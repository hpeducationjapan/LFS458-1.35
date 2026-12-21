# 課題7.2:  Deployment の操作

Deployment は、前のラボで作業してきた監視ループオブジェクトです。Deployment は、Pod および ReplicaSet に宣言型の更新を提供し、一般的に一定の数のPodが作成されることを確認します。複数のPodが単一ノードにある可能性があります。Deploymentは、コンテナ化されたアプリケーションのロールアウトとスケーリングを管理するために使用される高レベルのリソースオブジェクトです。Deployment は、レプリカの数とコンテナイメージなど、アプリケーションの希望状態を説明します。Deployment が作成されるとき、Kubernetes は必要な ReplicaSet を自動的に作成して管理します。次に、アプリケーションの希望状態が満たされるように、必要なPod を作成および管理します。Deployment はローリング更新も提供します。これにより、ダウンタイムなくアプリケーションを新しいバージョンに更新できます。古いレプリカを新しいレプリカで段階的に置き換えることで実現されます。Kubernetesで Deploymentを使用することで、高可用性と信頼性を確保しながら、コンテナ化されたアプリケーションを簡単に管理およびスケーリングできます。  <br> 
<br>

**1.  YAML ファイルを作成することから始めます。この場合、kind は deployment に設定されます。命令型の方法を使用してYAML ファイルを生成できます。**
```
student@setX-cp:~$  kubectl create deploy webserver --image nginx:1.22.1 --replicas=2 \
--dry-run=client -o yaml | tee dep.yaml

student@setX-cp:~$ cat dep.yaml
```

![chap7-2](./pic/Chap7-2.png)


**2. 新しく形成されたDeployment を作成して検証します。クラスタに 2 つのレプリカの Pod が作成されるはずです。**
```
student@setX-cp:~$ kubectl create -f dep.yaml


deployment.apps/webserver created
```
```
student@setX-cp:~$ kubectl get deploy


NAME        READY   UP-TO-DATE   AVAILABLE   AGE
webserver   2/2     2            2           10s
```
```
student@setX-cp:~$ kubectl get pod 


NAME                         READY   STATUS    RESTARTS   AGE
webserver-6cbc654ddc-lssbm   1/1     Running   0          42s
webserver-6cbc654ddc-xpmtl   1/1     Running   0          42s  
```

**3. Pods 内で実行されているイメージを確認します。この情報を次のセクションで使用します。**
```
student@setX-cp:~$ kubectl describe pod webserver-6cbc654ddc-lssbm | grep Image:


Image: nginx:1.22.1
```

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter07/Lab7-3.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)

