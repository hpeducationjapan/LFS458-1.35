# 課題5.1: TLS アクセスの設定

**概要**

Kubernetes API を使用すると、kubectl があなたに代わって API 呼び出しを行います。適切な TLS キーを使用すると、curlを実行し、golang クライアントも使用できます。kube-apiserver への呼び出しは、PodSpec または目的の状態を取得または設定します。リクエストが新しい状態を表す場合、Kubernetes Control Plane は、現在の状態が指定された状態と一致するまで、クラスタを更新します。いくつかの終了状態には複数のリクエストが必要な場合があります。たとえば、ReplicaSet を削除するには、最初にレプリカの数をゼロに設定し、その後、ReplicaSet を削除します。  <br>
API リクエストは JSON として情報を渡す必要があります。kubectl は API リクエストを行う際に .yaml を JSON に変換します。API リクエストには多くの設定がありますが、apiVersion、kind、metadata、および spec 設定を含める必要があり、デプロイするコンテナの種類を宣言します。spec フィールドは、作成されるオブジェクトに依存します。  <br>
kube-apiserver へのリモートアクセスを設定してから、API のさらに多くを探索します。  <br>
  

**1. まずホームディレクトリに戻りkubectl 設定ファイルを確認します。3 つの証明書とAPI サーバアドレスを利用します。**
```
student@setX-cp:~$ cd ; pwd
student@setX-cp:~$ less $HOME/.kube/config

< 省略>
```

**2. 証明書情報を利用して変数を作成します。環境変数を設定後、設定した値を確認しましょう。まず、client-certificate-data キーを設定します。**
```
student@setX-cp:~$ export client=$(grep client-cert $HOME/.kube/config |cut -d" " -f 6)
student@setX-cp:~$ echo $client

LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUM4akNDQWRxZ0F3SUJ  
BZ0lJRy9wbC9rWEpNdmd3RFFZSktvWklodmNOQVFFTEJRQXdGVEVUTUJFR0  
ExVUUKQXhNS2EzVmlaWEp1WlhSbGN6QWVGdzB4TnpFeU1UTXhOelEyTXpKY  
UZ3MHhPREV5TVRNeE56UTJNelJhTURReApGekFWQmdOVkJBb1REbk41YzNS  
< 省略>
```

**3. ほぼ同じコマンドですが、今回はclient-key-data をkey 変数に設定します。**
```
student@setX-cp:~$ export key=$(grep client-key-data $HOME/.kube/config |cut -d " " -f 6)
student@setX-cp:~$ echo $key

< 省略>
```

**4. 最後に、certificate-authority-data をauth 変数に設定します。**
```
student@setX-cp:~$ export auth=$(grep certificate-authority-data $HOME/.kube/config |cut -d " " -f 6)
student@setX-cp:~$ echo $auth

< 省略>
```

**5. 次にcurl で利用できるように、環境変数に設定した値をエンコードしファイルに保存します。**
```
student@setX-cp:~$ echo $client | base64 -d - > ./client.pem
student@setX-cp:~$ echo $key | base64 -d - > ./client-key.pem
student@setX-cp:~$ echo $auth | base64 -d - > ./ca.pem
```

**6. 設定ファイルからAPI サーバのURL を確認します。ホスト名やIP アドレスが異なる場合があります。**
```
student@setX-cp:~$ kubectl config view |grep server

server: https://k8scp:6443
```

**7. curl コマンドと保存したファイルを利用して、API サーバに接続します。先のコマンドで出力されたホスト名やIP アドレスを使います。**
```
student@setX-cp:~$ curl --cert ./client.pem --key ./client-key.pem --cacert ./ca.pem https://k8scp:6443/api/v1/pods

 {
  "kind": "PodList",
  "apiVersion": "v1",
  "metadata": {
    "selfLink": "/api/v1/pods",
    "resourceVersion": "239414"
  },
< 省略>
```

**8. コマンドが成功したら、新しいPod を作成するためにJSON ファイルを作成します。find を使用して、tarball の出力でこのファイルを検索することを忘れないでください。なお、このファイルはLFS458-JP 内に含まれているのでコピーして使います。**
```
student@setX-cp:˜$ cp /home/student/LFS458/SOLUTIONS/s_05/curlpod.json .

student@setX-cp:~$ vim curlpod.json
```

![chap5-2](/uploads/6b28416942620d0b29b97f4b53c3ba30/chap5-2.png)

[curlpod.json](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter05/labfiles/curlpod.json)


**9. 保存したJSON ファイルをXPOST してAPI 呼び出しを行うcurl コマンドを実行します。利用するスケジューラやTaint など、多くの内容を出力されます。出力内容を確認してみましょう。Pod が作成中なので、最後の数行はPending 状態になっているはずです。**
```
student@setX-cp:~$ curl --cert ./client.pem --key ./client-key.pem --cacert ./ca.pem https://k8scp:6443/api/v1/namespaces/default/pods -XPOST -H'Content-Type: application/json' -d@curlpod.json

{
  "kind": "Pod",
  "apiVersion": "v1",
  "metadata": {
    "name": "curlpod",
< 省略>
```

**10. 新しいPod が作成され、ステータスがRunning になっていることを確認します。**
```
student@setX-cp:~$ kubectl get pods

NAME      READY   STATUS    RESTARTS   AGE
curlpod   1/1     Running   0          45s
```

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter05/Lab5-2.md)

[Top](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35)
