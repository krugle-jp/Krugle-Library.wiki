ShastaでKrugle Code LLMのモデルファイルをダウンロードするにあたり、モデルレポジトリ(huggingface.co)へのアクセス用トークンが必要となります。
このトークンの更新の頻度を上げたことから、お手数ですがインストール作業の都度最新のトークンをKrugleの担当エンジニアにご確認いただく必要が生じます。

`\shasta-win\shasta.conf`を編集します。
* **`hf_`から始まるアクセストークンを最新の内容に変更**　← お手数ですがKrugleの担当エンジニアにご確認ください
* `YOUR_KE_HOST`をKrugle Enterpriseサーバーのホスト名に変更
* KAS認証が有効な環境では、`YOUR_KE_USERNAME`と`YOUR_KE_PASSWORD`も変更





この変更に伴い、Shasta Deployment GuideとAiO Server Deployment Guideの内容を更新いたしましたので、ご確認をお願いいたします。


