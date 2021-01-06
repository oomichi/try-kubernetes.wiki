Kubernetes PodがDocker container, Linux cgroup をベースにどのように実現されているのかをまとめる。

シンプルな busybox Pod を起動する。
- 10.0.2.15のworker node、docker ID: 7e5464e849a2335aed6f321b813c59422a809975b7c88d31b03236b0a6b441b4 で起動していることが分かる。

```
$ kubectl describe pod pod-busybox
..
Node:         localhost/10.0.2.15
...
Containers:
  mycontainer:
    Container ID:  docker://7e5464e849a2335aed6f321b813c59422a809975b7c88d31b03236b0a6b441b4
```

次にそのworker nodeにログインし、該当するDocker containerを確認する。
```
$ sudo docker ps
CONTAINER ID        IMAGE                                           COMMAND                  CREATED             STATUS              PORTS                    NAMES
7e5464e849a2        busybox                                         "sleep 3600"             4 minutes ago       Up 4 minutes                                 k8s_mycontainer_pod-busybox_default_4640f0a9-7443-449c-af2f-8a7d1b928a8c_0
...
```