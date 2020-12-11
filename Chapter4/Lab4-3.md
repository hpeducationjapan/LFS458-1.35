# 課題4.4: 基本的なノードのメンテナンス2 (Option)

この節では、Pod をノードから退去させ、別のノードに再スケジュールさせます。これは基本的なメンテナンスやOS のローリングアップデート時に利用できます。

**1. Deployment を作成し、Pod をスケールアウトさせます。**
```
student@lfs458-node-1a0a:~$ kubectl create deployment maint --image=nginx
```
deployment.apps/maint created  
```
student@lfs458-node-1a0a:~$ kubectl scale deployment maint --replicas=20
```
deployment.apps/maint scaled  

**2. 2 つ目のノードのターミナルで、現在存在するDocker コンテナの数を取得します。29 個ほど存在するはずです（wc はステータス表示のための行もカウントしてしまうため、実際のコンテナ数より1 つ多いです）。メインシステムでは25 個ほど起動しており、ステータス行の分1 つ多いはずです。あなたの数は異なるかもしれません。**
```
student@lfs458-node-1a0a:~$ sudo docker ps | wc -l
```
26  
```
student@lfs458-worker:~$ sudo docker ps | wc -l
```
30  

**3. 確実にメンテナンスを行うためには、対象のノードからコンテナを移動し、新しいコンテナのデプロイを防止する必要があります。これはノードに対してdrain もしくはcordon コマンドを実行することで実現可能です。現時点でDaemonSet に対してdrainは利用できません。DaemonSet については後の章で詳しく説明します。まずはノードの一覧を取得しましょう。表示されるノード名はこの出力とは異なるはずです。**
```
student@lfs458-node-1a0a:~$ kubectl get nodes
```
NAME STATUS ROLES AGE VERSION  
lfs458-worker Ready <none> 4h v1.17.1  
lfs458-node-1a0a Ready master 4h v1.17.1  

**4. Pod をdrain（排水、流出の意）するように、ワーカノードを更新します。いくつかのリソースはdrain しませんが、後ほど解消する想定内のエラーです。エラーメッセージ内にaborting command とあるので、drain を実行できなかったことがわかります。確認すると、先ほどと同じ数のコンテナが起動中で、スケジューラによる新規Pod の配置を防ぐTaint が新しく追加されているはずです。**
```
student@lfs458-node-1a0a:~$ kubectl drain lfs458-worker
```
node/lfs458-worker cordoned  
error: unable to drain node "lfs458-worker", aborting command...  
There are pending nodes to be drained:  
lfs458-worker  
error: DaemonSet-managed pods (use --ignore-daemonsets to ignore):  
calico-node-vndn7, kube-proxy-rjjls  
```
student@lfs458-node-1a0a:~$ kubectl describe node |grep -i taint  
```
Taints: <none>  
Taints: node.kubernetes.io/unschedulable:NoSchedule  

**5. エラー出力が示している通り、–ignore-daemonsets オプションを利用すると、移動できないコンテナを無視できます。このコマンドを実行すると、出力内容の最後の方に新たなエラーが表示されます。ノード上で起動しているPod とコンテナの数は変わらないはずです。**
```
student@lfs458-node-1a0a:~$ kubectl drain lfs458-worker --ignore-daemonsets
```
node/lfs458-worker already cordoned  
WARNING: ignoring DaemonSet-managed Pods: kube-system/calico-node-dr279, kube-system/kube-proxy-qhc4f  
evicting pod "maint-5bcc549596-b66fr"  
evicting pod "maint-5bcc549596-2h5zg"  
evicting pod "nginx-85ff79dd56-8h72c"  
< 省略>  
pod/maint-5bcc549596-xfbb6 evicted  
pod/maint-5bcc549596-zmpdq evicted  
pod/maint-5bcc549596-p2nnm evicted  
node/lfs458-worker evicted  

**6. 再度コマンドを実行します。今回はノードが既にcordon（立入禁止、隔離の意）されていて、Node がdrain されていることがわかります。daemonset は残るため、すべてのPod が退去済みという訳ではありません。コマンドが2 行になっていることに注意しましょう。バックスラッシュを省いて1 行にしても構いません。**
```
student@lfs458-node-1a0a:~$ kubectl drain lfs458-worker --ignore-daemonsets --delete-local-data
```
node/lfs458-worker already cordoned  
WARNING: ignoring DaemonSet-managed Pods: kube-system/calico-node-dr279, kube-system/kube-proxy-qhc4f  
node/lfs458-worker drained  

**7. ワーカノードを確認すると、Pod とコンテナの数が減ったことがわかるはずです。これらのPod は特別なTaint でのみ退去できるものです。この特別なTaint については、Scheduling の章にて説明します。**
```
student@lfs458-worker:~$ sudo docker ps | wc -l
```
5  

**8. スケジューラがこのノードを再度利用できるように、ノードのTaint を更新します。スケジューラはPod をデプロイする時にのみTaint の確認を行うため、先程退去したPod がワーカノードに戻っていないはずです。確認しましょう。**
```
student@lfs458-node-1a0a:~$ kubectl uncordon lfs458-worker
```
node/lfs458-worker uncordoned  
```
student@lfs458-node-1a0a:~$ kubectl describe node |grep -i taint
```
Taints: <none>  
Taints: <none>  
```
student@lfs458-worker:~$ sudo docker ps | wc -l
```
5  
```
student@lfs458-node-1a0a:~$ sudo docker ps | wc -l
```
61  

**9. 最後にmaint Deployment を削除します。**
```
student@lfs458-node-1a0a:~$ kubectl delete deployment maint
```
deployment.apps "maint" deleted  


以上  