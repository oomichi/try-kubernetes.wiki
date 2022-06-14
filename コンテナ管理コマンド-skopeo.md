概要
----
Kubespray のコードレビュー議論で「dockerコマンドの代りに nerdctl を使うべきかな」という指摘から
「nerdctl は containerd に依存しているから、skopeo のほうがさらに良いのではないか」という指摘が出てきた。
skopeo は使ったことがないので、試してココに記載していく。


参考
----
- https://www.redhat.com/en/blog/skopeo-10-released
