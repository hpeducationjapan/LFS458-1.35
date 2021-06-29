# 課題4.1: 基本的なノードのメンテナンス

この節では、etcd データベースをバックアップし、コントロールプレーンノードおよびWorker ノードのKubernetes のバージョンを更新します。  

**etcd データベースをバックアップ**

アップグレードの手法は安定化してきたものの、引き続きアップグレードの前にクラスタの状態をバックアップしておくのが良いでしょう。マーケットにはetcd のバックアップや管理に利用可能なツールが多く存在し、明確なバックアップおよびリストアの手法を提供しています。ここでは標準のスナップショットコマンドを利用しますが、リストアの方法は使うツールやクラスタのバージョン、復旧のもととなる故障状態に依存することに注意してください。  

**1. etcd デーモンのデータディレクトリを探します。Pod の設定はマニフェストにて確認できます。**
```
student@setX-master:~$ sudo grep data-dir /etc/kubernetes/manifests/etcd.yaml
```

 \- --data-dir=/var/lib/etcd  

**2. etcd コンテナにログインし、etcdctl が提供するオプションを確認します。コンテナ名の補完には、tab キーを利用してください。**
```
student@setX-master:~$ kubectl -n kube-system exec -it etcd-<Tab> -- sh
```

**etcd コンテナ内で操作**

**(a) etcdctl コマンドの引数とオプションを確認します。少し時間をかけて利用可能なオプションや引数を確認しましょ
う。Bourne shell では利用できないかもしれませんが、一度タイプしたあとは、コマンドと引数をコピー・ペーストし
たほうが簡単かもしれません。**
```
# etcdctl -h
```
 NAME:  
 etcdctl - A simple command line client for etcd3.  
  
 USAGE:  
 etcdctl [flags]  
 < 省略>  
  
**(b) TLS を利用するために、etcdctl コマンドに指定すべき3 つのファイルを探しましょう。ディレクトリに移動し、存在
するファイルを参照してください。新しいバージョンのetcd イメージは最小化されています。その結果、find コマンドがもはや利用できないかもしれません。/etc/kubernetes/pki/etcdというパスを覚えておく必要があります。ls コマンドが存在しないため、代わりにecho を使ってファイルを確認します。**
```
# cd /etc/kubernetes/pki/etcd
# echo *
```
 ca.crt ca.key healthcheck-client.crt healthcheck-client.key peer.crt peer.key server.crt server.key  

**(c) 利用できるコマンドに制限のあるシェルでは特に、環境変数を利用することで、各鍵ファイルの名前の入力を省略することができます。コンテナのシェルからログアウトし、必要なファイルそれぞれへのパスを指定します。**
```
# exit
```
**コンテナ内ここまで**

**3. ループバックIP とポート2379 を利用して、データベースの状態を確認します。サーバ証明書と鍵、およびCA 証明書を指定する必要があります。下記のコマンド例にはコメントが記載されていますが、コメントやバックスラッシュは入力する必要はありま
せん。**
```
student@setX-master:~$ kubectl -n kube-system exec -it etcd-master -- sh \ # 以前と同様(etcd-masterの名前に注意)
-c "ETCDCTL_API=3 \ #Version to use
ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt \ # CA 証明書を指定
ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt \ # サーバ証明書と鍵を指定
ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key \
etcdctl endpoint health" # エンドポイントの動作を確認するためのコマンド
```

 https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 11.942936ms  

**4. クラスタに属するetcd データベースの数を確認します。50% より多くのクォラムを確保するため、3 台や5 台がよく利用されます。上矢印キーを押して前のコマンドを表示し、編集すれば、コマンド全体を再び入力する必要はありません。**
```
student@setX-master:~$ kubectl -n kube-system exec -it etcd-master -- sh \ # 以前と同様(etcd-masterの名前に注意)
-c "ETCDCTL_API=3 \ #Version to use
ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt \ # CA 証明書を指定
ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt \ # サーバ証明書と鍵を指定
ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key \
etcdctl member list" # エンドポイントの動作を確認するためのコマンド
```
 fb50b7ddbf4930ba, started, master, https://10.128.0.35:2380, https://10.128.0.35:2379, false  

**5. クラスタの状態を、表形式で確認することもできます。**
```
student@setX-master:~$ kubectl -n kube-system exec -it etcd-master -- sh -c "ETCDCTL_API=3 \
ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt \
ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key etcdctl --endpoints=https://127.0.0.1:2379 \
-w table endpoint status --cluster" #<-- Note the addition of -w table

+---------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
|        ENDPOINT           |        ID        | VERSION | DB SIZE | IS LEADER | IS LEARNER | RAFT TERM | RAFT INDEX | RAFT APPLIED INDEX | ERRORS |
+---------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
| https://10.128.15.193:2379| 4ef398947c14d552 |   3.4.9 |  4.2 MB |      true |      false |         2 |    2315318 |            2315318 |        |
+---------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
```
**6. etcd データベースの台数が確認できたので、その状態を確認し、バックアップを取得します。引数にsnapshot を指定し、スナップショットをコンテナ内のデータディレクトリ/var/lib/etcd/に保存します。**
```
student@setX-master:~$ kubectl -n kube-system exec -it etcd-master -- sh -c "ETCDCTL_API=3 \
ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt \
ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key etcdctl --endpoints=https://127.0.0.1:2379 \
snapshot save /var/lib/etcd/snapshot.db"
```
{"level":"info","ts":1598380941.6584022,"caller":"snapshot/v3_snapshot.go:110","msg":"created temporary db file","path":"/var/lib/etcd/snapshot.db.part"}  
{"level":"warn","ts":"2020-08-25T18:42:21.671Z","caller":"clientv3/retry_interceptor.go:116","msg":"retry stream intercept"}  
{"level":"info","ts":1598380941.6736135,"caller":"snapshot/v3_snapshot.go:121","msg":"fetching snapshot","endpoint":"https://127.0.0.1:2379"}  
{"level":"info","ts":1598380941.7519674,"caller":"snapshot/v3_snapshot.go:134","msg":"fetched snapshot","endpoint":"https://127.0.0.1:2379","took":0.093466104}  
{"level":"info","ts":1598380941.7521122,"caller":"snapshot/v3_snapshot.go:143","msg":"saved","path":"/var/lib/etcd/snapshot.db"}  
Snapshot saved at /var/lib/etcd/snapshot.db  

**7. ノード上にスナップショットが存在することを確認します。ファイルの更新時刻が少し前の時間になっているべきです。**
```
student@setX-master:~$ sudo ls -l /var/lib/etcd/
```
 total 3888  
 drwx------ 4 root root 4096 Aug 25 11:22 member  
 -rw------- 1 root root 3973152 Aug 25 18:42 snapshot.db  

**8. スナップショットとクラスタの構築に利用した情報を、ローカルにバックアップします。またノードが利用できなくなった場合に備えて、他のシステムにもバックアップしましょう。**
<br>
<br>
すぐにリストアできるようにするため、cronjob 等を利用して定期的にスナップショットを取得するように留意してください。snapshot restore を使う際は、データベースが利用されていないことが重要です。
HA クラスタでは、コントロールプレーンノードは除去・置換されるため、リストアは不要です。リストア方法の詳細は、ここに記載されています: https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster 

```
student@setX-master:~$ mkdir $HOME/backup
student@setX-master:~$ sudo cp /var/lib/etcd/snapshot.db $HOME/backup/snapshot.db-$(date +%m-%d-%y)
student@setX-master:~$ sudo cp /root/kubeadm-config.yaml $HOME/backup/
student@setX-master:~$ sudo cp -r /etc/kubernetes/pki/etcd $HOME/backup/
```

**クラスタをアップグレード**

**1. まず、APT のパッケージメタデータを更新します。**
```
student@setX-master:~$ sudo apt update
```
 Hit:1 http://us-central1.gce.archive.ubuntu.com/ubuntu bionic InRelease  
 Get:2 http://us-central1.gce.archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]  
 Get:3 http://us-central1.gce.archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]  
 Get:5 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]  
 \<省略\>  

**2. 利用可能なパッケージを確認します。一覧が長くなるため、上下にスクロールして最近のバージョンを探します。ここでは、
1.19.0 を選択します。**
```
student@setX-master:~$ sudo apt-cache madison kubeadm
```

 kubeadm | 1.19.0-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.8-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.6-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.5-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.4-01 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.4-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.3-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.2-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.1-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.18.0-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.17.11-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
 kubeadm | 1.17.9-00 | http://apt.kubernetes.io kubernetes-xenial/main amd64 Packages  
\<省略\>  

**3. kubeadm のバージョン固定を解除し、パッケージを更新します。**
```
student@setX-master:~$ sudo apt-mark unhold kubeadm
```

 Canceled hold on kubeadm.  

```
student@setX-master:~$ sudo apt-get install -y kubeadm=1.19.0-00
```

 Reading package lists... Done  
 Building dependency tree  
 Reading state information... Done  
 \<省略\>  


**4. 他のソフトウェアと一緒に更新されることを防ぐため、再びバージョンを固定します。**
```
student@setX-master:~$ sudo apt-mark hold kubeadm
```
 kubeadm set on hold.  

**5. インストールされたKubeadm のバージョンを確認します。**
```
student@setX-master:~$ sudo kubeadm version
```

 kubeadm version: &version.Info\{Major:"1", Minor:"19", GitVersion:"v1.19.0"GitCommit:"9f2892aab98fe339f3bd70e3c470144299398ace", GitTreeState:"clean",BuildDate:"2020-08-13T16:10:16Z", GoVersion:"go1.13.15", Compiler:"gc", Platform:"linux/amd64"\}  
  
**6. マスターノードをアップデートする準備のため、まずはじめに可能な限りPod を追い出す必要があります。Daemonset はその性質上全てのノードで稼働し、またCalico などは稼働し続ける必要があります。Daemonset はここでは無視します。**

```
student@setX-master:~$ kubectl drain master --ignore-daemonsets
```
 node/master cordoned  
 WARNING: ignoring DaemonSet-managed Pods: kube-system/calico-node-r6rkh, kube-system/kube-proxy-kngq6  
 evicting pod kube-system/calico-kube-controllers-5447dc9cbf-6d7nw  
 evicting pod kube-system/coredns-66bff467f8-brl45  
 evicting pod kube-system/coredns-66bff467f8-q5ms8  
 pod/calico-kube-controllers-5447dc9cbf-6d7nw evicted  
 pod/coredns-66bff467f8-brl45 evicted  
 pod/coredns-66bff467f8-q5ms8 evicted  
 node/master evicted  

**7. upgrade plan パラメータを指定し、既存のクラスタをチェックした上で、ソフトウェアをアップデートします。v1.19.0 よりも新しいバージョンが利用可能かもしれませんが、v1.19.0 を利用してください。**
```
student@setX-master:~$ sudo kubeadm upgrade plan
```
 [upgrade/config] Making sure the configuration is correct:  
 [upgrade/config] Reading configuration from the cluster...  
 [upgrade/config] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -oyaml'  
 [preflight] Running pre-flight checks.  
 [upgrade] Running cluster health checks  
 [upgrade] Fetching available versions to upgrade to  
 [upgrade/versions] Cluster version: v1.18.1  
 [upgrade/versions] kubeadm version: v1.19.0  
 [upgrade/versions] Latest stable version: v1.19.0  
 [upgrade/versions] Latest stable version: v1.19.0  
 [upgrade/versions] Latest version in the v1.18 series: v1.18.8  
 [upgrade/versions] Latest version in the v1.18 series: v1.18.8  
  
 Components that must be upgraded manually after you have upgraded the  
 control plane with 'kubeadm upgrade apply':  
 COMPONENT CURRENT AVAILABLE  
 Kubelet 2 x v1.18.1 v1.18.8  
  
 Upgrade to the latest version in the v1.18 series:  
  
 COMPONENT CURRENT AVAILABLE  
 kube-apiserver v1.18.1 v1.18.8  
 kube-controller-manager v1.18.1 v1.18.8  
 kube-scheduler v1.18.1 v1.18.8  
 kube-proxy v1.18.1 v1.18.8  
 CoreDNS 1.6.7 1.7.0  
 etcd 3.4.3-0 3.4.3-0  
  
  
 You can now apply the upgrade by executing the following command:  
  
 kubeadm upgrade apply v1.18.8  
  
 _____________________________________________________________________  
  
 Components that must be upgraded manually after you have upgraded the  
 control plane with 'kubeadm upgrade apply':  
 COMPONENT CURRENT AVAILABLE  
 kubelet 2 x v1.18.1 v1.19.0  
  
 Upgrade to the latest stable version:  
  
 COMPONENT CURRENT AVAILABLE  
 kube-apiserver v1.18.1 v1.19.0  
 kube-controller-manager v1.18.1 v1.19.0  
 kube-scheduler v1.18.1 v1.19.0  
 kube-proxy v1.18.1 v1.19.0  
 CoreDNS 1.6.7 1.7.0  
 etcd 3.4.3-0 3.4.9-1  
  
 You can now apply the upgrade by executing the following command:  
  
 kubeadm upgrade apply v1.19.0  
  
 _____________________________________________________________________  
  
  
 The table below shows the current state of component configs as understood  
 by this version of kubeadm.  
 Configs that have a "yes" mark in the "MANUAL UPGRADE REQUIRED" column require  
 manual config upgrade or resetting to kubeadm defaults before a successful  
 upgrade can be performed. The version to manually upgrade to is denoted in  
 the "PREFERRED VERSION" column.  
  
 API GROUP CURRENT VERSION PREFERRED VERSION MANUAL UPGRADE REQUIRED  
 kubeproxy.config.k8s.io v1alpha1 v1alpha1 no  
 kubelet.config.k8s.io v1beta1 v1beta1 no  
 _____________________________________________________________________  
  
**8. アップグレードを実際に実行する準備ができました。非常に多くの内容が出力されます。アップグレードを継続するかを尋ねられることに注意し、yes を入力します。しばらく経った後、エラーやetcd やその他パッケージのバージョンの更新といった提示された内容を確認しましょう。**
```
student@setX-master:~$ sudo kubeadm upgrade apply v1.19.0
```
 [upgrade/config] Making sure the configuration is correct:  
 [upgrade/config] Reading configuration from the cluster...  
 [upgrade/config] FYI: You can look at this config file with 'kubectl -n  
 kube-system get cm kubeadm-config -oyaml'  
 [preflight] Running pre-flight checks.  
 [upgrade] Running cluster health checks  
 [upgrade/version] You have chosen to change the cluster version to "v1.19.0"  
 [upgrade/versions] Cluster version: v1.18.1  
 [upgrade/versions] kubeadm version: v1.19.0  
 [upgrade/confirm] Are you sure you want to proceed with the upgrade? [y/N]: y #<--- y を入力  
  
 \<省略\>
  
 [upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.19.0". Enjoy!  
  
 [upgrade/kubelet] Now that your control plane is upgraded, please proceed with  
 upgrading your kubelets if you haven't already done so.  
  
**9. projectcalico.org やその他のCNI について、更新に対応するバージョンを確認します。apply コマンドが何かしらの情報を表示する場合がありますが、Kubernetes に直接関連しないプロジェクトについても、新しいバージョンに対応するよう、アップデートする必要があります。**

**10. ノードの状態を確認します。マスターノードはスケジューリングが無効化されているべきです。加えて、一部のソフトウェアが更新されておらず、またデーモンが再起動されていないため、古いバージョンが表示されます。**
```
student@setX-master:~$ kubectl get node

NAME     STATUS                     ROLES    AGE     VERSION
master   Ready,SchedulingDisabled   master   7h48m   v1.18.1
worker   Ready                      <none>   7h46m   v1.18.1

```

**11. kubelet とkubectl の固定を解除します。**
```
student@setX-master:~$ sudo apt-mark unhold kubelet kubectl
```

 Canceled hold on kubelet.  
 Canceled hold on kubectl.  

**12. 両方のパッケージを、kubeadm と同じバージョンに更新します。**
```
student@setX-master:~$ sudo apt-get install -y kubelet=1.19.0-00 kubectl=1.19.0-00
```
 Reading package lists... Done  
 Building dependency tree  
 Reading state information... Done  
  
 \<省略\>
  
 Setting up kubelet (1.19.0-00) ...  
 Setting up kubectl (1.19.0-00) ...  
  
**13. 他の更新操作によって更新されないよう、Kubernetes に関連するソフトウェアを再び固定します。**
```
student@setX-master:~$ sudo apt-mark hold kubelet kubectl
```
 kubelet set on hold.  
 kubectl set on hold.  

**14. デーモンを再起動します。**
```
student@setX-master:~$ sudo systemctl daemon-reload
student@setX-master:~$ sudo systemctl restart kubelet
```
**15. マスターノードが新しいバージョンに更新されたことを確認します。その後、他のマスターノードを同じ手順でアップデートします。ただし、sudo kubeadm upgrade apply ではなくsudo kubeadm upgrade node を実行してください。**
```
student@setX-master:~$ kubectl get node

NAME     STATUS                     ROLES    AGE   VERSION
master   Ready,SchedulingDisabled   master 7h50m   v1.19.0  
worker   Ready                      <none> 7h48m   v1.18.1

```

**16. マスターノードをスケジュール可能にします。**
```
student@setX-master:~$ kubectl uncordon master
```
 node/master uncordoned  

**17. マスターノードのステータスがReady と表示されることを確認します。**
```
student@setX-master:~$ kubectl get node

NAME   STATUS   ROLES    AGE   VERSION
master Ready    master   8h    v1.19.0  
worker Ready    <none>   8h    v1.18.1

```

**18. クラスタのWorker ノードをアップデートします。Worker ノードに対する2 つめのターミナルセッションを用意してください。いくつかのコマンドをマスターノードでも実行する必要があるため、2 つセッションを用意すると便利です。まずはじめにWorker ノードでのソフトウェア更新を許可します。**
```
student@setX-worker:~$ sudo apt-mark unhold kubeadm
```
 Canceled hold on kubeadm.  

**19. kubeadm パッケージをマスターノードと同じバージョンに更新します。**
```
student@setX-worker:~$ sudo apt-get update && sudo apt-get install -y kubeadm=1.19.0-00
```
 Hit:1 http://us-central1.gce.archive.ubuntu.com/ubuntu bionic InRelease  
  
 \<省略\>  
  
 Setting up kubeadm (1.19.0-00) ...  
  
**20. 　　パッケージを再度固定します。**
```
student@setX-worker:~$ sudo apt-mark hold kubeadm
```
 kubeadm set on hold.  

**21. マスターノードのターミナルセッションに戻り、Worker ノードをdrain します。ただし、Daemonset はそのまま残します。エラーが出た場合、--force オプションをつけてみて下さい。**
```
student@setX-master:~$ kubectl drain worker --ignore-daemonsets (--force)
```
 node/worker cordoned  
 WARNING: ignoring DaemonSet-managed Pods: kube-system/calico-node-nwm8w, kube-system/kube-proxy-66sh2  
 evicting pod default/before-688b465898-2sdx7  
 evicting pod default/after-6967f9db5-ws852  
 evicting pod kube-system/calico-kube-controllers-5447dc9cbf-5j947  
 \<省略\>
  
 pod/coredns-66bff467f8-nxclf evicted  
 pod/calico-kube-controllers-5447dc9cbf-5j947 evicted  
 node/worker evicted  
```
student@setX-master:~$ kubectl get node

NAME   STATUS                      ROLES    AGE   VERSION
master Ready                       master   8h    v1.19.0  
worker Ready,SchedulingDisabled    <none>   8h    v1.18.1

```

**22. Worker ノードに戻り、更新されたノードの設定をダウンロードします。**
```
student@setX-worker:~$ sudo kubeadm upgrade node
```
 [upgrade] Reading configuration from the cluster...  
 [upgrade] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -oyaml'  
 [upgrade] Skipping phase. Not a control plane node.  
 [kubelet-start] Downloading configuration for the kubelet from the "kubelet-config-1.19" ConfigMap in the kube-system 5 
 [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"  
 [upgrade] The configuration for this node was successfully updated!  
 [upgrade] Now you should go ahead and upgrade the kubelet package using your package manager.  
  
**23. ソフトウェアの固定を解除し、Master ノードと同じバージョンに更新します。**
```
student@setX-worker:~$ sudo apt-mark unhold kubelet kubectl
```
 Canceled hold on kubelet.  
 Canceled hold on kubectl.  
```
student@setX-worker:~$ sudo apt-get install -y kubelet=1.19.0-00 kubectl=1.19.0-00
```
 Reading package lists... Done  
 Building dependency tree  
 Reading state information... Done  
 The following packages were automatically installed and are no longer required:  
  
 \<省略\>  
  
 Preparing to unpack .../kubectl_1.19.0-00_amd64.deb ...  
 Unpacking kubectl (1.19.0-00) over (1.18.1-00) ...  
 Preparing to unpack .../kubelet_1.19.0-00_amd64.deb ...  
 Unpacking kubelet (1.19.0-00) over (1.18.1-00) ...  
 Setting up kubelet (1.19.0-00) ...  
 Setting up kubectl (1.19.0-00) ...  
  
**24. 通常のアップデートにてパッケージが更新されないようにします。**
```
student@setX-worker:~$ sudo apt-mark hold kubelet kubectl
```
 kubelet set on hold.  
 kubectl set on hold.  

**25. デーモンプロセスを再起動し、更新されたソフトウェアを反映します。**
```
student@setX-worker:~$ sudo systemctl daemon-reload
student@setX-worker:~$ sudo systemctl restart kubelet
```

**26. マスターノードに戻り、ノードの状態を確認します。Worker ノードのステータスに注目してください。**
```
student@setX-master:~$ kubectl get node

NAME   STATUS                     ROLES    AGE   VERSION
master Ready                      master   8h    v1.19.0  
worker Ready,SchedulingDisabled   <none>   8h    v1.19.0 

```
  
**27. Pod をWorker ノード上に配置可能にします。**
```
student@setX-master:~$ kubectl uncordon worker
```
 node/worker uncordoned  
  
**28. 両方のノードがReady ステータスと表示されることを確認します。**
```
student@setX-master:~$ kubectl get nodes

NAME     STATUS   ROLES    AGE   VERSION
master   Ready    master   8h   v1.19.0
worker   Ready    <none>   8h   v1.19.0

```

以上
