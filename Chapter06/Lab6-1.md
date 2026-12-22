# 課題6.1: RESTful API アクセス

**概要**

クラスタのコントロールプレーンにアクセスする方法の探索を続けます。セキュリティチャプターで、Bearer トークンの使用の 1つを含む複数の認証方法があることを説明します。その後、アプリケーションレベルでKubernetes API にアクセスするためのローカルプロキシサーバーをデプロイします。  <br>
クラスタにRESTful 方法で API リクエストを行うために curl コマンドを使用します。IP アドレスとポート、トークンがわかれば、クラスタデータをRESTful 方法で取得できます。デフォルトでは、ほとんどの情報は制限されていますが、認証ポリシーの変更により、より多くのアクセスが可能になる可能性があります。  <br>
<br>
<br>

**0. directoryを移動していたらホームに戻っておいてください。**
```
student@setX-cp:~$ cd ~
```

**1. まず、API サーバーのレプリカが実行されているノードの IP とポートを知る必要があります。CP システムには通常、1つ実行されています。kubectl config view を使用して、全体的なクラスタ設定を取得し、server エントリを見つけます。これにより、IPとポートの両方が得られます。**
```
student@setX-cp:~$ kubectl config view

apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://k8scp:6443
  name: kubernetes
< 省略>
```

**2. Kubernetes による token シークレットの作成はもはや最近のリリースでは自動的ではありません。その後、ユーザーが必要に応じて設計することになります。以下に示すコマンドを使用してトークンを作成します。**
```
student@setX-cp:~$ export token=$(kubectl create token default)
```
**3. クラスタから基本的なAPI 情報を取得できるかどうかをテストします。サーバー名とポート、トークンを渡し、-k オプションを使用して証明書を使用しないようにします。**
```
student@setX-cp:~$ curl https://k8scp:6443/apis --header "Authorization: Bearer $token" -k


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

**4. 同じコマンドを試しますが、API v1 を確認します。パスが api に変更されていることに注意してください。**
```
student@setX-cp:~$ curl https://k8scp:6443/api/v1 --header "Authorization: Bearer $token" -k

< 省略>
```

**5. 次に、namespace のリストを取得してみます。これはエラーを返すはずです。リクエストは systemserviceaccount: として表示されています。systemserviceacは、クラスタ内のすべてのnamespace を一覧表示するための RBAC 認可権限を持っていないのでエラーになります。RBACについてはセキュリティの章で取り扱います。**
```
student@setX-cp:~$ curl https://k8scp:6443/api/v1/namespaces --header "Authorization: Bearer $token" -k

< 省略>  
"message": "namespaces is forbidden: User \"system:serviceaccount:default...  
< 省略>
```


以上 

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/Lab6-2.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
