 課題8.2: Horizontal Pod Autoscaler (HPA)

<br>


**1. この演習では、Kubernetes がリアルタイムのリソース使用量に基づいてアプリケーションを自動スケーリングする方法を探索します。Horizontal Pod Autoscaler（HPA）は Pod のレプリカ数を調整して、ターゲットの CPU 利用率を維持します。前のラボですでに metrics-server をインストール済みです。これは HPA がパフォーマンスメトリクスを収集するために必要です。**  <br>

<br>

**2. 測定可能なCPUリソースを消費する軽量のWebアプリケーションをデプロイします。イメージ registry.k8s.io/hpa-exampleは、各リクエストで CPU 作業を実行する小さな HTTP サーバーです。resources.requests と resources.limits を明示的に設定することで、HPA が監視するCPU 境界を定義します。10m（10 ミリコア）の制限により、小さな負荷でも注目すべきスケーリングイベントがトリガーされます。**
```
student@setX-cp:~$ cp /home/student/LFS458-JP/SOLUTIONS/s_08/hpa-deploy.yaml .

student@setX-cp:~$ vim hpa-deploy.yaml
```
![Chap8-2](./Chap8-2.png)



**3.  Deploymentを作成します。**
```
student@setX-cp:~$ kubectl create-f hpa-deploy.yaml

deployment.apps/hpa-app created
service/hpa-app created
```  

**4. デプロイメントが期待どおりに実行されていることを確認します。kubectl get コマンドは Deployment、ReplicaSet、Pods、およびService を表示します。各 Pod は、ワーカーノードの 1 つで Running である必要があり、スケジューリングとネットワークが成功したことを示しています。**
```
student@setX-cp:~$ kubectl get deploy,rs,pods,svc-o wide


NAME                    READY UP-TO-DATE AVAILABLE AGE  CONTAINERS IMAGES SELECTOR               
deployment.apps/hpa-app 2/2   2          2         2m6s web        registry.k8s.io/hpa-example app=hpa-app

NAME                               DESIRED CURRENT READY AGE  CONTAINERS IMAGES                      SELECTOR
replicaset.apps/hpa-app-844785cc56 2       2       2     2m6s web        registry.k8s.io/hpa-example app=hpa-app,pod-template-hash=844785cc56

NAME                         READY STATUS  RESTARTS AGE  IP           NODE        NOMINATED NODE   READINESS GATES
pod/hpa-app-844785cc56-djrtq 1/1   Running 0        2m6s 192.168.0.1  set0-cp     <none>    <none>
pod/hpa-app-844785cc56-zbklc 1/1   Running 0        2m6s 192.168.1.68 set0-worker <none>    <none>

NAME               TYPE      CLUSTER-IP    EXTERNAL-IP PORT(S) AGE  SELECTOR
service/hpa-app    ClusterIP 10.107.208.86 <none>      80/TCP  2m6s app=hpa-app
service/kubernetes ClusterIP 10.96.0.1     <none>      443/TCP 20m  <none>
```

**5. ワーカノードから共有ディレクトリをマウントできることを確認します。**

**ワーカーノードで実施**
```
student@setX-worker:~$ sudo apt-get -y install nfs-common

< 省略>
```
```
student@setX-worker:~$ showmount -e k8scp

Export list for k8scp:  
/opt/sfw *
```
```
student@setX-worker:~$ sudo mount k8scp:/opt/sfw /mnt
student@setX-worker:~$ ls -l /mnt

total 4  
-rw-r--r-- 1 root root 9 Sep 28 17:55 hello.txt 
``` 

**6. コントロールプレーンノードでPersistentVolume を作成するためのYAML ファイルを作成しましょう。マスタノードのホスト名と先ほど作成したディレクトリを利用します。YAML ファイルの構文確認しか行われないので、間違った名前やディレクトリを指定してもエラーは発生しません。ただし、設定に間違いのあるPersistentVolume を利用しようとするPod は起動に失敗します。また、現時点でaccessModes は実際にはアクセス制御を行わず、Label として利用されることに注意しましょう。**

**コントロールプレーンノードで実施**

```
student@setX-cp:˜$ cp /home/student/LFS458/SOLUTIONS/s_09/PVol.yaml .

student@setX-cp:~$ vim PVol.yaml
```
![chap8-6](/uploads/8cd950f5be50a11755f5105b4e5e62c3/chap8-6.png)

[PVol.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/labfiles/PVol-0.yaml)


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

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/Lab8-3.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35)
