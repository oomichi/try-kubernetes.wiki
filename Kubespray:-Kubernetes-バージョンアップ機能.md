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
----------------
（Unsafe Upgrade もあるが商用で使うことは考えられないので、ここでは Graceful Upgrade のみ説明する）
Kubespray はクラスタアップデート実施中にノードの cordon, drain と uncordoning を行うことをサポートしている。
これが upgrade-cluster.yml が cluster.yml と分離されている理由だ。これが kube-master が少なくとも1つは
デプロイされていることの条件となっている。
Graceful Upgrade は以下のコマンドで実施する。
```
$ kubectl get nodes
NAME          STATUS   ROLES    AGE   VERSION
kubespray01   Ready    master   76m   v1.17.13
kubespray02   Ready    master   75m   v1.17.13
kubespray03   Ready    <none>   74m   v1.17.13
$
$ ansible-playbook upgrade-cluster.yml -b -i inventory/sample/hosts.yml -e kube_version=v1.18.10
```
