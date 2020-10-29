# 課題9.1: ConfigMap の作成

**概要**

アプリケーションの中には、コンテナファイルが短命であることが問題となるものもあります。例えば、ファイルは、コンテナを再起動する際に消えてしまいます。また、Pod 内のコンテナ間でファイルを共有する手段も必要になります。  
Volume はPod 内のコンテナがアクセスできるディレクトリです。クラウドプロバイダはPod のライフタイムより長く残るVolumeを提供しているため、AWS やGCE のVolume を事前にデータを格納した状態でPod に提供することや、1 つのPod から他のPod へVolume を移動することも可能です。Ceph も動的かつ永続的なVolume を実現するためのソリューションとして好評です。  

現在のDocker Volume とは異なり、Kubernetes のVolume は、Pod 内のコンテナではなくPod と同じライフタイムを持っています。また、同じPod 内で異なる種類のVolume を同時に利用することは可能ですが、Volume をネストする形でマウントすることはできません。それぞれのVolume に各自のマウントポイントが必要です。Volume はspec.volumes を用いて定義し、マウントポイントはspec.containers.volumeMounts パラメータを用いて定義します。Volume は現在24 種類あり、種類によっては他の制限がある可能性もあります。  
https://kubernetes.io/docs/concepts/storage/volumes/#types-of-volumes  

キーと値のペアの集合といえるConfigMap も利用します。このデータは、環境変数として、もしくは設定データとしてPod が読み込めるように提供できます。ConfigMap はbase64 でエンコードした配列ではありませんが、Secret と似ています。文字列として格納し、シリアル化した状態で読むことが可能です。  
<br>
<br>
ConfigMap にデータを取り込む方法は3 つあります: リテラル値から、ファイルから、そしてディレクトリから取り込むことが可能です。  

**1. データに色を含むConfigMap を作成しましょう。ConfigMap に取り込むためのファイルを作成します。まず、primary というディレクトリを作成し、4 つのファイルを作成します。次に、ホームディレクトリ内にあなたが好きな色を含むファイルを作成します。**

例では"blue" です。
```
student@lfs458-node-1a0a:~$ mkdir primary
student@lfs458-node-1a0a:~$ echo c > primary/cyan
student@lfs458-node-1a0a:~$ echo m > primary/magenta
student@lfs458-node-1a0a:~$ echo y > primary/yellow
student@lfs458-node-1a0a:~$ echo k > primary/black
student@lfs458-node-1a0a:~$ echo "known as key" >> primary/black
student@lfs458-node-1a0a:~$ echo blue > favorite
```

**2. 作成したファイルとリテラル値を含むConfigMap を作成します。**
```
student@lfs458-node-1a0a:~$ kubectl create configmap colors --from-literal=text=black --from-file=./favorite --from-file=./primary/
```
configmap/colors created  

**3. ConfigMap が保存されていることを確認します。まずyaml フォーマットで出力し、内容を確認します。-o json オプションを使ってjson フォーマットで出力することも可能です。**
```
student@lfs458-node-1a0a:~$ kubectl get configmap colors
```
NAME DATA AGE  
colors 6 30s  
```
student@lfs458-node-1a0a:~$ kubectl get configmap colors -o yaml
```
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

**4. 次に、ConfigMap を利用するPod を作成しましょう。ここでは環境変数ilike にConfigMap のデータを設定しています。**
```
student@lfs458-node-1a0a:~$ vim simpleshell.yaml
```
![chap9-1](/uploads/5515fca0f09300225dcdb284511eac8b/chap9-1.png)

[simpleshell.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter9/labfiles/simpleshell-0.yaml)


**5. Pod を作成し、環境変数を確認しましょう。パラメータを確認後、Pod からexit し、Pod を削除します。**
```
student@lfs458-node-1a0a:~$ kubectl create -f simpleshell.yaml
```
pod/shell-demo created  
```
student@lfs458-node-1a0a:~$ kubectl exec shell-demo -- /bin/bash -c 'echo $ilike'
```
blue  
```
student@lfs458-node-1a0a:~$ kubectl delete pod shell-demo
```
pod "shell-demo" deleted  

**6. ConfigMap のすべてのデータを環境変数として含むことも可能です。env: の段落をコメントアウトし、envFrom を追加します。前の設定と新しい設定を比較してみましょう。違いを理解するのに役立ちます。Pod を再作成し、すべての変数を確認してから、Pod を削除します。環境変数の出力にConfigMap に設定したすべてのデータが含まれているはずです。**
```
student@lfs458-node-1a0a:~$ vim simpleshell.yaml
```
![chap9-2](/uploads/c380504fe35fc825e3dbec88457174a9/chap9-2.png)

[simpleshell.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter9/labfiles/simpleshell-1.yaml)

```
student@lfs458-node-1a0a:~$ kubectl create -f simpleshell.yaml
```
pod/shell-demo created  
```
student@lfs458-node-1a0a:~$ kubectl exec shell-demo -- /bin/bash -c 'env'
```
black=k  
known as key  
KUBERNETES_SERVICE_PORT_HTTPS=443  
cyan=c  
< 省略>  
```
student@lfs458-node-1a0a:~$ kubectl delete pod shell-demo
```
pod "shell-demo" deleted  

**7. ConfigMap をYAML ファイルから作成することも可能です。車を定義するパラメータを含むYAML ファイルを作成しましょう。**
```
student@lfs458-node-1a0a:~$ vim car-map.yaml
```
![chap9-3](/uploads/12846eee335f003f3c4ecfbc27fe7d4b/chap9-3.png)

[car-map.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter9/labfiles/car-map.yaml)


**8. ConfigMap を作成しましょう。それから設定を検証しましょう。**
```
student@lfs458-node-1a0a:~$ kubectl create -f car-map.yaml
```
configmap/fast-car created  
```
student@lfs458-node-1a0a:~$ kubectl get configmap fast-car -o yaml
```

![chap9-4](/uploads/3dc86f0c21dfe62bf962989d5e6a831e/chap9-4.png)


**9. 次に、ConfigMap のデータをPod 内のコンテナにVolume としてマウントします。以前の環境設定をコメントアウトし、次の設定を追加します。containers: とvolumes: の行は、同じインデント幅です。**
```
student@lfs458-node-1a0a:~$ vim simpleshell.yaml
```
![chap9-5](/uploads/c1bd8a3ff10f53e3137a990651889436/chap9-5.png)

[simpleshell.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration/-/blob/master/Chapter9/labfiles/simpleshell-2.yaml)


**10. Pod を再作成しましょう。Volume がマウントされていることと、Volume 内のあるファイルの内容を確認します。ファイルは改行を含んでいないため、次のプロンプトはShelby という出力と同じ行に表示される可能性があります。**
```
student@lfs458-node-1a0a:~$ kubectl create -f simpleshell.yaml
```
pod "shell-demo" created  
```
student@lfs458-node-1a0a:~$ kubectl exec shell-demo -- /bin/bash -c 'df -ha |grep car'
```
/dev/root 9.6G 3.2G 6.4G 34% /etc/cars  
```
student@lfs458-node-1a0a:~$ kubectl exec shell-demo -- /bin/bash -c 'cat /etc/cars/car.trim'
```
Shelby　に続いてあなたのプロンプトが表示されます。  

**11. 利用していたPod とConfigMap を削除しましょう。**
```
student@lfs458-node-1a0a:~$ kubectl delete pods shell-demo
```
pod "shell-demo" deleted  
```
student@lfs458-node-1a0a:~$ kubectl delete configmap fast-car colors
```
configmap "fast-car" deleted  
configmap "colors" deleted  

以上
