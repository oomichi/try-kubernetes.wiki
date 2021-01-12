https://lwn.net/Articles/679786/ の意訳

Rami Rosen氏が投稿した記事

多くの年月が経った後、Linux Kernel の cgroup インフラストラクチャは API の変更を伴う書き直しが行われるようになった。
どのような変更が行われたのかを知ることは開発者、特にコンテナライゼーションに関わる開発者にとっては重要だ。
ここでは Linux Kernel v4.5 で商用利用可能な状況になった cgroup v2 の新たな機能について説明する。
これはスペインで行われた Netdev 1.1 カンファレンスでのプレゼンテーションをベースに書かれてる。
https://www.youtube.com/watch?v=zMJD8PJKoYQ

背景
----
cgroup サブシステムと関連したコントローラは複数のシステム資源 CPU, memory, I/O などを使用状況を含めて管理している。
それらは Linux の namespace サブシステムとともに管理されており、これらのサブシステムは Linux container の基礎を築いていた。
現在では Docker, LXC, OpenVZ, Kubernetes など Linux Containers を活用したプロジェクトでは、これら cgroup を活用している。

Linux cgroup サブシステムの開発は 2006 年に Google の Rohit Seth と Paul Menage によって主導された。
初期、このプロジェクトは Process Containers と呼ばれていたが、その後 Control Groups に名称変更された。
この名称変更は Linux containers との混乱を避けるためであり、短縮名称として cgroup と呼ばれるようになった。

現在では 12 cgroup コントローラが cgroup v1 に存在している。一つを除くすべてが数年間存在している。
新たに追加されたコントローラが PIDs controller だ。これは Aditya Kali によって開発されたものであり、Kernel v4.3 で統合された。
これは cgroup 内部に作成できる process 数を制限できる。これは fork-bomb 攻撃への解決策として利用可能だ。
PID 空間は最大数、約400万の PIDs (PID_MAX_LIMIT) から構成される。今日の RAM 容量を持ってすれば、1つのコンテナ内部からの
fork-bomb によって簡単に消費しきってしまうことが可能だ。PIDs controller は cgroup v1 と v2 の両方によってサポートされている。

長い間、多くの非一貫性、カオスに見える cgroup の実装について多くの批判があった。例えば、ある cgroup の中に subgroup を作成した場合、
いくつかの cgroup controllers はサブグループのパラメータを設定するが、他の controllers はそれを行わない。
また、他の例では interface files (cpuset controllerの clone_childrenなど) を使っている controllers があり、その files がすべての
controllers 上で現れるが実際に有効な files のは1つだけなど。

メンテ名である Tejun Heo は Youtube で "design followed implementation", "different decisions were taken for different controllers", and "sometimes too much flexibility causes a hindrance" と発言した。また 2012 年の LWN では、「cgroup は kernel 開発者が最も嫌っている kernel の機能の1つだ」とも言われた。

移行
----

cgroups v2 インターフェースは kernel v4.5 にて non-experimental と宣言された。しかしながら cgroups v1 サブシステムは kernel から削除されなかった。
つまり、system が起動した際、cgroups v1 と v2 両方が初期設定で有効になっているのだ。我々は両方を混在して利用できるが、同じタイプの controller を v1 と v2 両方
の cgroups で制御することはできない。

