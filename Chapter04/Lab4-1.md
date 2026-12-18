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

**2. apt リポジトリ定義を置き換えるので、apt は Google でホストされているリポジトリの代わりに、新しいリポジトリをポイントします。下のコマンドで Kubernetes マイナーバージョンを、アップグレードしようとしているマイナーバージョンに置き換えてください。**
```
student@setX-cp:˜$ sudo sed -i 's/34/35/g' /etc/apt/sources.list.d/kubernetes.list
student@setX-cp:˜$ sudo apt-get update

```

**3. 利用可能なパッケージを表示します。**
```
student@setX-cp:˜$ sudo apt-cache madison kubeadm


kubeadm | 1.35.2-1.1 | https://pkgs.k8s.io/core:/stable:/v1.35/deb Packages
kubeadm | 1.35.1-1.1 | https://pkgs.k8s.io/core:/stable:/v1.35/deb Packages
kubeadm | 1.35.0-1.1 | https://pkgs.k8s.io/core:/stable:/v1.35/deb Packages
<省略>
```

**4. kubeadm のホールドを削除してパッケージを更新します。次のマイナーリリースのアップデート 1 にアップデートすることを忘れずに。**
```
student@setX-cp:~$ sudo apt-mark unhold kubeadm

Canceled hold on kubeadm.
```
```
student@setX-cp:~$ sudo apt-get install -y kubeadm=1.35.2-1.1

Reading package lists... Done
Building dependency tree
Reading state information... Done
< 省略>
```

**5. ホールドを再度追加して、他のソフトウェアに沿った更新を防ぎます。**
```
student@setX-cp:~$ sudo apt-mark hold kubeadm

 kubeadm set on hold. 
```

**6. Kubeadm のバージョンを確認します。ちょうどインストールした新しいバージョンを示すはずです。**
```
student@setX-cp:~$ sudo kubeadm version


kubeadm version: &version.Info{Major:"1", Minor:"35", EmulationMajor:"", EmulationMinor:"",
MinCompatibilityMajor:"", MinCompatibilityMinor:"", GitVersion:"v1.35.2",
GitCommit:"fdc9d74cbf2da6754ebf81d56f80ae2948cd6425", GitTreeState:"clean",
BuildDate:"2026-02-26T20:04:53Z", GoVersion:"go1.25.7", Compiler:"gc",
Platform:"linux/amd64"}^^I^^I
``` 
  
**7. cp ノードを更新するための準備として、可能な限り多くの Pod を排出する必要があります。daemonset の性質は、すべてのノードでそれらを持つことです。Ciliumのように残る必要があります。ノード名を変更してクラスタノード名と一致させ、daemonsetを無視するオプションを追加してください。※Node名 setX-cp は自分の環境に合わせて変更して下さい。**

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

**8. upgrade plan 引数を使用して、既存のクラスタをチェックしてから、ソフトウェアを更新します。使用中の.1アップデートより後の利用可能なバージョンがあることに気付くかもしれません。前のラボで1.34.1 を使用してクラスタを初期化した場合、1.35.1 にアップグレードしてください。出力を読み進んで、アップグレードで何が変わるかを感じてください。**
```
student@setX-cp:~$ sudo kubeadm upgrade plan

[preflight] Running pre-flight checks.
[upgrade/config] Reading configuration from the "kubeadm-config" ConfigMap in namespace
"kube-system"
...
[upgrade/config] Use 'kubeadm init phase upload-config kubeadm--config your-config-file' to re-upload it.
[upgrade] Running cluster health checks
[upgrade] Fetching available versions to upgrade to
[upgrade/versions] Cluster version: 1.34.2
[upgrade/versions] kubeadm version: v1.35.2
[upgrade/versions] Target version: v1.35.3
[upgrade/versions] Latest version in the v1.34 series: v1.34.6

< 省略 >

```
  
**9. ソフトウェアを実際にアップグレードする準備が整いました。出力がたくさんあります。コマンドはアップグレードを続行したいかどうかを尋ねることに注意してください。yes で y で答えてください。エラーまたは提案 (etcd のバージョンアップグレードなど)を探すために少し時間をかけてください。再度、前のラボで使用されたバージョンから次のマイナーリリースのアップデート1を使用してください。プロセスは完了するまでに数分かかります。**
```
student@setX-cp:~$ sudo kubeadm upgrade apply v1.35.2

[preflight] Running pre-flight checks.
[upgrade/config] Reading configuration from the cluster...
[upgrade/config] FYI: You can look at this config file with 'kubectl-n kube-system get cm
kubeadm-config-o yaml'
[upgrade] Running cluster health checks
[upgrade/version] You have chosen to change the cluster version to "v1.35.2"
[upgrade/versions] Cluster version: v1.34.2
[upgrade/versions] kubeadm version: v1.35.2
[upgrade] Are you sure you want to proceed? [y/N]: y  　　<-yを入力  

[upgrade/prepull] Pulling images required for setting up a Kubernetes cluster
[upgrade/prepull] This might take a minute or two, depending on the speed of your internet connection
[upgrade/prepull] You can also perform this action beforehand using 'kubeadm config images pull'
[upgrade/apply] Upgrading your Static Pod-hosted control plane to version "v1.35.2" (timeout: 5m0s)...

< 省略 >

```
   
**10. ノードのステータスを確認します。cp はスケジューリングが無効になっているはずです。また、すべてのソフトウェアを更新していないのと、デーモンを再起動していないため、以前のバージョンが表示されます。**
```
student@setX-cp:~$ kubectl get node

NAME        STATUS                   ROLES         AGE   VERSION
set0-cp     Ready,SchedulingDisabled control-plane 109m  v1.34.2
set0-worker Ready                    <none>         61m  v1.34.2
```

**11. kubelet および kubectl のホールドを解放します。**
```
student@setX-cp:~$ sudo apt-mark unhold kubelet kubectl

 Canceled hold on kubelet.  
 Canceled hold on kubectl. 
```

**12. 両方のパッケージをkubeadm と同じバージョンにアップグレードします。**
```
student@setX-cp:~$ sudo apt-get install -y kubelet=1.35.2-1.1 kubectl=1.35.2-1.1


Reading package lists... Done
Building dependency tree
Reading state information... Done

< 省略>

```
  
**13. 再度ホールドを追加して、他の更新がKubernetes ソフトウェアを更新しないようにします。**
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

NAME        STATUS                   ROLES         AGE  VERSION
set0-cp     Ready,SchedulingDisabled control-plane 113m v1.35.2
set0-worker Ready                    <none>        65m  v1.34.2
```

**16. コントロールプレーンノードをスケジューラーで利用可能にします。再度、名前を変更してクラスタノード名をコントロールプレーンと一致させてください。**
```
student@setX-cp:~$ kubectl uncordon setX-cp

node/set0-cp uncordoned
```

**17. コントロールプレーンノードのステータスがReady と表示されることを確認します。**
```
student@setX-cp:~$ kubectl get node

NAME        STATUS ROLES         AGE  VERSION
set0-cp     Ready  control-plane 114m v1.35.2
set0-worker Ready  <none>        66m  v1.34.2
```

**18. クラスタのワーカーノードを更新します。ワーカーへの 2 番目のターミナルセッションを開きます。cp でもいくつかのコマンドを実行する必要があることに注意してください。2つのセッションを開いておくと役に立つかもしれません。ワーカーでソフトウェアを更新できるようにすることから始めます。**
<br>

**Worker ノードで実施**

```
student@setX-worker:~$ sudo apt-mark unhold kubeadm

Canceled hold on kubeadm. 
```
<br>
Kubernetes コミュニティが所有するパッケージリポジトリの紹介  <br>
注：レガシーパッケージリポジトリ (apt.kubernetes.io および yum.kubernetes.io) は、2023 年 9 月 13 日から廃止予定となり、凍結されています。pkgs.k8s.io でホストされている新しいパッケージリポジトリの使用を強くお勧めします。また、2023 年 9 月 13 日以降にリリースされた Kubernetes バージョンをインストールするために必要です。  
廃止予定のレガシーリポジトリとそのコンテンツは、今後いつでも、さらに通知期間なしに削除される可能性があり
ます。新しいパッケージリポジトリは、v1.24.0 から始まる Kubernetes バージョンのダウンロードを提供しています。  
https://kubernetes.io/blog/2023/08/15/pkgs-k8s-io-introduction/
<br>
<br>

**19. apt リポジトリ定義を置き換えるので、apt は Google でホストされているリポジトリの代わりに、新しいリポジトリをポイントします。下のコマンドで Kubernetes マイナーバージョンを、アップグレードしようとしているマイナーバージョンに置き換えてください。**
```
student@setX-worker:˜$ sudo sed -i 's/34/35/g' /etc/apt/sources.list.d/kubernetes.list

student@setX-worker:˜$ sudo apt-get update

```

**20. 利用可能なパッケージを表示します。**
```
student@setX-worker:˜$ sudo apt-cache madison kubeadm


kubeadm | 1.35.2-1.1 | https://pkgs.k8s.io/core:/stable:/v1.35/deb Packages
kubeadm | 1.35.1-1.1 | https://pkgs.k8s.io/core:/stable:/v1.35/deb Packages
kubeadm | 1.35.0-1.1 | https://pkgs.k8s.io/core:/stable:/v1.35/deb Packages
<省略>

```

**21. コントロールプレーンノードと同じバージョンに kubeadm パッケージを更新します。**
```
student@setX-worker:˜$ sudo apt-get update && sudo apt-get install -y kubeadm=1.35.2-1.1


<省略>
Setting up kubeadm (1.35.2-1.1) ...

```

**22. パッケージを再度ホールドします。**
```
student@setX-worker:~$ sudo apt-mark hold kubeadm

kubeadm set on hold. 
```

**23. コントロールプレーンノードターミナルセッションに戻り、ワーカーノードをDrainしますが、daemonset が残るようにしてください。※workerは自分の環境に合わせて変更して下さい。のターミナルセッションに戻り、Worker ノードをdrain します。ただし、Daemonset はそのまま残します。**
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

**24. Worker ノードに戻り、更新されたノード構成をダウンロードします。**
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
  
**25. ソフトウェアのホールドを削除してから、cp で設定したのと同じバージョンに更新します。**
```
student@setX-worker:~$ sudo apt-mark unhold kubelet kubectl

Canceled hold on kubelet.  
Canceled hold on kubectl. 
```
```
student@setX-worker:~$ sudo apt-get install -y kubelet=1.35.2-1.1 kubectl=1.35.2-1.1

Reading package lists... Done
Building dependency tree
<省略>
Setting up kubectl (1.35.2-1.1) ...
Setting up kubelet (1.35.2-1.1) ...
<省略>

```
  
**26. 通常の更新に沿ってパッケージが更新されないようにしてください。**
```
student@setX-worker:~$ sudo apt-mark hold kubelet kubectl

kubelet set on hold.  
kubectl set on hold.
```

**27. ソフトウェアが有効になるようにデーモンプロセスを再起動します。**
```
student@setX-worker:~$ sudo systemctl daemon-reload

student@setX-worker:~$ sudo systemctl restart kubelet
```

**28. コントロールプレーンノードに戻ります。ノードのステータスを表示します。ワーカーステータスに注意してください。**
<br>

**コントロールプレーンノードで実施**

```
student@setX-cp:~$ kubectl get node

NAME        STATUS                   ROLES         AGE  VERSION
set0-cp     Ready                    control-plane 118m v1.35.2
set0-worker Ready,SchedulingDisabled <none>        70m  v1.35.2
```
  
**29. Pod をワーカーノードに展開できるようにします。自分のワーカー名を使用してください。TABを使用すると、コマンドラインの補完が有効な場合、名前を入力するのに役立ちます。**
```
student@setX-cp:~$ kubectl uncordon setX-worker

node/set0-worker uncordoned
```
  
**30. ノードが両方ともReadyステータスを示し、同じアップグレードされたバージョンであることを確認します。**
```
student@setX-cp:~$ kubectl get nodes

NAME        STATUS ROLES         AGE  VERSION
set0-cp     Ready  control-plane 119m v1.35.2
set0-worker Ready  <none>        71m  v1.35.2
```

以上 

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter04/Lab4-2.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/tree/main?ref_type=heads)
