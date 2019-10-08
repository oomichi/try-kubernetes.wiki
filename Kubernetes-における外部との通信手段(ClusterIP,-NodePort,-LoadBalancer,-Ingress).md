https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0 を読む

意訳
```
Kubernetes において NodePort、LoadBalancer、Ingress の違いの説明を求められることが最近多い。
それらは全て外部から k8s クラスタへトラフィックを運ぶための異なる方法だ。
それぞれの詳細を見ていき、あなたにあったものを選ぼう。
```
ClusterIP
```
ClusterIP: ClusterIP service はデフォルトの k8s service だ。これはクラスタ内部で異なる APPs 間の
通信を行うのに使える。外部アクセスには対応しない。Internet からのアクセスが出来ないにも
関わらず、なぜ私がここで ClusterIP を挙げたのか。それは k8s proxy を使うことで Internet からの
アクセスが可能になるからだ。下記のコマンドで proxy を起動することにより、
http://localhost:8080/api/v1/proxy/namespaces/<NAMESPACE>/services/<SERVICE-NAME>:<PORT-NAME>/
でアクセス可能になる。たとえば
http://localhost:8080/api/v1/proxy/namespaces/default/services/my-internal-service:http/
などだ。

$ kubectl proxy --port=8080

どのようなときに ClusterIP + proxy を使うか。主に下記のようにデバッグ用途（商用では使うなとのこと）
1. Services のデバッグ
2. 内部 dashboard の表示、内部トラフィックの許可など
```
NodePort
```
NodePort: NodePort service は外部トラフィックを直接サービスに送り込む最も原始気的な方法だ。
NodePort はその名が示すとおり、全てのノード上で特定のポートをオープンし、そのポート宛の
トラフィックを特定サービスにフォワーディングする。そのサービスは Pod に LB する。

NodePort にはいくつかのデメリットがある。
1. 1つのポートあたり1つのサービスしかもてない。
2. 30000-32767 番の範囲のポートしか使えない。
3. もしもノードの IP アドレスが変わったら、それを（あなた自身で）処理しなければならない
これらの理由により、NodePort を商用で使うことはお薦めしない。
デモやその他の一時的な用途には使える。
```
LoadBalancer
```
LoadBalancer: LoadBalancer service は最も標準的な方法だ。GKE では、全てのトラフィックを
あなたのサービスにフォワーディングするために単一の IP アドレスをあなたに提供する
Network Load Balancer を作成する。
もしも service を外部に直接公開したい場合、この方法が default だ。
全てのトラフィックはサービスにフォワーディングされる。フィルタリングやルーティングは不要だ。
つまり、HTTP/HTTPSに関わらず、TCP、UDP、Websocket、gRPCなど何でも使える。

LoadBalancerの大きなデメリットは、それぞれの service が独自のIP アドレスを持つことがあり、
その公開したサービス毎の LoadBalancer に対してそれぞれ支払いする必要があることだ。
しかもそれは多くの場合、高額になる。
```
Ingress
```
前述のものとはことなり、Ingress は実際には service の一種ではない。
その代わりに、それは複数サービスの前に置かれ、クラスタへつながる smart router もしくは
entrypoint として動作する。
Ingress を使うことによって多くの異なることができ、そして多くの Ingress Controller の種類が
存在する。それらの Controller はそれぞれ異なる Capabilities を持っている。

GKE におけるデフォルトの Ingress Controller は HTTP(S) Load Balancer を作成する。
これは path もしくは subpath ベースのルーティングの両方を可能にする。
たとえば、foo.yourdomain.com で foo サービスをルーティングしつつ、
yourdomain.com/bar/ というパスで bar サービスをルーティングすることも可能だ。

Ingress はサービスを公開する上でもっともパワフルな方法だ。
しかし、同時に Ingress は最も複雑な方法と言えるだろう。
Ingress Controller は多くの種類がある。たとえば、Google Cloud Load Balancer、
Nginx、Contour、Istio さらに多くがある。
また、cert-manager のような Ingress Controllers向けのプラグインも存在する。

Ingress は同一IPアドレスに対して複数のサービスを公開したい場合にもっともパワフルな
方法になるだろう。同じ L7 プロトコル（HTTP/HTTPSなどの）で異なる複数のサービスを
公開することが可能だ。あなたは1つのロードバランサにのみ料金を支払えばよい。
```