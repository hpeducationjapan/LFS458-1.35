# 課題9.3: CoreDNS を扱う

**1. CoreDNS によって、IP アドレスの代わりにホスト名を利用することが可能です。少し前の手順でservice-lab NodePort を
Accounting namespace に作成しました。Ubuntu を使ってテスト用の新しいPod を作成します。作成するPod はnettool とい
う名前にします。**
```
student@master:~$ vim nettool.yaml
```

![chap9-3](/uploads/1193e8e39d44c1908f58f0f0b723955d/chap9-3.png)

[nettool.yaml](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.19/-/blob/master/Chapter9/labfiles/nettool.yaml)


**2. Pod を確認します。Pod を管理するDeployment コントローラがまだ起動しているため、新しいPod がすぐに起動しているはずです。**
```
student@lfs458-node-1a0a:~$ kubectl -n accounting get pods
```
NAME READY STATUS RESTARTS AGE  
nginx-one-74dd9d578d-ddt5r 1/1 Running 0 1m  
nginx-one-74dd9d578d-hfzml 1/1 Running 0 1m  

**3. Deployment にLabel も付けたので、accounting namespace でDeployment を確認してみましょう。**
```
student@lfs458-node-1a0a:~$ kubectl -n accounting get deploy --show-labels
```
NAME READY UP-TO-DATE AVAILABLE AGE LABELS  
nginx-one 2/2 2 2 10m system=secondary  

**4. Label を指定してDeployment を削除しましょう。**
```
student@lfs458-node-1a0a:~$ kubectl -n accounting delete deploy -l system=secondary
```
deployment.apps "nginx-one" deleted  

**5. セカンダリノードからLabel を削除しましょう。ここでの書式は、削除したいキー（この場合はsystem）の直後にマイナス記号を付けます。**
```
student@lfs458-node-1a0a:~$ kubectl label node lfs458-worker system-
```
node lfs458-worker labeled  


以上
