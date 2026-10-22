# Flow Lite v1.5.7

* レガシーOfficeドキュメント向け変換APIの追加
  * `.doc` / `.rtf` / `.odt` から `.docx` への変換
  * `.ppt` / `.odp` から `.pptx` への変換
  * `.xls` / `.ods` から `.xlsx` への変換
* 軽微な不具合の修正

***

# Biblio v0.5.12

Biblio v0.5.12は、ナレッジベースのビルドキャンセル、ビルド再開、タスクステータス表示に関する問題を修正したメンテナンスリリースです。モデル呼び出し中のキャンセル時にバックグラウンドWorkerが残留する問題を解消し、キャンセル後も既存のファイル処理記録があるナレッジベースでは「Resume Build」を継続して利用できるようになりました。また、ファイルクロールおよびインデックス作成タスクの終了ステータスや実行履歴の記録を改善しました。

### バグ修正

* モデル呼び出し中にビルドをキャンセルした際、バックグラウンドWorkerが停止せず残留する問題の修正
* ビルドキャンセル時に関連処理を終了し、Workerを解放する処理の追加
* インデックスビルドのキャンセル後に「Start Build」が誤って表示される問題の修正
* 既存のファイル処理記録があるナレッジベースにおける「Resume Build」表示の維持
* 終了中タスクのステータス更新によって後続ビルドの状態が上書きされる問題の修正
* ファイルクロールおよびインデックス作成タスクの結果ステータス判定の修正
* キャンセル済みタスクが失敗として報告される問題の修正
* 失敗したインデックス作成タスクが成功として報告される問題の修正
* ファイルクロール完了時に最終ステータスが正しく更新されない問題の修正
* タスク終了時に開始時刻および実行時間が失われる問題の修正
* 完了・失敗・キャンセル済みタスクにおける開始時刻および実行時間の保持
* ファイルクロール完了後、インデックス作成タスクが正常に作成されているにもかかわらず画面上にエラーが表示される問題の修正

***

# Krugle Squad v0.3.7

Krugle Squad v0.3.7では、クライアント切断後もサーバー側でAI応答を継続できるようになり、承認やユーザーへの質問が必要な場合には回答を待機し、その後同じ処理位置から再開できるようになりました。Scheduled Taskではコードの直接実行に対応し、BlueprintのScript Nodeには行番号表示やフルスクリーン表示を備えたコードエディターを追加しました。File Syncでは同期先Workspaceディレクトリの指定と帯域制御に対応しました。Web Admin Consoleではスマートフォン・タブレットへの対応、メニュー単位の権限制御、Core Skill Pack管理などを追加しました。このほか、長時間稼働するSandboxの接続切断、停止後もAI処理が継続する問題、無効化されたアカウントの既存サインインが有効なままとなる問題、金額表記が数式としてレンダリングされる問題などを修正しました。

### 〖重要〗アップデート時の注意事項

1. 再インストールまたはアップデートの前に、`/opt/arcfact/data`をバックアップしてください。
2. 新しいインストーラーを展開し、`upgrade.sh`を実行して既存のSquad環境をアップデートしてください。

### 新機能

* ディレクトリ一覧におけるファイル更新日時の任意表示
* クライアント切断後もサーバー側で現在のAI応答を完了する処理の追加
* AI応答処理におけるキュー状態および待機状態の表示
* AIによる承認要求・質問発生時の処理一時停止
* ユーザー回答後に同じ処理位置から会話を再開する機能
* サーバーからディスパッチされた会話における承認・質問待機への対応
* チャットへのファイル貼り付けおよびドラッグ＆ドロップによるContext追加
* Web Chatにおけるリンクプレビュー表示
* デバイスタイプ単位でのサインイン枠管理
* 同一デバイスタイプからの新規サインインによる既存サインインの置き換え
* File Syncにおける同期先Workspaceディレクトリの指定
* File Syncにおける帯域制御
* ファイル保存時における他ユーザーによる変更有無の事前確認
* File Managerにおける複数フォルダサイズの一括表示
* AIが実行したTool Operationを記録するOperation Logの追加
* SkillのPrivate Copy作成時におけるSkill名の一貫性維持
* Preset Skill名のユーザー言語での表示
* Scheduled Taskの独立したバックグラウンドプロセスでの実行
* Scheduled Task一覧における最終実行ステータスの表示
* Scheduled Taskにおけるコード直接実行タイプの追加
* Scheduled Taskから参照するファイルが存在しない場合の警告表示
* Blueprint Script NodeにおけるFile Volumeからのファイル選択
* Blueprint Script Nodeのコードエディターにおける行番号表示
* Blueprint Script Nodeのコードエディターにおけるフルスクリーン表示
* Blueprint Script NodeのコードエディターにおけるOne Lightテーマ対応
* Blueprint Inputの保存およびAI応答前の表示
* Web File Managerにおける複数ファイルの一括Unhide
* Memory Serviceにおけるユーザー出力言語への対応
* Memory Relayが有効化されていない理由の管理者向け表示
* サイズ上限を超えるページの分割解析およびMarkdown再結合
* Skill Cardにおける説明文の長さ制限
* Skill Cardにおけるデフォルトカバー画像の表示
* Blueprint実行要件における必要なWorkspace Script Fileの表示
* File Syncにおける復旧可能な同期問題を表示するProblem Listの追加
* User Menuにおけるアカウント表示名の表示

### 改善

* Skill Copy、Container Operationなど時間を要する処理の非同期化によるAPI応答性の改善
* ディレクトリ表示時の変換ステータス確認対象を当該ディレクトリ内ファイルのみに限定
* 大規模アカウントにおけるディレクトリ表示性能の改善
* AI Activity TrackingおよびDebug Recordの廃止とPersonal AI Diagnosis Historyへの置き換え
* Risk Prediction機能の廃止
* 全ユーザーに必須のSkillおよびWorkerに対するDelete / Fire操作の非表示化
* サーバー側で適用されるSync Ignore Ruleのクライアントへの通知
* File Sync再スキャン処理のバックグラウンド化およびステータス表示
* Cover、Icon、Avatar、File DownloadにおけるCache Validation対応
* System Taskで利用するSkillのユーザーディレクトリへのコピー廃止
* 同名リソースの同時作成時におけるConflict通知
* Preset Contentの要求言語への対応
* Cover Imageの言語別マッチング
* OnlyOffice Document Server連携の廃止
* すべてのBlueprint Script Nodeの会話Workspace内実行への統一
* Scheduled Taskの実行時刻計算のUTCへの統一
* Scheduled Taskが作成する会話名へのローカル時刻適用
* Blueprint Development Workflow Presetにおける次Stage Cardへの設定引き継ぎ
* Blueprint Stage Labelからの絵文字削除
* Blueprintによるコマンド実行前の確認処理追加
* WebPおよびAVIF画像の認識改善
* Worker Command Blacklistへのデータベース書き込みコマンド追加
* User InformationのLocal Profile優先読み込み

### バグ修正

* 長時間稼働するSandboxでIDE、Preview、Browserなどの接続が失われる問題の修正
* 正常なSandboxが誤って再作成される問題の修正
* AI応答停止後もSandbox内でAI処理が継続する問題の修正
* Context Compactionの利用量が誤分類される問題の修正
* キャンセルされた画像・動画・長時間音声・Text-to-Speech呼び出しの利用量記録の修正
* 再開した会話の利用量記録が早期終了する問題の修正
* Sandbox Outputが早期にTimeoutする問題の修正
* Rate Limitが解除されず継続する場合がある問題の修正
* アカウントの無効化・削除・パスワード変更後も既存サインインが有効なままとなる問題の修正
* 二要素認証完了前にサインイン枠を消費する問題の修正
* サインインおよび権限チェックに関する複数の問題の修正
* ConnectorおよびModel Secretがクライアントへ返される問題の修正
* Contextとして選択したフォルダがAIへ渡されない問題の修正
* AI応答停止時に生成済みテキストが失われる問題の修正
* Unattended RunでWorker Command Blacklistが適用されない問題の修正
* Device LedgerのCredential FieldがTool Result内でマスクされない問題の修正
* Device Last Seen時刻が不正確になる問題の修正
* 新規会話の初回Turn利用量が会話利用量に計上されない問題の修正
* アップデート後にBuilt-in Skillが名前競合として報告される問題の修正
* 所有済みOfficial Skillが未追加として表示される問題の修正
* 会話復元後にInput Placeholderが残る問題の修正
* 空のMessage Bubbleが表示される問題の修正
* Shareが受信者またはWeb Admin Consoleの権限付与対象者へ届かない問題の修正
* SSO Profile PictureがProfile参照時にのみ更新される問題の修正
* Web Chat、File Preview、PDF Exportで金額表記が数式としてレンダリングされる問題の修正
* Proxy環境でLink Previewが失敗する問題の修正
* 大量の空白を含むMessageによってServer処理が停止する問題の修正
* File WatcherおよびPermission WatcherがHome Directory全体を監視し過剰なResourceを消費する問題の修正
* Watcherの監視範囲を表示対象Directory内に限定し、Top-level Directory変更時に再構築する処理への変更
* あるDeviceで行ったAppearance変更が他Deviceに反映されない問題の修正
* WorkerのSkill File欠落時に会話が失敗する問題の修正
* Companion Browser無効化、Skill Provisioning、Connection、Channel Authenticationの各失敗理由の個別表示
* Public Catalog外のInstalled WorkerおよびPreset Official WorkerでRaw Identifierが表示される問題の修正
* BlueprintでWorkspace Fileを利用した際のImport Errorの修正
* Chat Interaction ModeにおけるBlueprint Lookup失敗の修正
* Inputが存在しない場合にもBlueprint Input Cardが表示される問題の修正
* Memory Serviceが破損したEmbedding Model Bindingを修復しない問題の修正
* Directory切り替え後にGit Logを読み込めない問題の修正
* Blueprint Variable Input欄が入力内容に応じて拡張されない問題の修正
* Local UserとDirectory User間でAccount Display Nameが同期しない問題の修正
* サーバー側で強制されるSync Ignore RuleがUI上でLocked表示されない問題の修正

### Web Admin Console

#### 新機能

* 1つのModel Connectionに対する複数Model設定
* Modelごとの任意Display NameおよびContext Window設定
* Asset ManagementへのCore Skill Pack Panel追加
* Active ReleaseおよびPrevious Releaseの表示
* Manifest Detail、Pending Pack、Scan Result、Rollback Resultの表示
* Core Skill Packの再スキャンおよび確認付きPrevious Release Rollback
* Asset ManagementにおけるBundle ImportおよびDeployment Asset対応
* Web AppおよびWeb Admin ConsoleにおけるClient Platform・OS情報の報告
* Usernameクリック時のUser Management検索条件自動入力
* スマートフォン、タブレット、狭幅DesktopへのResponsive対応
* 1024px未満におけるSide NavigationのDrawer化
* スマートフォンにおけるDialogおよびSide PanelのFull Screen表示
* スマートフォンにおけるAdmin TableのCard Layout表示
* メニュー単位のPermission設定
* Web Admin Console Sign-in権限を付与されたAccountのみによるサインイン制限
* Permission Subject詳細のHoverおよびClick表示
* Password Reset FieldのShow / Hide切り替え

#### 改善

* Official BlueprintおよびWorkerのMarket Visibility Tagの一括編集
* Legacy DeploymentにおけるReview Center、Client Version Policy、Launcher Policyの非表示化
* Asset ConsoleのBlueprint ListをすべてのDeploymentで表示
* BlueprintおよびWorker TabにおけるCard単位Actionおよび一括編集
* 複数Official Blueprint / Workerの単一ZIPファイルへのExport
* 大容量Bundle Uploadへの対応
* Upload上限を超えるファイルに対する明確なエラーメッセージ表示
* Model DialogのConnectionセクションとModelsセクションへの分割
* ModelごとのContext WindowがConnection Defaultを継承する仕組みの説明追加

#### バグ修正

* Local Storageに保存されたAvatarがWeb Admin ConsoleのUser Managementに表示されない問題の修正
* SidebarおよびSign-in PageにBranding設定が反映されない問題の修正
* Gateway Subpath配下でWeb Admin Consoleが読み込めない問題の修正
* Group PickerがGroup Hierarchyに従わない問題の修正
* Password Reset時に確認が求められない問題の修正
* User PageにおけるNickname Field Labelの言語間不整合の修正
* 稼働していないSandboxにClose Actionが表示される問題の修正
* Drawerから開いたDialogでEscキーを押した際にDrawerまで閉じる問題の修正
* スマートフォンにおけるPager、Tab Bar、Card Tap、Select Allの操作不具合の修正
* スマートフォンにおけるCard Tap Targetの拡大
* Full-screen DialogからDate Panelがはみ出す問題の修正
* Drawer内Entry選択後もDrawerが開いたままとなる問題の修正
* Drawer表示中に背面Pageを操作できる問題の修正
