# 課題5.2: API 呼び出しを探索

**1. コマンドがあなたに代わって何をしているかを確認する一つの方法はstrace を使用することです。この場合、現在のエンドポイント、つまり API 呼び出しのターゲットを確認します。ツールがない場合はインストールします。(本環境ではインストール済みです)**
```
student@setX-cp:~$ sudo apt-get install -y strace

student@setX-cp:~$ kubectl get endpoints


NAME         ENDPOINTS        AGE
kubernetes   10.128.0.3:6443  3h
```

**2. このコマンドを strace で前置して実行します。多くの出力があります。終わり近くで、ローカルディレクトリ/home/student/.kube/cache/discovery/k8scp_6443 への複数の openat 関数に注意してください。行が見つからない場合は、すべての出力をファイルにリダイレクトして、grep で検索することもできます。この情報はキャッシュされているため、コマンドを複数回実行する場合、いくつかの違いが見えるかもしれません。また、IPアドレスが異なる場合もあります。**
```
student@setX-cp:~$ strace kubectl get endpoints


execve("/usr/bin/kubectl", ["kubectl", "get", "endpoints"], [/*....
....
openat(AT_FDCWD, "/home/student/.kube/cache/discovery/k8scp_6443..
< 省略>
```

**3. 親ディレクトリに変更して探索します。エンドポイントIP は異なるため、システムに適したものに次のものを置き換えてください。**
```
student@setX-cp:~$ cd /home/student/.kube/cache/discovery/

student@setX-cp:~/.kube/cache/discovery$ ls


k8scp_6443
```
```
student@setX-cp:~/.kube/cache/discovery$ cd k8scp_6443/
```

**4. 内容を表示します。Kubernetes の様々な設定情報を含むディレクトリがあります。**
```
student@setX-cp:~/.kube/cache/discovery/k8scp_6443$ ls


admissionregistration.k8s.io certificates.k8s.io          node.k8s.io
apiextensions.k8s.io         coordination.k8s.io          policy
apiregistration.k8s.io       crd.projectcalico.org        rbac.authorization.k8s.io
apps                         discovery.k8s.io             scheduling.k8s.io
authentication.k8s.io        events.k8s.io                servergroups.json
authorization.k8s.io         extensions                   storage.k8s.io
autoscaling                  flowcontrol.apiserver.k8s.io v1
batch                        networking.k8s.io
```

**5. find コマンドを使用してサブファイルをリストします。プロンプトはこのページで見やすくするために変更されています。**
```
student@setX-cp:./k8scp_6443$ find .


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
```

**6. API のバージョン 1 で利用可能なオブジェクトを表示します。各オブジェクト、またはkind について、そのオブジェクトのアクション (例えば、次の例で見られる create などの動詞) を確認できます。コマンドを 1 行に収めるため、プロンプトが切り詰められている点に注意してください。一部はHTTP動詞GETなどですが、その他は製品固有のオプション、標準HTTP動詞ではありません。コマンドは、インストールされているバージョンに応じてpython かもしれません。**
```
student@setX-cp:.$ python3 -m json.tool v1/serverresources.json

< 省略>
```

![chap5-3](./pic/Chap5-3.png)


**7. オブジェクトの一部にはshortName があり、コマンドラインで使用しやすくします。endpoints の shortName を探します。**
```
student@setX-cp:.$ python3 -m json.tool v1/serverresources.json | less

< 省略>
```

![chap5-1](./pic/Chap5-4.png)


**8. shortName を使用してエンドポイントを表示します。前述のコマンドの出力と一致するはずです。**
```
student@setX-cp:.$ kubectl get ep


NAME         ENDPOINTS        AGE
kubernetes   10.128.0.3:6443  3h
```

**9. バージョン1 のファイルには、37個のオブジェクトがあることがわかります。**
```
student@setX-cp:.$ python3 -m json.tool v1/serverresources.json | grep kind


    "kind": "APIResourceList",
            "kind": "Binding",
            "kind": "ComponentStatus",
            "kind": "ConfigMap",
            "kind": "Endpoints",
            "kind": "Event",
< 省略>
```

**10. 別のファイルを見ると、さらに見つかります。**
```
student@setX-cp:$ python3 -m json.tool apps/v1/serverresources.json | grep kind


    "kind": "APIResourceList",
            "kind": "ControllerRevision",
            "kind": "DaemonSet",
            "kind": "DaemonSet",
            "kind": "Deployment",
< 省略>
```

**11. システムリソースを解放するため、curlpod を削除します。$HOMEに戻ります。**
```
student@setX-cp:$ kubectl delete po curlpod


pod "curlpod" deleted

student@setX-cp:$ cd $HOME
```  

**12. 時間が許す限り、このディレクトリの他のファイルを見てください。**

以上  

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
