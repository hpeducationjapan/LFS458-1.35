# 課題8.1: 新規Service のデプロイ


**概要**

Service は、Pod の論理的なグループにアクセスするためのポリシーを定義するオブジェクトです。これを用いてマイクロサービスを作成することができます。フロントエンドやバックエンドのコンテナを削除・置換する際、対応するリソースへの永続的なアクセスを可能にするため、Service は通常、Label を用いてリソースを割り当てます。  
Kubernetes ネイティブアプリケーションはEndpoints API を利用してPod にアクセスできます。Kubernetes ネイティブではないアプリケーションは、仮想IP アドレスベースのブリッジを利用してバックエンドPod にアクセスできます。ServiceType には次の種類が存在します。 

• ClusterIP: デフォルトのServiceType です。クラスタ内部のIP アドレスでサービスやアプリを公開します。クラスタ内からのみアクセス可能です。  
• NodePort: ノードのIP アドレスを静的ポートで公開します。ClusterIP も自動的に作成します。  
• LoadBalancer: クラウドプロバイダのロードバランサを利用してService を外部に公開します。NodePort とClusterIP も自動的に作成します。  
• ExternalName: CNAME レコードを利用してService をExternalName の引数にマッピングします。  

Service を利用してアクセス先と実際の処理を行うPod を切り離すことで、クライアントからバックエンドアプリケーションへのアクセスを中断することなく、すべてのエージェントもしくはオブジェクトの置き換えができるようになります。  

**1. nginx サーバを2 つデプロイするyamlファイルを作成し、kubectl を実行しましょう。**

API はv1beta バージョンを利用します。kind はDeployment とし、nginx というLabel を付けましょう。レプリカを2 つ作成し、8080 番ポートを公開します。次の例には多くの解説コメントを含めています。ファイルを作成する際にはこのコメントを含む必要はありません。このファイルもtar ファイル内にあるはずです。  

```
student@lfs458-node-1a0a:~$ vim nginx-one.yaml
```
![chap8-1](/uploads/412e393092fb63f27fabca1e27e84757/chap8-1.png)

[nginx-one.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter8/labfiles/nginx-one-0.yaml)
 
**2. クラスタ内のノードのLabel を一覧表示してみましょう。**
```
student@lfs458-node-1a0a:~$ kubectl get nodes --show-labels
```
\< 省略\>

**3. 次のコマンドを実行し、エラーの原因を探してみましょう。accounting namespace が見つからないというエラーが表示されるはずです。**
```
student@lfs458-node-1a0a:~$ kubectl create -f nginx-one.yaml
```
Error from server (NotFound): error when creating　"nginx-one.yaml": namespaces "accounting" not found  

**4. accounting Namespace を作成し、Deployment を再作成してみましょう。今回はエラーは起きないはずです。**
```
student@lfs458-node-1a0a:~$ kubectl create ns accounting
```
namespace/accounting" created  
```
student@lfs458-node-1a0a:~$ kubectl create -f nginx-one.yaml
```
deployment.apps/nginx-one created  
```
student@lfs458-node-1a0a:~$ kubectl -n accounting get pods
```
NAME READY STATUS RESTARTS AGE  
nginx-one-74dd9d578d-fcpmv 1/1 Running 0 10m  
nginx-one-74dd9d578d-sts5l 1/1 Running 0 3s  

**5. YAML ファイルで設定したLabel を利用してPod を一覧表示してみましょう。Pod にはsystem=secondary というLabel を付けました。**
```
student@lfs458-node-1a0a:~$ kubectl get pods -l system=secondary --all-namespaces
```
NAMESPACE NAME READY STATUS RESTARTS AGE  
accounting nginx-one-74dd9d578d-fcpmv 1/1 Running 0 20m  
accounting nginx-one-74dd9d578d-sts5l 1/1 Running 0 9m  

**6. YAML ファイルでは8080 番ポートを公開しました。新しいDeployment を公開してみましょう。**
```
student@lfs458-node-1a0a:~$ kubectl -n accounting expose deployment nginx-one
```
service/nginx-one exposed  

**7. 公開したエンドポイントを確認しましょう。各Pod の8080 番ポートが公開されたことを確認します。**
```
student@lfs458-node-9q6r:~$ kubectl -n accounting get ep nginx-one
```
NAME ENDPOINTS AGE  
nginx-one 192.168.1.72:8080,192.168.1.73:8080 47s  

**8. まず8080 番ポートで、次に80 番ポートで、Pod へのアクセスを試してみましょう。コンテナの8080 番ポートは公開済みですが、中のアプリケーションはまだこのポートを待ち受けるように設定していません。nginx サーバはデフォルトでは80 番ポートを待ち受けます。そのポートへのcurl コマンドで一般的なウェルカムページを表示できます。**
```
student@lfs458-node-1a0a:~$ curl 192.168.1.72:8080
```
curl: (7) Failed to connect to 192.168.1.72 port 8080: Connection refused
```
student@lfs458-node-1a0a:~$ curl 192.168.1.72:80
```
\<\!DOCTYPE html\>  
\<html\>  
\<head\>  
\<title\>Welcome to nginx!\<\/title\>  
\< 省略\>  

**9. Deployment を削除し、80 番ポートを公開するようにYAML ファイルを修正して、Deployment を再作成しましょう。**
```
student@lfs458-node-1a0a:~$ kubectl -n accounting delete deploy nginx-one
```
deployment.apps "nginx-one" deleted  
```
student@lfs458-node-1a0a:~$ vim nginx-one.yaml
```

![chap8-2](/uploads/ae8afcedd1d3024f2c1d16b62283cf32/chap8-2.png)

[nginx-one.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter8/labfiles/nginx-one-1.yaml)

```
student@lfs458-node-1a0a:~$ kubectl create -f nginx-one.yaml
```
deployment.apps/nginx-one created  

以上  
