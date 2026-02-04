2026/1/8付でKrugle AiOサーバの最新バージョンv0.8.0をリリースいたしました。


## Krugle Search / KrugleKnow サービス
v6.2.11

* feat: KAS認証設定時、グループ区切り文字として「\」に加えて「¥」が使用できるようになりました



## KrugleAI Inference Service - Shasta
v0.8.0-beta

* feat: MoEモデルのサポートを追加
* feat: 新しいNVIDIAおよびAMD GPU用のドライバーを更新
* fix:  パフォーマンスの向上
* fix:  バグの修正リスト



## KrugleAI Web - AI Core
v0.8.0-alpha

* feat: タイムゾーンサポートを追加しました。デフォルトのタイムゾーンは Asia/Tokyo です。
 
 必要に応じて settings_live.py を編集して別のタイムゾーンを設定できます。TIMEZONE = os.getenv(『TIMEZONE』) or 『Asia/Tokyo』

* fix: KE_USERNAME 設定における日本円記号の問題を修正しました。




## KrugleAI IDE Extension - KLiP
v0.7.6-beta  （変更なし）
