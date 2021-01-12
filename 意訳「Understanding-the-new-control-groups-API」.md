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
現在では Docker, LXC, OpenVZ, Kubernetes など Linux Containers を活用したプロジェクトでは、これら cgroup を活用していた。

Linux cgroup サブシステムの開発は 2006 年に Google の Rohit Seth と Paul Menage によって主導された。
初期、このプロジェクトは Process Containers と呼ばれていたが、その後 Control Groups に名称変更された。
この名称変更は Linux containers との混乱を避けるためであり、短縮名称として cgroup と呼ばれるようになった。

現在では 12 cgroup コントローラが cgroup v1 に存在している。一つを除くすべてが数年間存在している。
新たに追加されたコントローラが PIDs controller だ。これは Aditya Kali によって開発されたものであり、Kernel v4.3 で統合された。
