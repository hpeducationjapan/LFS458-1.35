# 課題8.5: StorageClass を使用してボリュームを動的にプロビジョニングする

**この演習にはhelmが必要です**
  
Kubernetes の StorageClasses は、ストレージ リソースのプロビジョニングと管理のプロセスを簡素化および自動化し、ユーザーにワークロードに適したストレージ タイプを選択する柔軟性を提供し、管理者がポリシーを適用してストレージ インフラストラクチャをより効率的に管理できるようにします。StorageClasses を使用すると、ストレージ リソースの動的なプロビジョニングが可能になります。StorageClasses がない場合、管理者はユーザーが作成した PersistentVolumeClaim (PVC) ごとに PersistentVolumes (PV) を手動で作成する必要があります。StorageClasses を使用すると、このプロセスは自動化されます。ユーザーが PVC を作成し、StorageClasses を指定すると、システムは要件を満たす対応する PV を自動的に作成します。  

**1. まず、クラスターで使用可能なストレージ クラスがあるかどうかを一覧表示して確認します。**
```
student@setX-cp:~$ kubectl get sc

No resources found
```

**2. StorageClass はまだ作成されていません。sc を作成する前に、プロビジョナーをデプロイする必要があります。Kubernetesには内部 NFS プロビジョナーが含まれていません。NFS 用の StorageClass を作成するには、外部プロビジョナーを使用する必要があります。nfs プロビジョナーをデプロイしましょう。**

```
student@setX-cp:˜$ helm repo add nfs-subdir-external-provisioner \
https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/


"nfs-subdir-external-provisioner" has been added to your repositories
```
```
student@setX-cp:˜$ helm install nfs-subdir-external-provisioner \
nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
--set nfs.server=k8scp \
--set nfs.path=/opt/sfw/


NAME: nfs-subdir-external-provisioner
LAST DEPLOYED: Mon Jan 8 12:11:39 2024
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

**3. インストールにより、StorageClass も作成されました。**
```
student@setX-cp:˜$ kubectl get sc

NAME         PROVISIONER                                   RECLAIMPOLICY     VOLUMEBINDINGMODE ALLOWVOLUMEEXPANSION AGE
nfs-client   cluster.local/nfs-subdir-external-provisioner Delete            Immediate         true                 12m
```  

**4. 使用可能な PV および PVC があるかどうかを確認するためのリスト。前のラボでのクリーンアップで、それらはすべて削除されているはずです。**
```
student@setX-cp:˜$ kubectl get pv,pvc

No resources found
```

**5. 新しい PVC 用の YAML ファイルを作成します。**
```
student@setX-cp:˜$ cp /home/student/LFS458/SOLUTIONS/s_09/pvc-sc.yaml .
student@setX-cp:˜$ vim pvc-sc.yaml
```

![chap8-15](/uploads/233140d3f0db1f442bba918ba6c7da44/chap8-15.png)

[pcv-sc.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter08/labfiles/pvc-sc.yaml)

**6. 新しい PVC が作成されると、動的ボリュームがプロビジョニングされることを作成して確認します。**
```
student@setX-cp:˜$ kubectl create -f pvc-sc.yaml

persistentvolumeclaim/pvc-one created
```
```
student@setX-cp:˜$ kubectl get pv,pvc


NAME                                                      CAPACITY ACCESS MODES  RECLAIM POLICY STATUS CLAIM           STORAGECLASS REASON AGE
persistentvolume/pvc-71149612-33f1-4b18-916d-c67f79aca797 200Mi    RWX           Delete         Bound  default/pvc-one nfs-client    
       28s

NAME                          STATUS VOLUME                                   CAPACITYACCESS MODES STORAGECLASS AGE
persistentvolumeclaim/pvc-one Bound  pvc-71149612-33f1-4b18-916d-c67f79aca797 200Mi          RWX   nfs-client   28s
```

**7. PVC を使用するための新しいポッドを作成します。**
```
student@setX-cp:˜$ cp /home/student/LFS458/SOLUTIONS/s_09/pod-sc.yaml .

student@setX-cp:˜$ vim pod-sc.yaml
```

![chap8-16](/uploads/2fdf87235694a3b37e0b3476e541114d/chap8-16.png)

[pod-sc.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter08/labfiles/pod-sc.yaml)


**8. ファイルを使用してポッドを作成します。**
```
student@setX-cp:˜$ kubectl create -f pod-sc.yaml

pod/web-server created
```

**9. 新しいファイルを作成し、ポッド内にコピーします。**
```
student@setX-cp:˜$ echo "Welcome to the demo of storage class" > index.html

student@setX-cp:˜$ kubectl cp index.html web-server:/usr/share/nginx/html
```

**10. ファイルはnginxサーバーのデフォルトの場所にコピーされました。コンテナの一時的な読み取り/書き込みレイヤーの代わりに、PVを使用しているため、ファイルはNFSサーバーに保存されます。**
```
student@setX-cp:˜$ ls -l /opt/sfw/default-pvc-one-pvc-<Hit the Tab key>

-rw-rw-r-- 1 student student 37 Jan 8 13:08 index.html
```

**11. ポッド、ボリューム要求を削除してクリーンアップします。**
```
student@setX-cp:˜$ kubectl delete pod/web-server pvc/pvc-one

pod "web-server" deleted
persistentvolumeclaim "pvc-one" deleted
```


以上  


[Top](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35)
