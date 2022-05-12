Kubernetes では各ノードに配置された kubelet が CRI Runtime(Containerd, CRI-Oなど) を操作し、CRI runtimeがコンテナを OCI Runtime (runc, kata containerなど) でデプロイする。
kubectl コマンドでは以下のように CRI Runtime のみ確認でき、OCI Runtime を参照できない。
```
$ kubectl get nodes -o yaml
...
    nodeInfo:
      architecture: amd64
      bootID: 2df9a778-6245-4e49-8108-5999d83aed40
      containerRuntimeVersion: containerd://1.6.2
...
```
ここでは OCI Runtime の確認方法を記述する。

OCI Runtimeの変更
-----------------
デフォルトでは RunC が OCI Runtime として使われるが、ここでは Kata Container を OCI Runtime として使い、Kata Container が使われていることを確認する方法を調べる。
Kubespray では以下の設定によって、簡単に Kata Container を利用できる。
```
kata_containers_enabled: true
```
なお、Kata Container は実際に動作する仮想マシン（コンテナの代替）として QEMU や Firecracker が利用可能だが、現時点で Kubespray (v2.18) では QEMU しか選択できないため、QEMU を利用する。
