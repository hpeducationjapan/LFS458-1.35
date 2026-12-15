# 課題4.1: 基本的なノードのメンテナンス

このセクションでは、etcd データベースをバックアップしてから、コントロールプレーンノードとワーカーノードで使用されている Kubernetes のバージョンを更新します。  

**[etcd データベースのバックアップ]**

アップグレードプロセスは安定してきていますが、アップグレード前にクラスタの状態をバックアップすることは良い考えです。市場で利用可能なetcd をバックアップおよび管理するための多くのツールがあり、それぞれ異なるバックアップおよび復元プロセスがあります。含まれているスナップショットコマンドを使用していますが、復元する正確なステップは使用されるツール、クラスタのバージョン、および復元される災害の性質に依存することに注意してください。  

**1. etcd デーモンのデータディレクトリを見つけます。Pod のすべての設定はマニフェストで確認できます。**
```
student@setX-cp:~$ sudo grep data-dir /etc/kubernetes/manifests/etcd.yaml

  -- -data-dir=/var/lib/etcd
```

**2. コンテナから etcdctl コマンドを実行し、etcdctl が提供するオプションを確認します。tab キーを使用してコンテナ名を補完します。コンテナ名にはノード名が付加されます。**
```
student@setX-cp:~$ kubectl -n kube-system exec -it etcd-<Tab> -- etcdctl -h

NAME:
  etcdctl - A simple command line client for etcd3.

USAGE:
  etcdctl [flags]
<省略>
```

**3. ループバック IP とポート2379を使用してデータベースのヘルスをチェックします。ピア証明書とキー、および証明書発行者を環境変数として渡す必要があります。コマンドはコメント付きなので、コメントやバックスラッシュを入力する必要はありません。※一行目のetcd-<setX-cp>は自分の環境に合わせて変更して下さい。**
```
student@setX-cp:~$ kubectl -n kube-system exec -it etcd-<setX-cp> -- \
etcdctl \
--cacert=/etc/kubernetes/pki/etcd/ca.crt \
--cert=/etc/kubernetes/pki/etcd/server.crt \
--key=/etc/kubernetes/pki/etcd/server.key \
--endpoints=https://127.0.0.1:2379 \
endpoint health

https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 11.942936ms 
```

**4. クラスタの一部であるデータベースの数を決定します。3つと5つは本番環境で一般的で、クォーラムの50％+1を提供します。現在の演習環境では、1つのデータベースのみが表示されます。up-arrow を使用して前のコマンドに戻り、コマンド全体を入力し直さずにコマンドを編集できることを覚えておいてください。**
```
student@setX-cp:~$ kubectl -n kube-system exec -it etcd-<setX-cp> -- \
etcdctl \
--cacert=/etc/kubernetes/pki/etcd/ca.crt \
--cert=/etc/kubernetes/pki/etcd/server.crt \
--key=/etc/kubernetes/pki/etcd/server.key \
--endpoints=https://127.0.0.1:2379 \
member list


 fb50b7ddbf4930ba, started, cp, https://10.128.0.35:2380, https://10.128.0.35:2379, false 
```

**5. -w オプションで渡されているテーブル形式でクラスタのステータスを表示することもできます。もう一度、up-arrow を使用すると、長い文字列の最後の部分を簡単に編集できます。**
```
student@setX-cp:~$  kubectl -n kube-system exec -it etcd-<setX-cp> -- \
etcdctl \
--cacert=/etc/kubernetes/pki/etcd/ca.crt \--cert=/etc/kubernetes/pki/etcd/server.crt \--key=/etc/kubernetes/pki/etcd/server.key \
--endpoints=https://127.0.0.1:2379 \
member list -w table


+------------------+---------+-------+--------------------------+--------------------------+------------+
|ID                | STATUS  | NAME  |PEER ADDRS                |CLIENT ADDRS              | IS LEARNER |
+------------------+---------+-------+--------------------------+--------------------------+------------+
| 802d78549985d5a8 | started | cp    | https://10.128.0.15:2380 | https://10.128.0.15:2379 |   false    |
+------------------+---------+-------+--------------------------+--------------------------+------------+

```

**6. クラスタに何個のetcd データベースがあり、そのヘルスが何であるかを知ったので、バックアップできます。snapshot引数を使用してスナップショットをコンテナデータディレクトリ/var/lib/etcd/に保存します。**
```
student@setX-cp:~$  kubectl -n kube-system exec -it etcd-<setX-cp> -- \
etcdctl \
--cacert=/etc/kubernetes/pki/etcd/ca.crt \
--cert=/etc/kubernetes/pki/etcd/server.crt \
--key=/etc/kubernetes/pki/etcd/server.key \
--endpoints=https://127.0.0.1:2379 \
snapshot save /var/lib/etcd/snapshot.db


{"level":"info","ts":"2026-03-30T13:26:33.928034Z","caller":"snapshot/v3_snapshot.go:83","
^^I^^I msg":"created temporary db file","path":"/var/lib/etcd/snapshot.db.part"}
{"level":"info","ts":"2026-03-30T13:26:33.936817Z","logger":"client","caller":"v3@v3.6.5/
^^I^^I maintenance.go:236","msg":"opened snapshot stream; downloading"}
.
.
.
Snapshot saved at /var/lib/etcd/snapshot.db
Server version 3.6.0 
``` 

**7. ノードの観点からスナップショットが存在することを確認します。ファイルの日付は数分前であるはずです。**
```
student@setX-cp:~$ sudo ls -l /var/lib/etcd/

total 3888
drwx------ 4 root root    4096 Aug 25 11:22 member
-rw------- 1 root root 3973152 Aug 25 18:42 snapshot.db 
```

**8. スナップショットと、ノードが利用できなくなった場合に備えて、ローカルおよび別のシステムでクラスタを作成するために使用される他の情報の両方をバックアップします。定期的にスナップショットを作成することを忘れないでください。おそらくcronjob を使用してタイムリーな復元を確保します。snapshot restoreを使用する場合、データベースが使用されていないことが重要です。HA クラスタはコントロールプレーンノードを削除して置き換え、復元を必要としません。**
```
student@setX-cp:~$ mkdir $HOME/backup
student@setX-cp:~$ sudo cp /var/lib/etcd/snapshot.db $HOME/backup/snapshot.db-$(date +%m-%d-%y)
student@setX-cp:~$ sudo cp /root/kubeadm-config.yaml $HOME/backup/
student@setX-cp:~$ sudo cp -r /etc/kubernetes/pki/etcd $HOME/backup/
```

**9. 復元中の誤りはクラスタを使用不可にする可能性があります。問題が発生し、クラスタを再構築する必要がある代わりに、コースの最後のラボ演習の後にデータベースの復元を試みてください。復元プロセスの詳細については、以下を参照してください**

https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster

<br>
<br>

**[クラスタをアップグレード]**

**1. APT のパッケージメタデータを更新することから始めます。**
```
 student@setX-cp:~$ sudo apt update

Hit:1 http://us-central1.gce.archive.ubuntu.com/ubuntu bionic InRelease
Get:2 http://us-central1.gce.archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:3 http://us-central1.gce.archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Get:5 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
<省略>

```
<br>
Kubernetes コミュニティが所有するパッケージリポジトリの紹介  <br>
注：レガシーパッケージリポジトリ (apt.kubernetes.io および yum.kubernetes.io) は、2023 年 9 月 13 日から廃止予定となり、凍結されています。pkgs.k8s.io でホストされている新しいパッケージリポジトリの使用を強くお勧めします。また、2023 年 9 月 13 日以降にリリースされた Kubernetes バージョンをインストールするために必要です。廃止予定のレガシーリポジトリとそのコンテンツは、今後いつでも、さらに通知期間なしに削除される可能性があります。新しいパッケージリポジトリは、v1.24.0 から始まる Kubernetes バージョンのダウンロードを提供しています。詳細については、URL を参照してください：
https://kubernetes.io/blog/2023/08/15/pkgs-k8s-io-introduction/  
<br>
<br>

**2. apt リポジトリ定義を置き換えて、apt が Google がホストするリポジトリではなく新しいリポジトリを指すようにします。以下のコマンドの Kubernetes マイナー バージョンを、アップグレードするマイナー バージョンに置き換えてください。**
```
student@setX-cp:˜$ sudo sed -i 's/30/31/g' /etc/apt/sources.list.d/kubernetes.list
student@setX-cp:˜$ sudo apt-get update

```

**3. 利用可能なパッケージを確認します。**
```
student@setX-cp:˜$ sudo apt-cache madison kubeadm


kubeadm | 1.31.1-1.1 | https://pkgs.k8s.io/core:/stable:/v1.31/deb Packages
kubeadm | 1.31.0-1.1 | https://pkgs.k8s.io/core:/stable:/v1.31/deb Packages
<省略>
```

**4. kubeadm のバージョン固定を解除し、パッケージを更新します。次のバージョンの 1 つめのアップデートに更新するように注意して下さい。(以下コマンドで指定しているバージョンをそのまま指定して下さい。)**
```
student@setX-cp:~$ sudo apt-mark unhold kubeadm

Canceled hold on kubeadm.
```
```
student@setX-cp:~$ sudo apt-get install -y kubeadm=1.31.1-1.1

Reading package lists... Done
Building dependency tree
Reading state information... Done
< 省略>
```

**5. 他のソフトウェアと一緒に更新されることを防ぐため、再びバージョンを固定します。**
```
student@setX-cp:~$ sudo apt-mark hold kubeadm

 kubeadm set on hold. 
```

**6. インストールされたKubeadm のバージョンを確認します。先ほどインストールした新しいバージョンが表示されるはずです。**
```
student@setX-cp:~$ sudo kubeadm version


kubeadm version: &version.Info{Major:"1", Minor:"31", GitVersion:"v1.31.1",GitCommit:"948afe5ca072329a73c8e79ed5938717a5cb3d21", GitTreeState:"clean",BuildDate:"2024-09-11T21:26:49Z", GoVersion:"go1.22.6", Compiler:"gc", Platform:"linux/amd64"}

``` 
  
**7. コントロールプレーンノードをアップデートする準備のため、まずはじめに可能な限りPod を追い出す必要があります。Daemonset はその性質上全てのノードで稼働し、またCalico などは稼働し続ける必要があります。Daemonset はここでは無視します。**

```
student@setX-cp:~$ kubectl drain setX-cp --ignore-daemonsets

node/cp cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/cilium-5tv9d, kube-system/kube-proxy-8x9c5
evicting pod kube-system/coredns-5d78c9869d-z5ngb
evicting pod kube-system/cilium-operator-788c7d7585-wnb5b
evicting pod kube-system/coredns-5d78c9869d-4h2bs
pod/cilium-operator-788c7d7585-wnb5b evicted
pod/coredns-5d78c9869d-z5ngb evicted
pod/coredns-5d78c9869d-4h2bs evicted
node/cp drained
```

**8. upgrade plan パラメータを指定し、既存のクラスタをチェックした上で、ソフトウェアをアップデートします。利用している.1 アップデートよりも新しいバージョンが利用か可能かもしれませんが。前の演習でクラスタを 1.25.1 を使って構築した場合は1.26.1 を利用します。1.26.1 を使って構築した場合は 1.27.1 に更新します。出力を確認し、アップデートによる変更を確認しましょう。この演習では 1.30.1 から 1.31.1 にアップデートします。**
```
student@setX-cp:~$ sudo kubeadm upgrade plan

[upgrade/config] Making sure the configuration is correct:
[upgrade/config] Reading configuration from the cluster...
[upgrade/config] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[preflight] Running pre-flight checks.
[upgrade] Running cluster health checks
[upgrade] Fetching available versions to upgrade to
[upgrade/versions] Cluster version: 1.30.1
[upgrade/versions] kubeadm version: v1.31.1
[upgrade/versions] Target version: v1.31.1
[upgrade/versions] Latest version in the v1.30 series: v1.30.5

< 省略 >

```
  
**9. アップグレードを実際に実行する準備ができました。非常に多くの内容が出力されます。アップグレードを継続するかを尋ねられることに注意し、yes に相当する y を入力します。しばらく経った後、エラーやetcd やその他パッケージのバージョンの更新といった提示された内容を確認しましょう。更新には5分ほどかかります。**
```
student@setX-cp:~$ sudo kubeadm upgrade apply v1.31.1

[preflight] Running pre-flight checks.
[upgrade/config] Reading configuration from the cluster...
[upgrade/config] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[upgrade] Running cluster health checks
[upgrade/version] You have chosen to change the cluster version to "v1.31.1"
[upgrade/versions] Cluster version: v1.30.1
[upgrade/versions] kubeadm version: v1.31.1
[upgrade] Are you sure you want to proceed? [y/N]: y  <-yを入力


[upgrade/prepull] Pulling images required for setting up a Kubernetes cluster
[upgrade/prepull] This might take a minute or two, depending on the speed of your internet connection
[upgrade/prepull] You can also perform this action beforehand using 'kubeadm config images pull'
[upgrade/apply] Upgrading your Static Pod-hosted control plane to version "v1.31.1" (timeout:5m0s)...

< 省略 >

[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.31.1". Enjoy!

[upgrade/kubelet] Now that your control plane is upgraded, please proceed with upgrading your kubelets if you haven't already done so.

```
   
**10. ノードの状態を確認します。コントロールプレーンノードはスケジューリングが無効化されているべきです。加えて、一部のソフトウェアが更新されておらず、またデーモンが再起動されていないため、古いバージョンが表示されます。**
```
student@setX-cp:~$ kubectl get node

NAME          STATUS                     ROLES           AGE    VERSION
set0-cp       Ready,SchedulingDisabled   control-plane   103m   v1.30.1
set0-worker   Ready                      <none>          102m   v1.30.1
```

**11. kubelet とkubectl の固定を解除します。**
```
student@setX-cp:~$ sudo apt-mark unhold kubelet kubectl

 Canceled hold on kubelet.  
 Canceled hold on kubectl. 
```

**12. 両方のパッケージを、kubeadm と同じバージョンに更新します。**
```
student@setX-cp:~$ sudo apt-get install -y kubelet=1.31.1-1.1 kubectl=1.31.1-1.1

Reading package lists... Done
Building dependency tree
Reading state information... Done

< 省略>

```
  
**13. 他の更新操作によって更新されないよう、Kubernetes に関連するソフトウェアを再び固定します。**
```
student@setX-cp:~$ sudo apt-mark hold kubelet kubectl

 kubelet set on hold.  
 kubectl set on hold.
```

**14. デーモンを再起動します。**
```
student@setX-cp:~$ sudo systemctl daemon-reload
student@setX-cp:~$ sudo systemctl restart kubelet
```
**15. コントロールプレーンノードが新しいバージョンに更新されたことを確認します。その後、他のコントロールプレーンノードを同じ手順でアップデートします。ただし、sudo kubeadm upgrade apply ではなくsudo kubeadm upgrade node を実行してください。**
```
student@setX-cp:~$ kubectl get node

NAME          STATUS                     ROLES           AGE    VERSION
set0-cp       Ready,SchedulingDisabled   control-plane   107m   v1.31.1
set0-worker   Ready                      <none>          105m   v1.30.1
```

**16. コントロールプレーンノードをスケジュール可能にします。ノード名は実際の環境のノード名に一致するように変更して下さい。**
```
student@setX-cp:~$ kubectl uncordon setX-cp

node/cp uncordoned
```

**17. コントロールプレーンノードのステータスがReady と表示されることを確認します。**
```
student@setX-cp:~$ kubectl get node

NAME          STATUS   ROLES           AGE    VERSION
set0-cp       Ready    control-plane   108m   v1.31.1
set0-worker   Ready    <none>          106m   v1.30.1
```

**18. クラスタのWorker ノードをアップデートします。Worker ノードに対する2 つめのターミナルセッションを用意してください。いくつかのコマンドをコントロールプレーンノードでも実行する必要があるため、2 つセッションを用意すると便利です。まずはじめにWorker ノードでのソフトウェア更新を許可します。**
<br>

**Worker ノードで実施**

```
student@setX-worker:~$ sudo apt-mark unhold kubeadm

Canceled hold on kubeadm. 
```

**19. リポジトリを更新して、kubeadm パッケージをコントロールプレーンノードと同じバージョンに更新します。**
```
student@setX-worker:˜$ sudo sed -i 's/30/31/g' /etc/apt/sources.list.d/kubernetes.list

student@setX-worker:˜$ sudo apt-get update

```

**20. 利用可能なパッケージを確認します。**
```
student@setX-worker:˜$ sudo apt-cache madison kubeadm


kubeadm | 1.31.1-1.1 | https://pkgs.k8s.io/core:/stable:/v1.31/deb Packages
kubeadm | 1.31.0-1.1 | https://pkgs.k8s.io/core:/stable:/v1.31/deb Packages
<省略>

```

**21. kubeadm パッケージを コントロールプレーンノードと同じバージョンに更新します。**
```
student@setX-worker:˜$ sudo apt-mark unhold kubeadm

student@setX-worker:˜$ sudo apt-get update && sudo apt-get install -y kubeadm=1.31.1-1.1


<省略>
Setting up kubeadm (1.31.1-1.1) ...

```

**22. パッケージを再度固定します。**
```
student@setX-worker:~$ sudo apt-mark hold kubeadm

kubeadm set on hold. 
```

**23. コントロールプレーンノードのターミナルセッションに戻り、Worker ノードをdrain します。ただし、Daemonset はそのまま残します。**
<br>

**コントロールプレーンノードで実施**

```
student@setX-cp:~$ kubectl drain setX-worker --ignore-daemonsets

node/setX-worker cordoned
WARNING: ignoring DaemonSet-managed Pods: kube-system/calico-node-nwm8w, kube-system/kube-proxy-66sh2
Warning: ignoring DaemonSet-managed Pods: kube-system/cilium-gzdk6, kube-system/kube-proxy-lpsmq
evicting pod kube-system/cilium-operator-788c7d7585-hc9wf
evicting pod kube-system/coredns-5d78c9869d-h4p7v
evicting pod kube-system/coredns-5d78c9869d-d4nv8
pod/cilium-operator-788c7d7585-hc9wf evicted
pod/coredns-5d78c9869d-h4p7v evicted
pod/coredns-5d78c9869d-d4nv8 evicted
node/worker drained
< 省略>

pod/coredns-66bff467f8-nxclf evicted
pod/calico-kube-controllers-5447dc9cbf-5j947 evicted
node/setX-worker drained
```

**24. Worker ノードに戻り、更新されたノードの設定をダウンロードします。**
<br>

**Woker ノードで実施**
```
student@setX-worker:~$ sudo kubeadm upgrade node

[upgrade] Reading configuration from the cluster...
[upgrade] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[preflight] Running pre-flight checks
[preflight] Skipping prepull. Not a control plane node.
[upgrade] Skipping phase. Not a control plane node.
[upgrade] Backing up kubelet config file to /etc/kubernetes/tmp/kubeadm-kubelet-config1674290445/config.yaml
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[upgrade] The configuration for this node was successfully updated!
[upgrade] Now you should go ahead and upgrade the kubelet package using your package manager.
```
  
**25. ソフトウェアの固定を解除し、コントロールプレーンノードと同じバージョンに更新します。**
```
student@setX-worker:~$ sudo apt-mark unhold kubelet kubectl

Canceled hold on kubelet.  
Canceled hold on kubectl. 
```
```
student@setX-worker:~$ sudo apt-get install -y kubelet=1.31.1-1.1 kubectl=1.31.1-1.1

Reading package lists... Done
Building dependency tree

< 省略>

Setting up kubectl (1.30.1-1.1) ...
Setting up kubelet (1.30.1-1.1) ...
```
  
**26. 通常のアップデートにてパッケージが更新されないようにします。**
```
student@setX-worker:~$ sudo apt-mark hold kubelet kubectl

kubelet set on hold.  
kubectl set on hold.
```

**27. デーモンプロセスを再起動し、更新されたソフトウェアを反映します。**
```
student@setX-worker:~$ sudo systemctl daemon-reload

student@setX-worker:~$ sudo systemctl restart kubelet
```

**28. コントロールプレーンノードに戻り、ノードの状態を確認します。Worker ノードのステータスに注目してください。**
<br>

**コントロールプレーンノードで実施**

```
student@setX-cp:~$ kubectl get node

NAME          STATUS                     ROLES           AGE    VERSION
set0-cp       Ready                      control-plane   114m   v1.31.1
set0-worker   Ready,SchedulingDisabled   <none>          113m   v1.31.1
```
  
**29. Pod をWorker ノード上に配置可能にします。**
```
student@setX-cp:~$ kubectl uncordon setX-worker

node/setX-worker uncordoned
```
  
**30. 両方のノードがReady ステータスと表示されることを確認します。**
```
student@setX-cp:~$ kubectl get nodes

NAME          STATUS   ROLES           AGE    VERSION
set0-cp       Ready    control-plane   115m   v1.31.1
set0-worker   Ready    <none>          114m   v1.31.1
```

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter04/Lab4-2.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/tree/main?ref_type=heads)
