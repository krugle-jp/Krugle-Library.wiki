<html>
<head>

</head>
<body>

<p class="p4"><span class="s4"><h2><b>概要</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1">Krugle Code LLM が動作する Shasta では最大120Kトークンをサポートしており、長いコンテキストを扱うことが可能です。</p>
<p class="p1">ただし、それは稼働環境が持つGPUのVRAM容量と密接に関係しており、設定によっては著しい性能劣化をもたらす可能性もありますので注意が必要です。</p>
<p class="p2"><br></p>
<p class="p1">運用上、特に重要となる設定は以下の2つです。</p>
<p class="p4"><span class="s4"><ul><li>
<p class="p1">contextLength</p>
<p class="p2">入力として扱うコンテキスト長の上限</p>
</li><li>
<p class="p1">maxTokens</p>
<p class="p2">出力トークン数の上限</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1">これらの設定値は、単純に大きくすればよいものではありません。</p>
<p class="p1"><span class="s2"><b>GPU VRAM の消費量、応答性能、共有環境での安定性</b></span>に直接影響するため、用途に応じた現実的な設定が必要です。</p>
<p class="p2"><br></p>
<p class="p1">また、実際のVRAM消費量は設定値だけで決まるわけではありません。</p>
<p class="p3"><b>対話履歴、システムプロンプト、添付文脈、RAGで追加される参照情報、長文化したユーザ入力</b><span class="s3"> などにより、同じ設定値でも実消費量が重くなることがあります。</span></p>
<p class="p4"><span class="s4"><hr></span></p>
<p class="p4"><span class="s4"><h2><b>本ドキュメントの目的</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1">本ページでは、以下を目的として説明します。</p>
<p class="p4"><span class="s4"><ul><li>
<p class="p1">contextLength<span class="s1"> / </span>maxTokens<span class="s1"> の役割を整理する</span></p>
</li><li>
<p class="p1">設定値と VRAM 消費の関係を理解する</p>
</li><li>
<p class="p1">実際の入力内容によって VRAM 使用量が増えるケースを把握する</p>
</li><li>
<p class="p1">GPU に載りきらない場合に何が起きるかを理解する</p>
</li><li>
<p class="p1">運用時の推奨設定を示す</p>
</li><li>
<p class="p1">遅延や性能劣化が発生した際の確認ポイントをまとめる</p>
</li></ul></span></p>
<p class="p4"><span class="s4"><hr></span></p>
<p class="p4"><span class="s4"><h2><b>設定パラメータ</b></h2></span></p>
<p class="p2"><br></p>
<p class="p4"><span class="s4"><h3><b>contextLength</b></h3></span></p>
<p class="p2"><br></p>
<p class="p1">LLM が入力として扱うコンテキスト長の上限です。</p>
<p class="p1">プロンプト本文、システムメッセージ、会話履歴、添付された文脈などを含めた<span class="s2"><b>入力全体の上限</b></span>に関係します。</p>
<p class="p2"><br></p>
<p class="p1">この値を大きくすると、より長いコード、文書、会話履歴を保持したまま推論できます。</p>
<p class="p1">その一方で、推論時に保持すべき情報量も増えるため、<span class="s2"><b>VRAM 使用量が増加しやすくなります</b></span>。</p>
<p class="p2"><br></p>
<p class="p4"><span class="s4"><h3><b>maxTokens</b></h3></span></p>
<p class="p2"><br></p>
<p class="p1">LLM が生成する出力トークン数の上限です。</p>
<p class="p1">長い回答を返せるようになりますが、必要以上に大きい値を設定すると、応答完了までの時間が長くなることがあります。</p>
<p class="p2"><br></p>
<p class="p4"><span class="s4"><h3><b>contextLengthとmaxTokensの関係性</b></h3></span></p>
<p class="p2"><br></p>
<p class="p1">一般的に、contextLenghthに対するmaxTokensの割合は4:1がベストバランスとされています。</p>
<p class="p1">長い回答を得たい場合にはその割合を最大で2：1まで拡大することができますが、それを超えることは回答精度やリソース消費の観点からお勧めできません。</p>
<p class="p2"><br></p>
<p class="p4"><span class="s4"><hr></span></p>
<p class="p4"><span class="s4"><h2><b>実際のVRAM消費は「設定値」だけでは決まらない</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1">運用上、特に注意が必要なのはこの点です。</p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">contextLength</span> が同じでも、実際にセッションへ投入される入力内容が大きいほど、推論時の負荷は重くなります。</p>
<p class="p3"><span class="s3">特に以下のような要素が積み上がると、</span><b>想定より早く VRAM 消費が増え、性能低下につながる</b><span class="s3">ことがあります。</span></p>
<p class="p4"><span class="s4"><ul><li>
<p class="p1">長く蓄積された対話履歴</p>
</li><li>
<p class="p1">長文のシステムプロンプト</p>
</li><li>
<p class="p1">添付されたコードやドキュメント</p>
</li><li>
<p class="p1">RAG により追加された参照文書</p>
</li><li>
<p class="p1">長文のユーザ入力</p>
</li><li>
<p class="p1">複数ターンにまたがる要約されていない会話文脈</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1">つまり、<span class="s1">contextLength: 16384</span> に設定していても、常に同じ負荷で動くわけではありません。</p>
<p class="p3"><b>実際にどれだけの文脈がその都度プロンプトへ含まれているか</b><span class="s3"> が、性能に大きく影響します。</span></p>
<p class="p4"><span class="s4"><hr></span></p>
<p class="p4"><span class="s4"><h2><b>実務上の理解</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">contextLength</span> は「確保可能な最大枠」に近い考え方です。</p>
<p class="p1">しかし、実際の負荷はその枠の中で何をどれだけ使っているかで変わります。</p>
<p class="p2"><br></p>
<p class="p1">たとえば以下の2つは、同じ設定値でも負荷が異なります。</p>
<p class="p2"><br></p>
<p class="p4"><span class="s4"><h3><b>ケースA</b></h3></span></p>
<p class="p4"><span class="s4"><ul><li>
<p class="p1">contextLength: 16384</p>
</li><li>
<p class="p1">短い会話履歴</p>
</li><li>
<p class="p1">添付なし</p>
</li><li>
<p class="p1">短い質問</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1">この場合は比較的軽く動く可能性があります。</p>
<p class="p2"><br></p>
<p class="p4"><span class="s4"><h3><b>ケースB</b></h3></span></p>
<p class="p4"><span class="s4"><ul><li>
<p class="p1">contextLength: 16384</p>
</li><li>
<p class="p1">長い対話履歴が継続</p>
</li><li>
<p class="p1">コード断片やドキュメントを複数添付</p>
</li><li>
<p class="p1">RAG による参照文書も追加</p>
</li><li>
<p class="p1">出力も長め</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1">この場合、同じ設定値でも実負荷はかなり重くなります。</p>
<p class="p2"><br></p>
<p class="p1">そのため、設定値だけ見て「この環境なら大丈夫」と判断するのではなく、</p>
<p class="p3"><b>履歴や添付文脈の運用方法も含めて考える</b><span class="s3">必要があります。</span></p>
<p class="p4"><span class="s4"><hr></span></p>
<p class="p4"><span class="s4"><h2><b>よく使用する設定値</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1">一般的には、以下のような値を利用します。</p>
<p class="p4"><span class="s4"><ul><li>
<p class="p1">2048</p>
</li><li>
<p class="p1">4096</p>
</li><li>
<p class="p1">8192</p>
</li><li>
<p class="p1">16384</p>
</li><li>
<p class="p1">32768</p>
</li><li>
<p class="p1">65536</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1">実運用では、まずは以下を起点にするのが推奨です。</p>
<p class="p4"><span class="s4"><ul><li>
<p class="p1">通常運用</p>
<p class="p2">contextLength: 8192</p>
<p class="p2">maxTokens: 2048</p>
</li><li>
<p class="p1">やや長めの文脈を扱う場合</p>
<p class="p2">contextLength: 16384</p>
<p class="p2">maxTokens: 4096</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">32768</span> 以上は、GPU VRAM に十分な余裕がある場合や、明確に長い文脈が必要な場合に限定して利用してください。</p>
<p class="p4"><span class="s4"><hr></span></p>
<p class="p4"><span class="s4"><h2><b>設定例</b></h2></span></p>
<p class="p2"><br></p>
<p class="p4"><span class="s4"><h3><b>軽めの通常運用</b></h3></span></p>


<pre><code>contextLength: 8192
maxTokens: 2048</code></pre>


<p class="p1"><span class="s1"><h3><b>コード読解・レビュー向けの標準運用</b></h3></span></p>


<pre><code>contextLength: 16384
maxTokens: 4096</code></pre>


<p class="p1"><span class="s1"><h3><b>長い文脈が必要な特殊用途</b></h3></span></p>


<pre><code>contextLength: 32768
maxTokens: 4096</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>VRAM 消費との関係</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Shasta は、モデルを GPU 上にロードして推論を行います。</p>
<p class="p3">このとき、モデル本体に加えて、推論時に利用する各種メモリ領域が VRAM を消費します。特に <span class="s2">contextLength</span> を大きくすると、推論時に保持する情報量が増えるため、VRAM 使用量が増加します。</p>
<p class="p2"><br></p>
<p class="p3">概ね、以下の傾向があります。</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">モデルサイズが大きいほど VRAM を消費しやすい</p>
</li><li>
<p class="p1"><span class="s1">contextLength</span> が長いほど VRAM を消費しやすい</p>
</li><li>
<p class="p1">実際の入力文脈が長いほど VRAM 負荷が重くなりやすい</p>
</li><li>
<p class="p1">対話履歴や添付文脈が蓄積すると、同じ設定でも重くなりやすい</p>
</li><li>
<p class="p1">GPU に載りきらない場合、一部処理が CPU 側へオフロードされる</p>
</li><li>
<p class="p1">CPU オフロードが発生すると、応答性能が大きく低下する</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>15Bモデル利用時の参考値</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">以下は 15B モデル利用時の参考目安です。</p>
<p class="p3">実際の消費量は、量子化方式、実行条件、同時実行状況、実際に投入される文脈量などによって前後します。</p>



contextLength | maxTokens | VRAM目安
-- | -- | --
8192 | 4096 | 約12GB
16384 | 4096 | 約15GB
32768 | 4096 | 約20GB




<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>運用上の注意点</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">contextLength</span> は最大枠であり、実負荷は実際の入力総量で変わる</p>
</li><li>
<p class="p1">長い対話履歴は、それ自体が性能劣化要因になる</p>
</li><li>
<p class="p1">添付文脈やRAG結果が多いほど、同じ設定でも重くなりやすい</p>
</li><li>
<p class="p1">長時間セッションでは、後半になるほど遅くなることがある</p>
</li><li>
<p class="p1">設定変更だけでなく、履歴整理や新規セッション化も有効な対策になる</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>まとめ</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2">contextLength</span> と <span class="s2">maxTokens</span> は、単純に大きければよいというものではありません。</p>
<p class="p3">特に <span class="s2">contextLength</span> は VRAM 消費に強く影響し、GPU に載りきらない場合は CPU オフロードが発生して、応答性能が大きく低下します。</p>
<p class="p2"><br></p>
<p class="p3">さらに実運用では、<span class="s3"><b>対話履歴、添付文脈、RAGで追加された参照情報などの実入力総量</b></span> によって、同じ設定値でも負荷が大きく変わります。</p>
<p class="p2"><br></p>
<p class="p3">そのため、運用上は以下を基本方針としてください。</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">まずは </span>8192 / 2048<span class="s1"> から始める</span></p>
</li><li>
<p class="p1">必要があれば <span class="s1">16384 / 4096</span> へ段階的に上げる</p>
</li><li>
<p class="p1"><span class="s1">32768</span> 以上は特殊用途向けとする</p>
</li><li>
<p class="p1">性能問題が起きたら、まず <span class="s1">shasta ps</span> を確認する</p>
</li><li>
<p class="p1">長期セッションでは履歴肥大化も疑う</p>
</li><li>
<p class="p1">必要に応じて新規セッション化や履歴要約を行う</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>


</body>
</html>