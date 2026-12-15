# 課題7.1: ReplicaSet の操作

**概要**

コンテナの状態を理解して管理することはKubernetes の中心的なタスクです。このラボでは、まずコンテナのグループを管理するために使用されるAPIオブジェクトを調べます。利用可能なオブジェクトはKubernetesが成熟するにつれて変更されているため、使用中のKubernetes のバージョンが利用可能かどうかを決定します。最初のオブジェクトは ReplicaSet で、Deployments にある新しい管理機能は含まれていません。Deployment オペレーターは ReplicaSet オペレーターを管理します。また、DaemonSet と呼ばれる別のオブジェクトと監視ループを操作します。これにより、新しく追加されたノードでコンテナが実行されていることが確認されます。  <br>
次に、コンテナ内のソフトウェアを更新し、改訂履歴を表示して、以前のバージョンにロールバックします。  <br>
<br>
ReplicaSet は Replication Controller の次世代版であり、サポートされているセレクタのみが異なります。もう ReplicaSetを使用する唯一の理由は、コンテナソフトウェアを更新する必要がない場合、または通常のプロセスでは機能しない更新オーケストレーションが必要な場合です。  <br>
<br>

**1. 現在のReplicaSetsを表示します。前のラボの終了時にリソースを削除した場合は、default名前空間には報告されるものがないはずです。**
```
student@setX-cp:~$ kubectl get rs

No resources found in default namespace.
```

**2. 単純なReplicaSetの YAML ファイルを作成します。apiVersion 設定は、使用している Kubernetes のバージョンによって異なります。オブジェクトはapps/v1 apiVersion を使用して安定しています。後で演習の中で新しいバージョンに更新する古いnginx バージョンを使用します。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_07/rs.yaml .

student@setX-cp:~$ vim rs.yaml
```
![chap7-1](./Chap7-1.png)

[rs.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter07/labfiles/rs.yaml)


**3. ReplicaSet を作成します。**
```
student@setX-cp:~$ kubectl create -f rs.yaml

replicaset.apps/rs-one created
```

**4.  新しく作成されたReplicaSetを表示します。**
```
student@setX-cp:~$ kubectl describe rs rs-one

Name:         rs-one
Namespace:    default
Selector:     system=ReplicaOne
Labels:       <none>
Annotations:  <none>
Replicas:     2 current / 2 desired
Pods Status:  0 Running / 2 Waiting / 0 Succeeded / 0 Failed
Pod Template:
  Labels:  system=ReplicaOne
  Containers:
   nginx:
    Image:        nginx:1.22.1
    Port:         80/TCP
    Host Port:    0/TCP
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
Events:
```

**5. ReplicaSetで作成されたPodを表示します。作成したYAMLファイルから2つのPodがあるはずです。削除されるbusyboxの Completed が表示される場合があります。**
```
student@setX-cp:~$ kubectl get pods

NAME           READY   STATUS    RESTARTS   AGE
rs-one-2p9x4   1/1     Running   0          5m4s  
rs-one-3c6pb   1/1     Running   0          5m4s  
```

**6. 次にReplicaSetを削除しますが、制御する Pod は削除しません。**
```
student@setX-cp:~$ kubectl delete rs rs-one --cascade=orphan

replicaset.apps "rs-one" deleted
```

**7. ReplicaSetと Pod を再度表示します。**
```
student@setX-cp:~$ kubectl describe rs rs-one

Error from server (NotFound): replicasets.apps "rs-one" not found
```
```
student@setX-cp:~$ kubectl get pods  

NAME           READY   STATUS    RESTARTS   AGE
rs-one-2p9x4   1/1     Running   0          7m  
rs-one-3c6pb   1/1     Running   0          7m  
```

**8. ReplicaSetを再度作成します。selector フィールドを変更しない限り、新しいReplicaSetは所有権を引き継ぐはずです。Podソフトウェアバージョンはこのように更新することはできません。**
```
student@setX-cp:~$ kubectl create -f rs.yaml

replicaset.apps/rs-one created
```

**9.  ReplicaSetのAgeを表示してから、その中の Pod を表示します**
```
student@setX-cp:~$ kubectl get rs

NAME     DESIRED   CURRENT   READY   AGE
rs-one   2         2         2       46s
```
```
student@setX-cp:~$ kubectl get pods

NAME           READY   STATUS    RESTARTS   AGE
rs-one-2p9x4   1/1     Running   0          8m  
rs-one-3c6pb   1/1     Running   0          8m  
```

**10. 次に Pod をReplicaSetから分離します。Pod のラベルを編集することから始めます。system: パラメータを IsolatedPodに変更します。**
```
student@setX-cp:~$ kubectl edit pod rs-one-3c6pb

....
  labels:
    system: IsolatedPod   #<-- ReplicaOne から IsolatedPod に変更
managedFields:
....
```

**11. RReplicaSet内の Pod の数を表示します。2 つ実行されていると表示されるはずです。**
```
student@setX-cp:~$ kubectl get rs  

NAME     DESIRED   CURRENT   READY   AGE
rs-one   2         2         2       4m
```

**12. systemというラベルキーを持つ Pod を表示します。3 つの Pod があり、そのうち 1 つが他より新しいことに注意してください。ReplicaSetは分離された Pod を置き換えて、2 つのレプリカを保つようにしました。**
```
student@setX-cp:~$ kubectl get pod -L system

NAME           READY   STATUS    RESTARTS   AGE    SYSTEM
rs-one-3c6pb   1/1     Running   0          10m    IsolatedPod  
rs-one-2p9x4   1/1     Running   0          10m    ReplicaOne  
rs-one-dq5xd   1/1     Running   0          30s    ReplicaOne  
```

**13.  ReplicaSetを削除してから、残りの Pod を表示します。**
```
student@setX-cp:~$ kubectl delete rs rs-one

replicaset.apps "rs-one" deleted
```
```
student@setX-cp:~$ kubectl get po 

NAME           READY   STATUS        RESTARTS   AGE
rs-one-3c6pb   1/1     Running       0          14m  
rs-one-dq5xd   0/1     Terminating   0          4m  
```

**14. 上記の例では、Pod は終了を完了していません。少し待ってからもう一度確認してください。ReplicaSetがないはずですが、1つのPod があります。**
```
student@setX-cp:~$ kubectl get rs

No resources found in default namespaces. 
```
```
student@setX-cp:~$ kubectl get pod

NAME           READY   STATUS    RESTARTS   AGE
rs-one-3c6pb   1/1     Running   0          16m  
```

**15. ラベルを使用して Pod を削除します。**
```
student@setX-cp:~$ kubectl delete pod -l system=IsolatedPod

pod "rs-one-3c6pb" deleted
```
  

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter07/Lab7-2.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35)

