# 課題6.3: Jobs の操作

ほとんどのAPI オブジェクトは、利用できるように継続するようにデプロイされていますが、特定の回数実行したいJobと呼ばれるものと、定期的に実行したいCronJob と呼ばれるものがあります。  <br>
<br>
<br>


**[Job を作成]**

**1. 3 秒間スリープしてから停止するコンテナを実行するJobを作成します。サンプルをコピーして使います。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_06/job.yaml .

student@setX-cp:~$ vim job.yaml
```
![chap6-1](./Chap6-1.png)

[job.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/labfiles/job-0.yaml)


**2. Job を作成し、確認して詳細を表示します。例では、Job が 3 秒でチェックされ、その後に完了してから再度チェックされています。入力の速度に応じて異なる出力が表示される場合があります。**
```
student@setX-cp:~$ kubectl create -f job.yaml

job.batch/sleepy created
```
```
student@setX-cp:~$ kubectl get job

NAME     STATUS     COMPLETIONS   DURATION   AGE
sleepy   Complete   1/1           10s        24s
```
```
student@setX-cp:~$ kubectl describe jobs.batch sleepy

Name:           sleepy
Namespace:      default
Selector:       controller-uid=24c91245-d0fb-11e8-947a-42010a800002
Labels:         controller-uid=24c91245-d0fb-11e8-947a-42010a800002
job-name=sleepy
Annotations:    <none>
Parallelism:    1
Completions:    1
Start Time:     Thu, 23 Aug 2024 10:47:53 +0000
Completed At:   Thu, 23 Aug 2024 10:48:00 +0000
Duration:       5s
Pods Statuses:  0 Running / 1 Succeeded / 0 Failed

< 省略>
```
```
student@setX-cp:~$ kubectl get job

NAME     STATUS     COMPLETIONS   DURATION   AGE
sleepy   Complete   1/1           10s        64s
```

**3. Job の構成情報を表示します。Job の実行方法に影響を与えるために使用できる3つのパラメータがあります。-o yaml を使用してこれらのパラメータを確認します。backoffLimit、completions、および parallelism を確認できます。これらのパラメータを次に追加します。**
```
student@setX-cp:~$ kubectl get jobs.batch sleepy -o yaml

< 省略>
  uid: c2c3a80d-d0fc-11e8-947a-42010a800002
spec:
  backoffLimit: 6
  completions: 1
  parallelism: 1
  selector:
    matchLabels:
< 省略>
```

**4. Job はCompleted の状態でAGE が増え続けているでしょう。Job を削除します。**
```
student@setX-cp:~$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted from default namespace
```

**5. YAML を編集し、completions: パラメータを追加し、5 に設定します。**
```
student@setX-cp:~$ vim job.yaml
```

![chap6-2](./Chap6-2.png)

[job.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/labfiles/job-1.yaml)


**6. Job を再度作成します。Job を表示するにつれて、COMPLETIONS が 0/5 として開始されることに注意してください。**
```
student@setX-cp:~$ kubectl create -f job.yaml

job.batch/sleepy created
```
```
student@setX-cp:~$ kubectl get jobs.batch

NAME     STATUS    COMPLETIONS   DURATION   AGE
sleepy   Running   1/5           8s         8s
```

**7. 実行中のPod を表示します。ここでも、出力は入力の速度に応じて異なります。**
```
student@setX-cp:~$ kubectl get pods

NAME           READY   STATUS      RESTARTS   AGE
sleepy-z5tnh   0/1     Completed   0          8s  
sleepy-zd692   1/1     Running     0          3s  
< 省略>
```

**8. 最終的には、すべてのジョブが完了しています。確認してからJobを削除します。**
```
student@setX-cp:~$ kubectl get jobs

NAME     STATUS     COMPLETIONS   DURATION   AGE
sleepy   Complete   5/5           40s        57s
```
```
student@setX-cp:~$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted from default namespace
```

**9. YAML を再度編集します。今回はparallelism: パラメータを追加します。2 に設定して、一度に 2 つの Pod がデプロイされるようにします。**
```
student@setX-cp:~$ vim job.yaml
```
![chap6-3](./Chap6-3.png)

[job.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/labfiles/job-2.yaml)


**10. job を再度作成します。すべての 5 つが完了するまで、Pod が一度に2つデプロイされているのが表示されるはずです。**
```
student@setX-cp:~$ kubectl create -f job.yaml

job.batch/sleepy created
```
```
student@setX-cp:~$ kubectl get pods

NAME           READY   STATUS              RESTARTS   AGE
sleepy-8xwpc   1/1     Running             0          5s  
sleepy-xjqnf   1/1     Running             0          5s  
< 省略>
```
```
student@setX-cp:~$ kubectl get jobs

NAME     STATUS     COMPLETIONS   DURATION   AGE
sleepy   Complete   5/5           23s        39s

```

**11. 特定の秒数後に Job を停止するパラメータを追加します。activeDeadlineSeconds: を 15 に設定します。Job とすべてのPod は、15 秒間実行すると終了します。また、スリープ引数を5に増やしてから、自分で期限切れにならないようにします。**
```
student@setX-cp:~$ vim job.yaml
```
![chap6-4](./Chap6-4.png)

[job.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/labfiles/job-3.yaml)


**12. Job を削除して再度作成します。15 秒間実行してから、通常は 3/5 で、それ以上完了することなく経過時間だけが増え続けるはずです。**
```
student@setX-cp:~$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted from default namespace
```
```
student@setX-cp:~$ kubectl create -f job.yaml

job.batch/sleepy created
```
```
student@setX-cp:~$ kubectl get jobs

NAME     STATUS    COMPLETIONS   DURATION   AGE
sleepy   Running   1/5           6s         6s

```
```
student@setX-cp:~$ kubectl get jobs

NAME     STATUS    COMPLETIONS   DURATION   AGE
sleepy   Running   3/5           6s         6s

```

**13. オブジェクト YAML 出力のStatus セクションで message: エントリを表示します。**
```
student@setX-cp:~$ kubectl get job sleepy -o yaml

< 省略>
status:
  conditions:
  - lastProbeTime: 2024-08-23T10:48:00Z
    lastTransitionTime: 2024-08-23T10:48:00Z
    message: Job was active longer than specified deadline
    reason: DeadlineExceeded
    status: "True"
    type: Failed
  failed: 2
  startTime: 2024-08-23T10:48:00Z
  succeeded: 3

```

**14. Job を削除します。**
```
student@setX-cp:~$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted from default namespace
```
<br>
<br>

**[CronJob を作成]**

CronJob はウォッチループを作成します。時刻が true になるとき、あなたの代わりにバッチ Job を作成します。既存の Job ファイルを使用して開始します。  <br>
<br>


**1. tarball から yaml ファイルをコピーします。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_06/cronjob.yaml .

```

**2. ファイルを確認して、以下に示す注釈付きファイルのように見えるようにします。必要に応じて、以下に示す行を編集します。追加した3つのパラメータを削除する必要があります。他の行は、必要に応じてさらに右にインデントする必要があります。<br>
※この手順は不要です。cronjob.yamlをそのまま使って下さい。**
```
student@setX-cp:~$ vim cronjob.yaml
```
![chap6-8](./Chap6-5.png)

[cronjob.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/labfiles/cronjob.yaml)


**3. 新しい CronJob を作成します。Job を表示します。CronJob が実行され、新しいバッチ Job を生成するには 2 分かかります。**
```
student@setX-cp:~$ kubectl create -f cronjob.yaml

cronjob.batch/sleepy created
``` 

```
student@setX-cp:~$ kubectl get cronjobs.batch

NAME     SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   <none>     False     0        <none>          9s
```
```
student@setX-cp:~$ kubectl get jobs.batch

No resources found.
```

**4. 2 分後、Job の実行が開始されるのが表示されるはずです。**
```
student@setX-cp:~$ kubectl get cronjobs.batch

NAME     SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   <none>     False     0        46s             2m1s  
```
```
student@setX-cp:~$ kubectl get jobs.batch

NAME              STATUS     COMPLETIONS   DURATION   AGE
sleepy-29939542   Complete   1/1           7s         55s
```
```
student@setX-cp:~$ kubectl get jobs.batch

NAME              STATUS     COMPLETIONS   DURATION   AGE
sleepy-29939542   Complete   1/1           7s         2m8s
sleepy-29939544   Complete   1/1           8s         8s  
```

**5. Job が 10 秒以上続く場合は終了することを確認します。まず、sleep コマンドを編集して 30 秒実行してから、activeDeadlineSeconds: エントリをコンテナに追加します。**

```
student@setX-cp:~$ vim cronjob.yaml
```

![chap6-7](./Chap6-6.png)

[cronjob.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/labfiles/cron-job-1.yaml)


**6. CronJob を削除して再度作成します。バッチ Job が作成され、タイマーのため期限切れになるまで、数分かかります。実際の表示と異なる場合があります。**
```
student@setX-cp:~$ kubectl delete cronjobs.batch sleepy

cronjob.batch "sleepy" deleted from default namespace
```
```
student@setX-cp:~$ kubectl create -f cronjob.yaml

cronjob.batch/sleepy created
```
```
student@setX-cp:~$ kubectl get jobs

NAME              STATUS   COMPLETIONS   DURATION   AGE
sleepy-29939548   Failed   0/1           38s        38s
```
COMPLETIONS は 0/1 です。  
```
student@setX-cp:~$ kubectl get cronjobs.batch

NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   False     1        72s             94s
```
ACTIVEが1のままであることに注目して下さい。  
```
student@setX-cp:~$ kubectl get jobs

NAME              STATUS   COMPLETIONS   DURATION   AGE
sleepy-29939548   Failed   0/1           105s       105s  
```
```
student@setX-cp:~$ kubectl get jobs

NAME              STATUS    COMPLETIONS   DURATION   AGE
sleepy-29939548   Failed    0/1           2m9s       2m9s
sleepy-29939550   Running   0/1           9s         9s  
```
```
student@setX-cp:~$ kubectl get cronjobs.batch

NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   False     2        31s             2m53s  
```
ACTIVEが2である事に注目して下さい。  

**7. CronJob を削除してクリーンアップします。**
```
student@setX-cp:~$ kubectl delete cronjobs.batch sleepy

cronjob.batch "sleepy" deleted from default namespace
```


以上

[Top](https://github.com/hpeducationjapan/LFS458-1.35)
