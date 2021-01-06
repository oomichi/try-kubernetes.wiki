Kubernetes PodがDocker container, Linux cgroup をベースにどのように実現されているのかをまとめる。

シンプルな busybox Pod を起動する。
```
$ kubectl describe pod pod-busybox
..
Node:         localhost/10.0.2.15
...
Containers:
  mycontainer:
    Container ID:  docker://7e5464e849a2335aed6f321b813c59422a809975b7c88d31b03236b0a6b441b4
```
10.0.2.15のworker node、docker ID: 7e5464e849a2335aed6f321b813c59422a809975b7c88d31b03236b0a6b441b4 で起動していることが分かる。
