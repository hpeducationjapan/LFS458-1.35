# Kubernates Administration Lab
<br>

[キーファイル](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/key1.zip)


<TeraTermの場合>  
TeraTermを実行  
ホスト:各受講者ごとのグローバルIPアドレス  
サービス  
●SSH  
[OK]  
セキュリティ警告 [続行]  
指定されたユーザー名と取得した秘密鍵ファイルを用いてログイン  
ユーザ名：student  
●RSA/DSA/ECDSA/ED25519鍵を使う  
[秘密鍵] 入手した「key1.pem」を指定  
[OK]  


<PuTTYの場合>  
PuTTYを実行  
左側Category:  
Session  
Host Name:各受講者ごとのグローバルIPアドレス  
Port:22  

左側Category:  
Connection  
SSH  
　Auth  
  Private key file for authentication:  
  [Browse] 入手した「key1.ppk」を指定  
　[Open]  
  login as: student  

＜補足＞  
SSH接続時、studentユーザーで、鍵を使用した認証を行いますが、  
studentユーザーのパスワードは「password」です。  
sudo -i でrootユーザーになりかわるときにも、「password」を入力します。  


## Chapter02 Kubernetes の基本
[・Chapter02-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter2/Lab2.md)  
## Chapter03 インストールと設定
[・Chapter03-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter03/Lab3-1.md)  
[・Chapter03-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter03/Lab3-1.md)  
[・Chapter03-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter03/Lab3-3.md)  
[・Chapter03-Lab4](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter03/Lab3-4.md)  
[・Chapter03-Lab5](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter03/Lab3-5.md)  
## Chapter04 Kubernetes アーキテクチャ  
[・Chapter04-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter04/Lab4-1.md)  
[・Chapter04-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter04/Lab4-2.md)  
[・Chapter04-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter04/Lab4-3.md)  
## Chapter05 API とアクセス  
[・Chapter05-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter05/Lab5-1.md)  
[・Chapter05-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter05/Lab5-2.md)  
## Chapter06 API オブジェクト  
[・Chapter06-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter06/Lab6-1.md)  
[・Chapter06-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter06/Lab6-2.md)  
[・Chapter06-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter06/Lab6-3.md)  
## Chapter07 Deployment による状態管理  
[・Chapter07-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter07/Lab7-1.md)  
[・Chapter07-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter7/Lab7-2.md)  
[・Chapter07-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter07/Lab7-3.md)  
[・Chapter07-Lab4](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter7/Lab7-4.md)  
[・Chapter07-Lab5](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter07/Lab7-5.md)   
## Chapter08 Volume と Data  
[・Chapter08-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter08/Lab8-1.md)  
[・Chapter08-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter08/Lab8-2.md)  
[・Chapter08-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter08/Lab8-3.md)  
[・Chapter08-Lab4](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter08/Lab8-4.md)  
## Chapter09 Service  
[・Chapter09-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter09/Lab9-1.md)  
[・Chapter09-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter09/Lab9-2.md)  
[・Chapter09-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter09/Lab9-3.md)  
[・Chapter09-Lab4](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter09/Lab9-4.md)  
## Chapter10 Helm  
[・Chapter10-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter10/Lab10-1.md)    
## Chapter11 Ingress  
[・Chapter11-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter11/Lab11-1.md)  
[・Chapter11-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter11/Lab11-2.md)  
## Chapter12 スケジューリング  
[・Chapter12-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter12/Lab12-1.md)  
[・Chapter12-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter12/Lab12-2.md)  
## Chapter13 ロギングとトラブルシューティング  
[・Chapter13-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter13/Lab13-1.md)  
[・Chapter13-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter13/Lab13-2.md)  
[・Chapter13-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter13/Lab13-3.md)  
## Chapter14 Custom Resource Definition  
[・Chapter14-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter14/Lab14-1.md)  
## Chapter15 セキュリティ  
[・Chapter15-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter15/Lab15-1.md)  
[・Chapter15-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter15/Lab15-2.md)  
[・Chapter15-Lab3](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter15/Lab15-3.md)  
## Chapter16 High Availability  
[・Chapter16-Lab1](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter16/Lab16-1.md)  
[・Chapter16-Lab2](https://gitlab.com/hpe-education-japan/kubernetes-administration-1.35/-/blob/main/Chapter16/Lab16-2.md)  




