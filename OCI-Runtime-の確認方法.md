Kubernetes では各ノードに配置された kubelet が CRI Runtime(Containerd, CRI-Oなど) を操作し、CRI runtimeがコンテナを OCI Runtime (runc, kata containerなど) でデプロイする。
kubectl コマンドでは以下のように CRI Runtime のみ確認でき、OCI Runtime を参照できない。
```
$ kubectl get nodes -o yaml
...
    nodeInfo:
      architecture: amd64
      bootID: 2df9a778-6245-4e49-8108-5999d83aed40
      containerRuntimeVersion: containerd://1.6.2
...
```
ここでは OCI Runtime の確認方法を記述する。

OCI Runtimeの変更
-----------------
デフォルトでは RunC が OCI Runtime として使われるが、ここでは Kata Container を OCI Runtime として使い、Kata Container が使われていることを確認する方法を調べる。
Kubespray では以下の設定によって、簡単に Kata Container を利用できる環境を作れる。
```
kata_containers_enabled: true
```
なお、Kata Container は実際に動作する仮想マシン（コンテナの代替）として QEMU や Firecracker が利用可能だが、現時点で Kubespray (v2.18) では QEMU しか選択できないため、QEMU を利用する。

Kubespray では Vagrantfile が提供されているため、それを使って評価環境を作成する。
この Vagrantfile は特に指定しなければ inventory/sample 配下のインベントリが使われるため、ここではその配下のファイルで Kata Container を有効にしている。
```
$ git diff
diff --git a/inventory/sample/group_vars/k8s_cluster/k8s-cluster.yml b/inventory/sample/group_vars/k8s_cluster/k8s-cluster.yml
index 81984333..94dbd8c6 100644
--- a/inventory/sample/group_vars/k8s_cluster/k8s-cluster.yml
+++ b/inventory/sample/group_vars/k8s_cluster/k8s-cluster.yml
@@ -206,7 +206,7 @@ dns_domain: "{{ cluster_name }}"
 container_manager: containerd
 
 # Additional container runtimes
-kata_containers_enabled: false
+kata_containers_enabled: true
 
 kubeadm_certificate_key: "{{ lookup('password', credentials_dir + '/kubeadm_certificate_key.creds length=64 chars=hexdigits') | lower }}"
$
$ vagrant up
...
PLAY RECAP *********************************************************************
k8s-1                      : ok=813  changed=224  unreachable=0    failed=0    skipped=1131 rescued=0    ignored=5   
localhost                  : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

Friday 13 May 2022  00:06:31 +0000 (0:00:00.049)       0:18:03.755 ************ 
=============================================================================== 
container-engine/kata-containers : download_file | Download item ------- 95.62s
download : download_file | Download item ------------------------------- 76.97s
download : download_file | Download item ------------------------------- 67.03s
download : download_file | Download item ------------------------------- 33.12s
container-engine/kata-containers : kata-containers | Copy kata-containers binary -- 28.67s
download : download_file | Download item ------------------------------- 28.25s
download : download_container | Download image if required ------------- 27.87s
kubernetes/preinstall : Update package management cache (APT) ---------- 24.63s
kubernetes/control-plane : kubeadm | Initialize first master ----------- 23.24s
download : download_container | Download image if required ------------- 22.54s
container-engine/crictl : download_file | Download item ---------------- 21.40s
download : download_container | Download image if required ------------- 20.53s
container-engine/containerd : download_file | Download item ------------ 18.38s
download : download_file | Download item ------------------------------- 16.09s
container-engine/nerdctl : download_file | Download item --------------- 15.64s
kubernetes-apps/network_plugin/flannel : Flannel | Wait for flannel subnet.env file presence -- 14.41s
download : download_file | Download item ------------------------------- 13.06s
kubernetes/preinstall : Install packages requirements ------------------ 11.48s
download : download_container | Download image if required ------------- 11.01s
container-engine/runc : download_file | Download item ------------------ 10.73s
$
```
vagrant up成功。
Kubernetes が正常動作していることを確認する。
```
$ vagrant ssh k8s-1
$ mkdir .kube
$ sudo cp /etc/kubernetes/admin.conf .kube/config
$ sudo chmod 600 .kube/config 
$ sudo chown vagrant .kube/config 
$
$ kubectl get nodes
NAME    STATUS   ROLES                  AGE     VERSION
k8s-1   Ready    control-plane,master   8m21s   v1.23.6
$ kubectl -n kube-system get pods
NAME                              READY   STATUS    RESTARTS   AGE
coredns-76b4fb4578-8ntkd          1/1     Running   0          8m1s
dns-autoscaler-7874cf6bcf-2l6qw   1/1     Running   0          7m57s
kube-apiserver-k8s-1              1/1     Running   1          9m17s
kube-controller-manager-k8s-1     1/1     Running   1          9m17s
kube-flannel-fk627                1/1     Running   0          8m23s
kube-proxy-5hggg                  1/1     Running   0          8m23s
kube-scheduler-k8s-1              1/1     Running   1          9m17s
nodelocaldns-kmzkd                1/1     Running   0          7m56s
$
```
なお、デフォルトでは runc が使われており、Kata Container 用の RuntimeClass kata-qemu が作られているので、それを指定することで Kata Container を使った  Pod が作られる。
```
$ kubectl get runtimeclass
NAME        HANDLER     AGE
kata-qemu   kata-qemu   3m34s
$
$ cat nginx.yaml 
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  runtimeClassName: kata-qemu
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
$
$ kubectl apply -f nginx.yaml
```
Kata Container 関連の Linux プロセスが作られていることを確認する。
```
$ ps -ef | grep kata
root       24716       1  0 21:57 ?        00:00:00 /opt/kata/bin/containerd-shim-kata-v2 -namespace k8s.io -address /run/containerd/containerd.sock -publish-binary /usr/local/bin/containerd -id aedc0c2888327383ec2c63bfbed1f96253534bc47cd6bb3e07bf9ffb1a6fe367
root       24738   24716  0 21:57 ?        00:00:00 /opt/kata/libexec/kata-qemu/virtiofsd --syslog -o cache=always -o no_posix_lock -o source=/run/kata-containers/shared/sandboxes/aedc0c2888327383ec2c63bfbed1f96253534bc47cd6bb3e07bf9ffb1a6fe367/shared --fd=3 -f --thread-pool-size=1
root       24744       1  2 21:57 ?        00:00:03 /opt/kata/bin/qemu-system-x86_64 -name sandbox-aedc0c2888327383ec2c63bfbed1f96253534bc47cd6bb3e07bf9ffb1a6fe367 -uuid b0a8a3ba-1970-4722-8205-7a6a1ac506b5 -machine q35,accel=kvm,kernel_irqchip=on,nvdimm=on -cpu host,pmu=off
```

nerdctl コマンド一覧
--------------------

- nerdctl info
- nerdctl stats
- nerdctl inspect

以下のように各コマンドでは OCI Runtime が確認できない。
```
# nerdctl info
Client:
 Namespace:     k8s.io
 Debug Mode:    false

Server:
 Server Version: v1.6.4
 Storage Driver: native
 Logging Driver: json-file
 Cgroup Driver: systemd
 Cgroup Version: 1
 Plugins:
  Log: json-file
  Storage: aufs native overlayfs
 Security Options:
  apparmor
  seccomp
   Profile: default
 Kernel Version: 5.4.0-109-generic
 Operating System: Ubuntu 20.04.4 LTS
 OSType: linux
 Architecture: x86_64
 CPUs: 2
 Total Memory: 1.937GiB
 Name: k8s-1
 ID: 507fda95-8b04-4c05-8553-4cc3e853fa39

WARNING: No swap limit support
#
# nerdctl stats
CONTAINER ID   NAME      CPU %      MEM USAGE / LIMIT     MEM %     NET I/O          BLOCK I/O         PIDS
04169b7a3620   --        0.00%      568KiB / 8EiB         0.00%     1.18GB / 408MB   0B / 0B           1
12f96d49a3a4   --        0.00%      504KiB / 8EiB         0.00%     1.18GB / 408MB   16.4kB / 0B       1
17cfe246d1e2   --        0.00%      13.04MiB / 8EiB       0.00%     1.18GB / 408MB   1.14MB / 12.3kB   6
200f8690d883   --        285.19%    45.25MiB / 8EiB       0.00%     1.18GB / 408MB   2.39MB / 0B       13
28a0187553bb   --        0.00%      480KiB / 8EiB         0.00%     108kB / 83.8kB   0B / 0B           1
2bc917f7ab1f   --        0.00%      17.68MiB / 8EiB       0.00%     1.18GB / 408MB   762kB / 0B        9
3e5798e20414   --        0.00%      496KiB / 8EiB         0.00%     462kB / 77.3kB   0B / 0B           1
4565c10a66a1   --        0.00%      10.83MiB / 476.8MiB   2.27%     1.18GB / 408MB   0B / 0B           8
492fb55a2156   --        0.00%      508KiB / 8EiB         0.00%     1.18GB / 408MB   0B / 0B           1
55aaeae551f6   --        0.00%      516KiB / 8EiB         0.00%     1.18GB / 408MB   0B / 0B           1
56da0d48a1c2   --        1222.81%   227MiB / 8EiB         0.00%     1.18GB / 408MB   2.56MB / 0B       16
8ce74a54e170   --        0.00%      9.625MiB / 170MiB     5.66%     1.18GB / 408MB   0B / 12.3kB       9
acd4761a8d35   --        0.00%      4.336MiB / 8EiB       0.00%     462kB / 77.3kB   0B / 24.6kB       7
c701505cff40   --        0.00%      12MiB / 170MiB        7.06%     108kB / 83.8kB   0B / 0B           9
de6e41678d6f   --        0.00%      580KiB / 8EiB         0.00%     1.18GB / 408MB   77.8kB / 0B       1
fb7b32848bb5   --        0.00%      532KiB / 8EiB         0.00%     1.18GB / 408MB   0B / 0B           1
#
# nerdctl inspect 56da0d48a1c2
[
    {
        "Id": "56da0d48a1c2007e44490baa58c3de8112eb03cf1f1e20d6c34aeb065d3a8c27",
        "Created": "2022-05-13T00:06:25.257845126Z",
        "Path": "kube-apiserver",
        "Args": [
            "--advertise-address=172.18.8.101",
            "--allow-privileged=true",
            "--anonymous-auth=True",
            "--apiserver-count=1",
            "--authorization-mode=Node,RBAC",
            "--bind-address=0.0.0.0",
            "--client-ca-file=/etc/kubernetes/ssl/ca.crt",
            "--default-not-ready-toleration-seconds=300",
            "--default-unreachable-toleration-seconds=300",
            "--enable-admission-plugins=NodeRestriction",
            "--enable-aggregator-routing=False",
            "--enable-bootstrap-token-auth=true",
            "--endpoint-reconciler-type=lease",
            "--etcd-cafile=/etc/ssl/etcd/ssl/ca.pem",
            "--etcd-certfile=/etc/ssl/etcd/ssl/node-k8s-1.pem",
            "--etcd-keyfile=/etc/ssl/etcd/ssl/node-k8s-1-key.pem",
            "--etcd-servers=https://172.18.8.101:2379",
            "--event-ttl=1h0m0s",
            "--insecure-port=0",
            "--kubelet-client-certificate=/etc/kubernetes/ssl/apiserver-kubelet-client.crt",
            "--kubelet-client-key=/etc/kubernetes/ssl/apiserver-kubelet-client.key",
            "--kubelet-preferred-address-types=InternalDNS,InternalIP,Hostname,ExternalDNS,ExternalIP",
            "--profiling=False",
            "--proxy-client-cert-file=/etc/kubernetes/ssl/front-proxy-client.crt",
            "--proxy-client-key-file=/etc/kubernetes/ssl/front-proxy-client.key",
            "--request-timeout=1m0s",
            "--requestheader-allowed-names=front-proxy-client",
            "--requestheader-client-ca-file=/etc/kubernetes/ssl/front-proxy-ca.crt",
            "--requestheader-extra-headers-prefix=X-Remote-Extra-",
            "--requestheader-group-headers=X-Remote-Group",
            "--requestheader-username-headers=X-Remote-User",
            "--secure-port=6443",
            "--service-account-issuer=https://kubernetes.default.svc.cluster.local",
            "--service-account-key-file=/etc/kubernetes/ssl/sa.pub",
            "--service-account-lookup=True",
            "--service-account-signing-key-file=/etc/kubernetes/ssl/sa.key",
            "--service-cluster-ip-range=10.233.0.0/18",
            "--service-node-port-range=30000-32767",
            "--storage-backend=etcd3",
            "--tls-cert-file=/etc/kubernetes/ssl/apiserver.crt",
            "--tls-private-key-file=/etc/kubernetes/ssl/apiserver.key"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Pid": 22452,
            "ExitCode": 0,
            "FinishedAt": "0001-01-01T00:00:00Z"
        },
        "Image": "k8s.gcr.io/kube-apiserver:v1.23.6",
        "ResolvConfPath": "",
        "HostnamePath": "",
        "LogPath": "",
        "Name": "",
        "Driver": "overlayfs",
        "Platform": "linux",
        "AppArmorProfile": "cri-containerd.apparmor.d",
        "Mounts": null,
        "NetworkSettings": {
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "192.168.121.36",
            "IPPrefixLen": 24,
            "MacAddress": "52:54:00:b5:07:71",
            "Networks": {
                "unknown-cni0": {
                    "IPAddress": "10.233.64.1",
                    "IPPrefixLen": 24,
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "92:33:af:3a:0d:2e"
                },
                "unknown-eth0": {
                    "IPAddress": "192.168.121.36",
                    "IPPrefixLen": 24,
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "52:54:00:b5:07:71"
                },
                "unknown-eth1": {
                    "IPAddress": "172.18.8.101",
                    "IPPrefixLen": 24,
                    "GlobalIPv6Address": "fd3c:b398:698:756:5054:ff:fefc:1506",
                    "GlobalIPv6PrefixLen": 64,
                    "MacAddress": "52:54:00:fc:15:06"
                },
                "unknown-flannel.1": {
                    "IPAddress": "10.233.64.0",
                    "IPPrefixLen": 32,
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "16:37:9a:00:07:a7"
                },
                "unknown-veth01bfc6d0": {
                    "IPAddress": "",
                    "IPPrefixLen": 0,
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "1a:44:f5:0a:8f:36"
                },
                "unknown-veth68ff3a55": {
                    "IPAddress": "",
                    "IPPrefixLen": 0,
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "de:d1:8b:29:b6:e0"
                }
            }
        }
    }
]
```