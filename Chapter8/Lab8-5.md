# 課題8.5: StorageClass を使用してボリュームを動的にプロビジョニングする

Kubernetes の StorageClasses は、ストレージ リソースのプロビジョニングと管理のプロセスを簡素化および自動化し、ユーザーにワークロードに適したストレージ タイプを選択する柔軟性を提供し、管理者がポリシーを適用してストレージ インフラストラクチャをより効率的に管理できるようにします。StorageClasses を使用すると、ストレージ リソースの動的なプロビジョニングが可能になります。StorageClasses がない場合、管理者はユーザーが作成した PersistentVolumeClaim (PVC) ごとに PersistentVolumes (PV) を手動で作成する必要があります。StorageClasses を使用すると、このプロセスは自動化されます。ユーザーが PVC を作成し、StorageClasses を指定すると、システムは要件を満たす対応する PV を自動的に作成します。  

**1. まず、クラスターで使用可能なストレージ クラスがあるかどうかを一覧表示して確認します。**
```
student@setX-cp:~$ kubectl get sc

No resources found
```

**2. StorageClass はまだ作成されていません。sc を作成する前に、プロビジョナーをデプロイする必要があります。Kubernetesには内部 NFS プロビジョナーが含まれていません。NFS 用の StorageClass を作成するには、外部プロビジョナーを使用する必要があります。nfs プロビジョナーをデプロイしましょう。**

```
student@cp:˜$ helm repo add nfs-subdir-external-provisioner \
https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/


"nfs-subdir-external-provisioner" has been added to your repositories
```
```
student@cp:˜$ helm install nfs-subdir-external-provisioner \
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
student@cp:˜$ kubectl get sc

NAME         PROVISIONER                                   RECLAIMPOLICY     VOLUMEBINDINGMODE ALLOWVOLUMEEXPANSION AGE
nfs-client   cluster.local/nfs-subdir-external-provisioner Delete            Immediate         true                 12m
```  

**4. 使用可能な PV および PVC があるかどうかを確認するためのリスト。前のラボでのクリーンアップで、それらはすべて削除されているはずです。**
```
student@cp:˜$ kubectl get pv,pvc

No resources found
```

**5. 新しい PVC 用の YAML ファイルを作成します。**
```
student@cp:˜$ cp /home/student/LFS458/SOLUTIONS/s_09/pvc-sc.yaml .
student@cp:˜$ vim pvc-sc.yaml
```

![chap8-15](/uploads/233140d3f0db1f442bba918ba6c7da44/chap8-15.png)

[pcv-sc.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.31/-/blob/main/Chapter8/labfiles/pvc-sc.yaml)

**6. コントロールプレーンノードでPersistentVolume を作成するためのYAML ファイルを作成しましょう。マスタノードのホスト名と先ほど作成したディレクトリを利用します。YAML ファイルの構文確認しか行われないので、間違った名前やディレクトリを指定してもエラーは発生しません。ただし、設定に間違いのあるPersistentVolume を利用しようとするPod は起動に失敗します。また、現時点でaccessModes は実際にはアクセス制御を行わず、Label として利用されることに注意しましょう。**

**コントロールプレーンノードで実施**

```
student@setX-cp:˜$ cp /home/student/LFS458/SOLUTIONS/s_09/PVol.yaml .

student@setX-cp:~$ vim PVol.yaml
```
![chap8-6](/uploads/8cd950f5be50a11755f5105b4e5e62c3/chap8-6.png)

[PVol.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.31/-/blob/main/Chapter8/labfiles/PVol-0.yaml)


**7. PersistentVolume を作成し、作成できたことを確認しましょう。**
```
student@setX-cp:~$ kubectl create -f PVol.yaml

persistentvolume/pvvol-1 created
```
```
student@setX-cp:~$ kubectl get pv

NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   REASON   AGE
pvvol-1   1Gi        RWX            Retain           Available                                   4s
```

以上  

[Next](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.31/-/blob/main/Chapter8/Lab8-3.md)

[Top](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.31)
