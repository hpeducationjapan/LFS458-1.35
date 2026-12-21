# 課題3.5: クラスタの外からアクセスする 


DNS アドオンまたは環境変数を使用して、クラスタの外からサービスにアクセスできます。環境変数を使用してPodへのアクセスを取得します。  <br>


**1. Pod のリストを取得することから始めます。**
```
student@setX-cp:~$ kubectl get po

NAME                    READY   STATUS    RESTARTS   AGE
nginx-1423793266-13p69  1/1     Running   0          4m10s  
nginx-1423793266-8w2nk  1/1     Running   0          8m2s  
nginx-1423793266-fbt4b  1/1     Running   0          8m2s
```

**2. Pod の 1 つを選択し、exec コマンドを使用して Pod 内で printenv を実行します。以下の例では、上にリストされた最初のPod を使用します。**
```
student@setX-cp:~$ kubectl exec nginx-1423793266-13p69 -- printenv |grep KUBERNETES

KUBERNETES_SERVICE_PORT=443  
KUBERNETES_SERVICE_HOST=10.96.0.1  
KUBERNETES_SERVICE_PORT_HTTPS=443  
KUBERNETES_PORT=tcp://10.96.0.1:443  
< 省略>
```

**3. nginx の既存のサービスを見つけて削除します。**
```
student@setX-cp:~$ kubectl get svc

NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP   4h  
nginx        ClusterIP   10.100.61.122   <none>        80/TCP    17m  
```

**4. サービスを削除します。**
```
student@setX-cp:~$ kubectl delete svc nginx

service "nginx" deleted
```

**5. サービスを再度作成しますが、今回は LoadBalancer タイプを渡します。ステータスを確認して、記載された外部ポートに注意してください。出力には External-IP が pending として表示されます。プロバイダーがロードバランサーで応答しない限り、それは保留中として表示され続けます。**
```
student@setX-cp:~$ kubectl expose deployment nginx --type=LoadBalancer

service/nginx exposed
```
```
student@setX-cp:~$ kubectl get svc

NAME         TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
Kubernetes   ClusterIP      10.96.0.1      <none>        443/TCP        4h  
nginx        LoadBalancer   10.104.249.102 <pending>     80:32753/TCP   6s  
```

**6. ローカルシステムでブラウザを開き、ノードの公開 IP とノードポート32753を使用します。上記の出力で示されています。AWSまたはGCEなどのリモートノード上でラボを実行している場合は、PuTTY またはSSH でアクセスするために使用した公開IP を使用してください。curl を使用して IP アドレスを見つけることができるかもしれません。**
```
student@setX-cp:~$ curl -4 ifconfig.io
54.214.214.156

```

![chap3-7](./pic/Chap3-7.png)

**7. デプロイメントを 0 レプリカにスケールします。次に、web ページを再度テストします。すべての Pod が終了を完了したら、webページへのアクセスに失敗するはずです。**
```
student@setX-cp:~$ kubectl scale deployment nginx --replicas=0

deployment.apps/nginx scaled 
```
```
student@setX-cp:~$ kubectl get po

No resources found in default namespace.
```

**8. デプロイメントを 2 レプリカまでスケールアップします。web ページは再び機能するはずです。**
```
student@setX-cp:~$ kubectl scale deployment nginx --replicas=2

deployment.apps/nginx scaled
```
```
student@setX-cp:~$ kubectl get po

NAME                    READY   STATUS    RESTARTS   AGE
nginx-1423793266-7x181  1/1     Running   0          6s  
nginx-1423793266-s6vcz  1/1     Running   0          6s
```

**9. デプロイメントを削除してシステムリソースを復元します。deploymentを削除しても、エンドポイントやサービスは削除されないことに注意してください。**
```
student@setX-cp:~$ kubectl delete deployments nginx

deployment.apps "nginx" deleted
```
```
student@setX-cp:~$ kubectl delete ep nginx

endpoints "nginx" deleted
```
```
student@setX-cp:~$ kubectl delete svc nginx  

service "nginx" deleted
```
  

以上

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)