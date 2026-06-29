<!-- obsidian --><h1 data-heading="**1. 概要**"><strong>1. 概要</strong></h1>
<p>本手順書では、以下の2つのパッケージを使用して、Flow LiteとKrugle Biblioを導入する手順を説明します。</p>

区分 | 製品 / コンポーネント | パッケージ例 | GPU
-- | -- | -- | --
A | Flow Lite GPU | flow-lite-gpu-*.tar.gz | 必須
B | Krugle Biblio | biblio-*.tar.gz | -


<hr>
<h1 data-heading="**10. 導入完了確認チェックリスト**"><strong>10. 導入完了確認チェックリスト</strong></h1>
<p>以下を確認してください。</p>
<ul>
<li>Flow Lite が起動していること</li>
<li>Flow Lite のライセンスファイル <code>/opt/flow-lite/archaea.lic</code> が配置されていること</li>
<li>Biblio が起動していること</li>
<li>Biblio のDBマイグレーションが完了していること</li>
<li><code>https://&#x3C;host>/biblio/</code> で Krugle Biblio にアクセスできること</li>
<li><code>docker ps</code> で関連コンテナが起動していること</li>
</ul>
<hr>