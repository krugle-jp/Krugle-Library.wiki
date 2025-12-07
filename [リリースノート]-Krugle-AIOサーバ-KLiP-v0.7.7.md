# リリースノート AiO v0.7.7


## KrugleKnow サービス
v6.2.10

* fix: 検索結果をエクスポートする際の文字化け問題を修正しました。



## KrugleAI Inference Service - Shasta
バージョンは v0.7.0-beta のままです。


## KrugleAI Web - AI Core
v0.7.7-alpha

* feat: I18N サポートを追加しました。
* feat: 定義された AI ジョブの詳細を確認できるようになりました。
* fix: アプリプロンプトの 1024 文字制限を削除しました。
* feat: ホワイトリストとブラックリストフィルターにファイルパスパターンが新たに追加されました。

   （重要な注意：ディレクトリパターンは「/」で終わらなければなりません。）


   例：src/main/, /test/, target/


      [使用例]

       ホワイトリストの例（これらのファイルのみ処理します）：
```
.java, .py, src/main/, /test/
```

       これにより、以下のファイルのみが処理されます：

        - すべての .java と .py ファイル

        - src/main/ ディレクトリ内のすべてのファイル

        - パスに /test/ を含むすべてのファイル


      ブラックリストの例（これらのファイルを除外します）：
```
.png, .jpg, target/, /generated/
```

       これにより、以下のファイルが除外されます：

        - すべての .png と .jpg ファイル

        - target/ ディレクトリ内のすべてのファイル

        - パスに /generated/ を含むすべてのファイル

* feat: アプリプロンプトフィールドが、外部 Krugle ファイルを参照できるようになりました。


      使用例

       ステップ 1：KSE 内でファイルを検索し、完全な URI を取得します

        （例：security_demo_java-9104531002329965897/scmi_30.20.55.1_8767/master/docs/coding-standards.md）。
<img width="1238" height="458" alt="image" src="https://github.com/user-attachments/assets/2b75681d-fecd-4490-b8b7-77ed1e0aa851" />


       ステップ 2：テストアプリを作成し、このプロンプトを使用します（実際の URI に置き換えてください）：

```
以下のコードを @krugle/code_standard4655898828764093239/scmi_30.20.55.1_8767/main/java/EXAMPLE_coding-standards.md に従ってレビューしてください。

また、@krugle/code_standard4655898828764093239/scmi_30.20.55.1_8767/main/java/EXAMPLE_SECURITY_GUIDELINES.md に従ったセキュリティ要件も確認してください。

```{lang}
{code}
```
```