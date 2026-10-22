# **Krugle Squad 導入手順書**

# **1. 概要**

本手順書では、以下の2つのパッケージを使用して、Flow LiteとArcFactを導入する手順を説明します。

| **区分** | **製品 / コンポーネント** | **パッケージ例**               | **GPU** |
| ------ | ---------------- | ------------------------ | ------- |
| A      | Flow Lite GPU    | `flow-lite-gpu-*.tar.gz` | 必須      |
| B      | ArcFact          | `krugle-squad-*.tar.gz`  | -       |


導入順序は必ず以下の順番で実施してください。

```text
A → B 
```

本書では、Krugle Squad(ArcFact)とFlow Liteを同一のGPU搭載ホスト上に導入するシナリオに沿って記載します。  
既に導入済みで稼働中のFlow Liteサービスを利用する場合は、手順中の指示に従ってください。

---

# **2. 前提条件**
## **2.1 パッケージのダウンロード**

以下の3つのパッケージが、あらかじめ導入対象サーバー上に配置されていることを確認してください。

```bash
https://downloads.krugle.org/.archaea/
　flow-lite-gpu-*.tar.gz
　krugle-squad-*.tar.gz
　
　checkpoints.tgz [Option]
```

## **2.2 HTTPS用証明書ファイルの準備**
また、HTTPS通信用の証明書ファイルを準備してください。

例：自己証明書の場合
```bash

openssl req -newkey rsa:4096 -nodes -sha256 -keyout server.key -x509 -days 3650 -out server.crt
```

以降の手順では例として以下のファイル名を使用します。
```text
server.crt
server.key
```


---

# **3. A: Flow Lite GPU の導入**

Flow LiteをArcFact(Squad)と同一のGPUホスト上に導入します。  

#### 注意: 
####　別サーバ上で既に稼働中のFlow Liteを使用する場合はこの手順3をスキップしてください。

## **3.1 パッケージの展開**

```bash
tar -xzf flow-lite-gpu-*.tar.gz
cd flow-lite-gpu
```

## **3.2 インストーラーの実行**

```bash
sudo ./install.sh
```

インストール中に表示されるプロンプトに従って、以下の内容を入力します。

- 出力言語
- マルチモーダルモデル名
- マルチモーダルモデル用のAPIキー


## **3.3 [Option] checkpointモデルの展開**
このステップは、デフォルトの日本語パーサー`Linguastar`に替えて`Ingestar`を使用する場合にのみ必要ですので、通常はスキップしてください。

```bash
tar -xzf checkpoints.tgz -C /opt/flow-lite/
```

## **3.4 Flow Lite サービスの起動**

```bash
sudo systemctl start flow-lite
```

## **3.5 ライセンス登録**

Flow Lite のみライセンス登録が必要です。

まず、フィンガープリントファイルを作成します。

```bash
cd /opt/flow-lite
sudo ./fingerprint.sh > fingerprint.txt
```

作成された `fingerprint.txt` をKrugle担当者へご送付ください。

ライセンスファイル`archaea.lic`を受領したら、以下の場所に保存します。

```text
/opt/flow-lite/archaea.lic
```

## **3.6 Flow Lite の再起動**

ライセンスファイル配置後、Flow Lite を再起動します。

```bash
sudo systemctl restart flow-lite
```


---


# **4. B: Krugle Squad (ArcFact) の導入**

Krugle Squad (ArcFact) を導入します。

## **4.1 パッケージの展開**

```bash
tar -xzf krugle-squad-*.tar.gz
cd krugle-squad
```

## **4.2 インストーラーの実行**

```bash
sudo ./install.sh
```

インストール中に表示されるプロンプトに従って、以下の内容を入力します。

- LLM APIキー
- LLM API URL
- 利用するLLMモデル名
- Flow Lite URL [同一ホスト上の場合は http://flow-lite:8000]

## **4.3 HTTPS証明書の配置**

Squad Web UI 用のSSL証明書を配置します。

```bash
sudo cp server.crt server.key /opt/arcfact/ssl/
```

## **4.4 環境変数ファイル`/opt/arcfact/.env`の編集（3点）**

```bash
sudo vi /opt/arcfact/.env
```

* エージェントがプロンプトで使用する言語を日本語化
```
PROMPT_LANGUAGE=jp ##デフォルトはenになっている箇所をjpに変更してください
```

* 暗号化キー設定を無効化
```
#RECIPE_ENCRYPTION_KEY=
```

* HTTPSサーバ設定の調整
```
ALLOW_INSECURE_DEFAULTS=true
```


## **4.5 Krugle Squad(arcfact.service)の起動**

Krugle Squad (ArcFact) を起動します。
```bash
sudo systemctl start arcfact
```


---

# **5. アクセス確認**

導入完了後、ブラウザから以下のURLにアクセスします。
`<host>` には、Combo Gateway を導入したサーバーのホスト名またはIPアドレスを指定してください。

## **51 ArcFact へのアクセス**


```text
https://<host>/
```
* 初回のログインには`今すぐ登録`から`招待コード` を使用したアカウント登録が必要です。
* `招待コード`は`/opt/arcfact/.env` 中の`INVITATION_CODE`で設定してください。(default:ano94great)
   　　

---

# **6. 運用・メンテナンス**

## **6.1 サービス名一覧**

| **区分** | **コンポーネント**   | **systemdサービス名** |
| ------ | ------------- | ---------------- |
| A      | Flow Lite     | `flow-lite`      |
| B      | ArcFact       | `arcfact`        |


---

## **6.2 サービスの起動・停止・再起動・状態確認**

例：ArcFact を再起動する場合

```bash
sudo systemctl restart arcfact
```

例：ArcFact の状態を確認する場合

```bash
sudo systemctl status arcfact
```

一般的な操作は以下の形式で実行します。

```bash
sudo systemctl start <service-name>
sudo systemctl stop <service-name>
sudo systemctl restart <service-name>
sudo systemctl status <service-name>
```


---

## **6.3 稼働中コンテナの確認**

Dockerコンテナの稼働状況を確認します。

```bash
docker ps
docker stats
```

---

## **6.4 コンテナログの確認**

例：`manufact-api` コンテナのログを確認する場合

```bash
docker logs -f manufact-api
```

---

## **6.5 設定変更後の再起動**

製品の設定ファイルを変更した場合は、対象サービスを再起動します。

例：ArcFact の設定を変更する場合

```bash
sudo nano /opt/arcfact/.env
sudo systemctl restart arcfact
```

---

# **7 運用上の注意事項**

## **7.1 起動・停止は systemctl を使用してください**

各サービスの起動、停止、再起動には、原則として `systemctl` を使用してください。

```bash
sudo systemctl restart arcfact
```

`docker compose` を直接使用して起動・停止することは推奨されません。

## **7.2 docker compose を手動実行する場合**

やむを得ず `docker compose` を手動で実行する場合は、必要な環境変数を読み込んだ上で実行してください。

例：ArcFact の compose 状態を確認する場合

```bash
cd /opt/arcfact
sudo bash -c 'set -a; . ./compose.env; docker compose ps'
```

---

# **8. 自動起動について**

以下のサービスは、サーバー再起動時に自動起動します。

```text
flow-lite
arcfact
```

---

# **9. 再起動時の影響範囲**

| **操作**           | **影響**                                    |
| ---------------- | ----------------------------------------- |
| `arcfact` の再起動   | ArcFact のみ再起動されます。比較的安全で、他サービスへの影響は限定的です。 |
| `flow-lite` の再起動 | Flow Lite を利用する処理に一時的な影響があります。            |

---

# **10. 導入完了確認チェックリスト**

以下を確認してください。

- Flow Lite が起動していること
- Flow Lite のライセンスファイル `/opt/flow-lite/archaea.lic` が配置されていること
- Squad(ArcFact) のインストールが完了していること
- Squad(ArcFact) が起動していること
- `https://<host>/` で ArcFact にアクセスできること
- `docker ps` で関連コンテナが起動していること

---

以上で、Krugle Squadの導入は完了です。



