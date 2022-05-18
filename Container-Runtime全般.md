Kubernetesで利用される Container Runtime 全般を整理する。
各ワーカーノードに配備されている kubelet から、CRI Runtime、OCI Runtime がどのように使われているのか、CRI と OCI の仕様を含めて整理する。

CRI(Container Runtime Interface) Runtime
-----------
https://kubernetes.io/docs/concepts/architecture/cri/ より

```
CRI は、Kubernetes コンポーネントの再コンパイルせずに幅広い Container Runtime を kubelet が
使えるようにするための plugin interface である。
Kubernetes クラスタにおいて各ノードで稼働する Container Runtime が必要であり、
それにより kubelet は Pod とそれを構成するコンテナを起動可能になる。
CRI は kubelet と Container Runtime がコミュニケーションを行うための主要プロトコルである。
CRI は gRPC プロトコルで定義されている。
```
