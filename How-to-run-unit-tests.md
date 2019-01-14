kubernetes/kubernetes 配下の unit tests のローカル実行方法を記載する。

CI環境では pull-kubernetes-bazel-test ジョブが unit tests を流す。
```
Call:  /workspace/./test-infra/jenkins/../scenarios/kubernetes_bazel.py '--test=//... -//build/... -//vendor/...' --manual-test=//hack:verify-all --test-args=--config=unit --test-args=--build_tag_filters=-e2e,-integration --test-args=--test_tag_filters=-e2e,-integration --test-args=--flaky_test_attempts=3
```

https://github.com/kubernetes/community/blob/master/contributors/devel/testing.md#run-all-unit-tests に記載があった。

準備
----
```
$ wget https://dl.google.com/go/go1.11.1.linux-amd64.tar.gz
$ sudo tar -C /usr/local/ -xzf go1.11.1.linux-amd64.tar.gz
$ export PATH=$PATH:/usr/local/go/bin
$ echo "export PATH=$PATH:/usr/local/go/bin" >> $HOME/.bashrc
$ mkdir ${HOME}/go
$ echo "export GOPATH=${HOME}/go" >> ${HOME}/.bashrc
$ sudo apt-get update
$ sudo apt-get install make gcc
```

全 Unit Tests 実行
------------------
```
$ cd kubernetes
$ make test
```