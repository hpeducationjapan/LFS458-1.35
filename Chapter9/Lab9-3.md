課題9.3: Persistent Volume Claim (PVC) の作成
Pod が新しいPV を利用するためには、まずPersistent Volume Claim (PVC) を作成しなければなりません。
1. まず、既存のPVC があるかどうかを調べます。
student@lfs458-node-1a0a:~$ kubectl get pvc
No resources found in default namespace.
2. PVC を作成するためのYAML ファイルを作成しましょう。
student@lfs458-node-1a0a:~$ vim pvc.yaml
pvc.yaml
1 apiVersion: v1
2 kind: PersistentVolumeClaim
3 metadata:
4 name: pvc-one
5 spec:
6 accessModes:
7 - ReadWriteMany
8 resources:
9 requests:
10 storage: 200Mi
3. PVC を作成し、STATUS がBound になっていることを確認しましょう。サイズは200Mi を指定したにも関わらず、1Gi を利用し
ています。使用可能なPersistent Volume が1Gi のもののみだったためです。
student@lfs458-node-1a0a:~$ kubectl create -f pvc.yaml
persistentvolumeclaim/pvc-one created
student@lfs458-node-1a0a:~$ kubectl get pvc
NAME STATUS VOLUME CAPACITY ACCESSMODES STORAGECLASS AGE
pvc-one Bound pvvol-1 1Gi RWX 4s
4. PV が利用されているかどうかを確認するため、PV の状態を再確認しましょう。STATUS がBound になっているはずです。
student@lfs458-node-1a0a:~$ kubectl get pv
NAME CAPACITY ACCESSMODES RECLAIMPOLICY STATUS CLAIM
STORAGECLASS REASON AGE
pvvol-1 1Gi RWX Retain Bound default/pvc-one
5m
5. PVC を利用する新しいDeployment を作成しましょう。以前の課題で作成したDeployment のYAML ファイルをコピーし、
修正します。次のようにDeployment 名を変更し、一般的なspec に加え、containers: セクションの後半部分にvolumeMounts
の設定を追加します。volume 名は任意ですが、spec.template.spec.containers.< コンテナ>.volumeMounts.name と
spec.template.spec.volumes.< ボリューム>.name で一致させる必要があります。また、claimName に設定する値と同じ名前
のPVC が存在しなければなりません。volumes 行は、containers 行とdnsPolicy 行と同じインデントです。
student@lfs458-node-1a0a:~$ cp first.yaml nfs-pod.yaml
student@lfs458-node-1a0a:~$ vim nfs-pod.yaml
nfs-pod.yaml
1 apiVersion: apps/v1
2 kind: Deployment
3 metadata:
4 annotations:
5 deployment.kubernetes.io/revision: "1"
6 generation: 1
7 labels:
8 run: nginx
9 name: nginx-nfs
10 namespace: default
11 resourceVersion: "1411"
12 spec:
13 replicas: 1
14 selector:
15 matchLabels:
16 run: nginx
17 strategy:
18 rollingUpdate:
19 maxSurge: 1
20 maxUnavailable: 1
21 type: RollingUpdate
22 template:
23 metadata:
24 creationTimestamp: null
25 labels:
26 run: nginx
27 spec:
28 containers:
29 - image: nginx
30 imagePullPolicy: Always
31 name: nginx
32 volumeMounts:
33 - name: nfs-vol
34 mountPath: /opt
35 ports:
36 - containerPort: 80
37 protocol: TCP
38 resources: {}
39 terminationMessagePath: /dev/termination-log
40 terminationMessagePolicy: File
41 volumes: #<<-- この4 行
42 - name: nfs-vol
43 persistentVolumeClaim
44 claimName: pvc-one
45 dnsPolicy: ClusterFirst
46 restartPolicy: Always
47 schedulerName: default-scheduler
48 securityContext: {}
49 terminationGracePeriodSeconds: 30
6. 修正したファイルを利用してPod を作成しましょう。
student@lfs458-node-1a0a:~$ kubectl create -f nfs-pod.yaml
deployment.apps/nginx-nfs created
7. Pod の詳細を確認しましょう。DaemonSet のPod も起動しているかもしれません。
student@lfs458-node-1a0a:~$ kubectl get pods
NAME READY STATUS RESTARTS AGE
nginx-nfs-1054709768-s8g28 1/1 Running 0 3m
student@lfs458-node-1a0a:~$ kubectl describe pod nginx-nfs-1054709768-s8g28
Name: nginx-nfs-1054709768-s8g28
Namespace: default
Priority: 0
Node: lfs458-worker/10.128.0.5
< 省略>
Mounts:
/opt from nfs-vol (rw)
< 省略>
Volumes:
nfs-vol:
Type: PersistentVolumeClaim (a reference to a PersistentV...
ClaimName: pvc-one
ReadOnly: false
< 省略>
8. PVC の状態を一覧表示してみましょう。STATUS がBound になっているはずです。
student@lfs458-node-1a0a:~$ kubectl get pvc
NAME STATUS VOLUME CAPACITY ACCESS MODES STORAGECLASS AGE
pvc-one Bound pvvol-1 1Gi RWX 2m
