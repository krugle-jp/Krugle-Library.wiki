*2025.06.28更新

この不具合の修正バージョンでとして、KLiP v0.7.2を緊急リリースいたしました。

この修正により、~/.klipフォルダ内にconfig.yamlが存在しない場合、本来の仕様通りログイン後に以下の「モデルセットアップウィザード」に遷移する挙動となります。
<img width="357" alt="image" src="https://github.com/user-attachments/assets/456d76dc-9e19-4ce6-be8e-89c8175ce7af" />

こちらを使用することによりconfig.yamlが自動的に生成される形になります。

ご不便をおかけいたしましたことをお詫びいたします。


---

KLiPのv0.7.0から、設定ファイルが旧来の`config.json`から`config.yaml`に変更となりました。
これに伴う設定内容の移行のため、ログイン時のセットアップウィザードが起動する形がとられていますが、一部のユーザ様ではv0.7.1で「ログイン」の状態からの遷移ができない事象が発生しているというご報告をいただいています。

それらのケースでは、config.yamlの初期生成が正常にできていないこと状況であることが判明しています。
現在この件は不具合として調査中であり、根本的な原因が発見され次第適宜修正をする見込みとなっています。


それまでの期間、もし同様の事象が発生した場合には以下の暫定的な回避策にてご対応をお願いいたします。

1. VScodeを落とした状態
2. 以下のサンプルconfig.yamlを[/user/.klip]フォルダに配置

```yaml

models:
  - name: Krugle Code 15B Chat Local
    model: krugle-code-15b-chat
    provider: shasta
    apiBase: http://localhost:5668
    roles:
      - chat
      - edit
      - apply
      - autocomplete
    defaultCompletionOptions:
      contextLength: 16384
      temperature: 0.7
      topK: 45
      topP: 0.75
      maxTokens: 4096
  - name: Krugle Text Embedding Local
    model: krugle-text-embedding
    provider: shasta
    apiBase: http://127.0.0.1:5668
    roles:
      - embed
    defaultCompletionOptions:
      contextLength: 16384
      temperature: 0.7
      topK: 45
      topP: 0.75
      maxTokens: 4096
  - model: claude-3-7-sonnet-20250219
    apiKey: API_KEY
    provider: anthropic
    template: anthropic
    name: Claude 3.7 Sonet
    reasoning: true
    roles:
      - chat
      - edit
      - apply
    defaultCompletionOptions:
      contextLength: 200000
  - model: gpt-4o
    systemMessage: You are an expert software developer. You give helpful and
      concise responses.
    provider: openai
    apiKey: API_KEY
    name: GPT-4o
    roles:
      - chat
      - edit
      - apply
    defaultCompletionOptions:
      contextLength: 128000
context:
  - provider: codebase
    params:
      nFinal: 20
  - provider: code
  - provider: folder
  - provider: tree
  - provider: docs
  - provider: terminal
  - provider: diff
  - provider: search
  - provider: url
  - provider: open
  - provider: problems
  - provider: clipboard
  - provider: os
  - provider: debugger
  - provider: krugleknow
  - provider: skeleton
  - provider: commit
  - provider: web
    params:
      engine: google
      apiKey: YOUR_SERP_API_KEY
      n: 5
      country: us
      language: en
      useChromium: true
prompts:
  - name: inspect
    description: Code Quality and Security Check
    prompt: >-
      Please carefully analyze the provided code and conduct a comprehensive
      code review. Please pay special attention to the following aspects and
      provide detailed analysis and improvement suggestions:
        - Syntax errors: Check for syntax issues, type mismatches, or undefined variables
        - Logic defects: Identify potential logic flaws, improper boundary condition handling, infinite loops, or performance bottlenecks
        - Security vulnerabilities: Detect SQL injection, XSS attacks, CSRF vulnerabilities, unvalidated user input, and other security risks
        - Code quality: Evaluate code readability, modularity, naming conventions, and comment completeness
        - Best practices: Point out areas that don't conform to industry best practices and provide improvement suggestions

      Please list the issues found in order of severity, and provide specific
      solutions for each problem.
docs:
  - name: Krugle
    startUrl: https://krugle.co.jp
    favicon: ""
mcpServers:
  - name: Time
    command: uvx
    args:
      - mcp-server-time
      - --local-timezone
      - Asia/Tokyo
name: KLiP Assistant
version: 1.0.0
schema: v1

```


3. VScodeを起動してKLiPにログイン
4. config.yaml中のパラメータを修正（各モデルのapiBase URLなど）


お手数をおかけしますが、よろしくお願いいたします。


