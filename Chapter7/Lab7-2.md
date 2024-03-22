# 課題7.2: Deployment の利用

Deployment は、これまでの演習で扱ってきたウォッチループ・オブジェクトです。Deployment は Pod と ReplicaSet の宣言的な更新を可能にし、一般的に指定された数の Pod が作成されることを保証します。いくつかの Pod は単一のノードに作成される場合もあります。Deployment はハイレベルなリソースオブジェクトで、コンテナ化されたアプリケーションのロールアウトおよびスケーリングを管理します。Deployment は、レプリカの数や利用するコンテナイメージといった、アプリケーションの望ましい状態を記述します。  
Deployment が作成されると、Kubernetes は自動的に必要な ReplicaSet を作成・管理します。ReplicaSet は、アプリケーションの望ましい状態を満たすよう、必要な Pod を作成・管理します。Deployment はローリングアップデートを提供し、古いレプリカを順に新しいもので置き換えることで、ダウンタイム無しでアプリケーションを新しいバージョンに更新することを可能にします。 
 
 Kubernetes にてDeployment を使うことで、コンテナ化されたアプリケーションを簡単に管理・スケールしながら高い可用性や信頼性を実現できます。   
<br>
 
v1.12 からは、DaemonSet のデプロイはスケジューラが管理するため、あるノードには特定のDaemonSet のPod を配置しないように設定することも可能になりました。  
この自動化の仕組みは、ceph のようなハードウェアの一部であるストレージの追加や削除を頻繁に行う製品に役立ちます。メモリ、CPU、Volume のように宣言的に割り当てるリソースと組み合わせることによって、複雑なデプロイも可能になります。  

**1. まず、YAML ファイルを作成しましょう。この場合は、kind をDaemonSet に設定します。作業を簡略化するために、事前に作成してあったrs.yamlファイルをコピーして、いくつかの修正を加えましょう。Replicas: 2 の行を削除します。**
```
student@setX-master:~$ cp rs.yaml ds.yaml
student@setX-master:~$ vim ds.yaml
```

![chap7-2](/uploads/64cb53689fa1b623f8737e19e53e9a46/chap7-2.png)

[ds.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.27/-/blob/main/Chapter7/labfiles/ds.yaml)


**2. DaemonSet を作成し、状態を確認します。クラスタ内のノード1 つにつきPod が1 つあるはずです。**
```
student@setX-master:~$ kubectl create -f ds.yaml

daemonset.apps/ds-one created
```
```
student@setX-master:~$ kubectl get ds

NAME     DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
ds-one   2         2         2       2            2           <none>          1m
```
```
student@setX-master:~$ kubectl get pod 

NAME           READY   STATUS    RESTARTS   AGE
ds-one-b1dcv   1/1     Running   0          2m  
ds-one-z31r4   1/1     Running   0          2m  
```

**3. Pod 内で実行しているイメージを確認しましょう。この情報は次のセクションで利用します。**
```
student@setX-master:~$ kubectl describe po ds-one-b1dcv | grep Image:

Image: nginx:1.15.1
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.27/-/blob/main/Chapter7/Lab7-3.md)
