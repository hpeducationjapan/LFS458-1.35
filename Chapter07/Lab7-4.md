# 課題7.4: DaemonSet の操作

DaemonSetは、これまでの演習で扱ってきたDeploymentと同様の「監視ループ」を持つオブジェクトです。DaemonSetは、クラスターにノードが追加された際、そのノード上で確実にPodが作成されるようにします。一方、Deploymentは、クラスター全体で特定の数のPodが作成されることを保証するものであり、1つのノード上に複数のPodが配置されることもあります。DaemonSetを利用すれば、すべてのノードにアプリケーションを確実に配置できるため、メトリクス収集やログ記録といった用途に役立ちます。これは特に、ハードウェアが頻繁に入れ替わるような大規模なクラスターにおいて有効です。また、ノードがクラスターから削除される際には、DaemonSetによって、そのノード上のPodが削除（ガベージコレクション）されることが保証されます。Kubernetes v1.12以降、DaemonSetのデプロイはスケジューラーによって制御されるようになりました。これにより、特定のノードには特定のDaemonSetのPodを配置しないように設定することも可能になっています。  <br>
こうした自動化のステップは、Cephのようにストレージの追加や削除が頻繁に行われる環境（ただし、特定のハードウェア群に限定される場合が多い）において有用です。また、メモリ、CPU、ボリュームといったリソースを明示的に定義した上で利用すれば、複雑なデプロイメントも可能になります。 <br>

<br>
 
**1. まず、YAML ファイルを作成しましょう。この場合は、kind をDaemonSet に設定します。作業を簡略化するために、事前に作成してあったrs.yamlファイルをコピーして、いくつかの修正を加えましょう。Replicas: 2 の行を削除します。**
```
student@setX-cp:~$ cp rs.yaml ds.yaml
student@setX-cp:~$ vim ds.yaml
```

![chap7-3](./pic/Chap7-3.png)

[ds.yaml](./labfiles/ds.yaml)


**2. 新しく形成されたDaemonSet を作成して検証します。クラスタ内のノードごとに 1 つの Pod があるはずです。**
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

**3. Pods 内で実行されているイメージを確認します。この情報を次のセクションで使用します。**
```
student@setX-cp:~$ kubectl describe po ds-one-b1dcv | grep Image:

Image: nginx:1.22.1
```

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter07/Lab7-5.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)

