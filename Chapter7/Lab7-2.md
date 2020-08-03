課題7.2: DaemonSet の利用
DaemonSet は、他の演習で利用してきたDeployment のような監視ループを持つオブジェクトです。DaemonSet は、クラスタにノード
を追加するたびに、そのノード上にPod を作成します。Deployment はクラスタ全体に作成するPod の合計数のみを管理するため、1
つのノードには複数作成し、あるノードには1 つも作成しないということが起こりえます。DaemonSet を利用すると、あるアプリケーシ
ョンが各ノード上に存在する状態を保つことが容易になります。ハードウェアを頻繁に交換する可能性のある大規模クラスタでのロ
グ収集やデータ収集には特に有益でしょう。クラスタからノードを削除する場合、DaemonSet はその前にPod をガベージコレクション
（削除）します。
v1.12 からは、DaemonSet のデプロイはスケジューラが管理するため、あるノードには特定のDaemonSet のPod を配置しないように
設定することも可能になりました。
この自動化の仕組みは、ceph のようなハードウェアの一部であるストレージの追加や削除を頻繁に行う製品に役立ちます。メモリ、
CPU、Volume のように宣言的に割り当てるリソースと組み合わせることによって、複雑なデプロイも可能になります。
1. まず、YAML ファイルを作成しましょう。この場合は、kind をDaemonSet に設定します。作業を簡略化するために、事前に作成
してあったrs.yamlファイルをコピーして、いくつかの修正を加えましょう。Replicas: 2 の行を削除します。
student@lfs458-node-1a0a:~$ cp rs.yaml ds.yaml
student@lfs458-node-1a0a:~$ vim ds.yaml
ds.yaml
1 ....
2 kind: DaemonSet
3 ....
4 name: ds-one
5 ....
6 replicas: 2 #<<<----この行を削除
7 ....
8 system: DaemonSetOne #<<-- 両方の参照を編集
9 ....
2. DaemonSet を作成し、状態を確認します。クラスタ内のノード1 つにつきPod が1 つあるはずです。
student@lfs458-node-1a0a:~$ kubectl create -f ds.yaml
daemonset.apps/ds-one created
student@lfs458-node-1a0a:~$ kubectl get ds
NAME DESIRED CURRENT READY UP-TO-DATE AVAILABLE NODE-SELECTOR AGE
ds-one 2 2 2 2 2 <none> 1m
student@lfs458-node-1a0a:~$ kubectl get po
NAME READY STATUS RESTARTS AGE
ds-one-b1dcv 1/1 Running 0 2m
ds-one-z31r4 1/1 Running 0 2m
3. Pod 内で実行しているイメージを確認しましょう。この情報は次のセクションで利用します。
student@lfs458-node-1a0a:~$ kubectl describe po ds-one-b1dcv | grep Image:
Image: nginx:1.11.1
課題7.3: ローリングアップデートとロールバック
マイクロサービスの利点の1 つは、クライアントリクエストに応答し続けながらもコンテナを置き換えたりアップグレードできることで
す。前のコンテナを削除したときにコンテナをアップグレードするOnDelete 設定を利用し、その後に、ローリングアップデートを即時
開始するRollingUpdate 機能も利用します。
7-20 CHAPTER 7. DEPLOYMENT による状態管理
nginx のバージョン
nginx ソフトウェアは、Kubernetes のアップデートとは異なるタイムラインに則ってアップデートされます。演習で古いバージョ
ンを使用している場合、新しいデフォルトバージョンを利用してください。nginx のバージョンは次のコマンドで閲覧できます：
sudo docker image ls nginx
1. まず、前述のセクションで作成したDaemonSet の現在のupdateStrategy の設定を確認します。
student@lfs458-node-1a0a:~$ kubectl get ds ds-one -o yaml \
| grep -A 3 Strategy
updateStrategy:
rollingUpdate:
maxUnavailable: 1
type: RollingUpdate
2. OnDelete アップデートストラテジを使うようにオブジェクトを編集します。これにより、Pod のいくつかを手動で強制終了できる
ようになり、それらが再作成されたら、イメージを更新します。
student@lfs458-node-1a0a:~$ kubectl edit ds ds-one
....
updateStrategy:
rollingUpdate:
maxUnavailable: 1
type: OnDelete #<-- この行を編集
status:
....
3. nginx サーバの新しいバージョンを利用するようにDaemonSet を更新しましょう。今回はedit コマンドではなくset コマンドを
利用します。バージョンは1.12.1-alpine に設定します。
student@lfs458-node-1a0a:~$ kubectl set image ds ds-one nginx=nginx:1.12.1-alpine
daemonset.apps/ds-one image updated
4. 前述のセクションで確認したPod のImage: パラメータは変わっていないことを確認します。
student@lfs458-node-1a0a:~$ kubectl describe po ds-one-b1dcv |grep Image:
Image: nginx:1.11.1
5. Pod を削除します。代わりのPod が起動するまで待ち、もう一度バージョンを確認します。
student@lfs458-node-1a0a:~$ kubectl delete po ds-one-b1dcv
pod "ds-one-b1dcv" deleted
student@lfs458-node-1a0a:~$ kubectl get po
NAME READY STATUS RESTARTS AGE
ds-one-xc86w 1/1 Running 0 19s
ds-one-z31r4 1/1 Running 0 4m8s
student@lfs458-node-1a0a:~$ kubectl describe po ds-one-xc86w |grep Image:
Image: nginx:1.12.1-alpine
6. 古い方のPod で実行しているイメージを確認します。バージョンはまだ1.11.1 と表示されるはずです。
student@lfs458-node-1a0a:~$ kubectl describe po ds-one-z31r4 |grep Image:
Image: nginx:1.11.1
7. DaemonSet の変更履歴を確認します。2 件の履歴があるはずです。--record オプションを使っていなかったので、なぜこのオ
ブジェクトを更新したのかわからなくなっています。
student@lfs458-node-1a0a:~$ kubectl rollout history ds ds-one
daemonsets "ds-one"
REVISION CHANGE-CAUSE
1 <none>
2 <none>
8. DaemonSet のそれぞれのバージョンの設定を確認します。2 つの出力内容の違いはImage: の行のみのはずです。
student@lfs458-node-1a0a:~$ kubectl rollout history ds ds-one --revision=1
daemonsets "ds-one" with revision #1
Pod Template:
Labels: system=DaemonSetOne
Containers:
nginx:
Image: nginx:1.11.1
Port: 80/TCP
Environment: <none>
Mounts: <none>
Volumes: <none>
student@lfs458-node-1a0a:~$ kubectl rollout history ds ds-one --revision=2
....
Image: nginx:1.12.1-alpine
.....
9. kubectl rollout undo を利用してDaemonSet を過去のバージョンに戻しましょう。まだOnDelete 機能を利用しているの
で、Pod に変更はないはずです。
student@lfs458-node-1a0a:~$ kubectl rollout undo ds ds-one --to-revision=1
daemonset.apps/ds-one rolled back
student@lfs458-node-1a0a:~$ kubectl describe po ds-one-xc86w |grep Image:
Image: nginx:1.12.1-alpine
10. Pod を削除し、代わりのPod が作成されるのを待ってから、もう一度イメージのバージョンを確認しましょう。
student@lfs458-node-1a0a:~$ kubectl delete po ds-one-xc86w
pod "ds-one-xc86w" deleted
student@lfs458-node-1a0a:~$ kubectl get po
NAME READY STATUS RESTARTS AGE
ds-one-qc72k 1/1 Running 0 10s
ds-one-xc86w 0/1 Terminating 0 12m
ds-one-z31r4 1/1 Running 0 28m
student@lfs458-node-1a0a:~$ kubectl describe po ds-one-qc72k |grep Image:
Image: nginx:1.11.1
11. DaemonSet の詳細を確認します。イメージがv1.11.1 と表示されるはずです。
student@lfs458-node-1a0a:~$ kubectl describe ds |grep Image:
Image: nginx:1.11.1
12. DaemonSet の現在の設定をYAML で出力します。出力内容の終わりの方のupdateStrategy を探します。
student@lfs458-node-1a0a:~$ kubectl get ds ds-one -o yaml
apiVersion: apps/v1
kind: DaemonSet
.....
terminationGracePeriodSeconds: 30
updateStrategy:
type: OnDelete
status:
currentNumberScheduled: 2
.....
13. アップデートポリシーをRollingUpdate に設定して、新しいDaemonSet を作成しましょう。まずは新しい設定ファイルを生成
します。非推奨の警告を受けるはずです。
student@lfs458-node-1a0a:~$ kubectl get ds ds-one -o yaml --export > ds2.yaml
Flag --export has been deprecated, This flag is deprecated
and will be removed in future.
14. ファイルを修正します。8 行目あたりの名前と38 行目あたりのアップデートストラテジをデフォルトのRollingUpdate に変更し
ます。
student@lfs458-node-1a0a:~$ vim ds2.yaml
....
name: ds-two
....
type: RollingUpdate
15. 新しいDaemonSet を作成し、新しいPod のnginx のバージョンを確認します。
student@lfs458-node-1a0a:~$ kubectl create -f ds2.yaml
daemonset.apps/ds-two created
student@lfs458-node-1a0a:~$ kubectl get po
NAME READY STATUS RESTARTS AGE
ds-one-qc72k 1/1 Running 0 28m
ds-one-z31r4 1/1 Running 0 57m
ds-two-10khc 1/1 Running 0 5m
ds-two-kzp9g 1/1 Running 0 5m
student@lfs458-node-1a0a:~$ kubectl describe po ds-two-10khc |grep Image:
Image: nginx:1.11.1
16. 設定ファイルを修正し、イメージを1.12.1-alpine のような新しいバージョンに設定しましょう。
student@lfs458-node-1a0a:~$ kubectl edit ds ds-two
....
- image: nginx:1.12.1-alpine
.....
17. DaemonSet の作成時からの経過時間を確認します。確認したタイミングによりますが、作成時からの経過時間は10 分程にな
っているはずです。
student@lfs458-node-1a0a:~$ kubectl get ds ds-two
NAME DESIRED CURRENT READY UP-TO-DATE AVAILABLE NODE-SELECTOR AGE
ds-two 2 2 2 2 2 <none> 10m
18. 今度はPod の作成時からの経過時間を確認します。2 つのPod がDaemonSet より直近に作成されているはずです。また、ロー
リングアップデートではPod を1 つずつ停止・再作成するため、2 つのPod の間に数秒の差があるはずです。
student@lfs458-node-1a0a:~$ kubectl get po
NAME READY STATUS RESTARTS AGE
ds-one-qc72k 1/1 Running 0 36m
ds-one-z31r4 1/1 Running 0 1h
ds-two-2p8vz 1/1 Running 0 34s
ds-two-8lx7k 1/1 Running 0 32s
19. Pod がソフトウェアの新しいバージョンを利用していることを確認します。
student@lfs458-node-1a0a:~$ kubectl describe po ds-two-8lx7k |grep Image:
Image: nginx:1.12.1-alpine
20. ロールアウトのステータスとDaemonSet の履歴を確認します。
student@lfs458-node-1a0a:~$ kubectl rollout status ds ds-two
daemon set "ds-two" successfully rolled out
student@lfs458-node-1a0a:~$ kubectl rollout history ds ds-two
daemonsets "ds-two"
REVISION CHANGE-CAUSE
1 <none>
2 <none>
21. 更新の変更点を確認すると、先に確認した履歴と同じであるはずです。今回は更新の実行にPod の削除を必要としませんでし
た。
student@lfs458-node-1a0a:~$ kubectl rollout history ds ds-two --revision=2
...
Image: nginx:1.12.1-alpine
22. 最後にDaemonSet を削除します。
student@lfs458-node-1a0a:~$ kubectl delete ds ds-one ds-two
daemonset.apps "ds-one" deleted
daemonset.apps "ds-two" deleted

以上
