# 課題8.3: Kustomize での作業

<br>  

**1. Kustomize は、kubectl CLI に組み込まれている Kubernetes 構成をカスタマイズするためのツールです。**
```
student@setX-cp:~$ kubectl kustomize --help


Build a set of KRM resources using a 'kustomization.yaml' file. The DIR argument must be a path to a directory 
containing 'kustomization.yaml', or a git repository URL with a path suffix specifying same with respect to the repository root. If DIR is omitted, '.' is assumed.

Examples:
# Build the current working directory
kubectl kustomize
...
<省略>

```

**2. ディレクトリ構造を作成し、リソースファイルを適切なディレクトリにコピーします。**
```
student@setX-cp:˜$ mkdir -p myapp/base myapp/overlays/dev myapp/overlays/prod

student@setX-cp:~$  tree myapp


myapp
|--base
|-- overlays
    |-- dev
    |-- prod
```

**3.  Solutions ディレクトリから適切なリソース yaml ファイルを上記で作成されたディレクトリ構造にコピーします。**
```
student@setX-cp:~$ cp /home/student/LFS458-JP/SOLUTIONS/s_08/*.yaml-base myapp/base/

student@setX-cp:~$ cp /home/student/LFS458-JP/SOLUTIONS/s_08/*.yaml-dev myapp/overlays/dev

student@setX-cp:~$ cp /home/student/LFS458-JP/SOLUTIONS/s_08/*.yaml-prod myapp/overlays/prod

student@setX-cp:~$ tree myapp


myapp
|-- base
|   |
|   |-- deployment.yaml-base
|   |-- kustomization.yaml-base
|   |-- service.yaml-base
|-- overlays
    |-- dev
    |   |-- deployment-patch.yaml-dev
    |   |-- kustomization.yaml-dev
    |   |-- service-patch.yaml-dev
    |-- prod
        |-- deployment-patch.yaml-prod
        |-- kustomization.yaml-prod
        |-- service-patch.yaml-prod

5 directories, 9 files
```

**4.  ベースディレクトリのマニフェストファイルの名前を変更します。**
```
student@setX-cp:~$ cd myapp/base

student@setX-cp:~/myapp/base$ for file in *.yaml-base; do mv "$file" "${file/-base/}"; done

student@setX-cp:~/myapp/base$ ls *.yaml


deployment.yaml kustomization.yaml service.yaml

```

**5.  overlays/dev ディレクトリのマニフェストファイルの名前を変更します。**
```
student@setX-cp:~/myapp/base$ cd ../overlays/dev/

student@setX-cp:~/myapp/overlays/dev$ for file in *.yaml-dev; do mv "$file" "${file/-dev/}"; done

student@setX-cp:~/myapp/overlays/dev$ ls *.yaml


deployment-patch.yaml kustomization.yaml service-patch.yaml

```

**6. overlays/prod ディレクトリのマニフェストファイルの名前を変更します。**
```
student@setX-cp:~/myapp/overlays/dev$ cd ../prod

student@setX-cp:~/myapp/overlays/prod$ for file in *.yaml-prod; do mv "$file" "${file/-prod/}"; done

student@setX-cp:~/myapp/overlays/prod$ ls *.yaml


deployment-patch.yaml kustomization.yaml service-patch.yaml
```

**7. ファイルとディレクトリ構造が以下の出力と一致することを確認します。**
```
student@setX-cp:~/myapp/overlays/prod$ cd

student@setX-cp:~$ tree myapp


myapp
|-- base
|   |-- deployment.yaml
|   |-- kustomization.yaml
|   |-- service.yaml
|-- overlays
    |-- dev
    |   |-- deployment-patch.yaml
    |   |-- kustomization.yaml
    |   |-- service-patch.yaml
    |-- prod
        |-- deployment-patch.yaml
        |-- kustomization.yaml
        |-- service-patch.yaml
        
5 directories, 9 files
```

**8. ベースディレクトリの kustomization.yaml マニフェストファイルに、作成する必要があるリソースの詳細と、メタデータ注入および名前変更に関する追加情報が含まれています。**
```
student@setX-cp:~$ vim myapp/base/kustomization.yaml

```
![Chap8-3](./pic/Chap8-3.png)

[kustomization.yaml](./labfiles/kustomization.yaml-base)


**9. 構成をビルドして、クラスタに適用する前に出力をプレビューします。ベースリソース設定は基礎として使用され、特定の環境向けにビルドするときに環境固有の変更が適用されます。**
```
student@setX-cp:~$ kubectl kustomize myapp/base

student@setX-cp:~$ kubectl kustomize myapp/overlays/dev

student@setX-cp:~$ kubectl kustomize myapp/overlays/prod

```

**10. 検証されたら、kubectl と-k オプションを使用して構成をクラスタに適用できます。**
```
student@setX-cp:~$ kubectl apply -k myapp/base/


service/lf-myapp created
deployment.apps/lf-myapp created
```

**11. リソースが正しくデプロイされたこと、および kustomization.yaml に従ってメタデータが注入されたことを確認します。**
```
student@setX-cp:~$ kubectl get all -l company=linux-foundation


NAME                          READY STATUS  RESTARTS AGE
pod/lf-myapp-5b68c7d779-ngsq4 1/1   Running 0        3m23s


NAME             TYPE      CLUSTER-IP    EXTERNAL-IP PORT(S) AGE
service/lf-myapp ClusterIP 10.104.21.181 <none>      80/TCP  3m23s

NAME                     READY UP-TO-DATE AVAILABLE AGE
deployment.apps/lf-myapp 1/1   1          1         3m23s

NAME                                DESIRED CURRENT READY AGE
replicaset.apps/lf-myapp-5b68c7d779 1       1       1     3m23s
```

**12. 同様に、残りの構成にもパッチを適用できます。**
```
student@setX-cp:~$ kubectl apply -k myapp/overlays/dev/


service/dev-lf-myapp created
deployment.apps/dev-lf-myapp created
```

**13. overlays/dev ディレクトリに存在するマニフェストファイルに従って、リソースが設定されていることを確認します。**  <br>

**14. リソースを削除してクリーンアップします。**
```
student@setX-cp:~$ kubectl delete -k myapp/overlays/dev/


service "dev-lf-myapp" deleted from default namespace
deployment.apps "dev-lf-myapp" deleted from default namespace
```


以上  


[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
