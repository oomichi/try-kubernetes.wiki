背景
----
プロジェクトの初期段階にシングルノードでの開発・テスト・PoCを行い、その後スケーラビリティ確保のためにKubernetesへ移行する、というシナリオが多くあった。
このシングルノードでのアプリデプロイを行うため、docker-compose、もしくはシングルノードのKubernetesクラスタを構築するのが多かったが、Podmanを使えばKubernetes的なアプリデプロイを軽量に行うことができるため、Kubernetesを知っている人には学習コストが低く、またKubernetesへの移行も容易なのではないかと考えた。
そこでここではKubernetes移行を前提にしつつ、podmanについて整理したいと思う。

Podman概要
----
Red Hatが中心となって開発している。
しかし、Red HatだけでなくUbuntuでもパッケージ提供されているため、幅広く使われている模様。
dockerdのようなデーモンはなく、podmanコマンド実行で全ての処理が行われる模様。

Podman実行
---

podman run コマンド実行
```
$ podman run -dt python
Resolved "python" as an alias (/etc/containers/registries.conf.d/shortnames.conf)
Trying to pull docker.io/library/python:latest...
Getting image source signatures
Copying blob 7c45daddd450 done
Copying blob f9a1922eee8a done
Copying blob 0a9573503463 done
Copying blob 7c632e57ea62 done
Copying blob 1ccc26d841b4 done
Copying blob 800d84653581 done
Copying blob 0952bd8ba4ec done
Copying blob f0f1ba982665 done
Copying config 3c055746a2 done
Writing manifest to image destination
Storing signatures
55c9a36ebd4490ae45128a78b5e1451e62f5ec5c455f76527ab31d6e2c95600d
$
$ podman ps
CONTAINER ID  IMAGE                            COMMAND     CREATED        STATUS            PORTS       NAMES
55c9a36ebd44  docker.io/library/python:latest  python3     8 seconds ago  Up 8 seconds ago              laughing_kowalevski
$
```
コンテナのストップ
```
$ podman stop 55c9a36ebd44
55c9a36ebd44
$
$ podman ps
CONTAINER ID  IMAGE       COMMAND     CREATED     STATUS      PORTS       NAMES
$
$ podman ps -a
CONTAINER ID  IMAGE                                    COMMAND               CREATED         STATUS
  PORTS                   NAMES
1cdfa20f0dbc  k8s.gcr.io/pause:3.5                                           4 days ago      Created
  0.0.0.0:8080->8443/tcp  4058843aef63-infra
42e4f2549bf2  quay.io/centos7/httpd-24-centos7:latest  /usr/bin/run-http...  4 days ago      Created
  0.0.0.0:8080->8443/tcp  httpd_in_pod
55c9a36ebd44  docker.io/library/python:latest          python3               18 minutes ago  Exited (137) 48 seconds ago                          laughing_kowalevski
$
```
Kubernetesマニフェストの利用
```
$ cat podman-nginx.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-podman
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
  restartPolicy: Never
$
$ podman play kube podman-nginx.yaml
Error: short-name "nginx" did not resolve to an alias and no unqualified-search registries are defined in "/etc/containers/registries.conf"
$
```

マニフェストの書き方
----