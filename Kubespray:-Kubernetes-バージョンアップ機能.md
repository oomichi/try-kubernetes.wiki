Kubernetesクラスタのデプロイメントツールの一つである Kubespray には Kubernetes クラスタのバージョンアップ機能がある。
ここではその機能を解説する。

まずは公式ドキュメントの翻訳から

公式ドキュメント
---------------
- https://github.com/kubernetes-sigs/kubespray/blob/master/docs/upgrades.md

Kubespray では初期デプロイメントと同じ方法で Kubernetes クラスタのバージョンアップを行う。
つまり、各コンポーネントは初期デプロイメントと同様の順番でダウンすることになる。

また、Kubernetes クラスタを構成するコンポーネントのバージョンを個別に指定することが可能である。
たとえば、以下のコンポーネントのバージョンが存在する。

- docker_version
- kube_version
- etcd_version
- calico_version
- calico_cni_version
- weave_version
- flannel_version
- kubedns_version

Graceful Upgrade
================
（Unsafe Upgrade もあるが商用で使うことは考えられないので、ここでは Graceful Upgrade のみ説明する）

