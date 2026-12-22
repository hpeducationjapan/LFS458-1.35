# 課題7.3: Deployment を使用したロールアウトおよびロールバック

マイクロサービスの利点の1つは、クライアントリクエストへの応答を継続しながらコンテナを置き換えて更新できることです。先行者が削除されたときにコンテナをアップグレードする recreate 設定を使用し、次に RollingUpdate 機能を使用します。これはローリング更新をすぐに開始します。 <br> 
<br>


**nginx バージョン**

nginx ソフトウェアは Kubernetes から区別されたタイムラインで更新されます。ラボに古いバージョンが表示されている場合は、現在のデフォルトを使用してから、新しいバージョンを使用してください。バージョンはレジストリのリポジトリで確認できます。  <br>
  
<br>

**1. 前のセクションで作成した Deployment の現在の strategy 設定を表示することから始めます。**
```
student@setX-cp:~$ kubectl get deploy webserver -o yaml | grep -A 4 strategy


  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate

```

**2.   オブジェクトを編集してRecreate更新戦略を使用させます。これにより、Pod の一部を手動で終了できるようになり、再作成時に更新されたイメージで実行されます。**
```
student@setX-cp:~$ kubectl edit deploy webserver


....
strategy:
rollingUpdate: # <-- この行は削除
  maxSurge: 25% # <-- この行は削除
  maxUnavailable: 25% # <-- この行は削除
type: Recreate # <-- この行を編集
....

```

**3.  Deploymentを新しいバージョンの nginx サーバーを使用するように更新します。今回は edit の代わりに set コマンドを使用します。バージョンを1.23.1-alpineに設定します。**
```
student@setX-cp:~$ kubectl set image deploy webserver nginx=nginx:1.23.1-alpine


deployment.apps/webserver image updated
```

**4.  前のセクションで確認した Image: パラメータが Pod に対して変更されていないことを確認します。**
```
student@setX-cp:~$ kubectl get pod

NAME                       READY STATUS  RESTARTS AGE
webserver-6cf9cd5c74-qjph4 1/1   Running 0        35s
webserver-6cf9cd5c74-zc6x9 1/1   Running 0        35s
```
```
student@setX-cp:~$ kubectl describe po webserver-6cf9cd5c74-qjph4 |grep Image:


Image: nginx:1.23.1-alpine
```

**5.  Deployment の 変更履歴を表示します。2 つのリビジョンがリストされているのが表示されるはずです。change-cause annotationを追加しなかったため、オブジェクトが更新された理由が表示されませんでした。**

```
student@setX-cp:~$ kubectl rollout history deploy webserver


deployment.apps/webserver
REVISION CHANGE-CAUSE
1        <none>
2        <none>
```

**6. Deployment の異なるバージョンの設定を表示します。Image: 行が 2 つの出力間の唯一の違いであるはずです。**
```
student@setX-cp:~$ kubectl rollout history deploy webserver --revision=1


deployment.apps/webserver with revision #1
Pod Template:
  Labels: app=webserver
    pod-template-hash=6cbc654ddc
  Containers:
    nginx:
    Image:        nginx:1.22.1
    Port:         <none>
    Host Port:    <none>
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
```
```
student@setX-cp:~$ kubectl rollout history deploy webserver --revision=2


....
    Image: nginx:1.23.1-alpine
.....

```

**7. kubectl rollout undo を使用して、Deployment を以前のバージョンに戻します。**
```
student@setX-cp:~$ kubectl rollout undo deploy webserver


deployment.apps/webserver rolled back
```
```
student@setX-cp:~$ kubectl get pod


NAME                       READY STATUS  RESTARTS AGE
webserver-6cbc654ddc-7wb5q 1/1   Running 0        37s
webserver-6cbc654ddc-svbtj 1/1   Running 0        37s
```
```
student@setX-cp:~$ kubectl describe pod webserver-6cbc654ddc-7wb5q |grep Image:


  Image: nginx:1.22.1

```

**8.  時間があれば「RollingUpdate」戦略を試してみましょう。最初にデプロイメント設定ファイルを開き、更新戦略を「RollingUpdate」に変更します。次に、前と同じようにコンテナイメージを新しいバージョンに更新します（たとえば、nginx:1.26-alpine に設定します）。これらの変更を加えた後、更新を適用して、ロールアウトの実行方法を観察し、新しいバージョンが段階的にデプロイされることを確認します。**

<br>

**9. Deployment を削除してシステムをクリーンナップします。**
```
student@setX-cp:~$  kubectl delete deploy webserver


deployment.apps "webserver" deleted
```

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter07/Lab7-4.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)

