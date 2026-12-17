# 課題7.4: DaemonSet の操作

DaemonSet は、ラボの残りの部分で作業してきた監視ループオブジェクトのような Deployment です。DaemonSet は、ノードがクラスタに追加されたときに Pod が作成されることを確認します。Deployment は一般的に一定数の Pod が作成されることのみを確認し、複数の Pod が単一ノードにある可能性があります。DaemonSet を使用することは、各ノードにアプリケーションがあることを確認するのに役立つ場合があります。特にハードウェアが頻繁に交換される可能性のある大規模なクラスタでは、メトリクスとログに役立つように。ノードがクラスタから削除された場合、DaemonSet は削除前に Pod がガベージコレクションされることを確認します。Kubernetes v1.12 以降、スケジューラが DaemonSet のデプロイメントを処理します。これは、特定の DaemonSetPod を持たないようにノードを設定できることを意味します。  <br>
このオートメーションの追加ステップは、ストレージが追加または削除されることが多い製品（ceph など）での使用に役立つ可能性があります。ただし、おそらくハードウェアのサブセット間でのみです。宣言されたリソース（メモリ、CPU またはボリューム）と一緒に使用する場合、複雑なデプロイメントを許可します。  <br>

<br>
 
v1.12 からは、DaemonSet のデプロイはスケジューラが管理するため、あるノードには特定のDaemonSet のPod を配置しないように設定することも可能になりました。  
この自動化の仕組みは、ceph のようなハードウェアの一部であるストレージの追加や削除を頻繁に行う製品に役立ちます。メモリ、CPU、Volume のように宣言的に割り当てるリソースと組み合わせることによって、複雑なデプロイも可能になります。  

**1. まず、YAML ファイルを作成しましょう。この場合は、kind をDaemonSet に設定します。作業を簡略化するために、事前に作成してあったrs.yamlファイルをコピーして、いくつかの修正を加えましょう。Replicas: 2 の行を削除します。**
```
student@setX-cp:~$ cp rs.yaml ds.yaml
student@setX-cp:~$ vim ds.yaml
```

![chap7-2](/uploads/64cb53689fa1b623f8737e19e53e9a46/chap7-2.png)

[ds.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter07/labfiles/ds.yaml)


**2. DaemonSet を作成し、状態を確認します。クラスタ内のノード1 つにつきPod が1 つあるはずです。**
```
student@setX-cp:~$ kubectl create -f ds.yaml

daemonset.apps/ds-one created
```
```
student@setX-cp:~$ kubectl get ds

NAME     DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
ds-one   2         2         2       2            2           <none>          1m
```
```
student@setX-cp:~$ kubectl get pod 

NAME           READY   STATUS    RESTARTS   AGE
ds-one-b1dcv   1/1     Running   0          2m  
ds-one-z31r4   1/1     Running   0          2m  
```

**3. Pod 内で実行しているイメージを確認しましょう。この情報は次のセクションで利用します。**
```
student@setX-cp:~$ kubectl describe po ds-one-b1dcv | grep Image:

Image: nginx:1.15.1
```

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter07/Lab7-5.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35)

