# 課題9.5: StorageClass を使用してボリュームを動的にプロビジョニング

**この演習にはhelmが必要です**
  
StorageClasses は Kubernetes でストレージリソースのプロビジョニングと管理のプロセスを簡素化および自動化し、ユーザーにワークロードに適した適切なストレージタイプを選択する柔軟性を提供し、管理者がポリシーを適用し、ストレージインフラストラクチャをより効果的に管理できます。StorageClasses はストレージリソースの動的プロビジョニングを実現します。StorageClasses がない場合、管理者は各ユーザーによって行われたPersistentVolumeClaim (PVC) に対して PersistentVolumes (PV) を手動で作成する必要があります。StorageClasses を使用すると、このプロセスが自動化されます。ユーザーがPVCを作成し、StorageClasses
を指定すると、システムは要件を満たす対応するPVを自動的に作成します。  <br>


**1. クラスタで利用可能なstorage class があるかどうかを確認するためにリストします。**
```
student@setX-cp:~$ kubectl get sc


No resources found
```

**2. Storage Class が作成されていません。sc を作成する前に、プロビジョナーをデプロイする必要があります。Kubernetes には内部NFS プロビジョナーが含まれていません。NFSのStorageClass を作成するには、外部プロビジョナーを使用する必要があります。nfs プロビジョナーをデプロイしましょう。nfsサーバーのホスト名とディレクトリ設定に注意します。**

```
student@setX-cp:˜$  helm repo add nfs-subdir-external-provisioner \
https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/


"nfs-subdir-external-provisioner" has been added to your repositories
```
```
student@setX-cp:˜$ helm install nfs-subdir-external-provisioner \
nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
--set nfs.server=k8scp \
--set nfs.path=/opt/sfw/


NAME: nfs-subdir-external-provisioner
LAST DEPLOYED: Mon Mar 19 12:11:39 2026
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

**3. インストールにより、StorageClass が作成されました。**
```
student@setX-cp:˜$ kubectl get sc


NAME         PROVISIONER                                   RECLAIMPOLICY     VOLUMEBINDINGMODE ALLOWVOLUMEEXPANSION AGE
nfs-client   cluster.local/nfs-subdir-external-provisioner Delete            Immediate         true                 12m
```  

**4. 利用可能なPVとPVCがあるかどうかを確認するためにリストします。前のラボのクリーンアップですべてを削除する必要があります。**
```
student@setX-cp:˜$ kubectl get pv,pvc


No resources found
```

**5. 新しい pvc の YAML ファイルを作成します。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/pvc-sc.yaml .

student@setX-cp:˜$ vim pvc-sc.yaml
```

![chap9-14](./pic/Chap9-14.png)

[pcv-sc.yaml](./labfiles/pvc-sc.yaml)


**6. 新しい pvc を作成して、動的ボリュームがプロビジョニングされていることを確認します。**
```
student@setX-cp:˜$ kubectl create -f pvc-sc.yaml


persistentvolumeclaim/pvc-one created
```
```
student@setX-cp:˜$ kubectl get pv,pvc


NAME                                                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/pvc-4e4e44b6-e8ae-459a-9827-789d6d344ffd   200Mi      RWX            Delete           Bound    default/pvc-two   nfs-client     <unset>                          5s

NAME                            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/pvc-two   Bound    pvc-4e4e44b6-e8ae-459a-9827-789d6d344ffd   200Mi      RWX            nfs-client     <unset>                 5s
```

**7. pvc を使用する新しい pod を作成します。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/pod-sc.yaml .

student@setX-cp:˜$ vim pod-sc.yaml
```

![chap9-15](./pic/Chap9-15.png)

[pod-sc.yaml](./labfiles/pod-sc.yaml)


**8. ファイルを使用して pod を作成します。**
```
student@setX-cp:˜$ kubectl create -f pod-sc.yaml


pod/web-server created
```

**9. 新しいファイルを作成して、pod にコピーします。**
```
student@setX-cp:˜$ echo "Welcome to the demo of storage class" > index.html

student@setX-cp:˜$ kubectl cp index.html web-server:/usr/share/nginx/html
```

**10. ファイルは nginx サーバーのデフォルトの場所にコピーされました。コンテナの一時的な読み書き可能層ではなく、PVを使用したため、ファイルはNFS サーバーに保存されます。**
```
student@setX-cp:˜$ ls -l /opt/sfw/default-pvc-one-pvc-<Hit the Tab key>


-rw-rw-r-- 1 student student 37 Jan 8 13:08 index.html
```

**11. pod と volume claim を削除してクリーンアップします。**
```
student@setX-cp:˜$ kubectl delete pod/web-server pvc/pvc-one


pod "web-server" deleted
persistentvolumeclaim "pvc-one" deleted
```


以上  


[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
