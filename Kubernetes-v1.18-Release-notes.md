https://kubernetes.io/docs/setup/release/notes/#v1-18-0

Release notes から色々試してみる。

What's New (Major Themes)
=========================
Kubernetes Topology Manager が Beta へ
--------------------------------------
Topology Manager 機能は NUMA 環境における CPU やほかのデバイス（SR-IOV VFs など）のアライメントを行う。
これにより、低遅延のための快適化を実現する。
Topology Manager が存在する前は、CPU とデバイスの Manager はリソース配置をお互いに独立した形で行っていた。
これは複数の CPU ソケットを持つような巨大システムでは理想的とは言えないアロケーションとなってしまい、遅延が
重要なアプリケーションにおいて性能問題を引き起こしていた。
