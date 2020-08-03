課題8.1: 新規Service のデプロイ
概要
Service は、Pod の論理的なグループにアクセスするためのポリシーを定義するオブジェクトです。これを用いてマイクロサー
ビスを作成することができます。フロントエンドやバックエンドのコンテナを削除・置換する際、対応するリソースへの永続的な
アクセスを可能にするため、Service は通常、Label を用いてリソースを割り当てます。
Kubernetes ネイティブアプリケーションはEndpoints API を利用してPod にアクセスできます。Kubernetes ネイティブではな
いアプリケーションは、仮想IP アドレスベースのブリッジを利用してバックエンドPod にアクセスできます。ServiceType には
次の種類が存在します。
• ClusterIP: デフォルトのServiceType です。クラスタ内部のIP アドレスでサービスやアプリを公開します。クラスタ内か
らのみアクセス可能です。
• NodePort: ノードのIP アドレスを静的ポートで公開します。ClusterIP も自動的に作成します。
• LoadBalancer: クラウドプロバイダのロードバランサを利用してService を外部に公開します。
NodePort とClusterIP も自動的に作成します。
• ExternalName: CNAME レコードを利用してService をExternalName の引数にマッピングします。
Service を利用してアクセス先と実際の処理を行うPod を切り離すことで、クライアントからバックエンドアプリケーションへの
アクセスを中断することなく、すべてのエージェントもしくはオブジェクトの置き換えができるようになります。
1. nginx サーバを2 つデプロイするyamlファイルを作成し、kubectl を実行しましょう。API はv1beta バージョンを利用します。
kind はDeployment とし、nginx というLabel を付けましょう。レプリカを2 つ作成し、8080 番ポートを公開します。次の例には
多くの解説コメントを含めています。ファイルを作成する際にはこのコメントを含む必要はありません。このファイルもtar ファイ
ル内にあるはずです。
student@lfs458-node-1a0a:~$ vim nginx-one.yaml
nginx-one.yaml
1 apiVersion: apps/v1
2 # Determines YAML versioned schema.
3 kind: Deployment
4 # Describes the resource defined in this file.
5 metadata:
6 name: nginx-one
7 labels:
8 system: secondary
9 # Required string which defines object within namespace.
10 namespace: accounting
11 # Existing namespace resource will be deployed into.
12 spec:
13 selector:
14 matchLabels:
15 system: secondary
16 # Declaration of the label for the deployment to manage
17 replicas: 2
18 # How many Pods of following containers to deploy
19 template:
20 metadata:
labels:
22 system: secondary
23 # Some string meaningful to users, not cluster. Keys
24 # must be unique for each object. Allows for mapping
25 # to customer needs.
26 spec:
27 containers:
28 # Array of objects describing containerized application with a Pod.
29 # Referenced with shorthand spec.template.spec.containers
30 - image: nginx:1.11.1
31 # The Docker image to deploy
32 imagePullPolicy: Always
33 name: nginx
34 # Unique name for each container, use local or Docker repo image
35 ports:
36 - containerPort: 8080
37 protocol: TCP
38 # Optional resources this container may need to function.
39 nodeSelector:
40 system: secondOne
41 # One method of node affinity.
2. クラスタ内のノードのLabel を一覧表示してみましょう。
student@lfs458-node-1a0a:~$ kubectl get nodes --show-labels
< 省略>
3. 次のコマンドを実行し、エラーの原因を探してみましょう。accounting namespace が見つからないというエラーが表示される
はずです。
student@lfs458-node-1a0a:~$ kubectl create -f nginx-one.yaml
Error from server (NotFound): error when creating
"nginx-one.yaml": namespaces "accounting" not found
4. accounting Namespace を作成し、Deployment を再作成してみましょう。今回はエラーは起きないはずです。
student@lfs458-node-1a0a:~$ kubectl create ns accounting
namespace/accounting" created
student@lfs458-node-1a0a:~$ kubectl create -f nginx-one.yaml
deployment.apps/nginx-one created
5. Pod のステータスを確認しましょう。Running 状態ではないはずです。
student@lfs458-node-1a0a:~$ kubectl -n accounting get pods
NAME READY STATUS RESTARTS AGE
nginx-one-74dd9d578d-fcpmv 0/1 Pending 0 4m
nginx-one-74dd9d578d-r2d67 0/1 Pending 0 4m
6. Pod の詳細を確認してみましょう。出力の最後尾にあるEvents に、Pod がNode に割り当てられていない理由が表示されてい
ます。
student@lfs458-node-1a0a:~$ kubectl -n accounting describe pod \
nginx-one-74dd9d578d-fcpmv
Name: nginx-one-74dd9d578d-fcpmv
Namespace: accounting
Node: <none>
< 省略>
Events:
Type Reason Age From ....
---- ------ ---- ----
Warning FailedScheduling <unknown> default-scheduler
0/2 nodes are available: 2 node(s) didn't match node selector.
7. セカンダリノードにLabel を付与し、Label が付与されていることを確認しましょう。
student@lfs458-node-1a0a:~$ kubectl label node lfs458-worker \
system=secondOne
node/lfs458-worker labeled
student@lfs458-node-1a0a:~$ kubectl get nodes --show-labels
NAME STATUS ROLES AGE VERSION LABELS
lfs458-node-1a0a Ready master 1d1h v1.12.1 \
beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/
hostname=lfs458-node-1a0a,node-role.kubernetes.io/master=
lfs458-worker Ready <none> 1d1h v1.12.1 \
beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/
hostname=lfs458-worker,system=secondOne
8. accounting Namespace のPod を一覧表示してみましょう。まだPending 状態のものがあるかもしれません。Deployment を
作成してからあまり時間が経っていないと、設定したLabel の値をシステムがまだ確認していない場合があるからです。1 分
経ってもPod がPending と表示されたままの場合、Pod を1 つ削除してみましょう。Pod を削除した後に再確認すると、2 つの
Pod がRunning 状態になっているはずです。状態を変更したことにより、Deployment コントローラが両方のPod の状態を確
認したからです。
student@lfs458-node-1a0a:~$ kubectl -n accounting get pods
NAME READY STATUS RESTARTS AGE
nginx-one-74dd9d578d-fcpmv 1/1 Running 0 10m
nginx-one-74dd9d578d-sts5l 1/1 Running 0 3s
9. YAML ファイルで設定したLabel を利用してPod を一覧表示してみましょう。Pod にはsystem=secondary というLabel を付け
ました。
student@lfs458-node-1a0a:~$ kubectl get pods -l system=secondary --all-namespaces
NAMESPACE NAME READY STATUS RESTARTS AGE
accounting nginx-one-74dd9d578d-fcpmv 1/1 Running 0 20m
accounting nginx-one-74dd9d578d-sts5l 1/1 Running 0 9m
10. YAML ファイルでは8080 番ポートを公開しました。新しいDeployment を公開してみましょう。
student@lfs458-node-1a0a:~$ kubectl -n accounting expose deployment nginx-one
service/nginx-one exposed
11. 公開したエンドポイントを確認しましょう。各Pod の8080 番ポートが公開されたことを確認します。
student@lfs458-node-9q6r:~$ kubectl -n accounting get ep nginx-one
NAME ENDPOINTS AGE
nginx-one 192.168.1.72:8080,192.168.1.73:8080 47s
12. まず8080 番ポートで、次に80 番ポートで、Pod へのアクセスを試してみましょう。コンテナの8080 番ポートは公開済みです
が、中のアプリケーションはまだこのポートを待ち受けるように設定していません。nginx サーバはデフォルトでは80 番ポートを
待ち受けます。そのポートへのcurl コマンドで一般的なウェルカムページを表示できます。
student@lfs458-node-1a0a:~$ curl 192.168.1.72:8080
curl: (7) Failed to connect to 192.168.1.72 port 8080: Connection refused
student@lfs458-node-1a0a:~$ curl 192.168.1.72:80
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
< 省略>
13. Deployment を削除し、80 番ポートを公開するようにYAML ファイルを修正して、Deployment を再作成しましょう。
student@lfs458-node-1a0a:~$ kubectl -n accounting delete deploy nginx-one
deployment.apps "nginx-one" deleted
student@lfs458-node-1a0a:~$ vim nginx-one.yaml
nginx-one.yaml
1 ....
2 ports:
3 - containerPort: 8080 #<-- この行を編集
4 protocol: TCP
5 ....
student@lfs458-node-1a0a:~$ kubectl create -f nginx-one.yaml
deployment.apps/nginx-one created

以上
