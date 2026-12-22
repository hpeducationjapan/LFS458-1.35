# 課題9.2: 永続NFSボリューム(PV)の作成

まずNFS サーバーを展開します。テスト後、コンテナがクレームできるように永続NFSボリュームを作成します。  

**1. コントロールプレーンノードにNFS サーバをインストールします。**
```
student@setX-cp:~$ sudo apt-get update && sudo apt-get install -y nfs-kernel-server

< 省略>
```

**2. 共有するディレクトリを作成して入力します。また、/tmp/ と同様のアクセス許可を付与します。**
```
student@setX-cp:~$ sudo mkdir /opt/sfw
student@setX-cp:~$ sudo chmod 1777 /opt/sfw/
student@setX-cp:~$ sudo bash -c 'echo software > /opt/sfw/hello.txt'
```

**3. NFS サーバーファイルを編集して、新しく作成されたディレクトリを共有します。この場合、すべてでディレクトリを共有します。後のステップでsnoop を使用して、インバウンドリクエストを確認し、ファイルをより狭い範囲に更新できます。**
```
student@setX-cp:~$ sudo vim /etc/exports

以下を追加

/opt/sfw/ *(rw,sync,no_root_squash,subtree_check)
```  

**4. /etc/exportsを再度読み込みます。**
```
student@setX-cp:~$ sudo exportfs -ra
```

**5. ワーカノードから共有ディレクトリをマウントできることを確認します。**

**ワーカーノードで実施**
```
student@setX-worker:~$ sudo apt-get -y install nfs-common

< 省略>
```
```
student@setX-worker:~$ showmount -e k8scp

Export list for k8scp:  
/opt/sfw *
```
```
student@setX-worker:~$ sudo mount k8scp:/opt/sfw /mnt
student@setX-worker:~$ ls -l /mnt

total 4  
-rw-r--r-- 1 root root 9 Sep 28 17:55 hello.txt 
``` 

**6. コントロールプレーンノードに戻り、kind, PersistentVolume というオブジェクトの YAML ファイルを作成します。コントロールプレーンサーバーのホスト名と前のステップで作成したディレクトリを使用します。構文のみがチェックされ、不正な名前またはディレクトリはエラーを生成しません。ただし、リソースを使用するPodは開始しません。accessModes は現在実際のアクセスに影響を与えず、通常はラベルとして使用されます。**

**コントロールプレーンノードで実施**

```
student@setX-cp:˜$ cp /home/student/LFS458-JP/SOLUTIONS/s_09/PVol.yaml .

student@setX-cp:~$ vim PVol.yaml
```
![chap9-6](./pic/Chap9-6.png)

[PVol.yaml](./labfiles/PVol-0.yaml)


**7.  永続ボリュームを作成し、その作成を確認します。**
```
student@setX-cp:~$ kubectl create -f PVol.yaml

persistentvolume/pvvol-1 created
```
```
student@setX-cp:~$ kubectl get pv

NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   REASON   AGE
pvvol-1   1Gi        RWX            Retain           Available                                   4s
```

以上  

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter09/Lab9-3.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)
