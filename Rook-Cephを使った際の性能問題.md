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

原因
----
Ceph 切り替えに伴うI/O 性能劣化によって、Keycloak初期化時に行われる大量のDB操作がタイムアウトしていたことが原因だった。
Ceph Storage device に指定していた Standard_LRS を StandardSSD_LRS に切り換えることで対処した。

詳細
----
Root filesystem と、StandardSSD_LRS を Ceph Storage device として使用した際の Ceph PV の比較データ（fioコマンドで計測）
```
Root,512,read:   READ: bw=8162KiB/s (8357kB/s), 8162KiB/s-8162KiB/s (8357kB/s-8357kB/s), io=79.7MiB (83.6MB), run=10005-10005msec
PV,512,read:   READ: bw=13.5MiB/s (14.1MB/s), 13.5MiB/s-13.5MiB/s (14.1MB/s-14.1MB/s), io=135MiB (141MB), run=10005-10005msec
Root,512,write:  WRITE: bw=301KiB/s (308kB/s), 301KiB/s-301KiB/s (308kB/s-308kB/s), io=3043KiB (3116kB), run=10107-10107msec
PV,512,write:  WRITE: bw=41.2KiB/s (42.2kB/s), 41.2KiB/s-41.2KiB/s (42.2kB/s-42.2kB/s), io=444KiB (454kB), run=10764-10764msec
Root,512,randread:   READ: bw=8184KiB/s (8381kB/s), 8184KiB/s-8184KiB/s (8381kB/s-8381kB/s), io=80.0MiB (83.9MB), run=10010-10010msec
PV,512,randread:   READ: bw=20.4MiB/s (21.4MB/s), 20.4MiB/s-20.4MiB/s (21.4MB/s-21.4MB/s), io=204MiB (214MB), run=10004-10004msec
Root,512,randwrite:  WRITE: bw=238KiB/s (243kB/s), 238KiB/s-238KiB/s (243kB/s-243kB/s), io=2459KiB (2518kB), run=10344-10344msec
PV,512,randwrite:  WRITE: bw=31.9KiB/s (32.7kB/s), 31.9KiB/s-31.9KiB/s (32.7kB/s-32.7kB/s), io=351KiB (359kB), run=10986-10986msec
Root,1k,read:   READ: bw=15.0MiB/s (16.7MB/s), 15.0MiB/s-15.0MiB/s (16.7MB/s-16.7MB/s), io=160MiB (168MB), run=10030-10030msec
PV,1k,read:   READ: bw=24.3MiB/s (25.4MB/s), 24.3MiB/s-24.3MiB/s (25.4MB/s-25.4MB/s), io=243MiB (254MB), run=10004-10004msec
Root,1k,write:  WRITE: bw=601KiB/s (615kB/s), 601KiB/s-601KiB/s (615kB/s-615kB/s), io=6074KiB (6220kB), run=10113-10113msec
PV,1k,write:  WRITE: bw=77.8KiB/s (79.6kB/s), 77.8KiB/s-77.8KiB/s (79.6kB/s-79.6kB/s), io=842KiB (862kB), run=10825-10825msec
Root,1k,randread:   READ: bw=16.0MiB/s (16.8MB/s), 16.0MiB/s-16.0MiB/s (16.8MB/s-16.8MB/s), io=161MiB (168MB), run=10006-10006msec
PV,1k,randread:   READ: bw=44.3MiB/s (46.4MB/s), 44.3MiB/s-44.3MiB/s (46.4MB/s-46.4MB/s), io=443MiB (465MB), run=10012-10012msec
Root,1k,randwrite:  WRITE: bw=514KiB/s (526kB/s), 514KiB/s-514KiB/s (526kB/s-526kB/s), io=5196KiB (5321kB), run=10118-10118msec
PV,1k,randwrite:  WRITE: bw=57.1KiB/s (58.4kB/s), 57.1KiB/s-57.1KiB/s (58.4kB/s-58.4kB/s), io=635KiB (650kB), run=11125-11125msec
Root,4k,read:   READ: bw=63.0MiB/s (67.1MB/s), 63.0MiB/s-63.0MiB/s (67.1MB/s-67.1MB/s), io=640MiB (672MB), run=10008-10008msec
PV,4k,read:   READ: bw=93.3MiB/s (97.8MB/s), 93.3MiB/s-93.3MiB/s (97.8MB/s-97.8MB/s), io=934MiB (979MB), run=10007-10007msec
Root,4k,write:  WRITE: bw=2411KiB/s (2469kB/s), 2411KiB/s-2411KiB/s (2469kB/s-2469kB/s), io=23.8MiB (24.0MB), run=10116-10116msec
PV,4k,write:  WRITE: bw=7764KiB/s (7950kB/s), 7764KiB/s-7764KiB/s (7950kB/s-7950kB/s), io=76.1MiB (79.8MB), run=10039-10039msec
Root,4k,randread:   READ: bw=63.9MiB/s (67.0MB/s), 63.9MiB/s-63.9MiB/s (67.0MB/s-67.0MB/s), io=641MiB (672MB), run=10024-10024msec
PV,4k,randread:   READ: bw=149MiB/s (156MB/s), 149MiB/s-149MiB/s (156MB/s-156MB/s), io=1493MiB (1566MB), run=10007-10007msec
Root,4k,randwrite:  WRITE: bw=1883KiB/s (1928kB/s), 1883KiB/s-1883KiB/s (1928kB/s-1928kB/s), io=18.6MiB (19.5MB), run=10137-10137msec
PV,4k,randwrite:  WRITE: bw=1280KiB/s (1311kB/s), 1280KiB/s-1280KiB/s (1311kB/s-1311kB/s), io=12.8MiB (13.4MB), run=10200-10200msec
```
これでは分かりにくいので、グラフ化したのが以下の通り。
Sequential Read, Randome Read 共に Ceph を使った PV のほうが Local より速いことが分かる。

![sequential-read](https://user-images.githubusercontent.com/1287154/145662105-b264dbb9-b3c8-4b19-b02b-7486f01013c9.jpg)
![random-read](https://user-images.githubusercontent.com/1287154/145662108-53e99670-683e-4c07-a412-244211742edd.jpg)

一方、Writeになるとブロックサイズ 4k の Sequential Write 以外で Ceph が大幅に遅くなる。
特に Keycloak の DB 初期化で使われるであろう 1k 以下の Random Write では 8分の1くらいまで遅くなっている。

![sequential-write](https://user-images.githubusercontent.com/1287154/145662143-ba6fdf63-4c01-4f00-bd98-04cd01a0041a.jpg)
![random-write](https://user-images.githubusercontent.com/1287154/145662145-be62dd92-8111-4942-bb9d-fdd65cbcac2e.jpg)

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
