# 課題9.3: Persistent Volume Claim (PVC) の作成

新しいPVを利用する前に、Persistent Volume Claim (PVC) を作成する必要があります。  

**1. 現在存在するかどうかを判断することから始めます。**
```
student@setX-cp:~$ kubectl get pvc

No resources found in default namespace.
```

**2. 新しい pvc の YAML ファイルを作成します。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/pvc.yaml .

student@setX-cp:~$ vim pvc.yaml
```
![chap9-7](./Chap9-7.png)

[pvc.yaml](./labfiles/pvc.yaml)


**3. 新しい pvc を作成し、バウンドされていることを確認します。サイズは1Giですが、200Mi が提案されました。そのサイズ以上のボリュームのみを使用できます。**
```
student@setX-cp:~$ kubectl create -f pvc.yaml

persistentvolumeclaim/pvc-one created
```
```
student@setX-cp:~$ kubectl get pvc

NAME      STATUS   VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS   AGE
pvc-one   Bound    pvvol-1   1Gi        RWX                           4s
```

**4. pv のステータスをもう一度確認して、使用中かどうかを判断します。ステータスはBoundを表示する必要があります。**
```
student@setX-cp:~$ kubectl get pv

NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS   REASON   AGE
pvvol-1   1Gi        RWX            Retain           Bound    default/pvc-one                           5m
```

**5. pvc を使用する新しいデプロイメントを作成します。既存のデプロイメントyamlファイルをコピーして編集します。デプロイメント名を変更してから、コンテナの下にvolumeMounts セクションを追加し、一般的な spec に volumes セクションを追加します。使用される名前は両方の場所で一致する必要があります。どの名前を使用していても問題ありません。claimName は既存のpvc と一致する必要があります。次の例に示すように。volumes 行は containers と dnsPolicy と同じインデントです。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/nfs-pod.yaml .

student@setX-cp:~$ vim nfs-pod.yaml
```
![chap9-8](./Chap9-8.png)

[nfs-pod.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/labfiles/nfs-pod.yaml)


**6. 修正したファイルを利用してPod を作成しましょう。**
```
student@setX-cp:~$ kubectl create -f nfs-pod.yaml

deployment.apps/nginx-nfs created
```

**7. Pod の詳細を確認しましょう。DaemonSet のPod も起動しているかもしれません。**
```
student@setX-cp:~$ kubectl get pods

NAME                         READY   STATUS    RESTARTS   AGE
nginx-nfs-1054709768-s8g28   1/1     Running   0          3m
```
```
student@setX-cp:~$ kubectl describe pod nginx-nfs-1054709768-s8g28

Name:         nginx-nfs-1054709768-s8g28n
Namespace:    default
Priority:     0
Node:         worker/10.128.0.5

< 省略>
    Mounts:
      /opt from nfs-vol (rw)
      
< 省略>
Volumes:
  nfs-vol:
    Type:       PersistentVolumeClaim (a reference to a PersistentV...
    ClaimName:  pvc-one
    ReadOnly:   false
< 省略>
```

**8. PVC の状態を一覧表示してみましょう。STATUS がBound になっているはずです。**
```
student@setX-cp:~$ kubectl get pvc

NAME      STATUS   VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS   AGE
pvc-one   Bound    pvvol-1   1Gi        RWX                           2m
```

**9. 作成したDeployment と、PV とPVC を削除しましょう。**
```
student@setX-cp:~$ kubectl delete deploy nginx-nfs

deployment.apps "nginx-nfs" deleted
```
```
student@setX-cp:~$ kubectl delete pvc pvc-one

persistentvolumeclaim "pvc-one" deleted
```
```
student@setX-cp:~$ kubectl delete pv pvvol-1

persistentvolume "pvvol-1" deleted
```

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/Lab8-4.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35)
