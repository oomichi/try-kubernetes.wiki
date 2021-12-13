直面した問題
-----------
Kubernetes Cluster環境上に MySQL8 をデプロイし、そのMySQL8 をバックエンドとした Keycloak をデプロイしていた。
MySQLはデータ用にPersistent Volumeを利用しており、そのバックエンドはNFS serverを利用していた。
NFS serverを利用していた際はKeycloak 含めて正常にデプロイ・動作していたが、RookでデプロイしたCephに切り換えたところ、Keycloak のデプロイが失敗するようになった。

環境
----
- Azure Virtual Machine(Standard_D8s_v3(8CPU cores, 32GB memory), Ubuntu20.04) * 3
- Linux Kernel: 5.11.0-1022-azure
- Ceph Storage device: Standard_LRS
- Kubernetes: v1.20.7
- Kubernetes deployment tool: Kubespray v2.16.0
- CNI: Calico + VXLAN
- Ceph image: v16.2.6
- Ceph OSD nodes: 3

原因
----
Ceph 切り替えに伴うI/O 性能劣化によって、Keycloak初期化時に行われる大量のDB操作がタイムアウトしていたことが原因だった。
Ceph Storage device に指定していた Standard_LRS を StandardSSD_LRS に切り換えることで対処した。

詳細
----
Root filesystem、NFS PV、StandardSSD_LRS/StandardSSD_LRS を Ceph Storage device として使用した際の Ceph PV をブロックサイズ 512, 1k, 4k で比較（fioコマンドで計測）
グラフ化したのが以下の通り。
Sequential Read, Random Read 共に Ceph を使った PV のほうが Local より速いことが分かる。

![sequential-read-2](https://user-images.githubusercontent.com/1287154/145746234-c3e25b8e-849c-4384-9d37-f3fa736527ce.jpg)
![random-read-2](https://user-images.githubusercontent.com/1287154/145746236-96ebb12d-c603-49f8-9869-21c2b46f6885.jpg)

一方、Writeになるとブロックサイズ 4k の Write 以外で Ceph が大幅に遅くなる。

![sequential-write-2](https://user-images.githubusercontent.com/1287154/145746237-25009afa-2c2f-4523-869a-c4fb83080f73.jpg)
![random-write-2](https://user-images.githubusercontent.com/1287154/145746239-dff823a5-0429-4295-9e59-58152f554b60.jpg)

4k ブロックのスケールが大きすぎて 1k 以下が読みづらいので、512, 1k のみでグラフを再表示すると以下のようになる。
特にブロックサイズ 512 の時の Ramdom Write が NFS PV の51kB/s に対して Ceph Standard_LRS で26kB/s と約半分、StandardSSD_LRS で32kB/s とかなり性能が悪くなる。
これが Keycloak の初期化処理時の DB 処理時間に大きな影響を与えているものと思われる。

![sequential-write-3](https://user-images.githubusercontent.com/1287154/145746238-adbe2f3d-e361-4904-863b-64cdc4ee4225.jpg)
![random-write-3](https://user-images.githubusercontent.com/1287154/145746241-b743295a-b1a2-4054-9996-7af00dd154b1.jpg)

「Ceph 性能」でググると MySQL のバックエンドで利用すると期待したような性能が出ないという話もあるので、一般的な性能問題のようにも見える。

TODO
----

- http://lists.ceph.com/pipermail/ceph-users-ceph.com/2019-July/036237.html の理解、試行
- OSD ノード数を増やすと性能が改選するという話もあるので、既存の OSD ノード3から増やした際のベンチマークを計測

性能測定用スクリプト
-----------------
```
$ cat fio.yaml 
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-fio-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: test-fio-pod
spec:
  volumes:
    - name: task-pv-storage
      persistentVolumeClaim:
        claimName: test-fio-pvc
  containers:
    - name: task-pv-container
      image: ubuntu
      command: ["/bin/sleep", "3650d"]
      volumeMounts:
        - mountPath: "/mnt/pv-test"
          name: task-pv-storage
$ cat test-fio.sh 
#!/bin/bash

KUBEEXEC="kubectl exec test-fio-pod --"
BS_PATTERNS="512 1k 4k"
RW_PATTERNS="read write randread randwrite"

set -e
kubectl apply -f ./fio.yaml
${KUBEEXEC} apt update
${KUBEEXEC} apt install -y fio

for blocksize in ${BS_PATTERNS}; do
    for rwoption in ${RW_PATTERNS}; do
        echo -n "Root,${blocksize},${rwoption}:"
        ${KUBEEXEC} fio -filename=/test500m -direct=1 -rw=${rwoption} -bs=${blocksize} -size=500m -numjobs=64 -runtime=10 -group_reporting -name=file1 | egrep "WRITE|READ"
        echo -n "PV,${blocksize},${rwoption}:"
        ${KUBEEXEC} fio -filename=/mnt/pv-test/test500m -direct=1 -rw=${rwoption} -bs=${blocksize} -size=500m -numjobs=64 -runtime=10 -group_reporting -name=file1 | egrep "WRITE|READ"
    done
done
```

今後
----
幅広い環境で動作可能にするため特定ハードウェアへの依存はできるだけ無くしたいので、標準的な Standard_LRS でも必要な
性能が出せるようにチューニングしたい（Ceph, Linux Kernel などパラメータはありそう）
