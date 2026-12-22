# 課題7.5: DaemonSet を使用したロールアウトおよびロールバック

マイクロサービスの利点の一つは、クライアントからのリクエストに応答し続けながら、コンテナを置き換えたりアップグレードしたりできることです。ここでは、先行するコンテナが削除された際に新しいコンテナへアップグレードを行う「OnDelete」設定を使用します。  <br>

<br>


**nginx バージョン**

nginx ソフトウェアは Kubernetes から区別されたタイムラインで更新されます。ラボに古いバージョンが表示されている場合は、現在のデフォルトを使用してから、新しいバージョンを使用してください。バージョンはこのコマンドで確認できます：sudo docker image ls nginx  <br>
<br>
<br>

**1. 前のセクションで作成した DaemonSet の現在の updateStrategy 設定を表示することから始めます。**
```
student@setX-cp:~$ kubectl get ds ds-one -o yaml | grep -A 4 Strategy

  updateStrategy:
    rollingUpdate:
    maxSurge: 0
    maxUnavailable: 1
  type: RollingUpdate
```

**2. オブジェクトを編集してOnDelete更新戦略を使用させます。これにより、Pod の一部を手動で終了できるようになり、再作成時に更新されたイメージで実行されます。**
```
student@setX-cp:~$ kubectl edit ds ds-one

....
  updateStrategy:
    rollingUpdate:
      maxUnavailable: 1
    type: OnDelete       #<-- この行を編集
status:
....
```

**3. DaemonSetを新しいバージョンの nginx サーバーを使用するように更新します。今回は edit の代わりに set コマンドを使用します。バージョンを1.26.1-alpineに設定します。**
```
student@setX-cp:~$ kubectl set image ds ds-one nginx=nginx:1.26.1-alpine

daemonset.apps/ds-one image updated
```

**4.  前のセクションで確認した Image: パラメータが Pod に対して変更されていないことを確認します。**
```
student@setX-cp:~$ kubectl describe pod ds-one-b1dcv |grep Image:

Image: nginx:1.22.1
```

**5. Pod を削除します。置き換え Pod が実行されるのを待機してからバージョンを確認します。**
```
student@setX-cp:~$ kubectl delete pod ds-one-b1dcv

pod "ds-one-b1dcv" deleted
```
```
student@setX-cp:~$ kubectl get pod

NAME           READY   STATUS    RESTARTS   AGE
ds-one-xc86w   1/1     Running   0          19s  
ds-one-z31r4   1/1     Running   0          4m8s  
```
```
student@setX-cp:~$ kubectl describe pod ds-one-xc86w |grep Image:

Image: nginx:1.26.1-alpine
```

**6.  古い Pod 上で実行されているイメージを表示します。まだバージョン1.22.1 を表示するはずです。**
```
student@setX-cp:~$ kubectl describe pod ds-one-z31r4 |grep Image:

Image: nginx:1.22.1
```

**7. DaemonSet の変更履歴を表示します。2つのリビジョンがリストされているのが表示されるはずです。change-cause annotationを追加しなかったため、オブジェクトが更新された理由が表示されませんでした。**
```
student@setX-cp:~$ kubectl rollout history ds ds-one

daemonset.apps/ds-one
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

**8.  DaemonSet の異なるバージョンの設定を表示します。Image: 行が 2 つの出力間の唯一の違いであるはずです。**
```
student@setX-cp:~$ kubectl rollout history ds ds-one --revision=1


daemonset.apps/ds-one with revision #1
Pod Template:
  Labels:       system=DaemonSetOne
  Containers:
   nginx:
    Image:      nginx:1.22.1
    Port:       80/TCP
    Host Port:  0/TCP
    Environment:        <none>
    Mounts:     <none>
  Volumes:      <none>
```
```
student@setX-cp:~$ kubectl rollout history ds ds-one --revision=2


....
Image: nginx:1.26.1-alpine
.....
```

**9. kubectl rollout undo を使用して、DaemonSet を以前のバージョンに戻します。まだ OnDelete 戦略を使用しているため、Pod に変更はないはずです。**
```
student@setX-cp:~$ kubectl rollout undo ds ds-one --to-revision=1


daemonset.apps/ds-one rolled back 
```
```
student@setX-cp:~$ kubectl describe pod ds-one-xc86w |grep Image:


Image: nginx:1.26.1-alpine 
```

**10. Pod を削除して、置き換えの生成を待機してからイメージバージョンを確認します。**
```
student@setX-cp:~$ kubectl delete pod ds-one-xc86w


pod "ds-one-xc86w" deleted
```
```
student@setX-cp:~$ kubectl get pod


NAME           READY   STATUS      RESTARTS   AGE
ds-one-qc72k   1/1     Running     0          10s  
ds-one-xc86w   0/1     Terminating 0          12m  
ds-one-z31r4   1/1     Running     0          28m  
```
```
student@setX-cp:~$ kubectl describe pod ds-one-qc72k |grep Image:


Image: nginx:1.22.1
```

**11.  DaemonSet の詳細を表示します。イメージは出力には v1.22.1 である必要があります。**
```
student@setX-cp:~$ kubectl describe ds |grep Image:


Image: nginx:1.22.1
```

**12. DaemonSet の現在の設定を YAML 出力で表示します。updateStrategy:とtype:を探します**
```
student@setX-cp:~$ kubectl get ds ds-one -o yaml


apiVersion: apps/v1
kind: DaemonSet
.....
      terminationGracePeriodSeconds: 30
  updateStrategy:
    type: OnDelete
status:
  currentNumberScheduled: 2
.....
```

**13. 新しい DaemonSet を作成し、今回は更新ポリシーを RollingUpdate に設定します。新しい設定ファイルを生成することから始めます。**
```
student@setX-cp:~$ kubectl get ds ds-one -o yaml > ds2.yaml
```
(テキストでは  --export  をつけていてこのバージョンではエラーになります。)　　

**14. ファイルを編集します。名前を変更して、更新戦略をデフォルトのRollingUpdateに戻します。**
```
student@setX-cp:~$ vim ds2.yaml


....  
name: ds-two  
....  
  type: RollingUpdate 
```

[ds2.yaml](./labfiles/ds2.yaml)


**15. 新しい DaemonSet を作成し、新しい Pod の nginx バージョンを確認します。**
```
student@setX-cp:~$ kubectl create -f ds2.yaml


daemonset.apps/ds-two created
```
```
student@setX-cp:~$ kubectl get pod


NAME           READY   STATUS    RESTARTS   AGE
ds-one-qc72k   1/1     Running   0          28m  
ds-one-z31r4   1/1     Running   0          57m  
ds-two-10khc   1/1     Running   0          5m  
ds-two-kzp9g   1/1     Running   0          5m  
```
```
student@setX-cp:~$ kubectl describe pod ds-two-10khc |grep Image:


Image: nginx:1.22.1 
```

**16. 設定ファイルを編集して、イメージを 1.26-alpine などの新しいバージョンに設定します。**
```
student@setX-cp:~$ kubectl edit ds ds-two


....  
  - image: nginx:1.26.1-alpine  
.....
``` 

**17. DaemonSets の経過時間 (AGE) を表示します。入力にかかった時間にもよりますが、約 10 分経過しているはずです。**
```
student@setX-cp:~$ kubectl get ds ds-two


NAME     DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
ds-two   2         2         2       2            2           <none>          10m
```

**18. 次に Pod の経過時間 (AGE) を表示します。2 つはDaemonSetよりも大幅に経過時間が短いはずです。また、ローリング更新の性質上、一方のPodがもう一方より数秒遅れて終了・再作成されるため、両者の時間差が数秒生じます。**
```
student@setX-cp:~$ kubectl get pod


NAME           READY   STATUS    RESTARTS   AGE
ds-one-qc72k   1/1     Running   0          36m  
ds-one-z31r4   1/1     Running   0          1h  
ds-two-2p8vz   1/1     Running   0          34s  
ds-two-8lx7k   1/1     Running   0          32s  
```

**19.  Pod がソフトウェアの新しいバージョンを使用していることを確認します。**
```
student@setX-cp:~$ kubectl describe pod ds-two-8lx7k |grep Image:


Image: nginx:1.26.1-alpine
```

**20. DaemonSets のロールアウトステータスと履歴を表示します。**
```
student@setX-cp:~$ kubectl rollout status ds ds-two


daemon set "ds-two" successfully rolled out 
```
```
student@setX-cp:~$ kubectl rollout history ds ds-two 


daemonsets "ds-two"  
REVISION  CHANGE-CAUSE
1         <none>
2         <none>

```

**21. 更新の変更点を確認すると、先に確認した履歴と同じであるはずです。今回は更新の実行にPod の削除を必要としませんでした。**
```
student@setX-cp:~$ kubectl rollout history ds ds-two --revision=2


...  
Image: nginx:1.26.1-alpine 
```

**22.  DaemonSets を削除してシステムをクリーンアップします。**
```
student@setX-cp:~$ kubectl delete ds ds-one ds-two


daemonset.apps "ds-one" deleted  
daemonset.apps "ds-two" deleted
```


以上  

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)

