背景
----
プロジェクトの初期段階にシングルノードでの開発・テスト・PoCを行い、その後スケーラビリティ確保のためにKubernetesへ移行する、というシナリオが多くあった。
このシングルノードでのアプリデプロイを行うため、docker-compose、もしくはシングルノードのKubernetesクラスタを構築するのが多かったが、Podmanを使えばKubernetes的なアプリデプロイを軽量に行うことができるため、Kubernetesを知っている人には学習コストが低く、またKubernetesへの移行も容易なのではないかと考えた。
そこでここではKubernetes移行を前提にしつつ、podmanについて整理したいと思う。

Podman概要
----
Red Hatが中心となって開発している。
しかし、Red HatだけでなくUbuntuでもパッケージ提供されているため、幅広く使われている模様。
dockerdのようなデーモンはなく、podmanコマンド実行で全ての処理が行われる模様。

Podman実行
---

podman run コマンド実行
```
$ podman run -dt python
Resolved "python" as an alias (/etc/containers/registries.conf.d/shortnames.conf)
Trying to pull docker.io/library/python:latest...
Getting image source signatures
Copying blob 7c45daddd450 done
Copying blob f9a1922eee8a done
Copying blob 0a9573503463 done
Copying blob 7c632e57ea62 done
Copying blob 1ccc26d841b4 done
Copying blob 800d84653581 done
Copying blob 0952bd8ba4ec done
Copying blob f0f1ba982665 done
Copying config 3c055746a2 done
Writing manifest to image destination
Storing signatures
55c9a36ebd4490ae45128a78b5e1451e62f5ec5c455f76527ab31d6e2c95600d
$
$ podman ps
CONTAINER ID  IMAGE                            COMMAND     CREATED        STATUS            PORTS       NAMES
55c9a36ebd44  docker.io/library/python:latest  python3     8 seconds ago  Up 8 seconds ago              laughing_kowalevski
$
```

マニフェストの書き方
----