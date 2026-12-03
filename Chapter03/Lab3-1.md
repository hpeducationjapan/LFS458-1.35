# 課題3.1: Kubernetes のインストール


**概要**

さまざまなベンダがKubernetes のインストールツールを提供しています。その一つであるkubeadm の使い方をこの演習で学びます。kubeadm はKubernetes クラスタを構築する方法の主流になると期待されており、コミュニティがサポートする独立ツールです。  

**プラットフォーム: Digital Ocean, GCP, AWS, VirtualBox など**

このラボはUbuntu 24.04 インスタンス上で作成されており、Google Cloud Platform (GCP) 上で実行されています。ベンダーに依存しないように記述されているため、AWS、ローカルハードウェア、または仮想化環境内で実行できます。最大限の柔
軟性とオプションを提供するためです。プラットフォームごとに異なるアクセス方法と検討事項があります。v1.21.0 の時点で、VirtualBox の最小サイズ (ほぼ動作する状態) は 3vCPU/4G メモリ/5G の最小 OS (cp 用) と 1vCPU/2G メモリ/5G の最小OS(ワーカーノード用)です。その他のプロバイダーのほとんどは2CPU/7.5G で動作します。    
<br>

自分のサーバーを使う場合、すべてのノードでスワップを無効にし、ネットワークインターフェースが1つだけであることを確認する必要があります。複数のインターフェースはサポートされていますが、追加の設定が必要です。kubeadmコマンドを使用する際に警告またはエラーとして表示されるその他の要件があるかもしれません。ほとんどのコマンドは通常ユーザーとして実行されますが、ルート権限が必要なコマンドもあります。ノードにリモートアクセスする場合(GCPやAWSなど)、Linux または Mac を使用していない場合はPuTTY などのSSH クライアントを使う必要があります。PuTTY はwww.putty.orgからダウンロードできます。ノードにアクセスするために.pemまたは.ppkファイルが必要です。各クラウドプロバイダーは、このファイルをダウンロードまたは作成するプロセスを持っています。対面のインストラクター主導のトレーニングに参加している場合、ファイルはクラス中に提供されます。  

**重要**

Kubernetes を学習する間、すべてのファイアウォールを無効にしてください。コンポーネント間の通信に必要なポートのリストがありますが、必要な程度に完全でない可能性があります。GCP を使用する場合、プロジェクトにすべてのポートへのすべてのトラフィックを許可するルールを追加できます。VirtualBox を使用する場合、VM 間のネットワーキングをプロミスキャスモード（すべてのトラフィックを受信するモード）に設定する必要があります。  
<br>
次の演習では、単一ノードにKubernetes をインストールしてからクラスタを拡張し、計算リソースを追加します。使用する両ノードは同じサイズで、2 vCPU と 7.5G のメモリを提供します。より小さいノードを使用することはできますが、より遅く実行され、奇妙なエラーが発生する可能性があります。  

**YAML ファイルとホワイトスペース**

様々な演習ではYAMLファイルを使用します。このファイルはテキストに含まれています。時間が許せば、いくつかのファイルを自分で書くことをお勧めします。YAML の構文には空白のインデント要件があり、これは学ぶことが重要です。重要な注意:YAML ファイルでタブを使用しないでください。スペースのみを使用してください。インデンテーションが重要です。  
<br>
PDF を使用する場合、コピーアンドペーストを使用することはしばしば単一引用符を正しく貼り付けません。バッククォートとして貼り付けます。手動で修正する必要があります。ラボで説明されているファイルは、圧縮tar ファイルとしても利用可能になっています。このURLに移動してリソースを表示できます:  
https://training.linuxfoundation.org/cm/LFS458-JP  
ログインする際は、ユーザ名：LFtraining   パスワード：Penguin2014 を利用してください。  
<br>
現在のファイルの名前とリンク（講座が新しくなると変わります）を見つけたら、次のようにコマンドラインでwget を実行してノードにファイルをダウンロードし、展開します:  
```
$ wget https://cm.lf.training/LFS458-JP/LFS458-JP_V1.35.2_SOLUTIONS.tar.xz \
--user=LFtraining --password=Penguin2014

$  tar -xvf LFS458-JP_V1.35.2_SOLUTIONS.tar.xz
 
```
(注: PDF ビューアによって、上記の指示をコピーアンドペーストする場合、アンダースコアが消える可能性があり、スペースに置き換わるため、コマンドラインを手動で編集する必要があるかもしれません！)  

<br>
<br>

## Kubernetes をインストールする

コントロールプレーン (cp) とワーカーノードにログインします。対面のインストラクター主導のトレーニングに参加している場合、ノードの IP アドレスはインストラクターによって提供されます。SSH ターミナルを使用しているかPuTTYを使用しているかに応じて、アクセスするために.pemまたは.ppkキーを使用する必要があります。インストラクターはこれを提供します。  

**1. 1 つ目のノードでターミナルセッションを開きます。**

例えば、PuTTYまたはSSHセッション経由で最初のGCPノードに接続します。ユーザー名は表示されているもの(student) と異なる場合があります。ユーザーが存在しない場合は、非 root ユーザーを作成します。例で使用されているIPは、使用するIPと異なります。pem または ppk キーのアクセスモードを調整する必要があるかもしれません。この例は、Mac または Linux システムでモードを変更する方法を示しています。Windows も同様のプロセスがあるかもしれません。  
```
[student@laptop ~]$ chmod 400 LFS458-JP.pem
[student@laptop ~]$ ssh -i LFS458.pem student@35.226.100.87

The authenticity of host '54.214.214.156 (35.226.100.87)' can't be established.  
ECDSA key fingerprint is SHA256:IPvznbkx93/Wc+ACwXrCcDDgvBwmvEXC9vmYhk2Wo1E.  
ECDSA key fingerprint is MD5:d8:c9:4b:b0:b0:82:d3:95:08:08:4a:74:1b:f6:e1:9f.  
Are you sure you want to continue connecting (yes/no)?yes  
Warning: Permanently added '35.226.100.87' (ECDSA) to the list of known hosts.  
< 省略>
```
**2. 上記のwget コマンドを使用してコースのtarball をダウンロードして展開します。もう一度、コピーアンドペーストは常にアンダースコア文字を貼り付けるわけではありません。**  

**3. コマンドを入力することをお勧めします。PDF または e ラーニングを使用している場合は、コピーアンドペーストの代わりにコマンドを入力してください。コマンドを入力することで、コマンドと概念の両方を覚える可能性が高くなります。いくつかの例外があります。例えば、長いハッシュまたは出力がコピーするのが容易で、学習の機会を提供しない場合です。**

**4. rootになり、システムを更新およびアップグレードします。いくつかの質問が聞かれるかもしれません。その場合、再起動を許可し、現在インストールされているローカルバージョンを保持してください。これはyesその後2です。**
 
```
student@setX-cp:~$ sudo -i
root@setX-cp:~# apt-get update && apt-get upgrade -y

< 省略>  
You can choose this option to avoid being prompted; instead,  
all necessary restarts will be done for you automatically  
so you can avoid being asked questions on each library upgrade. 
```
```
Configuration file '/etc/cloud/cloud.cfg'
 ==> Modified (by you or by a script) since installation.
 ==> Package distributor has shipped an updated version.
   What would you like to do about it ?  Your options are:
    Y or I  : install the package maintainer's version
    N or O  : keep your currently-installed version
      D     : show the differences between the versions
      Z     : start a shell to examine the situation
 The default action is to keep your current version.
*** cloud.cfg (Y/I/N/O/D/Z) [default=N] ?  デフォルトでリターン

< 省略>  
No containers need to be restarted.

User sessions running outdated binaries:
 student @ session #1: sshd[950,1048]
 student @ user manager service: systemd[955]

No VM guests are running outdated hypervisor (qemu) binaries on this host.
N: Some packages may have been kept back due to phasing.

```

**5. nano(使い勝手の良いエディタ)、vim、emacs のようなテキストエディタをインストールします。いずれも使えますが、この演習で
は vim を使います。**
```
root@setX-cp:~# apt-get install -y vim

< 省略>
```

**6.  コンテナ環境の主な選択肢はcontainerd、cri-o、および古いクラスタでは Docker です。containerd をクラスに勧めます。デプロイが簡単で、クラウドプロバイダーによって一般的に使用されているためです。**

コンテナエンジンは 1 つだけインストールしてください。複数のエンジンがインストールされている場合、kubeadm の初期化プロセス検索パターンは現在 Docker を使用します。また、containerd 以外のエンジンは一部のコマンドで異なる出力を表示する可能性があることに注意してください。    

**7. 全ての依存関係を確保するため、いくつかのパッケージをインストール必要があります。バックスラッシュは必ずしも必要ではなく、一行で入力する場合は削除できることに注意してください。**
```
root@setX-cp:~# apt install apt-transport-https tree \
software-properties-common ca-certificates socat-y

< 省略 >
```

**8. swap を無効化していない場合は、無効化してください。クラウドプロバイダーは、swap をイメージ内で無効化しています。**
```
root@setX-cp:~# swapoff -a
```

**9. 今後のステップで使用できるようにモジュールをロードします。**
```
root@setX-cp:~# modprobe overlay

root@setX-cp:~# modprobe br_netfilter
```

**10. 必要なトラフィックを許可するようにカーネルネットワークを更新します。シェルが大なり記号 (>) を追加して、キャリッジリターン後にコマンドが続くことを示すことに注意してください。**
```
root@setX-cp:~# cat << EOF | tee /etc/sysctl.d/kubernetes.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
```

**11. 変更が現在のカーネルでも使用されていることを確認します。**
```
root@setX-cp:~# sysctl --system

* Applying /etc/sysctl.d/10-console-messages.conf ...
kernel.printk = 4 4 1 7
* Applying /etc/sysctl.d/10-ipv6-privacy.conf ...
...
net.ipv6.conf.all.use_tempaddr = 2
net.ipv6.conf.default.use_tempaddr = 2
* Applying /etc/sysctl.d/10-kernel-hardening.conf ...
kernel.kptr_restrict = 1
< 省略 >
```

**12. ソフトウェアをインストールするために必要なキーをインストールします。**
```
root@setX-cp:~# sudo mkdir -p /etc/apt/keyrings
root@setX-cp:~# curl-fsSL https://download.docker.com/linux/ubuntu/gpg \
| gpg--dearmor-o /etc/apt/keyrings/docker.gpg

root@setX-cp:~# echo \
"deb [arch=$(dpkg--print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(lsb_release-cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

```

**13. containerd ソフトウェアをインストールします**
```
root@setX-cp:~# apt-get update && apt-get install containerd.io-y
root@setX-cp:~# containerd config default | tee /etc/containerd/config.toml
root@setX-cp:~# sed-e 's/SystemdCgroup = false/SystemdCgroup = true/g'-i /etc/containerd/config.toml
root@setX-cp:~# systemctl restart containerd

Reading package lists... Done
Building dependency tree
Reading state information... Done
The following packages were automatically installed and are no longer required:
< 省略 >
```

**14. Kubernetes パッケージリポジトリの公開署名キーをダウンロードします。**
```
root@setX-cp:˜# curl-fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key \
| sudo gpg--dearmor-o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

```

**15.  適切なKubernetes apt リポジトリを追加します。このリポジトリは Kubernetes 1.34 のみのパッケージを持っていることに注意してください。他の Kubernetes マイナーバージョンの場合は、URL の Kubernetes マイナーバージョンを希望のマイナーバージョンに変更する必要があります。**
```
root@setX-cp:˜# echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /" \
| sudo tee /etc/apt/sources.list.d/kubernetes.list


deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg]
https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /

```  

**16. 新しいリポジトリで更新します。これにより、更新されたリポジトリ情報がダウンロードされます。**
```
root@setX-cp:~# apt-get update

< 省略>
```

**17. Kubernetes ソフトウェアをインストールします。定期的なリリースがあり、最新のものはコマンドラインで等号とバージョン情報を省略することで使用できます。歴史的に、新しいバージョンには多くの変更があり、バグが発生する可能性が高いです。その結果、インストールするソフトウェアを最近ですが安定したバージョンに保持します。後のラボではクラスタを新しいバージョンに更新します。**

```
root@setX-cp:~# apt-get install-y kubeadm=1.34.2-1.1 kubelet=1.34.2-1.1 kubectl=1.34.2-1.1

< 省略>
```
```
root@setX-cp:~# apt-mark hold kubelet kubeadm kubectl  

kubelet set on hold.  
kubeadm set on hold.  
kubectl set on hold.
```

**18. コントロールプレーンサーバのプライマリインターフェイスのIP アドレスを探します。**

以下の例ではens4インターフェースと IPは10.128.0.3です。お客様の IP アドレスは異なる可能性があります。IP アドレスを確認する 2 つの方法があります。  
    
```
root@setX-cp:~# hostname -i

10.128.0.3
```
```
root@setX-cp:~# ip addr show

....  
2: ens4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1460 qdisc mq state UP group default qlen 1000  
link/ether 42:01:0a:80:00:18 brd ff:ff:ff:ff:ff:ff  
inet 10.128.0.3/32 brd 10.128.0.3 scope global ens4  
valid_lft forever preferred_lft forever  
inet6 fe80::4001:aff:fe80:18/64 scope link  
valid_lft forever preferred_lft forever  
....  
```

**19. コントロールプレーン(cp) サーバーのローカル DNS エイリアスを追加します。/etc/hostsファイルを編集し、上記の IP アドレスを追加してk8scpという名前を割り当てます。**
```
root@setX-cp:~# vim /etc/hosts

10.128.0.3 k8scp       #<-- この行を追加
10.128.0.3 cp          #<-- この行を追加
127.0.0.1 localhost
....
```

**20.  クラスタの設定ファイルを作成します。**

いくつかのオプションを含めることができますが、それらは containerd、Docker、cri-o で異なります。コースの tarball に含まれているファイルを使用してください。クラスタが初期化された後、使用される他のデフォルト値を確認します。将来のラボでロードバランサーをデプロイするときにネットワーク証明書が機能し続けるため、IP ではなく/etc/hostsに追加したノードエイリアスを使用してください。ファイルはすでにコースの tarball に含まれており、変更は必要ありません。    

```
root@setX-cp:˜#  cp /home/student/LFS458-JP/SOLUTIONS/s_03/kubeadm-config.yaml /root/

root@setX-cp:˜# vim kubeadm-config.yaml

```
![chap3-13](/uploads/7efb310bcd620702d72c87d488af3b83/chap3-13.png){width=900 height=203}

[kubeadm-config.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter03/labfiles/kubeadm-config.yaml)
 

**21. コントロールプレーンノードを初期化し、出力内容を一行ずつ読みましょう。**

。ソフトウェアが成熟するにつれて出力が変わることを期待してください。最後に、非root ユーザーとして実行する設定の指示があります。トークンも記載されています。この情報は後でkubeadm token list コマンドで見つけることができます。出力はまた、クラスタへのPodネットワークを作成するように指示します。これが次のステップになります。ネットワークの設定を渡します。Cilium は設定ファイルに持っています。注意してください: 出力は、以下の演習ステップで完了する複数のコマンドをリストします。   
```
root@setX-cp:~# kubeadm init--config=kubeadm-config.yaml--upload-certs--node-name=cp tee kubeadm-init.out 

(teeを使い、のちの確認のために出力を保存します。)  

[init] Using Kubernetes version: v1.34.2  
[preflight] Running pre-flight checks  

< 省略 >

You can now join any number of the control-plane node  
running the following command on each as root:  
kubeadm join k8scp:6443 --token vapzqi.et2p9zbkzk29wwth \  
--discovery-token-ca-cert-hash
,→ sha256:f62bf97d4fba6876e4c3ff645df3fca969c06169dee3865aab9d0bca8ec9f8cd \
--control-plane --certificate-key
,→ 911d41fcada89a18210489afaa036cd8e192b1f122ebb1b79cce1818f642fab8
Please note that the certificate-key gives access to cluster sensitive
data, keep it secret!
As a safeguard, uploaded-certs will be deleted in two hours; If
necessary, you can use
"kubeadm init phase upload-certs --upload-certs" to reload certs afterward.
Then you can join any number of worker nodes by running the following
on each as root:
kubeadm join k8scp:6443 --token vapzqi.et2p9zbkzk29wwth \
--discovery-token-ca-cert-hash
,→ sha256:f62bf97d4fba6876e4c3ff645df3fca969c06169dee3865aab9d0bca8ec9f8cd
```

**22. 前の出力の最後の指示で示唆されているように、非ルートユーザーにクラスタへの管理者レベルのアクセスを許可します。コピーされた後の設定ファイルを簡単に見て、権限を修正します。**
```
root@setX-cp:~# exit
logout
student@setX-cp:~$ mkdir -p $HOME/.kube
student@setX-cp:~$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
student@setX-cp:~$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
```
student@setX-cp:~$ less .kube/config

apiVersion: v1  
clusters:  
- cluster:  
< 省略>
```

**23. コンテナネットワーキングインターフェース (CNI) に使用する Pod ネットワークを決定するには、クラスタの予想される需要を
考慮する必要があります。クラスタごとに1つのPodネットワークのみを使用できます。ただし、Multus CNI プロジェクトはこ
れを変更しようとしています。**

ネットワークは、コンテナ間、Pod 間、Pod からサービス、および外部からサービスへの通信を許可する必要があります。ネットワ
ークプラグインとしてCilium を使用します。これにより、コース内の後半でネットワークポリシーを使用できます。    

Cilium は通常、「cilium install」コマンドまたは「helm install」コマンドを使用してインストールされます。便利なため、
以下のコマンドを使用してcilium-cni.yaml ファイルを生成しました。注: このボックスのコマンドを実行する必要はあり
ません。参照用のみです。    

$ helm repo add cilium https://helm.cilium.io/  
$ helm repo update  
$ helm template cilium cilium/cilium--version 1.19.1 \
--namespace kube-system > cilium.yaml  
<br>

以下のようにcilium-cni.yaml使ってインストールします。

```
student@setX-cp:~$ find $HOME -name cilium-cni.yaml
student@setX-cp:~$ kubectl apply -f /home/student/LFS458-JP/SOLUTIONS/s_03/cilium-cni.yaml


serviceaccount/cilium created
serviceaccount/cilium-operator created
secret/cilium-ca created
configmap/cilium-config created  
< 省略> 
```

**24. 多くのオブジェクトは短い名前を持っていますが、kubectl コマンドは入力するのに多くの時間を要する可能性があります。bashオートコンプリートを有効にします。**

現在のシェルに設定を追加することから始めます。次に、$HOME/.bashrcファイルを更新して永続的にします。bash-completion パッケージがインストールされていることを確認してください。インストールされていない場合、シェル補完が機能するためにログアウトしてからログインします。  
```
student@setX-cp:~$ sudo apt-get install bash-completion -y
```
< ログアウトしてログインし直します>  
```
student@setX-cp:~$ source <(kubectl completion bash)
student@setX-cp:~$ echo "source <(kubectl completion bash)" >> ~/.bashrc
```

**25. もう一度Node をdescribe するコマンドを実行し、自動補完が有効であることを確認しましょう。**

サブコマンドの最初の3 文字を入力してからTab キーを押します。自動補完はdefault namespace を想定します。別のnamespace で自動補完を使用するためには、最初にnamespace を入力しましょう。Tab を何度も押すと、可能な値のリストが表示されます。必要な名前が使用できるまで入力を続けます。まず現在のノードを確認し(あなたのノード名はcpで始まっていないかもしれません)、次にkube-system 内のPod を確認しましょう。  
もしPod 一覧の代わりに -bash: _get_comp_words_by_ref: command not found のようなエラーが表示されたら、前の手順に戻って、必要なソフトウェアをインストールし、ログアウトしてからログインし直します。  
```
student@setX-cp:~$ kubectl des<Tab> n<Tab><Tab> cp<Tab>
student@setX-cp:~$ kubectl -n kube-s<Tab> g<Tab> po<Tab>
```

**26. kubectl ヘルプコマンドを確認してください。出力はコマンドから省略されています。ヘルプトピックを確認する時間を取ってください。**
```
student@setX-cp:~$ kubectl help

student@setX-cp:~$ kubectl help create
```

**27. クラスタを作成するときのkubeadm-config.yamlファイルに含まれている他の値を見てみましょう。**
```
student@setX-cp:~$ sudo kubeadm config print init-defaults

apiVersion: kubeadm.k8s.io/v1beta4
bootstrapTokens:
- groups:
  - system:bootstrappers:kubeadm:default-node-token
  token: abcdef.0123456789abcdef
  ttl: 24h0m0s
  usages:
  - signing
  - authentication
kind: InitConfiguration
 < 省略>
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter03/Lab3-2.md)

[Top](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35)