# 課題9.1: ConfigMap を作成する

**概要**

コンテナファイルは一時的ですが、一部のアプリケーションでは問題になる可能性があります。コンテナが再起動された場合、ファイルは失われます。さらに、Pod 内のコンテナ間でファイルを共有する方法が必要です。  

Volume は Pod 内のコンテナがアクセスできるディレクトリです。クラウドプロバイダーは、Pod のライフスパンより長く永続するボリュームを提供しており、AWS またはGCEボリュームを事前に入力してPodに提供するか、1つのPodから別のPodに転送できます。Ceph は、動的な永続ボリュームのもう1つの一般的なソリューションです。  

現在のDocker ボリュームと異なり、Kubernetes ボリュームは Pod のライフタイムを持ち、Pod 内のコンテナのライフタイムではありません。同じPod で異なるタイプのボリュームを同時に使用することもできます。ただし、ボリュームはネストされた方法でマウントすることはできません。各ボリュームには独自のマウントポイントが必要です。ボリュームは spec.volumes で宣言され、spec.containers.volumeMounts パラメーターでマウントポイントが宣言されます。各特定のボリュームタイプには、他の制限がある可能性があります。https://kubernetes.io/docs/concepts/storage/volumes/#types-of-volumes  

また、ConfigMap と連携します。これは基本的にキーと値のペアのセットです。このデータを Pod がアクセスでき、データを環境変数または構成データとして読み込めるようにできます。ConfigMap は Secret に似ていますが、base64 バイトエンコードされた配列ではありません。これらは文字列として保存され、シリアル化された形式で読み込めます。  
<br>
ConfigMap にデータを取り込む方法は3 つあります: リテラル値から、ファイルから、そしてディレクトリから取り込むことが可能です。  <br>
<br>

**1. プライマリカラーを含む ConfigMap を作成します。ConfigMap に取り込むファイルの一連を作成します。まず、primary ディレクトリを作成し、4 つのファイルで入力します。次に、ホームディレクトリに好きな色のファイルを作成します。**

```
student@setX-cp:~$ mkdir primary
student@setX-cp:~$ echo c > primary/cyan
student@setX-cp:~$ echo m > primary/magenta
student@setX-cp:~$ echo y > primary/yellow
student@setX-cp:~$ echo k > primary/black
student@setX-cp:~$ echo "known as key" >> primary/black
student@setX-cp:~$ echo blue > favorite
```

**2. これで、作成したファイルを使用してConfigMap を作成し、コマンドラインからのリテラル値を使用して入力します。**
```
student@setX-cp:~$ kubectl create configmap colors \
--from-literal=text=black \
--from-file=./favorite \
--from-file=./primar

configmap/colors created
```

**3. クラスタ内のデータがどのように構成されているかを表示します。yamlフォーマットを使用し、次にjson 出力タイプを使用してフォーマットを確認します。**
```
student@setX-cp:~$ kubectl get configmap colors

NAME     DATA   AGE
colors   6      30s
```
```
student@setX-cp:~$ kubectl get configmap colors -o yaml

apiVersion: v1
data:
  black: |
    k
    known as key
  cyan: |
    c
  favorite: |
    blue
  magenta: |
    m
  text: black
  yellow: |
    y
kind: ConfigMap
< 省略>
```

**4. これで、ConfigMap を使用する Pod を作成できます。この場合、特定のパラメーターが環境変数として定義されています。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/simpleshell.yaml .

student@setX-cp:~$ vim simpleshell.yaml
```
![chap9-1](./Chap9-1.png)

[simpleshell.yaml](./labfiles/simpleshell-0.yaml)


**5. Pod を作成し、環境変数を表示します。パラメーターを表示した後、終了してPodを削除します。**
```
student@setX-cp:~$ kubectl create-f simpleshell.yaml

pod/shell-demo created
```
```
student@setX-cp:~$ kubectl exec shell-demo -- /bin/bash -c 'echo $ilike'

blue
```
```
student@setX-cp:~$ kubectl delete pod shell-demo

pod "shell-demo" deleted
```

**6.  ファイルのすべての変数を環境変数として含めることもできます。前のenv: セクションをコメントアウトし、少し異なる envFromをファイルに追加します。新しいコードと古いコードを同時に持つと、違いを確認および理解するのに役立ちます。Podを再作成し、すべての変数をチェックし、Pod を再度削除します。これらは環境変数の出力全体に分散して見つかります。**
```
student@setX-cp:~$ vim simpleshell.yaml
```
![chap9-2](./Chap9-2.png)

[simpleshell.yaml](./labfiles/simpleshell-1.yaml)

```
student@setX-cp:~$ kubectl create -f simpleshell.yaml

pod/shell-demo created
```
```
student@setX-cp:~$ kubectl exec shell-demo -- /bin/bash -c 'env'

black=k
known as key

KUBERNETES_SERVICE_PORT_HTTPS=443
cyan=c
< 省略>
```
```
student@setX-cp:~$ kubectl delete pod shell-demo

pod "shell-demo" deleted
```

**7. ConfigMap は YAML ファイルからも作成できます。車を説明するいくつかのパラメーターを使用して 1 つを作成します。**
```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/car-map.yaml .

student@setX-cp:~$ vim car-map.yaml
```
![chap9-3](./Chap9-3.png)

[car-map.yaml](./labfiles/car-map.yaml)


**8. CConfigMap を作成し、設定を確認します。**
```
student@setX-cp:~$ kubectl create -f car-map.yaml

configmap/fast-car created
```
```
student@setX-cp:~$ kubectl get configmap fast-car -o yaml
```

![chap9-4](./Chap9-4.png)


**9. これで、ConfigMap をマウントされたボリュームとして Pod で利用できるようにします。前の環境設定をコメントアウトし、以下の新しいセクションを追加できます。containers: と volumes: エントリは同じ数のスペースでインデントされています。**
```
student@setX-cp:~$ vim simpleshell.yaml
```
![chap9-5](./Chap9-5.png)

[simpleshell.yaml](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/labfiles/simpleshell-2.yaml)


**10. Pod を再作成しましょう。Volume がマウントされていることと、Volume 内のあるファイルの内容を確認します。ファイルは改行を含んでいないため、次のプロンプトはShelby という出力と同じ行に表示される可能性があります。**
```
student@setX-cp:~$ kubectl create -f simpleshell.yaml

pod "shell-demo" created
```
```
student@setX-cp:~$ kubectl exec shell-demo -- /bin/bash -c 'df -ha |grep car'

/dev/vda2        99G  8.0G   87G   9% /etc/cars
```
```
student@setX-cp:~$ kubectl exec shell-demo -- /bin/bash -c 'cat /etc/cars/car.trim'

Shelby　# に続いてあなたのプロンプトが表示されます。
```

**11. 利用していたPod とConfigMap を削除しましょう。**
```
student@setX-cp:~$ kubectl delete pods shell-demo

pod "shell-demo" deleted
```
```
student@setX-cp:~$ kubectl delete configmap fast-car colors

configmap "fast-car" deleted  
configmap "colors" deleted
```
  

以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/Lab8-2.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35)

