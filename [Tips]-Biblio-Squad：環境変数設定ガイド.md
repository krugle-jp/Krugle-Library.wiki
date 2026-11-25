<html><head></head><body><h1><span>[Tips] Biblio / Squad / Flow Lite：環境変数設定ガイド</span></h1><h2><span>1. はじめに</span></h2><p><span>Krugle Biblio、Krugle Squad（Arcfact）および Flow Lite では、環境変数を設定することで、各種クラウド型AIサービスやローカル環境で稼働するLLM、VLM、Embeddingモデルを利用できます。</span></p><p><span>本ページでは、各製品におけるモデルの接続設定と、利用環境に応じた環境変数の設定例について解説します。</span></p><p><span>クラウド型AIサービスとローカル推論環境を組み合わせることで、処理性能、API利用コスト、情報セキュリティなどの要件に応じた柔軟なAI基盤の構成が可能です。</span></p><h3><span>対象製品と設定ファイル</span></h3>
製品 | 設定ファイル | 設定対象
-- | -- | --
Flow Lite | /opt/flow-lite/.env | 画像解析モデル（VLM）
Krugle Biblio | /opt/biblio/.env | 推論モデル、画像解析モデル、Embeddingモデル、その他の処理設定
Krugle Squad（Arcfact） | /opt/arcfact/.env | 推論・画像解析モデル

<h3><em>ログの確認</em></h3><h4><em>Flow Lite</em></h4><pre><code>sudo<span> journalctl -u flow-lite -n 100 --no-pager</span></code></pre><h4><span>Krugle Biblio</span></h4><pre><code><span>sudo journalctl -u biblio -n 100 --no-pager</span></code></pre><h4><span>Krugle Squad</span></h4><pre><code><span>sudo journalctl -u arcfact -n 100 --no-pager</span></code></pre><p><span>対象コンテナのログをリアルタイムで確認する場合：</span></p><pre><code><span>sudo docker logs -f --tail 100 &lt;CONTAINER_NAME&gt;</span></code></pre><p><span>ログを外部に共有する際は、APIキー、認証トークン、機密情報などが含まれていないことを確認してください。</span></p><div><hr></div><h2><span>12. セキュリティおよび運用上の注意事項</span></h2><ul><li><p><span>APIキーを含む設定ファイルのアクセス権限を適切に管理してください。</span></p></li><li><p><span>ローカル推論サーバーをインターネットへ直接公開しないでください。</span></p></li><li><p><span>ネットワークを経由して推論サーバーに接続する場合は、必要に応じてTLSによる通信の暗号化を行ってください。</span></p></li><li><p><span>Ollamaなどで使用する </span><code><span>ollama</span></code><span> というAPIキーの設定値は、実際のアクセス認証を保証するものではありません。</span></p></li><li><p><span>クラウド型AIサービスを利用する場合は、データの送信先、保存ポリシー、利用規約を確認してください。</span></p></li><li><p><span>モデル変更時は、既存のナレッジベース、Worker、Skill、Blueprintなどへの影響を確認してください。</span></p></li><li><p><span>本番環境へ適用する前に、検証環境で推論、画像解析、Embedding、Tool Callingなどの動作を確認してください。</span></p></li><li><p><span>API利用コスト、入力・出力トークン数、推論処理時間、メモリ使用量を継続的に監視することを推奨します。</span></p></li></ul><div><hr></div><h2><span>13. 関連情報</span></h2><ul><li><p><a href="https://github.com/krugle-jp/Krugle-Library/wiki"><span>Krugle Library</span></a></p></li><li><p><a href="https://aws.amazon.com/bedrock/"><span>AWS Bedrock</span></a></p></li><li><p><a href="https://www.sakura.ad.jp/aiengine/"><span>さくらのAI Engine</span></a></p></li><li><p><a href="https://ollama.com/"><span>Ollama</span></a></p></li><li><p><a href="https://github.com/ml-explore/mlx"><span>MLX</span></a></p></li><li><p><a href="https://github.com/ml-explore/mlx-lm"><span>MLX-LM</span></a></p></li><li><p><a href="https://github.com/Blaizzy/mlx-vlm"><span>MLX-VLM</span></a></p></li></ul><p><span>※ 本ページに掲載する環境変数、モデル名、APIエンドポイントなどは、製品バージョンや各AIサービスの仕様変更に伴い変更される場合があります。</span></p></body></html># Tips ‐ Biblio / Squad / Flow Lite におけるLLM・VLM・Embeddingモデルの環境変数設定ガイド

## 1. はじめに

Krugle Biblio、Krugle Squad（Arcfact）および Flow Lite では、環境変数を設定することで、各種クラウド型AIサービスやローカル環境で稼働するLLM、VLM、Embeddingモデルを利用できます。

本ページでは、各製品におけるモデルの接続設定と、利用環境に応じた環境変数の設定例について解説します。

クラウド型AIサービスとローカル推論環境を組み合わせることで、処理性能、API利用コスト、情報セキュリティなどの要件に応じた柔軟なAI基盤の構成が可能です。

### 対象製品と設定ファイル

| 製品                    | 設定ファイル                | 設定対象                                |
| --------------------- | --------------------- | ----------------------------------- |
| Flow Lite             | `/opt/flow-lite/.env` | 画像解析モデル（VLM）                        |
| Krugle Biblio         | `/opt/biblio/.env`    | 推論モデル、画像解析モデル、Embeddingモデル、その他の処理設定 |
| Krugle Squad（Arcfact） | `/opt/arcfact/.env`   | 推論・画像解析モデル                          |

### 本ページで紹介するモデルおよび推論環境

| AIサービス・推論環境        | モデル例              | 接続方式                |
| ------------------ | ----------------- | ------------------- |
| AWS Bedrock Mantle | Claude Haiku 4.5  | Bedrock / Anthropic |
| さくらのAI Engine      | Kimi K2.6         | OpenAI互換API         |
| Ollama             | Qwen3.6 / Qwen3.8 | OpenAI互換API         |
| MLX                | Muse-Glimmer-30B  | OpenAI互換API         |
| Ollama             | Qwen3-Embedding   | Ollama API          |

※ 本ページのモデル名およびエンドポイントは設定例です。実際に利用可能なモデルID、API仕様、認証方式については、各サービスおよび推論サーバーの仕様をご確認ください。

---

## 2. 設定変更前の注意事項

- 環境変数の変更前に、既存の `.env` ファイルをバックアップしてください。
- 同一用途の設定例を複数同時に有効化せず、利用するモデルに対応する設定を選択してください。
- `<YOUR_API_KEY>` は実際のAPIキーに置き換えてください。
- `<HOST>` および `<PORT>` は推論サーバーのホスト名またはIPアドレス、およびポート番号に置き換えてください。
- APIキーを含む `.env` ファイルをGitHubなどの公開リポジトリに登録しないでください。
- モデル名には、接続先の推論サーバーが受け付ける正確なモデルIDを指定してください。

### Dockerコンテナからローカル推論サーバーへの接続

各製品がDockerコンテナ内で稼働している場合、`localhost` や `127.0.0.1` は原則としてコンテナ自身を指します。

同一ホスト上で稼働するOllamaなどの推論サーバーを利用する場合は、コンテナからアクセス可能なホスト名またはIPアドレスを指定してください。

```text
http://host.docker.internal:11434/v1/
```

Linux環境で `host.docker.internal` が名前解決できない場合は、対象サービスのDocker Compose設定に以下の追加が必要となる場合があります。

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

また、推論サーバー側でコンテナからの接続を受け付けるネットワークインターフェースへのバインド設定が必要です。

---

## 3. Flow Liteの環境変数設定

設定ファイル：

```text
/opt/flow-lite/.env
```

### 3.1. 画像解析モデル（Vision / VLM）

Flow Liteにおける画像解析モデルの接続先を設定します。

| 環境変数                       | 設定内容       |
| -------------------------- | ---------- |
| `LITE_DOC_VISION_PROVIDER` | モデルの接続方式   |
| `LITE_DOC_VISION_MODEL`    | モデルID      |
| `LITE_DOC_VISION_API_KEY`  | APIキー      |
| `LITE_DOC_VISION_BASE_URL` | APIエンドポイント |

#### AWS Bedrock — Claude Haiku 4.5

```dotenv
LITE_DOC_VISION_PROVIDER=bedrock
LITE_DOC_VISION_MODEL=anthropic.claude-haiku-4-5
LITE_DOC_VISION_API_KEY=<YOUR_API_KEY>
LITE_DOC_VISION_BASE_URL=https://bedrock-mantle.ap-northeast-1.api.aws/anthropic
```

#### さくらのAI Engine — Kimi K2.6

```dotenv
LITE_DOC_VISION_PROVIDER=openai
LITE_DOC_VISION_MODEL=preview/Kimi-K2.6
LITE_DOC_VISION_API_KEY=<YOUR_API_KEY>
LITE_DOC_VISION_BASE_URL=https://api.ai.sakura.ad.jp/v1/
```

#### ローカル環境（Ollama）— Qwen3.5

```dotenv
LITE_DOC_VISION_PROVIDER=openai
LITE_DOC_VISION_MODEL=qwen3.5:35b
LITE_DOC_VISION_API_KEY=ollama
LITE_DOC_VISION_BASE_URL=http://host.docker.internal:11434/v1/
```

※ `LITE_DOC_VISION_MODEL` には、Ollamaに登録されているモデル名を指定してください。モデルの保存先ディレクトリではなく、APIが公開するモデルIDを使用します。

#### ローカル環境（MLX）— Qwen3.8-27B

```dotenv
LITE_DOC_VISION_PROVIDER=openai
LITE_DOC_VISION_MODEL=mlx-community/Qwen3.8-27B-8bit
LITE_DOC_VISION_API_KEY=<YOUR_API_KEY>
LITE_DOC_VISION_BASE_URL=http://<HOST>:<PORT>/v1/
```

---

## 4. Krugle Biblioの環境変数設定

設定ファイル：

```text
/opt/biblio/.env
```

Krugle Biblioでは、画像解析モデル、推論モデル、Embeddingモデルを個別に設定できます。

それぞれの処理特性に応じてモデルを選択することで、ナレッジベース構築時の処理性能やAPI利用コストの最適化を図ることができます。

### 4.1. 画像解析モデル（Vision / VLM）

| 環境変数                              | 設定内容       |
| --------------------------------- | ---------- |
| `MULTI_MODAL_LLM_BINDING`         | モデルの接続方式   |
| `MULTI_MODAL_LLM_MODEL`           | モデルID      |
| `MULTI_MODAL_LLM_BINDING_HOST`    | APIエンドポイント |
| `MULTI_MODAL_LLM_BINDING_API_KEY` | APIキー      |

#### AWS Bedrock — Claude Haiku 4.5

```dotenv
MULTI_MODAL_LLM_BINDING=bedrock
MULTI_MODAL_LLM_MODEL=anthropic.claude-haiku-4-5
MULTI_MODAL_LLM_BINDING_HOST=https://bedrock-mantle.ap-northeast-1.api.aws/anthropic
MULTI_MODAL_LLM_BINDING_API_KEY=<YOUR_API_KEY>
```

#### さくらのAI Engine — Kimi K2.6

```dotenv
MULTI_MODAL_LLM_BINDING=openai
MULTI_MODAL_LLM_MODEL=preview/Kimi-K2.6
MULTI_MODAL_LLM_BINDING_HOST=https://api.ai.sakura.ad.jp/v1/
MULTI_MODAL_LLM_BINDING_API_KEY=<YOUR_API_KEY>
```

#### ローカル環境（Ollama）— Qwen3.8-27B

```dotenv
MULTI_MODAL_LLM_BINDING=openai
MULTI_MODAL_LLM_MODEL=qwen3.8:27b
MULTI_MODAL_LLM_BINDING_HOST=http://host.docker.internal:11434/v1/
MULTI_MODAL_LLM_BINDING_API_KEY=ollama
```

#### ローカル環境（MLX）— Muse-Glimmer-30B

```dotenv
MULTI_MODAL_LLM_BINDING=openai
MULTI_MODAL_LLM_MODEL=mlx-community/Muse-Glimmer-30B-4bit
MULTI_MODAL_LLM_BINDING_HOST=http://<HOST>:<PORT>/v1/
MULTI_MODAL_LLM_BINDING_API_KEY=<YOUR_API_KEY>
```

### 4.2. 推論モデル（Inference / Completion）

ナレッジベース構築時の推論処理や、LLMを使用する検索・回答生成処理などで利用するモデルを設定します。

| 環境変数                  | 設定内容                 |
| --------------------- | -------------------- |
| `LLM_BINDING`         | モデルの接続方式             |
| `LLM_MODEL`           | モデルID                |
| `LLM_BINDING_HOST`    | APIエンドポイント           |
| `LLM_BINDING_API_KEY` | 接続先のAPIキー            |
| `OPENAI_API_KEY`      | OpenAI互換API用のAPIキー   |
| `ANTHROPIC_API_KEY`   | Anthropic系API用のAPIキー |

#### AWS Bedrock — Claude Haiku 4.5

```dotenv
LLM_BINDING=bedrock
LLM_MODEL=anthropic.claude-haiku-4-5
LLM_BINDING_HOST=https://bedrock-mantle.ap-northeast-1.api.aws/anthropic
ANTHROPIC_API_KEY=<YOUR_API_KEY>
LLM_BINDING_API_KEY=<YOUR_API_KEY>

# OPENAI_API_KEY=<YOUR_API_KEY>
```

**注意事項**

AnthropicまたはBedrock経由のAnthropicモデルを利用する場合は、デフォルトの `OPENAI_API_KEY` をコメントアウトし、`ANTHROPIC_API_KEY` を使用してください。

#### さくらのAI Engine — Kimi K2.6

```dotenv
LLM_BINDING=openai
LLM_MODEL=preview/Kimi-K2.6
LLM_BINDING_HOST=https://api.ai.sakura.ad.jp/v1/
OPENAI_API_KEY=<YOUR_API_KEY>
LLM_BINDING_API_KEY=<YOUR_API_KEY>
```

#### ローカル環境（Ollama）— Qwen3.8-27B

```dotenv
LLM_BINDING=openai
LLM_MODEL=qwen3.8:27b
LLM_BINDING_HOST=http://host.docker.internal:11434/v1/
OPENAI_API_KEY=ollama
LLM_BINDING_API_KEY=ollama
```

#### ローカル環境（MLX）— Qwen3.8-27B

```dotenv
LLM_BINDING=openai
LLM_MODEL=mlx-community/Qwen3.8-27B-8bit
LLM_BINDING_HOST=http://<HOST>:<PORT>/v1/
OPENAI_API_KEY=<YOUR_API_KEY>
LLM_BINDING_API_KEY=<YOUR_API_KEY>
```

### 4.3. 埋め込みモデル（Embedding）

ドキュメントやソースコードなどのテキストをベクトル化するEmbeddingモデルを設定します。

以下は、Ollama上で稼働するQwen3-Embeddingを利用する場合の設定例です。

```dotenv
EMBEDDING_BINDING=ollama
EMBEDDING_MODEL=qwen3-embedding:latest
EMBEDDING_DIM=4096
EMBEDDING_BINDING_HOST=http://host.docker.internal:11434
EMBEDDING_BATCH_NUM=1
EMBEDDING_FUNC_MAX_ASYNC=10
MAX_EMBED_TOKENS=4096
```

#### 環境変数の説明

| 環境変数                       | 設定内容                  | 設定例                                 |
| -------------------------- | --------------------- | ----------------------------------- |
| `EMBEDDING_BINDING`        | 接続方式                  | `ollama`                            |
| `EMBEDDING_MODEL`          | モデルID                 | `qwen3-embedding:latest`            |
| `EMBEDDING_DIM`            | 出力ベクトルの次元数            | `4096`                              |
| `EMBEDDING_BINDING_HOST`   | Ollamaの接続先            | `http://host.docker.internal:11434` |
| `EMBEDDING_BATCH_NUM`      | バッチ処理単位               | `1`                                 |
| `EMBEDDING_FUNC_MAX_ASYNC` | 非同期処理の最大並列数           | `10`                                |
| `MAX_EMBED_TOKENS`         | Embedding処理の最大トークン数設定 | `4096`                              |

**注意事項**

- `EMBEDDING_BINDING=ollama` の場合、本設定例ではOpenAI互換API用の `/v1/` をURLの末尾に付与しません。
- `EMBEDDING_DIM` は、実際にモデルが出力するベクトルの次元数と一致させてください。
- Embeddingモデルや次元数を変更する場合は、既存のベクトルインデックスとの互換性に注意してください。
- 次元数が同じ場合でも、異なるEmbeddingモデルによるベクトルを混在させることは推奨しません。
- 既存のナレッジベースへの影響を確認し、必要に応じてインデックスを再構築してください。
- 本番環境では、意図しないモデル更新を防ぐため、可能な限りモデルのバージョンを固定することを推奨します。

---

## 5. Krugle Biblioのその他の推奨設定

### 5.1. Biblio API - swagger-uiの有効化

```dotenv
ENABLE_SWAGGER=true
```

この環境変数を追記することにより、swagger-uiでBiblio(Archaea Server) APIのAPI仕様を参照することができます。

公開先URL：　`http://<HOST>:8021/docs/`




### 5.2. Source Scribeの処理対象ファイル数

```dotenv
MAX_FILES_PER_TUT=250
```

`MAX_FILES_PER_TUT` は、Source Scribeで処理可能なファイル総数を指定する環境変数です。

デフォルト値の `50` から、利用する推論モデルのコンテキストサイズや処理性能に応じて変更してください。

| 設定例   | 処理対象ファイル数 |
| ----- | --------: |
| デフォルト |        50 |
| 拡張設定例 |       250 |

ファイル数の上限を引き上げることで、より多くのファイルを処理対象とすることができます。

ただし、ファイル数の増加に伴い、入力トークン数、推論処理時間、メモリ消費量、API利用コストが増加する可能性があります。

### 5.3. ドキュメントのチャンクサイズ

```dotenv
CHUNK_SIZE=1200
CHUNK_OVERLAP_SIZE=100
```

| 環境変数                 | 設定内容              |
| -------------------- | ----------------- |
| `CHUNK_SIZE`         | ドキュメント分割時のチャンクサイズ |
| `CHUNK_OVERLAP_SIZE` | 隣接するチャンク間の重複サイズ   |

チャンクサイズは `500～1500` 程度を目安とし、ドキュメントの特性や利用するモデルの処理性能に応じて調整してください。

#### チャンクサイズを小さくする場合の設定例

```dotenv
CHUNK_SIZE=800
CHUNK_OVERLAP_SIZE=80
```

チャンクサイズが大きい場合は、より広い文脈を保持できる一方、1回の処理に必要となるトークン数が増加する可能性があります。

チャンクサイズが小さい場合は、細粒度の検索に適する一方、チャンク数の増加や文脈の分断が発生する可能性があります。

チャンク設定を変更した場合、既存のインデックスに対する反映方法を確認してください。

### 5.3. LinguaStarによる日本語ドキュメント処理

日本語ドキュメントの処理をLinguaStarにルーティングする場合は、以下の環境変数を設定します。

```dotenv
LINGUASTAR_URL=http://linguastar-server:5004
PARSER_JAPANESE_ROUTING=1
PARSER_JAPANESE_BACKEND=linguastar
```

| 環境変数                      | 設定内容                |
| ------------------------- | ------------------- |
| `LINGUASTAR_URL`          | LinguaStarの接続先      |
| `PARSER_JAPANESE_ROUTING` | 日本語ドキュメントのルーティング有効化 |
| `PARSER_JAPANESE_BACKEND` | 日本語ドキュメント処理のバックエンド  |

デフォルトの `flow-lite` を参照する構成から、LinguaStarを利用する構成に変更する場合は、接続先を `linguastar-server` に変更してください。

**注意事項**

- LinguaStarが稼働していることを確認してください。
- Biblioのコンテナから `linguastar-server` にアクセス可能であることを確認してください。
- 日本語ドキュメントが実際にLinguaStarへルーティングされていることを、処理ログなどで確認してください。

### 5.4. 推論モデルへの最大入力トークン数

```dotenv
MAX_TOKENS=64000
```

`MAX_TOKENS` は、エンティティおよびリレーションの抽出など、対象となる推論処理においてLLMへ送信する入力トークンサイズの設定です。

利用する推論モデルの仕様に応じて変更してください。

#### 大規模コンテキストに対応するモデルでの設定例

```dotenv
MAX_TOKENS=128000
```

**注意事項**

モデルが対応する最大コンテキストサイズと、実際に設定可能な入力トークン数は必ずしも一致しません。

システムプロンプト、追加コンテキスト、出力トークンなどに必要な領域を考慮し、モデルの最大コンテキストサイズに対して余裕を持たせて設定してください。

特にローカルLLMでは、入力トークン数の増加に伴い、Prefill処理時間やKVキャッシュのメモリ消費量が増加します。

タイムアウトやメモリ不足が発生する場合は、`MAX_TOKENS` や `MAX_FILES_PER_TUT` の値を段階的に調整してください。

---

## 6. Krugle Squad（Arcfact）の環境変数設定

設定ファイル：

```text
/opt/arcfact/.env
```

Krugle Squadで使用する推論・画像解析モデルの接続先を設定します。

### 6.1. 環境変数の説明

| 環境変数               | 設定内容       |
| ------------------ | ---------- |
| `LLM_PROVIDER`     | モデルの接続方式   |
| `LLM_NAME`         | モデルID      |
| `LLM_API_BASE_URL` | APIエンドポイント |
| `LLM_API_KEY`      | APIキー      |

### 6.2. AWS Bedrock — Claude Haiku 4.5

```dotenv
LLM_PROVIDER=bedrock
LLM_NAME=anthropic.claude-haiku-4-5
LLM_API_BASE_URL=https://bedrock-mantle.ap-northeast-1.api.aws/anthropic
LLM_API_KEY=<YOUR_API_KEY>
```

### 6.3. さくらのAI Engine — Kimi K2.6

```dotenv
LLM_PROVIDER=openai
LLM_NAME=preview/Kimi-K2.6
LLM_API_BASE_URL=https://api.ai.sakura.ad.jp/v1/
LLM_API_KEY=<YOUR_API_KEY>
```

### 6.4. ローカル環境（Ollama）— Qwen3.8-27B

```dotenv
LLM_PROVIDER=openai
LLM_NAME=qwen3.8:27b
LLM_API_BASE_URL=http://host.docker.internal:11434/v1
LLM_API_KEY=ollama
```

### 6.5. ローカル環境（MLX）— Qwen3.8-27B

```dotenv
LLM_PROVIDER=openai
LLM_NAME=mlx-community/Qwen3.8-27B-8bit
LLM_API_BASE_URL=http://<HOST>:<PORT>/v1
LLM_API_KEY=<YOUR_API_KEY>
```

### 6.6. モデル選定時の注意事項

Krugle Squadは、AIエージェントによるツール実行やファイル操作などを行うため、一般的なチャット用途とは異なるモデル特性が求められます。

モデルの選定時には、以下の項目を確認してください。

- Function Calling / Tool Callingへの対応
- マルチモーダル入力への対応
- 十分なコンテキストサイズ
- 指示追従性およびツール選択の精度
- APIレスポンス形式の互換性
- 長時間のエージェント処理における安定性
- 推論処理時間およびトークン生成速度

OpenAI互換APIを提供するモデルであっても、すべてのツール実行やマルチモーダル処理が正常に動作するとは限りません。実際のWorkerやSkillを利用した動作検証を推奨します。

---

## 7. 製品間の環境変数対応表

同じ推論モデルやAIサービスを複数の製品で利用する場合でも、製品および処理用途によって環境変数名が異なります。

| 設定項目   | Flow Lite                  | Biblio（画像解析）                      | Biblio（推論）            | Squad              |
| ------ | -------------------------- | --------------------------------- | --------------------- | ------------------ |
| 接続方式   | `LITE_DOC_VISION_PROVIDER` | `MULTI_MODAL_LLM_BINDING`         | `LLM_BINDING`         | `LLM_PROVIDER`     |
| モデルID  | `LITE_DOC_VISION_MODEL`    | `MULTI_MODAL_LLM_MODEL`           | `LLM_MODEL`           | `LLM_NAME`         |
| API接続先 | `LITE_DOC_VISION_BASE_URL` | `MULTI_MODAL_LLM_BINDING_HOST`    | `LLM_BINDING_HOST`    | `LLM_API_BASE_URL` |
| APIキー  | `LITE_DOC_VISION_API_KEY`  | `MULTI_MODAL_LLM_BINDING_API_KEY` | `LLM_BINDING_API_KEY` | `LLM_API_KE`*`Y`*  |

*Biblioの推論モデル設定では、接続方式に応じて `OPENAI_API_KEY` または `ANTHROPIC_API_KEY` の設定も必要となります。*

---

## *8. モデル構成の参考例*

*各製品の処理用途に応じて、クラウド型AIサービスとローカル推論環境を組み合わせることができます。*

*以下は構成の参考例であり、動作保証済みの組み合わせを示すものではありません。*

### *8.1. クラウド推論主体の構成*

| *処理用途*             | *モデル・推論環境*                       |
| ------------------ | -------------------------------- |
| *Flow Lite：画像解析*   | *Claude Haiku 4.5 / AWS Bedrock* |
| *Biblio：画像解析*      | *Claude Haiku 4.5 / AWS Bedrock* |
| *Biblio：推論*        | *Claude Haiku 4.5 / AWS Bedrock* |
| *Biblio：Embedding* | *Qwen3-Embedding / Ollama*       |
| *Squad：推論・画像解析*    | *Claude Haiku 4.5 / AWS Bedrock* |

*クラウド型AIサービスを主体とし、Embedding処理をローカル環境で実行する構成です。*

### *8.2. ローカル推論主体の構成*

| *処理用途*             | *モデル・推論環境*                 |
| ------------------ | -------------------------- |
| *Flow Lite：画像解析*   | *Qwen3.5 / Ollama*         |
| *Biblio：画像解析*      | *Muse-Glimmer-30B / MLX*   |
| *Biblio：推論*        | *Qwen3.8-27B / MLX*        |
| *Biblio：Embedding* | *Qwen3-Embedding / Ollama* |
| *Squad：推論・画像解析*    | *Qwen3.8-27B / MLX*        |

*各種モデルをローカル推論サーバー上で稼働させる構成です。*

*外部AIサービスへのデータ送信やAPI従量課金を抑制できます。ただし、モデルの同時稼働に必要なメモリ容量、GPU性能、推論サーバーの処理能力を考慮する必要があります。*

*完全な閉域環境での運用を行う場合は、LLM接続先以外の外部通信についても別途確認してください。*

### *8.3. ハイブリッド構成*

| *処理用途*             | *モデル・推論環境*                       |
| ------------------ | -------------------------------- |
| *Flow Lite：画像解析*   | *Qwen3.5 / Ollama*               |
| *Biblio：画像解析*      | *Qwen3.8-27B / Ollama*           |
| *Biblio：推論*        | *Kimi K2.6 / さくらのAI Engine*      |
| *Biblio：Embedding* | *Qwen3-Embedding / Ollama*       |
| *Squad：推論・画像解析*    | *Claude Haiku 4.5 / AWS Bedrock* |

*画像解析やEmbeddingなどの処理をローカル環境で実行し、高度な推論処理にクラウド型AIサービスを利用する構成です。*

*機密情報の取り扱いについては、クラウド側に送信されるプロンプトや検索結果などの内容を確認してください。*

---

## *9. 環境変数の変更手順*

*以下は、systemdで各製品を管理しているLinux環境を想定した一般的な設定変更手順です。*

*サービス名やインストール先が異なる場合は、実際の導入環境に合わせて読み替えてください。*

### *9.1. 設定ファイルのバックアップ*

```bash
sudo cp -a /opt/flow-lite/.env \
  /opt/flow-lite/.env.backup.$(date +%Y%m%d-%H%M%S)

sudo cp -a /opt/biblio/.env \
  /opt/biblio/.env.backup.$(date +%Y%m%d-%H%M%S)

sudo cp -a /opt/arcfact/.env \
  /opt/arcfact/.env.backup.$(date +%Y%m%d-%H%M%S)
```

*インストールされている製品についてのみ実行してください。*

*バックアップファイルにもAPIキーなどの機密情報が含まれるため、適切なアクセス権限で管理してください。*

### *9.2. 設定ファイルの編集*

#### *Flow Lite*

```bash
sudo vi /opt/flow-lite/.env
```

#### *Krugle Biblio*

```bash
sudo vi /opt/biblio/.env
```

#### *Krugle Squad*

```bash
sudo vi /opt/arcfact/.env
```

*本ページの設定例を参考に、利用するモデルに対応する環境変数を変更してください。*

### *9.3. サービスの再起動*

*環境変数の変更後、対象サービスを再起動します。*

*稼働中のナレッジベース構築処理やAIエージェントの実行処理がある場合は、処理完了後の再起動を推奨します。*

#### *Flow Lite*

```bash
sudo systemctl restart flow-lite
```

#### *Krugle Biblio*

```bash
sudo systemctl restart biblio
```

#### *Krugle Squad*

```bash
sudo systemctl restart arcfact
```

*※ 上記は標準的なサービス名を想定した例です。実際のサービス名は以下のコマンドで確認できます。*

```bash
systemctl list-unit-files --type=service |
  grep -Ei 'flow-lite|biblio|arcfact|archaea'
```

*Dockerコンテナの単純な再起動では、変更した環境変数が反映されない場合があります。各製品のサービス管理方式に従って再起動してください。*

### *9.4. サービスの稼働状況の確認*

```bash
sudo systemctl status flow-lite --no-pager
sudo systemctl status biblio --no-pager
sudo systemctl status arcfact --no-pager
```

*Dockerコンテナの稼働状況も確認してください。*

```bash
sudo docker ps -a
```

*サービスの起動状態だけでなく、実際のモデル接続および処理結果も確認してください。*

---

## *10. モデル接続の確認方法*

### *10.1. Ollamaのモデル一覧の確認*

*Ollamaが稼働しているホスト上で、以下のコマンドを実行します。*

```bash
ollama list
```

*API経由で確認する場合：*

```bash
curl -sS http://localhost:11434/api/tags
```

*OpenAI互換API経由で確認する場合：*

```bash
curl -sS http://localhost:11434/v1/models
```

*環境変数に指定するモデル名が、モデル一覧に存在することを確認してください。*

### *10.2. OpenAI互換APIの接続確認*

*以下は、OllamaやMLXなどのOpenAI互換APIに対する確認例です。*

```bash
export LLM_BASE_URL="http://<HOST>:<PORT>/v1"
export LLM_MODEL="<MODEL_ID>"

read -rs -p "API Key: " LLM_API_KEY
echo
```

*モデル一覧の取得：*

```bash
curl -sS --max-time 30 \
  "${LLM_BASE_URL}/models" \
  -H "Authorization: Bearer ${LLM_API_KEY}"
```

*推論リクエストの実行：*

```bash
curl -sS --max-time 120 \
  "${LLM_BASE_URL}/chat/completions" \
  -H "Authorization: Bearer ${LLM_API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"${LLM_MODEL}\",
    \"messages\": [
      {
        \"role\": \"user\",
        \"content\": \"日本語で簡潔に自己紹介してください。\"
      }
    ],
    \"max_tokens\": 128,
    \"stream\": false
  }"
```

*確認終了後は、一時的に設定した環境変数を解除してください。*

```bash
unset LLM_API_KEY LLM_BASE_URL LLM_MODEL
```

*※ 上記はOpenAI互換API用の確認方法です。BedrockのAnthropic互換エンドポイントに対しては、対応するAPI仕様および認証方式を使用してください。*

### *10.3. Dockerコンテナからの接続確認*

*BiblioのAPIコンテナ名が `flow-api` の場合の確認例：*

```bash
sudo docker exec flow-api \
  getent hosts host.docker.internal
```

*コンテナ内に `curl` がインストールされている場合は、以下の方法でも確認できます。*

```bash
sudo docker exec flow-api \
  curl -sS --max-time 10 \
  http://host.docker.internal:11434/v1/models
```

*ホストOSからの接続が成功する場合でも、Dockerコンテナから接続できるとは限りません。*

*名前解決、ネットワーク設定、ファイアウォール、推論サーバーのバインド設定を確認してください。*

---

## *11. トラブルシューティング*

| *エラー・症状*                         | *主な確認事項*                                 |
| -------------------------------- | ---------------------------------------- |
| *Connection refused*             | *推論サーバーの起動状態、ポート番号、バインド設定*               |
| *Connection timed out*           | *ネットワーク、ファイアウォール、接続先IPアドレス*              |
| *Name resolution failed*         | *Dockerコンテナ内の名前解決設定*                     |
| *HTTP 400 Bad Request*           | *API仕様、リクエスト形式、モデルの対応機能*                 |
| *HTTP 401 Unauthorized*          | *APIキー、認証方式*                             |
| *HTTP 403 Forbidden*             | *API利用権限、モデルへのアクセス権限*                    |
| *HTTP 404 Not Found*             | *APIエンドポイント、モデルID*                       |
| *HTTP 429 Too Many Requests*     | *レート制限、同時実行数、利用上限*                       |
| *HTTP 500 Internal Server Error* | *推論サーバーのログ、モデルの稼働状態*                     |
| *HTTP 502 Bad Gateway*           | *プロキシ、上流の推論サーバーの状態*                      |
| *HTTP 504 Gateway Timeout*       | *推論処理時間、プロキシのタイムアウト設定*                   |
| *Context length exceeded*        | *`MAX_TOKENS`、処理対象ファイル数、モデルの最大コンテキストサイズ* |
| *Embedding dimension mismatch*   | *`EMBEDDING_DIM`、モデルの出力次元数、既存インデックス*     |
| *Tool Callingエラー*                | *モデルのTool Calling対応、API互換性*              |
| *画像解析エラー*                        | *モデルの画像入力対応、画像データの形式、推論サーバーのVLM対応*       |
| *設定変更が反映されない*                    | *`.env` の重複設定、サービス再起動、コンテナの再作成状況*        |

### *ログの確認*

#### *Flow Lite*

```bash
sudo journalctl -u flow-lite -n 100 --no-pager
```

#### Krugle Biblio

```bash
sudo journalctl -u biblio -n 100 --no-pager
```

#### Krugle Squad

```bash
sudo journalctl -u arcfact -n 100 --no-pager
```

対象コンテナのログをリアルタイムで確認する場合：

```bash
sudo docker logs -f --tail 100 <CONTAINER_NAME>
```

ログを外部に共有する際は、APIキー、認証トークン、機密情報などが含まれていないことを確認してください。

---

## 12. セキュリティおよび運用上の注意事項

- APIキーを含む設定ファイルのアクセス権限を適切に管理してください。
- ローカル推論サーバーをインターネットへ直接公開しないでください。
- ネットワークを経由して推論サーバーに接続する場合は、必要に応じてTLSによる通信の暗号化を行ってください。
- Ollamaなどで使用する `ollama` というAPIキーの設定値は、実際のアクセス認証を保証するものではありません。
- クラウド型AIサービスを利用する場合は、データの送信先、保存ポリシー、利用規約を確認してください。
- モデル変更時は、既存のナレッジベース、Worker、Skill、Blueprintなどへの影響を確認してください。
- 本番環境へ適用する前に、検証環境で推論、画像解析、Embedding、Tool Callingなどの動作を確認してください。
- API利用コスト、入力・出力トークン数、推論処理時間、メモリ使用量を継続的に監視することを推奨します。

---

## 13. 関連情報

- [[Krugle Library](https://github.com/krugle-jp/Krugle-Library/wiki)](https://github.com/krugle-jp/Krugle-Library/wiki)
- [[AWS Bedrock](https://aws.amazon.com/bedrock/)](https://aws.amazon.com/bedrock/)
- [[さくらのAI Engine](https://www.sakura.ad.jp/aiengine/)](https://www.sakura.ad.jp/aiengine/)
- [[Ollama](https://ollama.com/)](https://ollama.com/)
- [[MLX](https://github.com/ml-explore/mlx)](https://github.com/ml-explore/mlx)
- [[MLX-LM](https://github.com/ml-explore/mlx-lm)](https://github.com/ml-explore/mlx-lm)
- [[MLX-VLM](https://github.com/Blaizzy/mlx-vlm)](https://github.com/Blaizzy/mlx-vlm)

※ 本ページに掲載する環境変数、モデル名、APIエンドポイントなどは、製品バージョンや各AIサービスの仕様変更に伴い変更される場合があります。