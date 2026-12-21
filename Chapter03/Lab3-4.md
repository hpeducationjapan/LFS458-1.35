# 課題3.4: シンプルなアプリケーションをデプロイする 

シンプルなアプリケーション(この場合はnginx ウェブサーバー) をデプロイできるかどうかをテストします。  <br>

**1. 新しいdeploymentを作成します。これは Kubernetes オブジェクトで、コンテナ内にアプリケーションをデプロイします。実行中であることを確認し、目的のコンテナ数が利用可能なコンテナと一致していることを確認します。**
```
student@setX-cp:~$ kubectl create deployment nginx --image=nginx

deployment.apps/nginx created
```
```
student@setX-cp:~$ kubectl get deployments

NAME  READY UP-TO-DATE AVAILABLE AGE
nginx 1/1   1          1         8s
```

**2. デプロイメントの詳細を表示します。オートコンプリートはサブコマンドとリソースでも機能することを忘れないでください。**
```
student@setX-cp:~$ kubectl describe deployment nginx

Name:                  nginx
Namespace:             default
CreationTimestamp:     Mon, 23 Apr 2019 22:38:32 +0000
Labels:                app=nginx
Annotations:           deployment.kubernetes.io/revision: 1
Selector:              app=nginx
Replicas:              1 desired | 1 updated | 1 total | 1 ava....
StrategyType:          RollingUpdate
MinReadySeconds:       0
RollingUpdateStrategy: 25% max unavailable, 25% max surge
< 省略>
```

**3. クラスタが新しいアプリケーションをプルしてデプロイするために取った基本的なステップを表示します。複数行の出力が表示されるはずです。最初の列は各メッセージの年齢を示します。JSONには順序がないため、時刻LAST SEENの時間は時系列で印刷されません。最終的に、古いメッセージは削除されます。**
```
student@setX-cp:~$ kubectl get events

< 省略>
```

**4. また、yaml 形式で出力を表示することもできます。これは、このデプロイメントを再度作成したり、新しいデプロイメントを作成したりするために使用できます。情報を取得しますが、出力をyamlに変更します。中ほどに現在のデプロイメントのステータス情報があることに注意してください。**
```
student@setX-cp:~$ kubectl get deployment nginx -o yaml
```

![chap3-2](./pic/Chap3-2.png)

**5. コマンドを再度実行し、出力をファイルにリダイレクトします。そして、ファイルを編集します。creationTimestamp、resourceVersion、uid の行を削除します。また、status: を含むすべての行をその後削除します。これは、他がすでに削除されている場合、約120 行目あたりのどこかにあるはずです。**
```
student@setX-cp:~$ kubectl get deployment nginx -o yaml > first.yaml
student@setX-cp:~$ vim first.yaml
< 先で説明した行を削除します>
```

**6. 既存のDeployment を削除します。**
```
student@setX-cp:~$ kubectl delete deployment nginx

deployment.apps "nginx" deleted
```

**7. ファイルを使用してもう一度デプロイメントを作成します。**
```
student@setX-cp:~$ kubectl create -f first.yaml

deployment.apps/nginx created
```

**8. 今このイテレーションの yaml 出力を確認して、最初のものと比較します。作成タイムスタンプ、リソースバージョン、削除した一意のID は新しいファイルにあります。これらは作成するすべてのリソースに対して生成されるため、競合や誤った情報を避けるためにyaml ファイルから削除する必要がある場合があります。タイムスタンプの違いもあるかもしれません。status もハードコードされるべきではありません。**  
```
student@setX-cp:~$ kubectl get deployment nginx -o yaml > second.yaml

student@setX-cp:~$ diff first.yaml second.yaml

< 省略>
```

**9. 生の出力を扱ったので、便利なYAMLまたはJSONを生成する2つの他の方法を確認します。--dry-runオプションを使用し、オブジェクトが作成されなかったことを確認します。前のnginxデプロイメントのみが見つかるはずです。出力は削除した一意の情報がありませんが、同じ本質的な値があります。**
```
student@setX-cp:~$ kubectl create deployment two --image=nginx --dry-run=client -o yaml
```
![chap3-4](./pic/Chap3-3.png)

```
student@setX-cp:~$ kubectl get deployment

NAME  READY UP-TO-DATE AVAILABLE AGE
nginx 1/1   1          1         7m
```

**10. 既存のオブジェクトは、使用准備完了のYAML出力で表示できます。既存のnginxデプロイメントを確認してください。**
```
student@setX-cp:~$ kubectl get deployments nginx -o yaml
```
![chap3-4](./pic/Chap3-4.png)

**11. 出力は JSON 出力でも表示できます。**
```
student@setX-cp:~$ kubectl get deployment nginx -o json
```
![chap3-5](./pic/Chap3-5.png)

**12. 新たにデプロイされた nginx コンテナは軽量なウェブサーバーです。デフォルトのウェルカムページを表示するためにserviceを作成する必要があります。ヘルプ出力を確認することから始めます。出力の中ほど、いくつかの例があることに注意してください。**
```
student@setX-cp:~$ kubectl expose -h
```
< 省略>  

**13. ウェブサーバーにアクセスしてみてください。使用するポートを宣言していないため、エラーが表示されます。**
```
student@setX-cp:~$ kubectl expose deployment/nginx

error: couldn't find port via --port flag or introspection  
See 'kubectl expose -h' for help and examples. 
```

**14. オブジェクト設定を変更するには、サブコマンドapply、edit、または非破壊的な更新のためのpatchを使用できます。applyコマンドは、前のコマンド、現在のコマンド、提供されたコマンドの 3 方向の差分を実行して、行う変更を決定します。記載されていないフィールドは影響を受けません。edit関数はエディタで getを実行してから、エディタを開き、次にapplyを実行します。JSON パッチとマージパッチまたは戦略的マージパッチ機能を使用して、API オブジェクトをその場で (in place) 更新できます。設定に初期化されると更新できない場合、リソースフィールドが含まれている場合は、replace--forceオプションを使用して、破壊的な更新を実行できます。これは最初に削除してから、リソースを再作成します。ファイルを編集します。コンテナ名(約31行目周辺)を見つけて、以下に示すようにポート情報を追加します。**
```
student@setX-cp:~$ vim first.yaml
```
![chap3-7](./pic/Chap3-6.png)

[first.yaml](./labfiles/first.yaml)

**15. オブジェクトが作成された方法により、replaceを使用してデプロイメントを終了して新しいものを作成する必要があります。**
```
student@setX-cp:~$ kubectl replace -f first.yaml

deployment.apps/nginx replaced
```

**16. Pod とデプロイメントを表示します。AGEは Pod が再作成されたことを示します。**
```
student@setX-cp:~$ kubectl get deploy,pod

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx   1/1     1            1           9m15s

NAME                        READY   STATUS    RESTARTS   AGE
pod/nginx-d46f5678b-x9872   1/1     Running   0          32s
```

**17. リソースを再度公開してみます。今回は機能するはずです。**
```
student@setX-cp:~$ kubectl expose deployment/nginx

service/nginx exposed 
```

**18. サービス設定を確認します。最初にサービスを確認してから、エンドポイント情報を確認します。ClusterIPは現在のエンドポイントではないことに注意してください。Cilium がClusterIPを提供します。Endpointは kubelet と kube-proxy によって提供されます。現在のエンドポイントIP に注意してください。下記の例では192.168.1.5:80です。この情報は数ステップ後で使用します。**
```
student@setX-cp:~$ kubectl get svc nginx

NAME    TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
nginx   ClusterIP   10.100.61.122   <none>        80/TCP    3m
```
 
```
student@setX-cp:~$ kubectl get ep nginx

NAME    ENDPOINTS        AGE
nginx   192.168.1.5:80   26s  
```

**19. クラスタ IP、ポート 80 へのアクセスをテストします。一般的な nginx がインストールされ、機能しているページが表示されるはずです。ENDPOINTSIP アドレスを確認する際に出力は同じでなければなりません。curl コマンドがタイムアウトする場合、Podは他のノードで実行されている可能性があります。そのノードで同じコマンドを実行すれば機能するはずです。**
```
student@setX-cp:~$ curl 10.100.61.122:80

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
< 省略>
```
```
student@setX-cp:~$ curl 192.168.1.5:80
```

**20. デプロイメントを 1 つから 3 つのウェブサーバーにスケールアップします。**
```
student@setX-cp:~$ kubectl get deployment nginx

NAME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   1/1     1            1           12m
```
```
student@setX-cp:~$ kubectl scale deployment nginx --replicas=3

deployment.apps/nginx scaled
```
```
student@setX-cp:~$ kubectl get deployment nginx

NAME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   3/3     3            3           12m
```

**21. 現在のエンドポイントを表示します。今後、3 つあるはずです。上記のUP-TO-DATEが 3 つでしたが、AVAILABLEが 2 つの場合、数秒待ってから再度試してください。完全にデプロイするのが遅い可能性があります。**
```
student@setX-cp:~$ kubectl get ep nginx

NAME    ENDPOINTS                                      AGE
nginx   192.168.0.3:80,192.168.1.5:80,192.168.1.6:80   7m40s
```

**22. nginx デプロイメントの最も古い Pod を見つけて削除します。Tabキーは長い名前に役立つことができます。AGEフィールドを使用して、どれが最も長い間実行されているかを決定します。他のターミナルで tcpdump が実行されている場合に注意してください。Pod を削除するときにアクティビティに注意してください。192.168.0アドレスを持つ Pod はおそらく cp にあり、192.168.1アドレスはおそらくワーカー上にあります。**
```
student@setX-cp:~$  kubectl get pod -o wide

NAME                     READY   STATUS    RESTARTS   AGE   IP                
nginx-1423793266-7f1qw   1/1     Running   0          14m   192.168.1.5
nginx-1423793266-8w2nk   1/1     Running   0          86s   192.168.1.6 
nginx-1423793266-fbt4b   1/1     Running   0          86s   192.168.0.3
```
```
student@setX-cp:~$ kubectl delete po nginx-1423793266-7f1qw

pod "nginx-1423793266-7f1qw" deleted
```

**23. 1 分か 2 分待ってからPodを再度表示します。1つは他よりも新しいはずです。次の例では、4分ではなく9秒です。tcpdumpがそのコンテナのvethインターフェースを使用していた場合、エラーが発生します。また、オブジェクトの短い名前を使用していることに注意してください。**
```
student@setX-cp:~$ kubectl get po

NAME                     READY   STATUS    RESTARTS   AGE                
nginx-1423793266-13p69   1/1     Running   0          9s 
nginx-1423793266-8w2nk   1/1     Running   0          4m1s  
nginx-1423793266-fbt4b   1/1     Running   0          4m1s
```

**24. エンドポイントを再度表示します。元のエンドポイント IP はもう使用されていません。Pod を削除でき、service はトラフィックを既存のバックエンドPodに転送します。**
```
student@setX-cp:~$ kubectl get ep nginx

NAME    ENDPOINTS                                      AGE
nginx   192.168.0.3:80,192.168.1.6:80,192.168.1.7:80   12m
```


以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter03/Lab3-5.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
