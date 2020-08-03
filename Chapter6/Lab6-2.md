# 課題6.2: プロキシを利用する

API を利用するもう1 つの方法はプロキシを利用する方法です。プロキシはノードから起動することも、Pod 内からサイドカーを利用して起動することもできます。次の手順では、ループバックアドレスで待ち受けするプロキシを起動します。curl を利用してAPI サーバにアクセスします。curl リクエストがプロキシ経由で成功し、クラスタ外からは成功しない場合、原因はAPI 処理部分ではなく、認証と認可の段階にあるかもしれません。  

**1. まず、プロキシを起動しましょう。デフォルトでフォアグラウンドで起動するようになっています。利用できるオプションは複数あります。まずは、help の出力内容を確認します。**
```
student@lfs458-node-1a0a:~$ kubectl proxy -h
```
Creates a proxy server or application-level gateway between localhost  
and the Kubernetes API Server. It also allows serving static content  
over specified HTTP path. All incoming data enters through one port  
and gets forwarded to the remote kubernetes API Server port, except  
for the path matching the static content path.  
Examples:  
# To proxy all of the kubernetes api and nothing else, use:
$ kubectl proxy --api-prefix=/
< 省略>

**2. API のプレフィックスを設定して、バックグラウンドでプロキシを起動します。Enter を押さないと、プロンプトが表示されない可能性があります。**

student@lfs458-node-1a0a:~$ kubectl proxy --api-prefix=/ &
[1] 22500
Starting to serve on 127.0.0.1:8001

**3. プロキシコマンド実行時に表示されたIP アドレスとポート番号を指定して、curl コマンドを実行します。出力内容はプロキシを通さない場合と同じになるはずです。ただし、見た目は多少異なっているかもしれません。**

student@lfs458-node-1a0a:~$ curl http://127.0.0.1:8001/api/
< 省略>

**4. namespace の一覧を表示させるためのAPI 呼び出しを行います。先ほどはパーミッションの関係でコマンドが失敗しましたが、今回はプロキシが代わりにリクエストをしているため成功するはずです。**

student@lfs458-node-1a0a:~$ curl http://127.0.0.1:8001/api/v1/namespaces
{
"kind": "NamespaceList",
"apiVersion": "v1",
"metadata": {
"selfLink": "/api/v1/namespaces",
"resourceVersion": "86902"
< 省略>
課題6.3: Job を利用する
多くのAPI オブジェクトはデプロイすると起動し続けますが、特定の回数だけ実行したい場合にはJob、定期的に実行したい場合に
はCronJob を利用することができます。
Job の作成
1. 3 秒sleep してから停止するコンテナを起動するJob を作成します。
student@lfs458-node-1a0a:~$ vim job.yaml
job.yaml
1 apiVersion: batch/v1
2 kind: Job
3 metadata:
4 name: sleepy
5 spec:
6 template:
7 spec:
8 containers:
9 - name: resting
10 image: busybox:1.30
11 command: ["/bin/sleep"]
12 args: ["3"]
13 restartPolicy: Never
2. Job を作成し、詳細を確認します。この例では3 秒以内にJob を確認し、完了後にもう一度確認します。入力のスピードによっ
て異なる出力が表示される場合があります。
student@lfs458-node-1a0a:~$ kubectl create -f job.yaml
job.batch/sleepy created
student@lfs458-node-1a0a:~$ kubectl get job
NAME COMPLETIONS DURATION AGE
sleepy 0/1 3s 3s
student@lfs458-node-1a0a:~$ kubectl describe jobs.batch sleepy
Name: sleepy
Namespace: default
Selector: controller-uid=24c91245-d0fb-11e8-947a-42010a800002
Labels: controller-uid=24c91245-d0fb-11e8-947a-42010a800002
job-name=sleepy
Annotations: <none>
Parallelism: 1
Completions: 1
Start Time: Tue, 16 Oct 2018 04:22:50 +0000
Completed At: Tue, 16 Oct 2018 04:22:55 +0000
Duration: 5s
Pods Statuses: 0 Running / 1 Succeeded / 0 Failed
< 省略>
student@lfs458-node-1a0a:~$ kubectl get job
NAME COMPLETIONS DURATION AGE
sleepy 1/1 5s 17s

**3. Job の設定情報を確認しましょう。Job の実行方法を変更する3 つのパラメータがあり、これらは-o yaml オプションをつけると確認できます。backoffLimit、completions、parallelism の3 つです。次はこれらのパラメータを追加していきます。**

student@lfs458-node-1a0a:~$ kubectl get jobs.batch sleepy -o yaml
< 省略>
uid: c2c3a80d-d0fc-11e8-947a-42010a800002
spec:
backoffLimit: 6
completions: 1
parallelism: 1
selector:
matchLabels:
< 省略>

**4. Job はCompleted の状態でAGE が増え続けているでしょう。Job を削除します。**

student@lfs458-node-1a0a:~$ kubectl delete jobs.batch sleepy
job.batch "sleepy" deleted
5. YAML を編集します。completions: パラメータを追加し、5 に設定します。
student@lfs458-node-1a0a:~$ vim job.yaml
job.yaml
1 < 省略>
2 metadata:
3 name: sleepy
4 spec:
5 completions: 5 #<--この行を追加
6 template:
7 spec:
8 containers:
9 < 省略>

**6. Job を再作成し、確認しましょう。COMPLETIONS が0/5 から始まることがわかるでしょう。**

student@lfs458-node-1a0a:~$ kubectl create -f job.yaml
job.batch/sleepy created
student@lfs458-node-1a0a:~$ kubectl get jobs.batch
NAME COMPLETIONS DURATION AGE
sleepy 0/5 5s 5s

**7. 起動中のPod を確認します。確認したタイミング次第で、出力内容は異なるかもしれません。**

student@lfs458-node-1a0a:~$ kubectl get pods
NAME READY STATUS RESTARTS AGE
sleepy-z5tnh 0/1 Completed 0 8s
sleepy-zd692 1/1 Running 0 3s
< 省略>

**8. しばらく待ってから再度確認をすると、すべてのJob が完了しているはずです。確認ができたら、Job を削除します。**

student@lfs458-node-1a0a:~$ kubectl get jobs
NAME COMPLETIONS DURATION AGE
sleepy 5/5 26s 10m
student@lfs458-node-1a0a:~$ kubectl delete jobs.batch sleepy
job.batch "sleepy" deleted

**9. 再度YAML を編集しましょう。今回はparallelism: パラメータを追加します。Pod を一度に2 つずつデプロイするように2 に設定します。**

student@lfs458-node-1a0a:~$ vim job.yaml
CHAPTER 6. API オブジェクト
job.yaml
1 < 省略>
2 name: sleepy
3 spec:
4 completions: 5
5 parallelism: 2 #<-- この行を追加
6 template:
7 spec:
8 < 省略>

**10. Job を再作成します。Pod が合計5 つになるまで、2 つずつデプロイされるはずです。**

student@lfs458-node-1a0a:~$ kubectl create -f job.yaml
job.batch/sleepy created
student@lfs458-node-1a0a:~$ kubectl get pods
NAME READY STATUS RESTARTS AGE
sleepy-8xwpc 1/1 Running 0 5s
sleepy-xjqnf 1/1 Running 0 5s
< 省略>
student@lfs458-node-1a0a:~$ kubectl get jobs
NAME COMPLETIONS DURATION AGE
sleepy 3/5 11s 11s

**11. 特定の秒数が経過した時点でJob を停止するパラメータを追加しましょう。activeDeadlineSeconds: を15 に設定します。起動して15 秒経ったら、Job と関連するすべてのPod が停止します。また、sleep コマンドの引数を5 に増やし、15 秒のうちに実行できるPod の数を減らしてみます（3 秒ならPod は5 回まで、5 秒ならPod は3 回まで実行できるはずです）。**

student@lfs458-node-1a0a:~$ vim job.yaml
1 < 省略>
2
3 completions: 5
4 parallelism: 2
5 activeDeadlineSeconds: 15 #<-- この行を追加
6 template:
7 spec:
8 containers:
9 - name: resting
10 image: busybox:1.30
11 command: ["/bin/sleep"]
12 args: ["5"] #<-- この行を修正
13 < 省略>
12. Job を削除し、再作成しましょう。15 秒経過したら、通常は3/5 以上COMPLETIONS が増えないまま、AGE のみが増え続けま
す。
student@lfs458-node-1a0a:~$ kubectl delete jobs.batch sleepy
job.batch "sleepy" deleted
student@lfs458-node-1a0a:~$ kubectl create -f job.yaml
job.batch/sleepy created
student@lfs458-node-1a0a:~$ kubectl get jobs
NAME COMPLETIONS DURATION AGE
sleepy 1/5 6s 6s
student@lfs458-node-1a0a:~$ kubectl get jobs
NAME COMPLETIONS DURATION AGE
sleepy 3/5 16s 16s

**13. オブジェクトのYAML 出力のStatus 部分のmessage: の行を確認しましょう。**

student@lfs458-node-1a0a:~$ kubectl get job sleepy -o yaml
< 省略>
status:
conditions:
- lastProbeTime: 2018-10-16T05:45:14Z
lastTransitionTime: 2018-10-16T05:45:14Z
message: Job was active longer than specified deadline
reason: DeadlineExceeded
status: "True"
type: Failed
failed: 2
startTime: 2018-10-16T05:44:59Z
succeeded: 3

**14. Job を削除します。**

student@lfs458-node-1a0a:~$ kubectl delete jobs.batch sleepy
job.batch "sleepy" deleted

**CronJob の作成**

CronJob は、指定した時間にバッチJob を実行するための監視ループを作成します。先ほど作成したJob ファイルを利用します。
**1. Job ファイルを新しいファイルにコピーしましょう。**

student@lfs458-node-1a0a:~$ cp job.yaml cronjob.yaml
**2. 次のコメントを参考に、ファイルを編集しましょう。先ほど追加した3 つのパラメータの削除や、他の行のインデントを増やす作業が必要です。**

student@lfs458-node-1a0a:~$ vim cronjob.yaml
1 apiVersion: batch/v1beta1 #<-- 「v1beta1」になるよう「beta1」を追加
2 kind: CronJob #<-- この行をCronJob に変更
3 metadata:
4 name: sleepy
5 spec:
6 schedule: "*/2 * * * *" #<-- Linux 形式のCronJob の書式を追加
7 jobTemplate: #<-- 新しくjobTemplate とspec を追加
8 spec:
9 template: #<-- ここ以降の行を4 スペース右に移動
10 spec:
11 containers:
12 - name: resting
13 image: busybox:1.30
14 command: ["/bin/sleep"]
args: ["5"]
16 restartPolicy: Never

**3. 新規CronJob を作成してから、Job の一覧を取得してみましょう。CronJob が実行され、新規のバッチJob が生成されるまで2分程かかります。**

student@lfs458-node-1a0a:~$ kubectl create -f cronjob.yaml
cronjob.batch/sleepy created
student@lfs458-node-1a0a:~$ kubectl get cronjobs.batch
NAME SCHEDULE SUSPEND ACTIVE LAST SCHEDULE AGE
sleepy */2 * * * * False 0 <none> 8s
student@lfs458-node-1a0a:~$ kubectl get jobs.batch
No resources found.

**4. 2 分後には、Job が起動しているはずです。**

student@lfs458-node-1a0a:~$ kubectl get cronjobs.batch
NAME SCHEDULE SUSPEND ACTIVE LAST SCHEDULE AGE
sleepy */2 * * * * False 0 21s 2m1s
student@lfs458-node-1a0a:~$ kubectl get jobs.batch
NAME COMPLETIONS DURATION AGE
sleepy-1539722040 1/1 5s 18s
student@lfs458-node-1a0a:~$ kubectl get jobs.batch
NAME COMPLETIONS DURATION AGE
sleepy-1539722040 1/1 5s 5m17s
sleepy-1539722160 1/1 6s 3m17s
sleepy-1539722280 1/1 6s 77s

**5. Job が10 秒以上起動したままの場合、停止するようにします。sleep コマンドの引数を30 秒に変更してから、activeDeadlineSeconds:の行をコンテナに追加します。**

student@lfs458-node-1a0a:~$ vim cronjob.yaml
1 ....
2 jobTemplate:
3 spec:
4 template:
5 spec:
6 activeDeadlineSeconds: 10 #<-- この行を追加
7 containers:
8 - name: resting
9 ....
10 command: ["/bin/sleep"]
11 args: ["30"] #<-- この行を編集
12 restartPolicy: Never
13 ....

**6. CronJob を削除し、再作成します。バッチJob が作成され、タイマーによって停止するまで数分かかる可能性があります。**

student@lfs458-node-1a0a:~$ kubectl delete cronjobs.batch sleepy
cronjob.batch "sleepy" deleted
student@lfs458-node-1a0a:~$ kubectl create -f cronjob.yaml
cronjob.batch/sleepy created
student@lfs458-node-1a0a:~$ kubectl get jobs
NAME COMPLETIONS DURATION AGE
sleepy-1539723240 0/1 61s 61s
student@lfs458-node-1a0a:~$ kubectl get cronjobs.batch
NAME SCHEDULE SUSPEND ACTIVE LAST SCHEDULE AGE
sleepy */2 * * * * False 1 72s 94s
student@lfs458-node-1a0a:~$ kubectl get jobs
NAME COMPLETIONS DURATION AGE
sleepy-1539723240 0/1 75s 75s
student@lfs458-node-1a0a:~$ kubectl get jobs
NAME COMPLETIONS DURATION AGE
sleepy-1539723240 0/1 2m19s 2m19s
sleepy-1539723360 0/1 19s 19s
student@lfs458-node-1a0a:~$ kubectl get cronjobs.batch
NAME SCHEDULE SUSPEND ACTIVE LAST SCHEDULE AGE
sleepy */2 * * * * False 2 31s 2m53s

**7. 最後にCronJob を削除します。**

student@lfs458-node-1a0a:~$ kubectl delete cronjobs.batch sleepy
cronjob.batch "sleepy" deleted