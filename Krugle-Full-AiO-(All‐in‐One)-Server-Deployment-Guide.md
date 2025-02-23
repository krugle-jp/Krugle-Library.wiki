# Krugle Full AiO (All-in-One) サーバー展開ガイド

バージョン:

- Krugle Enterprise Search: 6.2.4
- KrugleAI: 0.6.1

---

## 目次

- [Krugle Full AiO (All-in-One) サーバー展開ガイド](#krugle-full-aio-all-in-one-サーバー展開ガイド)
  - [目次](#目次)
  - [インストール](#インストール)
    - [前提条件](#前提条件)
      - [最低ハードウェア仕様](#最低ハードウェア仕様)
      - [必須ライブラリ](#必須ライブラリ)
    - [アップグレードの場合](#アップグレードの場合)
    - [インストーラーの実行](#インストーラーの実行)
  - [構成](#構成)
  - [アンインストール](#アンインストール)
  - [サービス管理](#サービス管理)
    - [Krugleサービスの開始](#krugleサービスの開始)
    - [Shastaサービスの開始](#shastaサービスの開始)
    - [Krugleサービスの停止](#krugleサービスの停止)
    - [Shastaサービスの停止](#shastaサービスの停止)
  - [ログ](#ログ)
    - [Krugle Search](#krugle-search)
    - [SCMI](#scmi)
    - [KrugleAI](#krugleai)
    - [Shasta](#shasta)


## インストール

### 前提条件

#### 最低ハードウェア仕様

- CPU: 16コア以上　※NVIDIA GPU搭載サーバの場合は8コア以上
- ディスク:  
  - / ~500GB - システムボリューム
  - /data ~2TB - データボリューム
- RAM: >32 GB
- OS: Ubuntu Server 20.04/22.04/24.04 x86 64bit または RHEL 8.x/9.x x86 64bit

> 注記

- クローリング対象の総ボリュームの2倍の容量を`/data`ディレクトリに割り当てることを推奨します。
- パフォーマンス向上のため、ディスクにはSSDドライブを推奨します。
- 各サーバーモジュールはDockerイメージとして提供されます。
- HTTPS用のサーバー証明書(.crt/.key)を準備してください。

> AWS EC2利用の最小構成

GPU搭載の場合
　AMI: Deep Learning OSS Nvidia Driver AMI GPU PyTorch 2.5 (Ubuntu 22.04) 
　EC2: g4dn.2xlarge 以上

GPU非搭載の場合：
　AMI: ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-xxx~
　EC2: c5a.8xlarge 以上

#### 必須ライブラリ

1. インストーラーはrootユーザーとして、またはsudo権限で実行する必要があります。

2. インストーラーを実行する前に、以下のツールをインストールする必要があります。

Ubuntuの場合:

- systemd
- tar
- ufw
- tee

```shell
% sudo apt update
% sudo apt install systemd tar ufw tee -y
```

RHEL/CentOSの場合:

- systemd
- tar
- firewalld
- tee

```shell
% sudo yum update
% sudo yum install systemd tar firewalld tee -y
```

3. 設定ファイルを編集するために、`vim`などのテキストエディタをインストールする必要があるかもしれません。

4. ファイアウォールサービスが開始されていることを確認してください。

Ubuntuの場合:

```shell
% sudo systemctl enable ufw
% sudo systemctl start ufw
% sudo ufw --force enable
```

```shell
% sudo ufw status
```

`Status: active`と表示される場合、ufwファイアウォールが有効になっています。

SSHでサーバーにアクセスする場合、ポート22が許可されていることを確認することが重要です。

```shell
% sudo ufw allow 22
% sudo ufw reload
```

RHEL/CentOSの場合:

```shell
% sudo systemctl enable firewalld
% sudo systemctl start firewalld
    
% sudo firewall-cmd --zone=public --add-port=22/tcp --permanent
% sudo firewall-cmd --reload
```

6. `$PATH`変数に`/usr/local/bin`が含まれていることを確認してください。

---



## アップグレードの場合

インストール開始前に以下の手順で旧バージョンのアンインストールをしてください。

1. 管理画面のプロジェクト一覧画面から'Mass Export'でクロール設定のバックアップを取得

2. '/opt/krugle/scmi/data/’以下のファイルを一時退避　
```shell
% mkdir /tmp/backup/
% mv /opt/krugle/scmi/data/ /tmp/backup/
```
 バージョンアップ終了後に/opt/krugle/scmi/data以下に戻してください。

3. 前バージョンのインストーラーを削除
```shell
% rm -rf /root/krugle-aio-installer/
```

4. Krugleサービスの停止
```shell
% sudo systemctl stop krugle
% sudo systemctl shasta
```

5. 旧バージョンのアンインストール
```shell
% cd /opt/krugle
% bash ./uninstall.sh
```
Krugleデータを削除するかを選択できます。(デフォルト:N = 保持)

```shell
Do you want to keep Krugle data on the server or remove it? Please make your decision carefully.
Remove Krugle data? (Y/N, default: N): 
```

6. サーバーのリスタート
```shell
% sudo reboot
```

---


### インストーラーの実行

1. **インストーラーをダウンロードする**

Krugle Full AiOインストーラーをKrugleダウンロードウェブサイトからダウンロードしてください（詳細についてはKrugleサポートチームにお問い合わせください）。

2. **インストーラーを展開する**

```shell
% tar -zxf ./Krugle-AiO-installer-*.tgz
```

3. **SSL設定**

**Krugleの使用にはHTTPSが必要です。**

PEM形式の証明書ファイル`krugle-aio-installer/krugle/kng/kse/ssl/server.crt`およびキー ファイル`krugle-aio-installer/krugle/kng/kse/ssl/server.key`を編集/置換して、独自の証明書とキーにしてください。

※自己証明書を使用される場合、以下の手順を例に証明書を作成／配置してください。
```shell
% cd krugle-aio-installer/krugle/kng/kse/ssl
% openssl req -newkey rsa:4096 -nodes -sha256 -keyout server.key -x509 -days 3650 -out server.crt
```

4. **インストーラーを実行する**

```shell
% cd krugle-aio-installer/
% sudo ./install.sh
```

Krugleサービスは`/opt/krugle`にインストールされ、Krugleデータは`/data/krugle`に配置されます。

1. **Krugleの起動**

Krugleサービスを開始できます。

```shell
% sudo systemctl start krugle
```

6. **登録（商用ユーザーのみ）**

**インストールウィザード**

Krugle Enterprise管理コンソールを使用するには、まずKrugle Enterpriseインストールウィザードを使用してネットワークにKrugle Enterpriseをインストールする必要があります。

ブラウザを開き、URL `http://<Krugleが稼働しているシステム>:8080/install/welcome.html`にアクセスして、登録画面にアクセスします。ここで、Krugleシステムのルート管理アカウント（ユーザー名とパスワード）を登録および作成できます。

`Registration`ステップでは、会社名/エイリアスと、データ暗号化に使用されるKrugleキーチェーンのパスワードを入力してください。

`Admin Account`ステップでは、管理者のメールアドレスとパスワードを入力します。その後、`admin`をユーザー名として、このパスワードを使用してKrugle Enterprise管理コンソールにログインできます。

メール通知にメールを使用しない場合は、`SMTP`ステップをスキップしてください。これは後でKrugle Enterprise管理コンソール内で設定できます。

現時点では、`Authentication`ステップを無視してもかまいません。これは、SAML、AD、LDAP、IBM Jazz SSOなどのシングルサインオン（SSO）のためにKrugle認証サービスを設定するためのものです。

**ライセンスキーのインストール/更新**

`admin/<上記STEP_4で設定したパスワード>`の資格情報を使用してKrugle Enterprise管理コンソールにログインします。`Configuration`タブに移動し、左側のメニューから`License Keys`をクリックします。`License Keys Token`セクションで`Generate`ボタンをクリックします。生成されたライセンストークンをKrugleサポートエンジニアに共有して、Krugle Enterprise商用ライセンスをリクエストします。

`Base License`と`Data Limit License`の2つのライセンスを受け取ります。`License Keys`メニューに戻り、ページの`Update`ボタンを選択します。`Base License`と`Data Limit License`をそれぞれ貼り付けてください。

これで、サーバーの登録が完了しました。

## 構成

> 注：以下の操作は任意であり、インストールには必要ありません。

1. **ヒープサイズ**

このセクションでは、大規模なコードリポジトリやファイルを扱う際にKrugleのパフォーマンスを向上させるためのパラメーター最適化方法について説明します。

Krugle HUBサービスのデフォルトのヒープサイズは4096 MB、Krugle Solrには8192 MBが割り当てられています。インデックス作成とクエリのニーズに基づいてJavaヒープサイズを調整してください。

Hubの設定を変更するには、以下の手順に従います。

a. テキストエディタを使用して、`/opt/krugle/kng/hub-entrypoint.sh`にある`hub-entrypoint.sh`ファイルを開きます:

```shell
% vi /opt/krugle/kng/hub-entrypoint.sh
```

b. `-Xms`と`-Xmx`の値を希望の値に変更します。例：

```shell
% java -Dkrugle.mode=live -Xms512m -Xmx8192m -jar /opt/kng/kng-hub.jar
```

Solrの設定を変更するには、以下の手順を実行します。

a. テキストエディタを使用して、`/opt/krugle/kng/solr.in.sh`にある`solr.in.sh`ファイルを開きます:

```shell
% vi /opt/krugle/kng/solr.in.sh
```

b. `SOLR_HEAP`の値を希望の値に調整します。例えば：

```shell
SOLR_HEAP="16000m"
```

## アンインストール

Krugleサービスを削除するには、アンインストールスクリプトを実行します。

```shell
cd /opt/krugle
bash ./uninstall.sh
```

Krugleデータを保持するか、削除するかを選択できます。

```shell
Do you want to keep Krugle data on the server or remove it? Please make your decision carefully.
Remove Krugle data? (Y/N, default: N): 
```

---


## アップグレード

インストール開始前に以下の手順で旧バージョンのアンインストールをしてください。

1. 管理画面のプロジェクト一覧画面から'Mass Export'でクロール設定のバックアップを取得

2. '/opt/krugle/scmi/data/’以下のファイルを一時退避　
```shell
mkdir /tmp/backup/
mv /opt/krugle/scmi/data/ /tmp/backup/
```
 バージョンアップ終了後に/opt/krugle/scmi/data以下に戻してください。

3. 前バージョンのインストーラーを削除
```shell
rm -rf /root/krugle-aio-installer/
```

4. Krugleサービスの停止
```shell
sudo systemctl stop krugle
sudo systemctl shasta
```

5. 旧バージョンのアンインストール
```shell
cd /opt/krugle
bash ./uninstall.sh
```
Krugleデータを削除するかを選択できます。(デフォルト:N = 保持)

```shell
Do you want to keep Krugle data on the server or remove it? Please make your decision carefully.
Remove Krugle data? (Y/N, default: N): 
```

6. サーバーのリスタート
```shell
sudo reboot
```

---

## サービス管理

### Krugleサービスの開始

```shell
% systemctl start krugle
```

### Shastaサービスの開始

```shell
sudo systemctl start shasta
```

### Krugleサービスの停止

```shell
% sudo systemctl stop krugle
```

### Shastaサービスの停止

```shell
sudo systemctl stop shasta
```

---

## ログ

各コンポーネントのログファイルは、以下のパスにあります。

### Krugle Search

- Hub: /data/krugle/hub/data/krugle/hub/logs/hub/*.log
- API: /data/krugle/hub/data/krugle/hub/logs/api/*.log
- Solr: /data/krugle/solr/logs/*.log
- KSE:
  - /data/krugle/kse/logs/k7/*.log
  - /data/krugle/kse/logs/nginx/*.log
  - /data/krugle/kse/logs/uwsgi/*.log

### SCMI

- Git SCMI: /data/krugle/scmi/gitscmi/logs/*.log
- Filesystem SCMI: /data/krugle/scmi/fsscmi/logs/*.log
- Jira SCMI: /data/krugle/scmi/jirascmi/logs/*.log
- Subversion SCMI: /data/krugle/scmi/svnscmi/logs/*.log

### KrugleAI

- API: /data/krugle/ai/logs/*.log
- Web: /data/krugle/ai/admin-ui/logs/*.log

### Shasta

- /var/log/shasta/shasta.log

---

ライセンス

[© 2024 Krugle/Aragon Consulting Group, Inc.](https://krugle.co.jp)
