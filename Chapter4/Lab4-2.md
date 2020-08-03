課題4.2: namespace のリソースを制限する
先の演習では、特定のDeployment に対して制限を設定しました。namespace 全体に制限を設定することも可能です。
1. まずlow-usage-limit という新しいnamespace を作成し、作成されたことを確認します。
student@lfs458-node-1a0a:~$ kubectl create namespace low-usage-limit
namespace/low-usage-limit created
student@lfs458-node-1a0a:~$ kubectl get namespace
NAME STATUS AGE
default Active 1h
kube-node-lease Active 1h
kube-public Active 1h
kube-system Active 1h
low-usage-limit Active 42s
2. CPU とメモリの使用量を制限するYAML ファイルを作成します。kind にはLimitRange を使用します。このファイルも、設定例を
含むtar ファイル内にあるはずです。
student@lfs458-node-1a0a:~$ vim low-resource-range.yaml
low-resource-range.yaml
1 apiVersion: v1
2 kind: LimitRange
3 metadata:
4 name: low-resource-range
5 spec:
6 limits:
7 - default:
8 cpu: 1
9 memory: 500Mi
10 defaultRequest:
11 cpu: 0.5
12 memory: 100Mi
13 type: Container
3. LimitRange オブジェクトを作成し、先ほど作成したNamespace、low-usage-limit に割り当てます。namespace の指定には、
--namespace もしくは-n を使用します。
student@lfs458-node-1a0a:~$ kubectl --namespace=low-usage-limit \
create -f low-resource-range.yaml
limitrange/low-resource-range created
4. 正常に実行できたことを確認します。なお、コマンドの実行にはnamespace の指定が必要であることを覚えておきましょう。特
に指定しなければ、default namespace を利用します。
student@lfs458-node-1a0a:~$ kubectl get LimitRange
No resources found in default namespace.
student@lfs458-node-1a0a:~$ kubectl get LimitRange --all-namespaces
NAMESPACE NAME CREATED AT
low-usage-limit low-resource-range 2019-01-08T17:54:22
5. namespace 内に新しいDeployment を作成します。
student@lfs458-node-1a0a:~$ kubectl -n low-usage-limit \
create deployment limited-hog --image vish/stress
deployment.apps/limited-hog created
6. 現在のDeployment 一覧を表示します。hog は引き続きdefault のnamespace で起動しています。Calico ネットワークポリシー
を使っている場合、次の出力より多くのDeployment が表示される可能性があります。
student@lfs458-node-1a0a:~$ kubectl get deployments --all-namespaces
NAMESPACE NAME READY UP-TO-DATE AVAILABLE AGE
default hog 1/1 1 1 7m57s
kube-system calico-kube-controllers 1/1 1 1 2d10h
kube-system coredns 2/2 2 2 2d10h
low-usage-limit limited-hog 0/1 0 0 9s
7. low-usage-limit namespace 内のすべてのPod を表示します。namespace 内のリソースの補完にはtab キーの補完機能が使
用できます。default namespace 以外のリソースをtab 補完するには、まず対象のnamespace を入力しましょう。
student@lfs458-node-1a0a:~$ kubectl -n low-usage-limit get pods
NAME READY STATUS RESTARTS AGE
limited-hog-2556092078-wnpnv 1/1 Running 0 2m11s
8. Pod の詳細を確認しましょう。Pod はnamespace 全体の設定を継承しています。先にnamespace を指定すれば、シェルの補
完機能が利用できます。
student@lfs459-node-1a0a:~$ kubectl -n low-usage-limit \
get pod limited-hog-2556092078-wnpnv -o yaml
< 省略>
spec:
containers:
- image: vish/stress
imagePullPolicy: Always
name: stress
resources:
limits:
cpu: "1"
memory: 500Mi
requests:
cpu: 500m
memory: 100Mi
terminationMessagePath: /dev/termination-log
< 省略>
9. 元のhog ファイルのために設定ファイルをコピーし、修正しましょう。新しいDeployment がlow-usage-limit のnamespace
に置かれるように、「namespace:」から始まる行を追加します。selfLink 行を削除しましょう。
student@lfs458-node-1a0a:~$ cp hog.yaml hog2.yaml
student@lfs458-node-1a0a:~$ vim hog2.yaml
演習4-29
hog2.yaml
1 ....
2 labels:
3 app: hog
4 name: hog
5 namespace: low-usage-limit #<<--- この行を追加し、次の行を削除
6 selfLink: /apis/apps/v1/namespaces/default/deployments/hog
7 spec:
8 ....
10. すべてのノードで追加のターミナルセッションを開き、top を実行します。新しくDeployment を作成したとき、まだ負荷の少ない
ノードにスケジュールされているでしょう。
新たなDeployment を作成します。
student@lfs458-node-1a0a:~$ kubectl create -f hog2.yaml
deployment.apps/hog created
11. Deployment の一覧を表示します。hog という同じ名前のDeployment が2 つ、それぞれ異なるnamespace で起動しているこ
とに注目しましょう。
student@lfs458-node-1a0a:~$ kubectl get deployments --all-namespaces
NAMESPACE NAME READY UP-TO-DATE AVAILABLE AGE
default hog 1/1 1 1 24m
kube-system calico-kube-controllers 1/1 0 0 4h
kube-system coredns 2/2 2 2 4h
low-usage-limit hog 1/1 1 1 26s
low-usage-limit limited-hog 1/1 1 1 5m11s
12. 他のターミナルで実行中のtop の出力内容を確認します。メモリの割り当てが完了した時点で、両方のhog Deployment が
ほぼ同じ量のリソースを利用しているはずです。各Deployment ごとの設定がnamespace のグローバルな設定を上書きして
います。各ノードで次のような内容を出力しているでしょう。これはプロセッサー1 つと合計8G のメモリのうち12% を利用して
いることを示しています。
25128 root 20 0 958532 954672 3180 R 100.0 11.7 0:52.27 stress
24875 root 20 0 958532 954800 3180 R 100.3 11.7 41:04.97 stress
13. システムリソースを解放するため、2 つのDeployment hog を削除します。
student@lfs458-node-1a0a:~$ kubectl -n low-usage-limit delete deployment hog
deployment.apps "hog" deleted
student@lfs458-node-1a0a:~$ kubectl delete deployment hog
deployment.apps "hog" deleted
課題4.3: 基本的なノードのメンテナンス
この節では、Pod をノードから退去させ、別のノードに再スケジュールさせます。これは基本的なメンテナンスやOS のローリングアッ
プデート時に利用できます。
1. Deployment を作成し、Pod をスケールアウトさせます。
student@lfs458-node-1a0a:~$ kubectl create deployment maint --image=nginx
deployment.apps/maint created
student@lfs458-node-1a0a:~$ kubectl scale deployment maint --replicas=20
deployment.apps/maint scaled
2. 2 つ目のノードのターミナルで、現在存在するDocker コンテナの数を取得します。29 個ほど存在するはずです（wc はステータ
ス表示のための行もカウントしてしまうため、実際のコンテナ数より1 つ多いです）。メインシステムでは25 個ほど起動しており、
ステータス行の分1 つ多いはずです。あなたの数は異なるかもしれません。
student@lfs458-node-1a0a:~$ sudo docker ps | wc -l
26
student@lfs458-worker:~$ sudo docker ps | wc -l
30
3. 確実にメンテナンスを行うためには、対象のノードからコンテナを移動し、新しいコンテナのデプロイを防止する必要がありま
す。これはノードに対してdrain もしくはcordon コマンドを実行することで実現可能です。現時点でDaemonSet に対してdrain
は利用できません。DaemonSet については後の章で詳しく説明します。まずはノードの一覧を取得しましょう。表示されるノード
名はこの出力とは異なるはずです。
student@lfs458-node-1a0a:~$ kubectl get nodes
NAME STATUS ROLES AGE VERSION
lfs458-worker Ready <none> 4h v1.17.1
lfs458-node-1a0a Ready master 4h v1.17.1
4. Pod をdrain（排水、流出の意）するように、ワーカノードを更新します。いくつかのリソースはdrain しませんが、後ほど解消する
想定内のエラーです。エラーメッセージ内にaborting command とあるので、drain を実行できなかったことがわかります。確認
すると、先ほどと同じ数のコンテナが起動中で、スケジューラによる新規Pod の配置を防ぐTaint が新しく追加されているはず
です。
student@lfs458-node-1a0a:~$ kubectl drain lfs458-worker
node/lfs458-worker cordoned
error: unable to drain node "lfs458-worker", aborting command...
There are pending nodes to be drained:
lfs458-worker
error: DaemonSet-managed pods (use --ignore-daemonsets to ignore):
calico-node-vndn7, kube-proxy-rjjls
student@lfs458-node-1a0a:~$ kubectl describe node |grep -i taint
Taints: <none>
Taints: node.kubernetes.io/unschedulable:NoSchedule
5. エラー出力が示している通り、–ignore-daemonsets オプションを利用すると、移動できないコンテナを無視できます。このコマ
ンドを実行すると、出力内容の最後の方に新たなエラーが表示されます。ノード上で起動しているPod とコンテナの数は変わ
らないはずです。
student@lfs458-node-1a0a:~$ kubectl drain lfs458-worker --ignore-daemonsets
node/lfs458-worker already cordoned
WARNING: ignoring DaemonSet-managed Pods: kube-system/calico-node-dr279, kube-system/kube-proxy-qhc4f
evicting pod "maint-5bcc549596-b66fr"
evicting pod "maint-5bcc549596-2h5zg"
evicting pod "nginx-85ff79dd56-8h72c"
< 省略>
pod/maint-5bcc549596-xfbb6 evicted
pod/maint-5bcc549596-zmpdq evicted
pod/maint-5bcc549596-p2nnm evicted
node/lfs458-worker evicted
6. 再度コマンドを実行します。今回はノードが既にcordon（立入禁止、隔離の意）されていて、Node がdrain されていることがわ
かります。daemonset は残るため、すべてのPod が退去済みという訳ではありません。コマンドが2 行になっていることに注意
しましょう。バックスラッシュを省いて1 行にしても構いません。
student@lfs458-node-1a0a:~$ kubectl drain lfs458-worker \
--ignore-daemonsets --delete-local-data
node/lfs458-worker already cordoned
WARNING: ignoring DaemonSet-managed Pods: kube-system/calico-node-dr279, kube-system/kube-proxy-qhc4f
node/lfs458-worker drained
7. ワーカノードを確認すると、Pod とコンテナの数が減ったことがわかるはずです。これらのPod は特別なTaint でのみ退去でき
るものです。この特別なTaint については、Scheduling の章にて説明します。
student@lfs458-worker:~$ sudo docker ps | wc -l
5
8. スケジューラがこのノードを再度利用できるように、ノードのTaint を更新します。スケジューラはPod をデプロイする時にのみ
Taint の確認を行うため、先程退去したPod がワーカノードに戻っていないはずです。確認しましょう。
student@lfs458-node-1a0a:~$ kubectl uncordon lfs458-worker
node/lfs458-worker uncordoned
student@lfs458-node-1a0a:~$ kubectl describe node |grep -i taint
Taints: <none>
Taints: <none>
student@lfs458-worker:~$ sudo docker ps | wc -l
5
student@lfs458-node-1a0a:~$ sudo docker ps | wc -l
61
9. 最後にmaint Deployment を削除します。
student@lfs458-worker:~$ kubectl delete deployment maint
deployment.apps "maint" deleted
