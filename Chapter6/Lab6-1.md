# 課題6.1: RESTful なAPI へのアクセス

**概要**

引き続きクラスタのコントロールプレーンへアクセスする方法を見ていきます。Security の章では認証方法が複数あることについて説明しますが、その1 つがBearer token を利用する方法です。ここではBearer token を利用して、アプリケーションレベルでKubernetes API にアクセスするためにローカルのプロキシサーバをデプロイします。  
<br>
curl コマンドを利用してセキュアではない方法でクラスタにAPI リクエストを送ります。IP アドレスとポート番号とトークンがわかれば、RESTful な方法でクラスタのデータを取得できます。デフォルトではほとんどの情報へのアクセスが制限されますが、認証ポリシーを変更することでアクセスできる範囲を増やすことができます。  

**0. directoryを移動していたらホームに戻っておいてください。**
```
student@setX-master:~$ cd ~
```

**1. まずはAPI サーバのレプリカを起動しているノードのIP アドレスとポート番号を知る必要があります。一般的にはコントロールプレーンノードがレプリカを1 つ実行しているでしょう。kubectl config view を利用してクラスタ設定を確認し、サーバのIP アドレスとポート番号を確認しましょう。これにより、IP とポートの両方を取得することができます。**
```
student@setX-master:~$ kubectl config view

apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://k8scp:6443
  name: kubernetes
< 省略>
```

**2. 次に、bearer token を見つける必要があります。これはデフォルトのトークンの一部です。まずはクラスタ全体のトークン一覧を確認してから、デフォルトのnamespace のトークン一覧を確認します。クラスタの各コントローラにsecret があるはずです。**
```
student@setX-master:~$ kubectl get secrets --all-namespaces

NAMESPACE         NAME                                             TYPE                               ...
default           default-token-jdqp7                              kubernetes.io/service-account-token...  
kube-public       default-token-b2prn                              kubernetes.io/service-account-token...  
kube-system       attachdetach-controller-token-ckwvh              kubernetes.io/servic...  
kube-system       bootstrap-signer-token-wpx66                     kubernetes.io/service-accou...
< 省略>
```
```
student@setX-master:~$ kubectl get secrets

NAME                  TYPE                                  DATA   AGE
default-token-jdqp7   kubernetes.io/service-account-token   3      23h
```

**3. Secret の詳細を確認します。出力されているtoken: の情報が必要になります。**
```
student@setX-master:~$ kubectl describe secret default-token-jdqp7

Name:         default-token-jdqp7
Namespace:    default
Labels:       <none>
< 省略>
token: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJrdWJlcm5ldGVz  
L3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3Bh  
Y2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubm  
< 省略>
```

**4. マウスでコピー＆ペースト、もしくはcut コマンドかawk コマンドを実行し、eyJh から末尾までの部分をtoken という変数に保存します。環境によってトークンのデータは異なります。また、CA 証明書の取得コマンドは正規表現を利用しているため、PDF
からのコマンドのコピー＆ペーストが機能せず、手動での置換が必要となる場合があることに注意して下さい。**
```
student@setX-master:~$ export token=$(kubectl describe secret default-token-jdqp7 |grep ^token |cut -f7 -d ' ')
```

**5. クラスタから基本的なAPI の情報を取得できるかを試します。サーバ名、ポート番号、トークンを渡します。また、-k オプションを利用することで証明書を利用する必要がなくなります。**
```
student@setX-master:~$ curl https://k8scp:6443/apis --header "Authorization: Bearer $token" -k

{
  "kind": "APIGroupList",
  "apiVersion": "v1",
  "groups": [
    {
      "name": "apiregistration.k8s.io",
      "versions": [
        {
          "groupVersion": "apiregistration.k8s.io/v1",
          "version": "v1"
< 省略>
```

**6. 同じコマンドで、今度はAPI v1 の情報を表示します。ただし、パスが/apis から/api/v1 に変わっていることに注意しましょう。**
```
student@setX-master:~$ curl https://k8scp:6443/api/v1 --header "Authorization: Bearer $token" -k

< 省略>
```

**7. 次にnamespace の一覧を取得します。エラーとなるはずです。クラスタ内のすべてのnamespace を見るためのRBAC 権限を持っていないsystem:serviceaccount:default ユーザとして閲覧しようとしているからです。**
```
student@setX-master:~$ curl https://k8scp:6443/api/v1/namespaces --header "Authorization: Bearer $token" -k

< 省略>  
"message": "namespaces is forbidden: User \"system:serviceaccount:default...  
< 省略>
```

**8. Pod に含まれている証明書を活用してAPI を利用することができます。**

証明書は/var/run/secrets/kubernetes.io/serviceaccount/ というディレクトリ以下に自動的に配置されていて、Podから利用できるようになっています。シンプルなPod をデプロイしてリソースを見ていきます。tokenファイルを開くと、$token 変数に設定した値と同じであることが確認できます。busybox コンテナに対して-i で標準入力を開き、-t でターミナルを割り当てます。ターミナルを終了してもコンテナは再起動せず、Pod は「Completed」状態となります。  
```
student@setX-master:~$ kubectl run -i -t busybox --image=busybox --restart=Never
```

**コンテナ内**
```
# ls /var/run/secrets/kubernetes.io/serviceaccount/

ca.crt namespace token
```
```
# exit
```

**コンテナ内ここまで**

**9. 最後にbusybox Pod を削除します。**
```
student@setX-master:~$ kubectl delete pod busybox

pod "busybox" deleted
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.26/-/blob/main/Chapter6/Lab6-2.md)
