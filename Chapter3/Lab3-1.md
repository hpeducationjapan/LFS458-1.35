# 課題3.1: Kubernetes のインストール


**概要**

さまざまなベンダがKubernetes のインストールツールを提供しています。その一つであるkubeadm の使い方をこの演習で学びます。kubeadm はKubernetes クラスタを構築する方法の主流になると期待されており、コミュニティがサポートする独立ツールです。  

**プラットフォーム: GCP, AWS, VirtualBox, etc**

本講座の演習は、AWS上で起動したUbuntu インスタンスを使って記述しています。  
柔軟性の観点から、特定のベンダに依存しないように記述しています。AWS でもローカルハードウェアでも仮想マシンでも実行できます。  
アクセス方法や注意事項はプラットフォームによって違います。  
VirtualBox については、v1.19.0 以降では（最低限稼働する）最小サイズは、master は3vCPU、メモリ4GB、ディスク5GB、最小インストールのOS、またワーカノードは1vCPU、メモリ2GB、ディスク5GB、最小インストールのOS となります。その他大抵のプラットフォームでは、2CPU、メモリ7.5G で動作します。  
<br>

ローカルマシンを利用しているなら、各ノードでswap を無効にします。kubeadm コマンドの使用中、警告やエラーとして表示される他の要件もあるかもしれません。多くのコマンドは普通のユーザとして実行しますが、root 権限を要するコマンドもあります。先の演習で紹介した手順に沿ってsudo アクセスを設定します。  
GCP やAWS を通してノードにリモートアクセスする場合、ローカルターミナルやPuTTY のようなSSH クライアントが必要になります。PuTTY は www.putty.org からダウンロードできます。ノードにアクセスするには、.pemファイルあるいは.ppkファイルも必要になります。それぞれのクラウドプロバイダにこのファイルをダウンロードまたは作成するプロセスがあります。講師と対面で受講している場合は、講義中にファイルが提供されるでしょう。  

**重要**

Kubernetes の学習中はすべてのファイアウォールを無効にしてください。コンポーネント間の通信に要求されるポート番号リストがありますが、このリストは不完全な場合もあります。GCP を使用している場合は、すべてのポートへのすべての通信を許可するルールをプロジェクトに追加できます。  VirtualBox を使用している場合は、VM 間のネットワークをpromiscuous mode に設定する必要がある点に注意してください。  
<br>
次の問題では、Kubernetes をシングルノードにインストールしてから、計算リソースの追加でクラスタを成長させます。2 つのノードの大きさは同じで、vCPU は2 つでメモリは4G です。より小さなノードの利用も可能ですが、処理速度は低下し、予期せぬエラーが発生する可能性があります。  

**YAML ファイルとホワイトスペース**

いくつかの演習では、この教材に含んでいるYAML ファイルを使用します。可能なときは、ファイルを自分で書くことをおすすめします。YAML の書式には、空白やインデントに関して覚えた方がよいルールがあるからです。重要な注意点として、YAML ファイル内ではタブを使用しないでください。インデントの仕様で、スペースのみ使用可能です。  
<br>
PDF を使用している場合は、コピーして貼り付けする場合、通常シングルクォート（’）が正しく反映されずに、バッククォート（‘）になってしまいます。そのためこれは手作業で直す必要があります。YAML ファイルは圧縮してtar ファイルとしても載せています。こちらのURL でこれらのリソースを確認できます:  
https://training.linuxfoundation.org/cm/LFS458-JP  
ログインする際は、ユーザ名：LFtraining   パスワード：Penguin2014 を利用してください。  
<br>
現在のファイルの名前とリンク（講座が新しくなると変わります）を見つけたら、次のようにコマンドラインでwget を実行してノードにファイルをダウンロードし、展開します:  
```
$ wget https://training.linuxfoundation.org/cm/LFS458-JP/LFS458-JP_V1.19-u1_SOLUTIONS.tar.bz2 --user=LFtraining --password=Penguin2014
$ tar -xvf LFS458-JP_V1.19-u1_SOLUTIONS.tar.bz2

```
(注意: 使用しているPDF ビューアによっては前述のコマンドをカット＆ペーストすると、アンダーライン（「_」）の記号がスペースに変換されてしまう場合があります。その場合は手動でコマンドラインを修正します)  

**Bionic**

Ubuntu 18 bionic が一般的な環境となってきましたが、この資料の執筆時点では一致するバイナリがKubernetes レポジトリ内に存在しません。アップデートが提供されるまでは、Ubuntu 16 xenial 用のバイナリを利用することも可能です。  

<br>
<br>

**Kubernetes をインストール**

ノードにログインします。講師と対面で受講している場合は、ノードのIP アドレスを講師から受け取ってください。アクセスするには、.pemあるいは.ppkのキーが必要になります。どちらが必要であるかは、ターミナルでssh を利用しているのかPuTTYを利用しているのかによります。キーは講師が提供します。  

**1. 1 つ目のノードでターミナルセッションを開きます。**

例えば、1 つ目のGCP ノードにPuTTY あるいはSSH セッションを通して接続します。例ではユーザ名student を利用していますが、違うユーザ名かもしれません。また、例の中のIP アドレスとあなたが利用するIP アドレスも違うでしょう。  
```
[student@laptop ~]$ ssh -i LFS458.pem student@35.226.100.87
```
The authenticity of host '54.214.214.156 (35.226.100.87)' can't be established.  
ECDSA key fingerprint is SHA256:IPvznbkx93/Wc+ACwXrCcDDgvBwmvEXC9vmYhk2Wo1E.  
ECDSA key fingerprint is MD5:d8:c9:4b:b0:b0:82:d3:95:08:08:4a:74:1b:f6:e1:9f.  
Are you sure you want to continue connecting (yes/no)?yes  
Warning: Permanently added '35.226.100.87' (ECDSA) to the list of known hosts.  
< 省略>  

**2. root になってシステムのアップデートとアップグレードを行います。**

いくつか入力が必要となるかもしれません。必要なら、再起動を許可し、現在ローカルにインストールされているバージョンを維持します。まずyes を入力し、それから2 を入力します。  
```
student@lfs458-node-1a0a:~$ sudo -i
root@lfs458-node-1a0a:~# apt-get update && apt-get upgrade -y
```
< 省略>  
You can choose this option to avoid being prompted; instead,  
all necessary restarts will be done for you automatically  
so you can avoid being asked questions on each library upgrade.  

```
Restart services during package upgrades without asking? [yes/no] yes
```
< 省略>  
A new version (/tmp/fileEbke6q) of configuration file /etc/ssh/sshd_config is  
available, but the version installed currently has been locally modified.  
<br>  
1. install the package maintainer's version  
2. keep the local version currently installed  
3. show the differences between the versions  
4. show a side-by-side difference between the versions  
5. show a 3-way difference between available versions  
6. do a 3-way merge between available versions  
7. start a new shell to examine the situation  

**3. nano、vim、emacs のようなテキストエディタをインストールします。いずれも使えますが、この演習ではvim を使います。**
```
root@lfs458-node-1a0a:~# apt-get install -y vim
```
< 省略>  

**4. Docker をインストールします。**

コンテナ環境の主な選択肢はDocker とcri-o です。cri-o は、Ubuntu 上でkubeadm を用いてクラスタを構築する際のデフォルトになっていないため、この講座ではDocker を推奨します。cri-o エンジンはRed Hat 製品のデフォルトで、他でも採用され始めています。本番環境ではまだ広く利用されていませんが、利用してみたい方のためにここで紹介しています。Docker のインストールは1 コマンドで済みます。現時点では、crio のインストールと設定には多数の手順が必要です。さらなる課題に挑戦したければ、cri-o を使いましょう。そうでなければ、Docker をインストールしてください。Docker とcri-o のどちらか1 つをインストールしてください。もし両方がインストールされていると、kubeadm の初期化プロセスはDocker を利用します。また、cri-o を選択した場合は、このテキストと異なる出力となる場合があることに注意しましょう。  

**(a) Docker を使用する場合:** 
```
root@lfs458-node-1a0a:~# apt-get install -y docker.io
```
< 省略>  

**(b) CRI-O を使用する場合:**  
< 省略>  
テキストを参照して下さい。  

**5. Kubernetes 用に新しいリポジトリを追加します。**

tar ファイルをダウンロードするか、GitHub にあるコードする利用することもできます。ファイルを作成して、利用するディストリビューション用のメインリポジトリを入力します。私たちはUbuntu 18.04 を使っていますが、kubernetes-xenial をキーワードmain と共に追加します。これはタブまたはスペースで4 つに区切られた1 行であることに注意しましょう。  
```
root@lfs458-node-1a0a:~# vim /etc/apt/sources.list.d/kubernetes.list

deb http://apt.kubernetes.io/ kubernetes-xenial main
```

**6. パッケージ用にGPG キーを追加します。このコマンドは3 行になっています。ただし、1 行で入力する場合はバックスラッシュ（「\」）を省略できます。なお、OK は期待される出力で、コマンドの一部ではありません。**
```
root@lfs458-node-1a0a:~# curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
```
OK  

**7. 記述したリポジトリを更新します。これにより、新しく追加したリポジトリ情報をダウンロードするようになります。**
```
root@lfs458-node-1a0a:~# apt-get update
```
< 省略>  

**8. ソフトウェアをインストールします。**

頻繁にリリースされているので、コマンドラインでイコールサイン(=) とバージョン情報を省けば、最新のリリースをインストールできます。最新のバージョンは通常、変更が多く、複数のバグが潜在する可能性があります。そのため、ソフトウェアをインストールしたバージョンで固定しましょう。

```
root@lfs458-node-1a0a:~# apt-get install -y kubeadm=1.18.1-00 kubelet=1.18.1-00 kubectl=1.18.1-00

```
< 省略>  
```
root@lfs458-node-1a0a:~# apt-mark hold kubelet kubeadm kubectl  
```
kubelet set on hold.  
kubeadm set on hold.  
kubectl set on hold.  

**9. Container Networking Interface (CNI) としてCalicoをインストールします**

どのPod ネットワークを使うかを決定する際、想定されるクラスタへの要件を考慮して選択しましょう。現時点では1 つのクラスタにつき、Pod ネットワークは1 つしか作成できません。今現在CNI-Genie プロジェクトがこの改善に取り組んでいます。   
コンテナ間・Pod 間・Pod とService 間・外部ネットワークとService 間の通信ができるネットワークが必要です。Dockerはdocker0 仮想ブリッジとveth 仮想インターフェイスを利用しており、通信するためにはそのホストで作業する必要があります。    
本トレーニングで後ほど必要になるNetwork Policies が利用可能な、Calico をネットワークプラグインとして使用します。現在、Calico はデフォルトではCNI を使用するデプロイを行いません。Calico のより新しいバージョンでは、メインファイルにRBAC を含んでいます。ダウンロードが完了したらコンテナでの使用を期待するIPv4 アドレス範囲を設定ファイル内から探します。  


```
root@lfs458-node-1a0a:~# wget https://docs.projectcalico.org/manifests/calico.yaml

```
**10. ファイルの閲覧にはless を使用します。コンテナにアサインされたIPV4 プールを探します。**

ファイル内には多くの設定があります。少し時間を取り、ファイル全体を確認しましょう。CALICO_IPV4POOL_CIDR は、その値がいかなるものでも、次のステップで実行するkubeadm init に与える値と一致しなければいけません。  
```
root@lfs458-node-1a0a:~# less calico.yaml
```
![chap3-1](/uploads/f3fc3ebf2b62dc4da5c8e1e95023d46e/chap3-1.png)

[calico.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter3/labfiles/calico.yaml)

**11. マスタサーバのプライマリインターフェイスのIP アドレスを探します。**

次の例では、ens4 インターフェイスで、IP アドレスは10.128.0.3 です。あなたの場合は異なっている可能性があります。  
```
root@lfs458-node-1a0a:~# ip addr show
```
....  
2: ens4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1460 qdisc mq state UP group default qlen 1000  
link/ether 42:01:0a:80:00:18 brd ff:ff:ff:ff:ff:ff  
inet 10.128.0.3/32 brd 10.128.0.3 scope global ens4  
valid_lft forever preferred_lft forever  
inet6 fe80::4001:aff:fe80:18/64 scope link  
valid_lft forever preferred_lft forever  
....  

**12. マスタサーバー用のローカルDNS エイリアスを追加します。/etc/hostsファイルを編集し、先のIP アドレスを追加してk8smaster という名前を割り当てます。**
```
root@lfs458-node-1a0a:~# vim /etc/hosts

10.128.0.3 k8smaster #<-- この行を追加
127.0.0.1 localhost
....
```
**13. クラスタ用の設定ファイルを作成しましょう。***

多くのオプションが含まれていますが、設定するのはコントロールプレーンのエンドポイント、デプロイするソフトウェアのバージョン、podSubnet の値のみです。クラスタの初期化後、他に使われているデフォルトの値を見てみましょう。IP アドレスではなくノードのエイリアス名を使ってください。そうすると、今後の演習でロードバランサをデプロイしたときもネットワーク証明書が効果を持ち続けます。  
```
root@lfs458-node-1a0a:~# vim kubeadm-config.yaml
```
![chap3-2](/uploads/19d0c4b4eae4cea00074a86194d10e65/chap3-2.png)

[kubeadm-config.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter3/labfiles/kubeadm-config.yaml)

**14. マスタノードを初期化し、出力内容を一行ずつ読みましょう。**

Kubernetes のバージョンによっては出力が異なっているかもしれません。最後の方に、root 以外のユーザでKubernetes を操作するための手順を記載しています。トークンも記載しています。この情報は、後からでもkubeadm token list コマンドで参照できます。この出力内容では、次の手順であるクラスタ用のPod ネットワークを作成することも指示しています。先の手順で閲覧した設定ファイル内のCalico のネットワーク設定をコマンドの引数に渡します。  
注意: このコマンドは、後の演習で実施しなければいけないコマンドをいくつか出力します。  
```
root@lfs458-node-1a0a:~# kubeadm init --config=kubeadm-config.yaml --upload-certs | tee kubeadm-init.out 
```
teeを使い、のちの確認のために出力を保存します。

**注目**

次はkubeadm init の出力です。入力を進める前に次のステップを読みましょう。  

[init] Using Kubernetes version: v1.18.1  
[preflight] Running pre-flight checks  
[WARNING IsDockerSystemdCheck]: detected "cgroupfs" as the  
Docker cgroup driver. The recommended driver is "systemd".  
....  
You can now join any number of the control-plane node  
running the following command on each as root:  

kubeadm join k8smaster:6443 --token vapzqi.et2p9zbkzk29wwth \  
--discovery-token-ca-cert-hash sha256:f62bf97d4fba6876e4c3ff645df3fca969c06169dee3865aab9d0bca8ec9f8cd \  
--control-plane --certificate-key 911d41fcada89a18210489afaa036cd8e192b1f122ebb1b79cce1818f642fab8  
Please note that the certificate-key gives access to cluster sensitive  
data, keep it secret!  
As a safeguard, uploaded-certs will be deleted in two hours; If  
necessary, you can use  
"kubeadm init phase upload-certs --upload-certs" to reload certs afterward.  
Then you can join any number of worker nodes by running the following  
on each as root:  
kubeadm join k8smaster:6443 --token vapzqi.et2p9zbkzk29wwth \  
--discovery-token-ca-cert-hash sha256:f62bf97d4fba6876e4c3ff645df3fca969c06169dee3865aab9d0bca8ec9f8cd  


**15. 先の出力の最後で提案があった方法で、root 以外のユーザにクラスタへの管理者レベルでのアクセスを許可します。設定ファイルを複製し、パーミッションを修正したら、設定ファイルを確認します。**
```
root@lfs458-node-1a0a:~# exit
logout
student@lfs458-node-1a0a:~$ mkdir -p $HOME/.kube
student@lfs458-node-1a0a:~$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
student@lfs458-node-1a0a:~$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
student@lfs458-node-1a0a:~$ less .kube/config
```
apiVersion: v1  
clusters:  
\- cluster:  
< 省略>  

**16. クラスタにネットワークプラグインの設定を適用します。**

最初にファイルを、root 以外のユーザのカレントディレクトリにコピーすることを忘れずに。

```
student@lfs458-node-1a0a:~$ sudo cp /root/calico.yaml .
student@lfs458-node-1a0a:~$ kubectl apply -f calico.yaml
```
configmap/calico-config created  
customresourcedefinition.apiextensions.k8s.io/felixconfigurations.crd.projectcalico.org created  
customresourcedefinition.apiextensions.k8s.io/ipamblocks.crd.projectcalico.org created  
customresourcedefinition.apiextensions.k8s.io/blockaffinities.crd.projectcalico.org created  
< 省略>  


**17. 多くのオブジェクトは短い名前ですが、kubectl の入力は少し大変かもしれません。bash の自動補完を有効にしましょう。**

まず、現在のシェルに設定を追加します。自動補完が永続的になるように˜/.bashrcファイルを更新します。bash-completion パッケージがインストールされていることを確認してください。インストールしたら、シェル補完が有効になるように一旦ログアウトしてからログインし直します。  
```
student@lfs458-node-1a0a:~$ sudo apt-get install bash-completion -y
```
< ログアウトしてログインし直します>  
```
student@lfs458-node-1a0a:~$ source <(kubectl completion bash)
student@lfs458-node-1a0a:~$ echo "source <(kubectl completion bash)" >> ~/.bashrc
```

**18. もう一度Node をdescribe するコマンドを実行し、自動補完が有効であることを確認しましょう。**

サブコマンドの最初の3 文字を入力してからTab キーを押します。自動補完はdefault namespace を想定します。別のnamespace で自動補完を使用するためには、最初にnamespace を入力しましょう。Tab を何度も押すと、可能な値のリストが表示されます。必要な名前が使用できるまで入力を続けます。まず現在のノードを確認し(あなたのノード名はlfs458-で始まっていないかもしれません)、次にkube-system 内のPod を確認しましょう。  
もしPod 一覧の代わりに -bash: _get_comp_words_by_ref: command not found  
のようなエラーが表示されたら、前の手順に戻って、必要なソフトウェアをインストールし、ログアウトしてからログインし直します。  
```
student@lfs458-node-1a0a:~$ kubectl des<Tab> n<Tab><Tab> lfs458-<Tab>
student@lfs458-node-1a0a:~$ kubectl -n kube-s<Tab> g<Tab> po<Tab>
```

**19. クラスタを作成するときのkubeadm-config.yamlファイルに含まれている他の値を見てみましょう。**
```
student@lfs458-node-1a0a:~$ sudo kubeadm config print init-defaults
```
apiVersion: kubeadm.k8s.io/v1beta2  
bootstrapTokens:  
\- groups:  
\- system:bootstrappers:kubeadm:default-node-token  
token: abcdef.0123456789abcdef  
ttl: 24h0m0s  
usages:  
\- signing  
\- authentication  
kind: InitConfiguration  
< 省略>  

以上