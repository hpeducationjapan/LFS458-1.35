# 課題6.2: プロキシの使用

API と相互作用するもう1 つの方法はproxy 経由です。プロキシはノードから、または sidecar の使用を通じて Pod 内から実行できます。次の手順では、ループバックアドレスでリッスンしているプロキシをデプロイします。curl を使用して API サーバーにアクセスします。curl リクエストが機能するにもかかわらずクラスタの外部からは機能しない場合、問題はAPIインジェスションプロセスのそれ以降の部分ではなく、認証と認可に絞り込まれます。  <br>
<br>
<br>

**1. プロキシを開始します。デフォルトではフォアグラウンドで開始されます。渡すことができるいくつかのオプションがあります。まずヘルプ出力を確認します。**
```
student@setX-cp:~$ kubectl proxy -h

Creates a proxy server or application-level gateway between localhost and the Kubernetes API Server. It also allows
serving static content over specified HTTP path. All incoming data enters through one port and gets forwarded to the
remote kubernetes API Server port, except for the path matching the static content path.

Examples:
  # To proxy all of the kubernetes api and nothing else, use:

  $ kubectl proxy --api-prefix=/
< 省略>
```

**2. API プレフィックスを設定してプロキシを開始し、バックグラウンドに配置します。プロンプトを表示するために enter を使用する必要があるかもしれません。プロセスIDを注意してください。下の例では225000 です。完了したときにプロセスを終了するために使用します。**
```
student@setX-cp:~$ kubectl proxy --api-prefix=/ &


[1] 22500  
Starting to serve on 127.0.0.1:8001 
```

**3. コントロールプレーンノードで別の端末を開きます。同じ curl コマンドを使用しますが、プロキシによって示される IP とポートを指します。出力はプロキシなしの場合と同じになりますが、形式は異なるかもしれません。**
```
student@setX-cp:~$ curl http://127.0.0.1:8001/api/

< 省略>
```

**4. API 呼び出しを行って namespace を取得します。コマンドは、前のセクションでRBACアクセス許可のため機能しませんでしたが、今はproxy があなたの代わりにリクエストを行っているため機能するはずです。**
```
student@setX-cp:~$ curl http://127.0.0.1:8001/api/v1/namespaces


{
  "kind": "NamespaceList",
  "apiVersion": "v1",
  "metadata": {
    "selfLink": "/api/v1/namespaces",
    "resourceVersion": "86902"
< 省略>
```

**5. プロキシサービスを停止します。もう必要ありません。前のステップからプロセスID を使用します。プロセスID は異なる場合があります。**
```
student@setX-cp:~$ kill 22500
```

以上 

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter06/Lab6-3.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)

