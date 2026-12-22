# 課題8.1: Helm とチャートでの作業

**概要**

Helmを利用すると、複雑な構成を容易にデプロイできます。これは、ベンダーが複数の要素から成るアプリケーションを一度の操作でデプロイする際に非常に便利です。Helmでは「チャート」と呼ばれるテンプレートファイルを用いて、必要なコンポーネントとその相互関係を定義します。TillerのようなローカルエージェントがAPIを介して、ユーザーの代わりにオブジェクトを作成します。いわば、「オーケストレーションのためのオーケストレーション」と言えるでしょう。  <br>
Helmのインストール方法にはいくつか種類があります。最新バージョンを利用する場合、ソースコードからビルドする必要があるかもしれません。ここでは、安定した比較的新しいバージョンをダウンロードして使用します。インストールが完了したら、チャートをデプロイして、クラスター上にMariaDBを構成します。  <br>
<br>
 
**[Helm のインストール]**
<br>
<br>

**1. コントロールプレーン ノードで wget を使用して圧縮された tar ファイルをダウンロードします。様々なバージョンは <https://github.com/helm/helm/releases/> で見つけることができます。**

```
student@setX-cp:~$ wget https://get.helm.sh/helm-v3.19.0-linux-amd64.tar.gz


<省略>
helm-v3.19.0-linux-amd64.tar.gz 100%[===================>] 17.18M--.-KB/s in 0.1s
2025-10-18 13:38:09 (101 MB/s)- ‘helm-v3.19.0-linux-amd64.tar.gz’ saved [16624839/16624839]
```

**2.  ファイルを展開して解凍します。**
```
student@setX-cp:~$ tar -xvf helm-v3.19.0-linux-amd64.tar.gz


linux-amd64/
linux-amd64/helm
linux-amd64/README.md
linux-amd64/LICENSE
```

**3. helm バイナリを/usr/local/bin/ディレクトリにコピーして、シェルサーチパス経由で使用可能にします。**
```
student@setX-cp:~$  sudo cp linux-amd64/helm /usr/local/bin/helm

```

**4.  Chartはアプリケーションをデプロイするためのファイルコレクションです。<https://github.com/kubernetes/charts/tree/master/stable> で入手可能な良い開始リポジトリがあります。ベンダーが提供する、または独自に作成できます。Helm ハブまたはMonocular のインスタンスで利用可能な安定したデータベースのChartsを現在検索します。リポジトリはしばしば変わるため、以下の出力は表示されるものと異なるかもしれません。**
```
student@setX-cp:˜$ helm search hub database


URL　
　　^^IAPP VERSION　　^^ICHART VERSION　　^^IDESCRIPTION
https://artifacthub.io/packages/helm/drycc/data...^^I1.0.2
^^I
^^IA PostgreSQL database used by Drycc Workflow.
https://artifacthub.io/packages/helm/drycc-cana...^^I1.0.0
^^I
^^IA PostgreSQL database used by Drycc Workflow.
https://artifacthub.io/packages/helm/camptocamp...^^I0.0.6
^^I1.0
^^IExpose services and secret to access postgres d...
https://artifacthub.io/packages/helm/cnieg/h2-d...^^I1.0.3
^^I1.4.199
^^IA helm chart to deploy h2-database

<省略>

```

**5. artifacthub.ioを検索することで見つけることが多い、様々なベンダーからリポジトリを追加することもできます。例えば、ealennは、echo プログラムを持っています。**
```
student@setX-cp:~$ helm repo add ealenn https://ealenn.github.io/charts


"ealenn" has been added to your repositories
```
```
student@setX-cp:~$  helm repo update


Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "ealenn" chart repository
Update Complete. Happy Helming!
```

**6. tester ツールをインストールします。--debug オプションは多くの出力を作成します。通常、出力はソフトウェアにアクセスする方法を示唆します。**
```
student@setX-cp:~$ helm upgrade -i tester ealenn/echo-server --debug


history.go:56: [debug] getting history for release tester
Release "tester" does not exist. Installing it now.
install.go:173: [debug] Original chart version: ""
install.go:190: [debug] CHART PATH: /home/student/.cache/helm/repository/echo-server-0.5.0.tgz
client.go:122: [debug] creating 4 resource(s)
NAME: tester

<省略>

```

**7. 新しく作成されたtester-echo-serverPod が実行していることを確認します。実行されていない場合は、問題を修正します。**
<br>

**8. 新しく作成されたサービスを探します。ClusterIP に curl を送信します。多くの情報が返されるはずです。**
```
student@setX-cp:~$  kubectl get svc


NAME               TYPE      CLUSTER-IP   EXTERNAL-IP PORT(S) AGE
kubernetes         ClusterIP 10.96.0.1    <none>      443/TCP 26h
tester-echo-server ClusterIP 10.98.252.11 <none>      80/TCP  11m
 
```
```
student@setX-cp:~$ curl 10.98.252.11


{"host":{"hostname":"10.98.252.11","ip":"::ffff:192.168.74.128","ips":
[]},"http":{"method":"GET","baseUrl":"","originalUrl":"/","protocol":
"http"},"request":{"params":{"0":"/"},"query":{},"cookies":{},"body":
{},"headers":{"host":"10.98.252.11","user-agent":"curl/7.58.0","accept":
"*/*"}},"environment":{"PATH":"/usr/local/sbin:/usr/local/bin:/usr/sbin:
/usr/bin:/sbin:/bin","TERM":"xterm","HOSTNAME":"tester-echo-server
786768d9f4-4zsz9","ENABLE__HOST":"true","ENABLE__HTTP":"true","ENABLE__
<省略>

```

**9. システムのChartの履歴を表示します。-a オプションを使用するとすべてのCharts（deleted と failed の試行を含む）が表示されます。**
```
student@setX-cp:~$  helm list


NAME    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                   APP VERSION
tester  default         1               2026-12-22 11:39:49.647872206 +0900 JST deployed        echo-server-0.5.0       0.6.0

```

**10. tester Chartを削除します。tester のリリースは見つかりません。**
```
student@setX-cp:~$ helm uninstall tester


release "tester" uninstalled
```
```
student@setX-cp:~$ helm list


NAME    NAMESPACE       REVISION        UPDATED STATUS  CHART   APP VERSION
```

**11. ダウンロードされたチャートを見つけます。ユーザーのホームディレクトリ下の圧縮tarball である必要があります。echo バージョンは多少異なる場合があります。**
```
student@setX-cp:~$ find $HOME -name *echo*


/home/student/.cache/helm/repository/echo-server-0.5.0.tgz
```

**12.  archiveディレクトリに移動して tarball を抽出します。中のファイルを見てください。**
```
student@setX-cp:~$ cd $HOME/.cache/helm/repository ; tar -xvf echo-server-*


echo-server/Chart.yaml
echo-server/values.yaml
echo-server/templates/_helpers.tpl
echo-server/templates/configmap.yaml
echo-server/templates/deployment.yaml
<省略>
```

**13. values.yamlファイルを確認して、設定できた値の一部を確認します。** 
```
student@setX-cp:~/.cache/helm/repository$ cat echo-server/values.yaml
```

**14. また、インストールに進む前に確認または変更するためにvalues ファイルをダウンロードできます。準備ができたら、別のリポジトリを追加し、Metrics Server チャートをダウンロードします。**
```
student@setX-cp:~/.cache/helm/repository$ helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/

student@setX-cp:~/.cache/helm/repository$ helm fetch metrics-server/metrics-server --untar

student@setX-cp:~/.cache/helm/repository$ cd metrics-server/

```

**15. チャートを見てみましょう。前のものと似ていることに気づくでしょう。:values.yaml: を読み進めます。デプロイする前に、values.yaml ファイルに変更を加えて–kubelet-insecure-tls 引数を含めます。**
```
student@setX-cp:~/.cache/helm/repository/metrics-server$ ls


Chart.lock Chart.yaml README.md charts ci files templates
values.schema.json values.yaml

```
```
student@setX-cp:~/.cache/helm/repository/metrics-server$ less values.yaml


# Default values for metrics-server.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.
image:
repository: registry.k8s.io/metrics-server/metrics-server
##

```

```
student@setX-cp:~/.cache/helm/repository/metrics-server$ vim values.yaml
```
![Chap8-1](./pic/Chap8-1.png)

[values.yaml](./labfiles/values.yaml)

**16. values.yamlファイルを使用してチャートをインストールします。出力を見て、Pod が実行していることを確認します。**
```
student@setXcp:~/.cache/helm/repository/metrics-server$ helm install metrics-server . -n kube-system


NAME: metrics-server
LAST DEPLOYED: Tue Oct 21 11:09:16 2025
NAMESPACE: kube-system
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
* Metrics Server
<省略>

```

**17. インストールされたメトリックスサーバーが正しく機能しており、メトリクスを表示できることを確認します。**
```
student@setX-cp:~/.cache/helm/repository/metrics-server$ kubectl get pods -n kube-system | grep metrics


metrics-server-799f7ccf68-b9t8d 1/1 Running 0 2m38s

```
```
student@setX-cp:~/.cache/helm/repository/metrics-server$ kubectl top nodes


NAME        CPU(cores) CPU(%) MEMORY(bytes) MEMORY(%)
set0-cp     202m       10%    1156Mi        14%
set0-worker 41m        2%     717Mi         9%

```

**18. Homeに戻っておきましょう。**
```
student@setX-cp:~/.cache/helm/repository/metrics-server$ cd ~
```


以上

[Next](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/Chapter08/Lab8-2.md)

[Top](https://github.com/hpeducationjapan/LFS458-1.35/blob/main/top/top.md)

