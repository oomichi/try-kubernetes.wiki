Kubernetesを中心とした開発貢献の統計情報を提供するサイト devstat での計算方法を調べ、ここに整理する。
特に2022年4月10日頃に開発貢献数（Contributions）が大幅に増えた原因を中心に調べる。

概要
----
github 上のアクティビティをアーカイブし、Grafana で可視化するツール

アーカイブ部分は [gharchive](https://www.gharchive.org/) というツールを使っている。
gharchive は Shopify の開発者 Ilya Grigorik 氏がメンテナンスしている Open Source Software である。
gharchive = github archive?

gharchive
---------
github は20種類以上のイベントを提供している。
たとえば新たな commit, fork, 新たなチケットの作成、コメント投稿などのイベントだ。
gharchive はこれらのイベントを毎時集計、アーカイブする。
gharchive は REST API を通してクライアントにそれらの集計情報を提供する。

例: Activity for 1/1/2015 @ 3PM UTC
```
$ wget https://data.gharchive.org/2015-01-01-15.json.gz
```

参考
----
- ソースコード: https://github.com/cncf/devstats/
- プレゼン: https://www.youtube.com/watch?v=D3CMuxQymR8