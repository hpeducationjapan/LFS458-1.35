# 課題3.2: クラスタを拡張する 

別のターミナルを開き、2 番目のノードに接続します。containerd と Kubernetes ソフトウェアをインストールします。これは cpノードで行った多くのステップですが、すべてではありません。
このブックでは、worker プロンプトを使用します。追加されているノードは、正しいノードを追跡するのに役立つためです。プロンプトはユーザーとコマンドを実行するシステムの両方を示していることに注意してください。ターミナルセッションの色とフォントを変更して、正しいノードを追跡するのに役立つかもしれません。  <br>


**1. 前と同じプロセスを使用して、2 番目のノードに接続します。インストラクター主導のクラスセッションに参加している場合、同じ.pemキーと新しい IP を使用します。インストラクターが提供する新しいノードにアクセスします。新しいターミナルウィンドウに異なるタイトルまたは色を付けることは、2 つのシステムを追跡するための良いアイデアです。プロンプトは非常に似ているように見えることができます。**  

**2.**
```
student@setX-worker:~$ sudo -i
```
**3.**
```
root@setX-worker:~# apt-get update && apt-get upgrade -y
```
< 質問された場合、サービスの再起動を許可し、現在ローカルにインストールされているバージョンを維持します>  

**4. containerd エンジンをインストールします。依存ソフトウェアから始めます。**
```
root@setX-worker:~#  apt install apt-transport-https \
software-properties-common ca-certificates tree socat -y

root@setX-worker:~# swapoff -a
root@setX-worker:~# modprobe overlay
root@setX-worker:~# modprobe br_netfilter

root@setX-worker:~# cat << EOF | tee /etc/sysctl.d/kubernetes.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

root@setX-worker:~# sysctl --system

root@setX-worker:~# mkdir -p /etc/apt/keyrings
root@setX-worker:~# curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
| sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

root@setX-worker:~#  echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

root@setX-worker:˜# apt-get update && apt-get install containerd.io -y
root@setX-worker:˜# containerd config default | tee /etc/containerd/config.toml
root@setX-worker:˜# sed -e 's/SystemdCgroup = false/SystemdCgroup = true/g' -i /etc/containerd/config.toml
root@set-Xworker:˜# systemctl restart containerd
```
**5. ソフトウェアの GPG キーを取得します。**
```
root@set-Xworker:˜# curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key \
| sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

```

**6. Kubernetes リポジトリを追加します。**
```
root@setX-worker:~#  echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /" \
| sudo tee /etc/apt/sources.list.d/kubernetes.list

```

**7. リポジトリを更新してから Kubernetes ソフトウェアをインストールします。cp のバージョンと一致することを確認してください。**
```
root@setX-worker:~# apt-get update
```

**8.**  
```
root@setX-worker:~# apt-get install-y kubeadm=1.34.2-1.1 kubelet=1.34.2-1.1 kubectl=1.34.2-1.1
```

**9. システムが更新される場合、バージョンが残ることを確認します。**
```
root@setX-worker:~# apt-mark hold kubeadm kubelet kubectl
```

**10. cp サーバーの IP アドレスを見つけます。インターフェース名は、ノードが実行されている場所に応じて異なります。現在 GCE内では、このノードタイプのプライマリインターフェースはens4です。お客様のインターフェース名は異なる可能性があります。出力から、cp ノード IP が 10.128.0.3 であることがわかります。**
```
student@setX-cp:~$ hostname -i

10.128.0.3
``` 
```
student@setX-cp:~$ ip addr show ens4 | grep inet

  inet 10.128.0.3/32 brd 10.128.0.3 scope global ens4  
  inet6 fe80::4001:aff:fe8e:2/64 scope link  
```

**11. この時点で、cp ノードから join コマンドをコピーアンドペーストできました。そのコマンドは 24 時間のみ機能します。将来ノードを追加したい場合は、独自のjoin コマンドを作成します。cp ノードのトークンを見つけます。トークンはデフォルトで 24 時間続きます。より長い場合、トークンが存在しない場合は、次のコマンドで見られるsudokubeadm token create コマンドで新しいトークンを生成できます。**
```
studentsetX-master:~$ sudo kubeadm token create --print-join-command


kubeadm join k8scp:6443--token kcu55w.7jso85i0e2dsn05y \--discovery-token-ca-cert-hash
sha256:0fb62b3c47bfd3af3c15d21f2ab6082fad1f913b244d5980816f8147ce9936ef

```

**12. ワーカーノードで、cp サーバーのローカル DNS エイリアスを追加します。/etc/hostsファイルを編集し、cpIP アドレスを追加してk8scpという名前を割り当てます。エントリは、cp で行った編集と正確に同じである必要があります。**
```
root@setX-worker:~# vim /etc/hosts

10.128.0.3 k8scp        #<-- この行を追加  
127.0.0.1 localhost
...
```

**13. トークンとハッシュをsha256:long-hashとして使用して、第 2 番目/ワーカーノードからクラスタに参加します。cp サーバーのプライベートIP アドレスとポート6443 を使用します。cp の kubeadm init の出力には、まだ利用可能な場合は使用する例があります。**
```
root@setX-worker:~#  kubeadm join \
k8scp:6443 --token wcal99.hxv9v0gtnz42g6dr \
--discovery-token-ca-cert-hash \
sha256:0fb62b3c47bfd3af3c15d21f2ab6082fad1f913b244d5980816f8147ce9936ef --node-name=worker


[preflight] Running pre-flight checks
[preflight] Reading configuration from the cluster...
[preflight] FYI: You can look at this config file with 'kubectl -n kube-system get cm
,→ kubeadm-config -oyaml'
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Writing kubelet environment file with flags to file
,→ "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Activating the kubelet service
[kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap...
This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.
Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
  
```

**14. セカンダリシステムで kubectl コマンドを実行してみます。失敗するはずです。ローカルの.kube/configファイルにはクラスタまたは認証キーがありません。**
```
root@setX-worker:~# exit
student@setX-worker:~$ kubectl get nodes

The connection to the server localhost:8080 was refused  
- did you specify the right host or port?
```
  
```
student@setX-worker:~$ ls -l .kube  

ls: cannot access '.kube': No such file or directory  
```



以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter03/Lab3-3.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
