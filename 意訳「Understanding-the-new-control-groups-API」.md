https://lwn.net/Articles/679786/ の意訳

大道まとめ
---------
- cgroups v1 と v2 が存在する
- cgroups v2 は v1 での反省（サブシステム間で一貫性のないインターフェース）を基に改善を図った。また、イベント発生通知の仕組みが性能的に大幅改善
- cgroups v2 では全コントローラ（リソースサブシステム）において1系統の階層しか作れないようになっている（unified hierarchy とも呼ばれる）
- cgroups v2 をマウントする際にはマウントタイプに cgroup2 を指定する（v1 のときは cgroup を指定）
- 2016年3月時点で cgroups v2 は初期開発段階
- 2019年10月時点で Fedora 31 がメジャーなディストロとして初めて cgroup v2 をデフォルトで有効化。Kubernetes は未だ未サポート。

記事の内容
=========

2016年3月23日、Rami Rosen氏が投稿した記事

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

cgroups v1 インターフェースを無効化する kernel command-line option: cgroup_no_v1 が kernel v4.6 で統合されたことを言及することは価値があるだろう。

cgroups v1 インターフェースを使うユーザ空間アプリケーションがあることも考慮し、cgroups v1 の Kernel サポートは少なくとも今後数年間は続くだろう。
それはちょうど我々が過去に iptables と ipchains でやったことと似たようなことだ。現在では iptables と nftables だが。
いくつかのユーザ空間アプリケーションは既に cgroups v2 への移行を始めている。例えば、systemd や CGManager だ。

cgroups の両バージョンはユーザによってマウントされた synthetic filesystem によって制御される。
直近の3年間の間、特別なマウントオプション __DEVEL__sane_behavior が cgroups v1 で有効になった。
このオプションはある実験的な機能を有効化するためのものだった。いくつかの機能は cgroups v2 を基に作られたものだった。
例えば、このオプションを使うことによって unified hierarchy mode を使うことを強要される。

systemd はリソース管理というよりはサービス管理のために cgroups を使い始めた。各 systemd service は個別の cgroup に
マッピングされた。しかしながら cgroups v2 への systemd の移行はまだ道半ばだ。__DEVEL__sane_behavior マウントオプションを使っているし。
また CGManager においても cgroups v2 のサポートは部分的である。それすらも Upstartを使った時のみ有効になるものであり、
systemd を使ったときは無効のままだ。

2016年3月現在、cgroups v2 で有効な cgroup controllers は、I/O, memory そして PIDs だけだ。CPU controller については既に実装パッチが存在し、
メーリングリストでの議論が行われている。

Heo によって投稿された resource groups サポートを追加するという興味深いパッチも出てきた。cgroups v1 において、同じプロセスの異なるスレッドを
別の cgroups へアサインすることができたが、しかし cgroups v2 ではそれができなくなるというものだ。結果として、プロセス内部のリソース管理は
異なるスレッドでの CPU サイクル制御は失われることになった。1つのプロセスのすべてのスレッドは同一の cgroup に所属しなければならなくなる。
提案された resource groups インフラでは、この失われた機能を setpriority() システムコールの拡張という形で実装されることになった。

cgroups v2 インターフェースの詳細
-------------------------------

cgroups v2 のマウントは以下のように行う。
```
mount -t cgroup2 none $MOUNT_POINT
```
注意点は -t で指定する type が変更になったことだ。cgroups v1 では -t cgroup を指定していたが、v2 では cgroup2 を指定することになる。
cgroups v1 では mount point はファイルシステムのどこでも良かった。しかし対照的に cgroups v2 ではマウントオプションは存在しない。

cgroups v2 をマウントすると、3つのコアインターフェースと共に cgroup のルートオブジェクトが生成される。例えば、/sys/fs/cgroup2 に
cgroups v2 がマウントされると、そのディレクトリ配下には以下の3つのファイルが作成される。

- cgroup.controllers: このファイルはその cgroup controllers がサポートされているのかを示している。
- cgroup.procs: cgroup filesystem を初めてマウントした際、root cgroup の cgroup.cprocs はゾンビプロセスを除き、すべてのプロセスの PIDs を含んでいる。
新たな cgroup が作られた際、その cgroup.procs は空である。新たな cgroup にプロセスを関連付けたい場合は cgroup.procs にその PID を書き込む必要がある。
- cgroup.subtree_control: そのサブ cgroup で有効な controllers を保持している。マウント直後、このファイルは空である。
デフォルトではサブ cgroup のすべての controllers が無効だからだ。
そのサブ cgroup における controllers の有効化、無効化は cgroups.subtree_control への書き込むによって制御する。
```
echo "+memory" > /sys/fs/cgroup2/cgroup.subtree_control
echo "-memory" > /sys/fs/cgroup2/cgroup.subtree_control
```

これら3つの cgroup コアインターフェースファイルは新たなサブ cgroup が作られるたびにそこに作られる。
3つのファイル意外に cgroup.events が作られる。このインターフェースファイルは non-root サブcgroup において一意なものだ。

cgroup.events ファイルはサブ cgroup に関連付けられたプロセス数を反映しており、"populated: value" というアイテムによって構成されている。
サブ cgroup にプロセスが何も関連付けられていない場合、この value は0になる。1以上のプロセスが関連付けられている場合、1 となる。

既に言及した通り、サブ cgroup の作成は cgroups v1 でのやり方と似た方式を採用している。しかし v2 では、cgroups v2 マウントポイント配下において、
1つの解消においてのみサブcgroup を作れることになる。新たなサブ cgroup が作成された時、cgroup.events の populated エントリの値は 0 であり、
それが示している通り新たな cgroup が作られた段階では何もプロセスが関連付けられていないことを示している。

ユーザ空間から poll(), inotify() または dnotify() を呼ぶことによって、このサブ cgroup におけるイベントをモニタリングできる。
またそれらのファイルの変更が通知されるようにできる。例えば、特定のサブ cgroup に関連付けられたプロセス中で最後のプロセスが終了したタイミングだったり、
最初のプロセスが特定のサブ cgroup に関連付けられたタイミングなどだ。この仕組みは cgroup v1 で行われたパラレルな仕組み release agent より
大幅に効率的な性能を誇る。

この通知の仕組みは特定の controller 固有のインターフェースファイルによって使われることもできる。例えば、cgroups v2 memory controller は
memory.events というインターフェースファイルがあり、それは OOM などのメモリイベントをモニタリング可能にするものである。

新たなサブ cgroup が作られるとき、そのサブ cgroup で有効になっている controller に対応した controller固有ファイルが作られる。
例えば、PIDs controller が有効になっている場合、2つのインターフェースファイルが作られることになる。pids.max と pids.current だ。
前者はその cgroup において fork 可能なプロセス数の上限であり、後者は現在のプロセス数を示している。

TODO: Let's take a look at two diagrams illustrating what ... を翻訳

サマリ
-----

cgroups v2 の実装はまだ終わっていない。前述の resource-group に関するパッチ以外にも、RDMA cgroup controller のパッチが現在パイプラインに入っている。
このパッチは cgroup ごとの resource accounting と制限を cgroup と RDMAデバイスごとに可能にしてくれる。現在これらのパッチは RFC フェーズを過ぎており、
そろそろ統合されると思われる。

我々が見てきた通り、cgroups v2 の新たなインターフェースは kernel において stable なインターフェースと宣言されており、cgroups v1 に対していくつかの利点がある。
ユーザ空間への通知などだ。一方で cgroups v2 の実装は未だ初期段階ではあるが、cgroups v1 よりも一貫性があり、最適化されたものになっている。