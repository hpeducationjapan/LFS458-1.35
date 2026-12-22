# 課題9.4: ResourceQuota を使用して PVC カウントと使用状況を制限する

クラウドベースのストレージの柔軟性には、ユーザー間での消費を制限する必要がある場合が多いです。ResourceQuota オブジェクトを使用して、総消費量と永続ボリュームクレーム数の両方を制限します。  

**1. NFS を使用するために作成したデプロイメント、pv、および pvc を削除することから始めます。すでに削除済みの場合は不要です。**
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

**2. ResourceQuota オブジェクトの yaml ファイルを作成します。ストレージ制限を 10 個のクレームと 500Mi の合計使用量に設定します。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/storage-quota.yaml .

student@setX-cp:~$ vim storage-quota.yaml
```
![chap9-9](./pic/Chap9-9.png)

[storage-quota.yaml](./labfiles/storage-quota-0.yaml)


**3. small という新しい namespace を作成します。新しいクォータを実行する前に namespace 情報を表示します。ダブルダッシュ --namespace の長い名前か、ニックネーム ns がリソースで機能します**
```
student@setX-cp:~$ kubectl create namespace small


namespace/small created
```
```
student@setX-cp:~$ kubectl describe ns small


Name:         small
Labels:       <none>
Annotations:  <none>
Status:       Active

No resource quota.

No LimitRange resource.
```

**4. small namespace で新しい pv と pvc を作成します。（pvはクラスターワイドのリソースです）**
```
student@setX-cp:~$ kubectl create -f PVol.yaml


persistentvolume/pvvol-1 created
```
```
student@setX-cp:~$ kubectl -n small create -f pvc.yaml


persistentvolumeclaim/pvc-one created
```

**5. 新しいリソースクォータを作成して、このオブジェクトをsmall namespace に配置します。**
```
student@setX-cp:~$ kubectl -n small create -f storage-quota.yaml


resourcequota/storagequota created
```

**6. small namespace にクォータがあることを確認します。出力を上記の同じコマンドと比較します。**
```
student@setX-cp:~$ kubectl describe ns small


Name:         small
Labels:       <none>
Annotations:  <none>
Status:       Active

Resource Quotas
 Name:                   storagequota
 Resource                Used   Hard
 --------                ---    ---
 persistentvolumeclaims  1      10
 requests.storage        200Mi  500Mi

No resource limits.

※pvc.yamlでpvcの容量は200MiにしているのでUsed=200Mi
```

**7. nfs-pod.yaml ファイルから namespace 行を削除します。行 11 付近にあります。これにより、コマンドラインで他の namespaceを渡すことができます。**
```
student@setX-cp:~$ vim nfs-pod.yaml
```

**8. コンテナを再度作成します。**
```
student@setX-cp:~$ kubectl -n small create -f nfs-pod.yaml


deployment.apps/nginx-nfs created
```

**9. デプロイメントに実行中のPod があるかどうかを判断します。**
```
student@setX-cp:~$ kubectl -n small get deploy


NAME        READY   UP-TO-DATE   AVAILABLE   AGE
nginx-nfs   1/1     1            1           43s
```
```
student@setX-cp:~$ kubectl -n small describe deploy nginx-nfs

< 省略>
```

**10. Pod が準備できているかどうかを確認します。**
```
student@setX-cp:~$ kubectl -n small get pod


NAME                         READY   STATUS    RESTARTS   AGE
nginx-nfs-2854978848-g3khf   1/1     Running   0          37s  
```

**11. Pod が実行中で、マウントされた NFS ボリュームを使用していることを確認します。namespace を最初に渡すと、Tab は Pod名を自動補完します。**
```
student@setX-cp:~$ kubectl -n small describe pod nginx-nfs-2854978848-g3khf


Name:         nginx-nfs-2854978848-g3khf
Namespace:    small
< 省略>
    Mounts:
      /opt from nfs-vol (rw)
< 省略>
```

**12. namespace のクォータ使用量を表示します。**
```
student@setX-cp:~$ kubectl describe ns small


< 省略>  
Resource Quotas
 Name:                   storagequota
 Resource                Used   Hard
 --------                ---    ---
 persistentvolumeclaims  1      10
 requests.storage        200Mi  500Mi

No resource limits.
```

**13. ホストの /opt/sfw ディレクトリ内に 300M ファイルを作成し、クォータの使用状況をもう一度確認します。NFS では、共有のサイズはデプロイメントに対してカウントされないことに注意してください。**
```
student@setX-cp:~$ sudo dd if=/dev/zero of=/opt/sfw/bigfile bs=1M count=300


300+0 records in  
300+0 records out  
314572800 bytes (315 MB, 300 MiB) copied, 0.196794 s, 1.6 GB/s
```
```
student@setX-cp:~$ kubectl describe ns small  


< 省略>  
Resource Quotas
 Name:                   storagequota
 Resource                Used   Hard
 --------                ---    ---
 persistentvolumeclaims  1      10
 requests.storage        200Mi  500Mi
< 省略>
```
```
student@setX-cp:~$ du -h /opt/


301M     /opt/sfw  
41M      /opt/cni/bin  
41M      /opt/cni  
341M     /opt/
```

**14. デプロイメントがクォータ以上を要求したときに何が起こるかを説明します。既存のデプロイメントをシャットダウンすることから始めます。**
```
student@setX-cp:~$ kubectl -n small get deploy


NAME        READY   UP-TO-DATE   AVAILABLE   AGE
nginx-nfs   1/1     1            1           11m
```
```
student@setX-cp:~$ kubectl -n small delete deploy nginx-nfs


deployment.apps "nginx-nfs" deleted 
```

**15. Pod がシャットダウンした後、namespace のリソース使用状況をもう一度表示します。Pod がシャットダウンされたときにストレージがクリーンアップされなかったことに注意してください。**
```
student@setX-cp:~$ kubectl describe ns small


< 省略>  
Resource Quotas
 Name:                   storagequota
 Resource                Used   Hard
 --------                ---    ---
 persistentvolumeclaims  1      10
 requests.storage        200Mi  500Mi
```

**16. pvc を削除し、それが使用していた pv を確認します。RECLAIM POLICY と STATUS に注意してください。**
```
student@setX-cp:~$ kubectl -n small get pvc


NAME      STATUS   VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS   AGE
pvc-one   Bound    pvvol-1   1Gi        RWX                           19m
```
```
student@setX-cp:~$ kubectl -n small delete pvc pvc-one


persistentvolumeclaim "pvc-one" deleted
```
```
student@setX-cp:~$ kubectl -n small get pv


NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM           STORAGECLASS   REASON   AGE
pvvol-1   1Gi        RWX            Retain           Released   small/pvc-one                           44m
```

**17. 動的にプロビジョニングされたストレージはStorageClass の ReclaimPolicy を使用します。これは Delete, Retain, またはこれらの一部のタイプでRecycle である可能性があります。手動で作成された永続ボリュームは、作成時に別の設定がない限り、デフォルトで Retain です。デフォルトのストレージポリシーは、データの回復を可能にするためにストレージを保持することです。これを変更するには、まずyaml 出力を表示します。**
```
student@setX-cp:~$ kubectl get pv/pvvol-1 -o yaml
```
![chap8-10](./pic/Chap9-10.png)


**18. 現在、オブジェクトを削除して再作成する必要があります。デリータープラグインの今後の開発が予定されています。ボリュームを再作成し、Retain ポリシーを使用させてから、実行中に変更します。**
```
student@setX-cp:~$ kubectl delete pv/pvvol-1


persistentvolume "pvvol-1" deleted
```
```
student@setX-cp:~$ grep Retain PVol.yaml


persistentVolumeReclaimPolicy: Retain
```
```
student@setX-cp:~$ kubectl create -f PVol.yaml


persistentvolume "pvvol-1" created
```

**19. kubectl patch を使用して、保持ポリシーを Delete に変更します。前の yaml 出力は正しい構文を得るのに役立ちます。**
```
student@setX-cp:~$ kubectl patch pv pvvol-1 -p '{"spec":{"persistentVolumeReclaimPolicy":"Delete"}}'


persistentvolume/pvvol-1 patched
```
```
student@setX-cp:~$ kubectl get pv/pvvol-1


NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   REASON   AGE
pvvol-1   1Gi        RWX            Delete           Available                                   2m
```

**20. 現在のクォータ設定を表示します。**
```
student@setX-cp:~$ kubectl describe ns small


....  
 requests.storage        0     500Mi
```

**21. pvc を再度作成します。Pod が実行されていない場合でも、リソースの使用状況に注意してください。**
```
student@setX-cp:~$ kubectl -n small create -f pvc.yaml


persistentvolumeclaim/pvc-one created
```
```
student@setX-cp:~$ kubectl describe ns small


....  
 requests.storage        200Mi  500Mi
```

**22. namespace から既存のクォータを削除します。**
```
student@setX-cp:~$ kubectl -n small get resourcequota

NAME           REQUEST                                                       LIMIT   AGE
storagequota   persistentvolumeclaims: 1/10, requests.storage: 200Mi/500Mi           6m4s
```
```
student@setX-cp:~$ kubectl -n small delete resourcequota storagequota


resourcequota "storagequota" deleted
```

**23. storagequota.yaml ファイルを編集し、容量を 100Mi に低下させます。**
```
student@setX-cp:~$ vim storage-quota.yaml
```
![chap9-11](./pic/Chap9-11.png)

[storage-quota.yaml](./labfiles/storage-quota-1.yaml)


**24. 新新しいストレージクォータを作成して確認します。ハード制限が既に超過されていることに注意してください。**
```
student@setX-cp:~$ kubectl -n small create -f storage-quota.yaml


resourcequota/storagequota created
```
```
student@setX-cp:~$ kubectl describe ns small


....
 persistentvolumeclaims  1      10
 requests.storage        200Mi  100Mi

No resource limits. 
```

**25. デプロイメントを再度作成します。その後デプロイメントを表示します。エラーは表示されていないことに注意してください。**
```
student@setX-cp:~$ kubectl -n small create -f nfs-pod.yaml


deployment.apps/nginx-nfs created
```
```
student@setX-cp:~$ kubectl -n small describe deploy/nginx-nfs


Name:                   nginx-nfs
Namespace:              small
< 省略>  
```

**26. Pod を確認して、実際に実行されているかどうかを確認します。**
```
student@setX-cp:~$ kubectl -n small get po


NAME                         READY   STATUS    RESTARTS   AGE
nginx-nfs-2854978848-vb6bh   1/1     Running   0          58s  
```

**27. クォータが設定されているように見えるにもかかわらず、より多くの Pod を展開できたため、ストレージの再利用が行われるかどうかをテストします。デプロイメントと永続ボリュームクレームを削除します。**
```
student@setX-cp:~$ kubectl -n small delete deploy nginx-nfs


deployment.apps "nginx-nfs" deleted
```
```
student@setX-cp:~$ kubectl -n small delete pvc/pvc-one


persistentvolumeclaim "pvc-one" deleted
```

**28. 永続ボリューム（Persistent Volume）が存在するか確認してください。削除が試みられたものの、失敗したことが確認できるはずです。詳細を確認すると、NFS用のボリューム削除プラグインが存在しないことがエラーの原因であるとわかります。他のストレージプロトコルには、こうしたプラグインが用意されています。**
```
student@setX-cp:~$ kubectl -n small get pv


NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM           STORAGECLASS   REASON   AGE
pvvol-1   1Gi        RWX            Delete           Failed   small/pvc-one                           20m
```

**29. pvを手動で削除します。デプロイメント、pvc、および pv がすべて削除されていることを確認してください。**
```
student@setX-cp:~$ kubectl delete pv/pvvol-1


persistentvolume "pvvol-1" deleted
```

**30. 永続ボリューム YAML ファイルを編集し、persistentVolumeReclaimPolicy: を Recycle に変更します。**
```
student@setX-cp:~$ vim PVol.yaml
```
![chap9-12](./pic/Chap9-12.png)

[PVol.yaml](./labfiles/PVol-1.yaml)

**[Recycle リクレームポリシー]**  <br>
「Recycle」リクレイムポリシーが非推奨となっていることは認識しています。代わりに、動的プロビジョニング（dynamic provisioning）を利用することが推奨されます。本ポリシーは、既存の環境で見かけることがあるため、学習目的でこの演習に含めています。  <br>


**31. LimitRange を namespace に追加し、永続ボリュームと永続ボリュームクレームを再度作成しようとします。前に使用したLimitRange を使用できます。**
```
student@setX-cp:~$ kubectl -n small create -f low-resource-range.yaml


limitrange/low-resource-range created
```

**32. namespace の設定を表示します。クォータとリソース制限の両方が表示される必要があります。**
```
student@setX-cp:~$ kubectl describe ns small


< 省略>  
Resource Limits
 Type       Resource  Min  Max  Default Request  Default Limit  ...
 ----       --------  ---  ---  ---------------  -------------  ...
 Container  cpu       -    -    500m             1              -
 Container  memory    -    -    100Mi            500Mi          -
```

**33. 永続ボリュームを再度作成します。リソースを表示します。Reclaim Policy は Recycle であることに注意してください。**
```
student@setX-cp:~$ kubectl -n small create -f PVol.yaml


※Warningが出ますが作成されます。
Warning: spec.persistentVolumeReclaimPolicy: The Recycle reclaim policy is deprecated. Instead, the recommended approach is to use dynamic provisioning.
persistentvolume/pvvol-1 created
```
```
student@setX-cp:~$ kubectl get pv


NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      ...
pvvol-1   1Gi        RWX            Recycle          Available   ...
```

**34. PersistentVolumeClaim を再度作成しようとします。リクエストが拒否されます。これは、定義された storage quota を超えているためです。これは、指定されたstorage request に基づいて適用されます。**
```
student@setX-cp:~$ kubectl -n small create -f pvc.yaml


Error from server (Forbidden): error when creating "pvc.yaml": persistentvolumeclaims "pvc-one" is forbidden: exceeded quota: storagequota, requested: requests.storage=200Mi, used: requests.storage=0, limited: requests.storage=100Mi
```

**35. resourcequota を編集して、requests.storage を 500Mi に増やします。**
```
student@setX-cp:~$ kubectl -n small edit resourcequota
```
![chap9-13](./pic/Chap9-13.png)


**36. pvc を再度作成します。今回は機能する必要があります。次にdeployment を再度作成します。**
```
student@setX-cp:~$ kubectl -n small create -f pvc.yaml


persistentvolumeclaim/pvc-one created
```
```
student@setX-cp:~$ kubectl -n small create -f nfs-pod.yaml


deployment.apps/nginx-nfs created
```

**37. namespace の設定を表示します。**
```
student@setX-cp:~$ kubectl describe ns small


< 省略>
```

**38. deployment を削除します。pv と pvc のステータスを表示します。**
```
student@setX-cp:~$ kubectl -n small delete deploy nginx-nfs


deployment.apps "nginx-nfs" deleted
```
```
student@setX-cp:~$ kubectl -n small get pvc


NAME      STATUS   VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS   AGE
pvc-one   Bound    pvvol-1   1Gi        RWX                           7m
```
```
student@setX-cp:~$ kubectl -n small get pv


NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM           ...          
pvvol-1   1Gi        RWX            Recycle          Bound    small/pvc-one   ...
```

**39. pvc を削除し、pv のステータスを確認します。Available として表示する必要があります。**
```
student@setX-cp:~$ kubectl -n small delete pvc pvc-one


persistentvolumeclaim "pvc-one" deleted
```
```
student@setX-cp:~$ kubectl -n small get pv


NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORA...
pvvol-1   1Gi        RWX            Recycle          Available                ...
```

**40. pv とこのラボの際に作成されたその他のリソースをすべて削除します。**
```
student@setX-cp:~$ kubectl delete pv pvvol-1


persistentvolume "pvvol-1" deleted
```
  

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter09/Lab9-5.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
