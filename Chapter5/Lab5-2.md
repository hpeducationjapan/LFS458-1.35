# 課題5.2: API 呼び出しを試しましょう

**1. コマンドが何を行っているのかを調べるにはstrace を利用できます。今回は、現在のエンドポイント、つまりAPI 呼び出しの対象について調べます。strace がインストールされていなければ、インストールしましょう。(本環境ではインストール済みです)**
```
student@lfs458-node-1a0a:~$ sudo apt-get install -y strace
student@lfs458-node-1a0a:~$ kubectl get endpoints
```
NAME ENDPOINTS AGE  
kubernetes 10.128.0.3:6443 3h  

**2. コマンドをstrace を使って再度実行します。出力結果は多くなるはずです。最後の方に、ローカルディレクトリ（/home/student/.kube/cache/discovery/k8smaster_6443）へのopenat 機能が複数表示されているはずです。見つからない場合は、出力をすべてファイルにリダイレクトし、grep して探しましょう。この情報はキャッシュされているため、コマンドを何度か実行する必要があるかもしれません。同様にIP アドレスも異なる場合があります。**
```
student@lfs458-node-1a0a:~$ strace kubectl get endpoints
```
execve("/usr/bin/kubectl", ["kubectl", "get", "endpoints"], [/*....  
....  
openat(AT_FDCWD, "/home/student/.kube/cache/discovery/k8smaster_6443..  
< 省略>  

**3. 出力されたディレクトリの親ディレクトリに移動し、次のコマンドを実行します。**
```
student@lfs458-node-1a0a:~$ cd /home/student/.kube/cache/discovery/
student@lfs458-node-1a0a:~/.kube/cache/discovery$ ls
k8smaster_6443
student@lfs458-node-1a0a:~/.kube/cache/discovery$ cd k8smaster_6443/
```

**4. 内容を確認しましょう。Kubernetes のさまざまな設定情報を含むディレクトリが確認できるはずです。**
```
student@lfs458-node-1a0a:~/.kube/cache/discovery/k8smaster_6443$ ls
```
admissionregistration.k8s.io batch node.k8s.io  
apiextensions.k8s.io certificates.k8s.io policy  
apiregistration.k8s.io coordination.k8s.io rbac.authorization.k8s.io  
apps crd.projectcalico.org scheduling.k8s.io  
authentication.k8s.io events.k8s.io servergroups.json  
authorization.k8s.io extensions storage.k8s.io  
autoscaling networking.k8s.io v1  

**5. find コマンドでディレクトリ内のすべてのファイルを表示します。このページではわかりやすくするためにプロンプトを修正しています。**
```
student@lfs458-node-1a0a:./k8smaster_6443$ find .
```
./batch  
./batch/v1  
./batch/v1/serverresources.json  
./batch/v1beta1  
./batch/v1beta1/serverresources.json  
./apiextensions.k8s.io  
./apiextensions.k8s.io/v1  
./apiextensions.k8s.io/v1/serverresources.json  
./apiextensions.k8s.io/v1beta1  
./apiextensions.k8s.io/v1beta1/serverresources.json  
< 省略>  

**6. API バージョン1 で利用可能なオブジェクトを見てみましょう。各オブジェクトやkind: キーで利用できるverb(動詞) や動作を確認できるはずです。例えば、次の例では「create」というverb が利用できます。GET のようにHTTP メソッドと同じようなverb もありますが、標準的なHTTP メソッドではないオブジェクト特有のverb もあります。オブジェクトを表示するコマンドにはpythonが利用できます。**
```
student@lfs458-node-1a0a:.$ python3 -m json.tool v1/serverresources.json
```
{  
&emsp;&emsp;"apiVersion": "v1",  
&emsp;&emsp;"groupVersion": "v1",  
&emsp;&emsp;"kind": "APIResourceList",  
&emsp;&emsp;"resources": [  
&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"kind": "Binding",  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"name": "bindings",  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"namespaced": true,  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"singularName": "",  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"verbs": [  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"create"  
&emsp;&emsp;&emsp;&emsp;]  
&emsp;&emsp;},  
< 省略>  

**7. 多くのオブジェクトにはshortName（略称）があります。これによってコマンドラインでの利用が容易になります。Endpoint を表示するためのshortName を見つけましょう。**
```
student@lfs458-node-1a0a:.$ python3 -m json.tool v1/serverresources.json | less
```

![chap5-1](/uploads/7b2eef220f0990953d9f50f798c95172/chap5-1.png)


**8. shortName を利用してエンドポイントを表示させます。先ほどのコマンドの出力内容と一致するはずです。**
```
student@lfs458-node-1a0a:.$ kubectl get ep
```
NAME ENDPOINTS AGE  
kubernetes 10.128.0.3:6443 3h  

**9. バージョン1 のファイルには、37 のオブジェクトがあることがわかります。**
```
student@lfs458-node-1a0a:.$ python3 -m json.tool v1/serverresources.json | grep kind
```
"kind": "APIResourceList",  
&emsp;&emsp;"kind": "Binding",  
&emsp;&emsp;"kind": "ComponentStatus",  
&emsp;&emsp;"kind": "ConfigMap",  
&emsp;&emsp;"kind": "Endpoints",  
&emsp;&emsp;"kind": "Event",  
< 省略>  

**10. 他のファイルを見ると、9 個表示されます。**
```
student@lfs458-node-1a0a:$ python3 -m json.tool apps/v1/serverresources.json | grep kind  
```
"kind": "APIResourceList",  
&emsp;&emsp;"kind": "ControllerRevision",  
&emsp;&emsp;"kind": "DaemonSet",  
&emsp;&emsp;"kind": "DaemonSet",  
&emsp;&emsp;"kind": "Deployment",  
< 省略>  

**11. システムリソースを解放するため、curlpod を削除します。**
```
student@lfs458-node-1a0a:$ kubectl delete po curlpod
```
pod "curlpod" deleted  

**12. 時間があるようであれば、他のファイルの内容も見てみましょう。**

以上  