直面した問題
-----------
Kubernetes Cluster環境上に MySQL8 をデプロイし、そのMySQL8 をバックエンドとした Keycloak をデプロイしていた。
MySQLはデータ用にPersistent Volumeを利用しており、そのバックエンドはNFS serverを利用していた。
NFS serverを利用していた際はKeycloak 含めて正常に動作していたが、RookでデプロイしたCephに切り換えたところ、Keycloak のデプロイが失敗するようになった。

環境
----
- Azure Virtual Machine(Standard_D8s_v3(8CPU cores, 32GB memory), Ubuntu20.04) * 3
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
