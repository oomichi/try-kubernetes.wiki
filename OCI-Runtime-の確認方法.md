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
