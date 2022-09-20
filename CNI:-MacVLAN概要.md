Kubespray開発でMacVLANのジョブが失敗し続ける問題に直面し、「そもそもMacVLANってなんだ？」というところから調べることにした。

MacVLAN概要
----------
macvlan は既にホストのインターフェースに接続済のスイッチのような機能である。
ホストのインターフェースは、物理インターフェースを複数の仮想インターフェースで共有するためにスレイブ化される。
それぞれの仮想インターフェースは異なるMACアドレスを持つ。
各macvlanが独自のMACアドレスを持つため、既にネットワーク上に存在する既存のDHCPサーバーを容易に利用できる。


関連サイト
- https://www.cni.dev/plugins/current/main/macvlan/
- https://backreference.org/2014/03/20/some-notes-on-macvlanmacvtap/