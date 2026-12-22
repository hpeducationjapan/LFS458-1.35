# 課題8.2: Horizontal Pod Autoscaler (HPA)

<br>


**1. この演習では、Kubernetes がリアルタイムのリソース使用量に基づいてアプリケーションを自動スケーリングする方法を探索します。Horizontal Pod Autoscaler（HPA）は Pod のレプリカ数を調整して、ターゲットの CPU 利用率を維持します。前のラボですでに metrics-server をインストール済みです。これは HPA がパフォーマンスメトリクスを収集するために必要です。**  <br>

<br>

**2. 測定可能なCPUリソースを消費する軽量のWebアプリケーションをデプロイします。イメージ registry.k8s.io/hpa-exampleは、各リクエストで CPU 作業を実行する小さな HTTP サーバーです。resources.requests と resources.limits を明示的に設定することで、HPA が監視するCPU 境界を定義します。10m（10 ミリコア）の制限により、小さな負荷でも注目すべきスケーリングイベントがトリガーされます。**
```
※ home に戻っておきます。
student@setX-cp:~$ cp /home/student/LFS458-JP/SOLUTIONS/s_08/hpa-deploy.yaml .

student@setX-cp:~$ vim hpa-deploy.yaml
```
![Chap8-2](./pic/Chap8-2.png)

[hpa-deploy.yaml](./labfiles/hpa-deploy.yaml)

**3.  Deploymentを作成します。**
```
student@setX-cp:~$ kubectl create -f hpa-deploy.yaml


deployment.apps/hpa-app created
service/hpa-app created
```  

**4. デプロイメントが期待どおりに実行されていることを確認します。kubectl get コマンドは Deployment、ReplicaSet、Pods、およびService を表示します。各 Pod は、ワーカーノードの 1 つで Running である必要があり、スケジューリングとネットワークが成功したことを示しています。**
```
student@setX-cp:~$ kubectl get deploy,rs,pods,svc -o wide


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

**5.  HPA リソースを作成する前に、--dry-run=client フラグを使用して YAML ファイルを生成できます。これは、実際の変更を行わずにKubernetes が作成することをプレビューするための安全で強力な方法です。生成された YAML はバージョン管理することもカスタマイズすることもできます。**
```
student@setX-cp:~$  kubectl autoscale deployment hpa-app \
--cpu=50% --min=2 --max=10 \
--dry-run=client -o yaml > hpa.yaml
```
```
student@setX-cp:~$ cat hpa.yaml


apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
...
```
ここで、HPA は 50% の CPU 利用率をターゲットにしています。Pods 全体の平均 CPU 使用量がリクエストされた値の50%を超える場合、Kubernetes はレプリカを追加します。使用量が低下すると、徐々にレプリカを削減します。  <br>
<br>

**6. HPA 定義を適用し、クラスタによって追跡されていることを確認します。HPA リストにエントリが即座に表示されますが、TARGETS 列は負荷が検出されるまで 0% のままです。**
```
student@setX-cp:˜$  kubectl apply -f hpa.yaml

student@setX-cp:~$ kubectl get hpa


horizontalpodautoscaler.autoscaling/hpa-app created

NAME    REFERENCE          TARGETS      MINPODS MAXPODS REPLICAS AGE
hpa-app Deployment/hpa-app cpu: 20%/50% 2       10      2        33s

```

この時点で、HPA はアクティブであり、メトリックスサーバーデータを継続的に監視しています。  <br>

**7. 別のターミナルで、siege ツールを使用してデプロイメント hpa-app のサービスへの同時 HTTP トラフィックをシミュレートします。各リクエストはコンテナ内で CPU 作業をトリガーし、CPU 利用率がスパイクします。HPA メトリクスが安定化し、スケーリングをトリガーするために、テストを数分実行します。**
```
student@setX-cp:~$ sudo apt-get update && sudo apt-get install -y siege

student@setX-cp:~$ siege -q -c 5 -t 2m http://10.107.208.86


New configuration template added to /home/student/.siege
Run siege-C to view the current settings in that file
```
リクエストのスパイクにより、平均CPU 使用率が50%を大きく超え、HPAがPodを自動的にスケールアップするように強制します。  <br>

**8. 負荷テストの実行中は、HPA の動作をリアルタイムで監視します。TARGETS 列は CPU 利用率の割合を表示し、レプリカの数が段階的に増加するのが確認されます。**
```
student@setX-cp:~$ watch kubectl get hpa


NAME    REFERENCE          TARGETS  MINPODS MAXPODS REPLICAS AGE
hpa-app Deployment/hpa-app 210%/50% 2       10      6        3m

```
HPA コントローラーは 15 秒ごとにメトリクスをポーリングします。スケーリングは保守的で、スラッシングを避けるため、スケーリングは遅延しているように見えるかもしれません。 <br>

**9. Pods を動的にスケーリングしているのを監視することもできます。新しい Pods は両方のノード間に分散され、スケジューラーがワークロードをバランスしていることを確認します。**
```
student@setX-cp:~$ watch kubectl get pods -o wide


NAME                     READY STATUS  RESTARTS AGE NODE
hpa-app-6d7d9c7c9c-hbw9t 1/1   Running 0        6m  set0-worker
hpa-app-6d7d9c7c9c-8qj9d 1/1   Running 0        2m  set0-cp
hpa-app-6d7d9c7c9c-7k2h4 1/1   Running 0        1m  set0-worker
...

```

**10. 負荷テストを　Ctrl/c で停止すると、平均 CPU 使用量が低下し、HPA はレプリカの数を段階的に削減します。スケーリングダウンは、安定性を確保し、変動を避けるためにより遅くなります。**
```
student@setX-cp:~$ # Press Ctrl+C in siege window

student@setX-cp:~$ watch kubectl get hpa


NAME    REFERENCE          TARGETS      MINPODS MAXPODS REPLICAS AGE
hpa-app Deployment/hpa-app cpu: 20%/50% 2       10      10       7m20s
```
デプロイメントは最終的にアイドルの状態で2つのPodに安定化します。  <br>
<br>

**11. トラブルシューティング時のヒント:**

・HPA が <unknown> メトリクスを表示する場合は、metrics-server が kube-system で健全に実行されていることを確認してください。  
・コンテナが cpu request を定義していることを確認してください。HPA は利用率を計算するために制限ではなくリクエストに依存します。  
・kubectl top pods をチェックしてライブ CPU 使用量を表示します。  
・スケーリング動作は、HPA v2 でカスタムメトリックスと安定化ウィンドウを使用して調整できます。  <br>
<br>

**12. 最後に、クラスタを他のラボのために解放するリソースをクリーンアップします。**
```
student@setX-cp:~$ kubectl delete -f hpa.yaml -f hpa-deploy.yaml


horizontalpodautoscaler.autoscaling "hpa-app" deleted from default namespace
deployment.apps "hpa-app" deleted from default namespace
service "hpa-app" deleted from default namespace
```


以上  

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/Lab8-3.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
