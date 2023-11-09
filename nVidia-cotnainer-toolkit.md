公式GitHub: https://github.com/NVIDIA/nvidia-container-toolkit

背景
----
LLMA系アプリケーションのコンテナにGPUを使わせるため、nVidiaのcontainer-toolkitを調べる必要が出てきた。
まずは、公式GitHubを翻訳しつつ理解する。

NVIDIA Container Toolkit
----
本ツールキットはGPUによって加速されたコンテナをビルド、実行するためのものだ。
NVIDIA GPUを活用するためにコンテナの設定を自動化するコンテナランタイムライブラリとユーティリティで本ツールキットは構成されている。
製品ドキュメントにはアーキテクチャ概要、プラットフォームサポート、そしてインストレーションガイド、ユーザーガイドが含まれている。
製品ドキュメントは https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/index.html

Getting Startd
---
NVIDIA driverがホストシステムのLinuxディストリビューションにインストールされている必要がある。
NVIDIA driverは https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html を参考にインストール。
CUDA Toolkitはホストシステムにインストールされている必要はない。

NVIDIA Container Toolkit自体のインストラクションは https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html を参考。

メモ
----
上記までのNVIDIA側の説明により、以下の疑問を持った。
- KubernetesではなくDocker上での実行を前提にしており、Kubernetesの場合はWorker nodeのホストOSにNVIDIA Driverをインストールしている必要がある。
AKSやEKSなどのマネージドKubernetesの場合、クラウドベンダはそのオプションを提供しているのか。
- DockerではなくPodmanを使った場合も問題なく本ツールキットを利用できるのか。

