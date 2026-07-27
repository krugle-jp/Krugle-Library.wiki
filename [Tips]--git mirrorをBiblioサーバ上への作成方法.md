
# Apache2によるGitリポジトリ再公開手順

## 1. 目的

上流Gitリポジトリへアクセス可能なLinuxユーザー `biblio` がリポジトリを取得し、その内容をApache2経由で別のクライアントへ公開します。

公開方式には、Git標準のSmart HTTPバックエンドである `git-http-backend` を使用します。

構成は次のとおりです。

```text
上流Gitリポジトリ
        |
        | git clone --mirror
        | 実行ユーザー: biblio
        v
/srv/git/sample-files.git
        |
        | Apache2 + git-http-backend
        | 実行ユーザー: www-data
        v
http://192.168.10.35:50080/git/sample-files.git
```

役割は以下です。実際の環境に合わせて調整してください。


```text
biblio
  - 上流Gitリポジトリへアクセス
  - 公開用mirrorリポジトリを作成
  - 定期的にfetchして更新

www-data
  - Apache2の実行ユーザー
  - git-http-backendでリポジトリを公開
  - 公開リポジトリの所有者
```

共有グループには既存の `www-data` グループを使用します。

---

# 2. 前提環境

本手順は以下を前提とします。

```text
OS             : Ubuntu Server 24.04 LTS
Apache         : Apache 2.4
Git公開ポート : TCP 50080 (Biblio/Squadと競合しないようにポートを80から変更しています)
Git保存先      : /srv/git
公開リポジトリ : /srv/git/sample-files.git
取得ユーザー   : biblio
Apacheユーザー : www-data
認証ユーザー   : biblio
```

---

# 3. 必要パッケージのインストール

```bash
sudo apt update

sudo apt install -y \
  apache2 \
  apache2-utils \
  git
```

バージョン確認：

```bash
apache2 -v
git --version
```

---

# 4. Apacheモジュールの有効化

```bash
sudo a2enmod cgid
sudo a2enmod alias
sudo a2enmod env
sudo a2enmod setenvif
sudo a2enmod auth_basic
sudo a2enmod authn_file
sudo a2enmod authz_user
```

有効化状態を確認します。

```bash
sudo apache2ctl -M | grep -E \
  'cgid|alias|env|setenvif|auth_basic|authn_file|authz_user'
```

最低限、以下が表示されます。

```text
cgid_module
alias_module
env_module
setenvif_module
auth_basic_module
authn_file_module
authz_user_module
```

---

# 5. `biblio` ユーザーを `www-data` グループへ追加

現在の所属を確認します。

```bash
id biblio
```

`www-data` グループに未所属の場合は追加します。

```bash
sudo usermod -aG www-data biblio
```

確認：

```bash
id biblio
```

期待する出力例：

```text
uid=1001(biblio) gid=1001(biblio) groups=1001(biblio),33(www-data)
```

グループ追加後は、`biblio` のログインセッションを一度終了して再ログインしてください。

一時的に新しいグループ情報を反映する場合：

```bash
sudo -iu biblio
```

---

# 6. Git公開ディレクトリの作成

```bash
sudo mkdir -p /srv/git
```

所有者と権限を設定します。

```bash
sudo chown root:www-data /srv/git
sudo chmod 2770 /srv/git
```

確認：

```bash
ls -ld /srv/git
```

期待例：

```text
drwxrws--- root www-data /srv/git
```

先頭の `2` はsetgidです。

これにより、`/srv/git` 配下に作成されるファイルやディレクトリは、原則として `www-data` グループを継承します。

---

# 7. `git-http-backend` の場所を確認

```bash
git --exec-path
```

Ubuntuでは通常、次の場所です。

```text
/usr/lib/git-core
```

実行ファイルを確認します。

```bash
ls -l /usr/lib/git-core/git-http-backend
```

実際のパスが異なる場合は、後述するApache設定の `ScriptAlias` を修正してください。

---

# 8. 公開用mirrorリポジトリの作成

## 8.1 推奨方法：上流リポジトリから直接mirror clone

上流リポジトリへアクセス可能な `biblio` ユーザーで実行します。

```bash
sudo -u biblio bash -c '
  umask 0007
  git clone --mirror \
    "<上流GitリポジトリURL>" \
    /srv/git/sample-files.git
'
```

例：

```bash
sudo -u biblio bash -c '
  umask 0007
  git clone --mirror \
    https://example.com/scm/sample-files.git \
    /srv/git/sample-files.git
'
```

AWS CodeCommitの場合の例：

```bash
sudo -u biblio bash -c '
  umask 0007
  git clone --mirror \
    https://git-codecommit.ap-northeast-1.amazonaws.com/v1/repos/sample-files \
    /srv/git/sample-files.git
'
```

`--mirror` を使用すると、以下も含めて複製されます。

```text
ブランチ
タグ
remote refs
notes
その他のref
```

公開用リポジトリには作業ツリーはありません。

---

## 8.2 既に通常clone済みの場合

通常clone済みリポジトリが以下にあるとします。

```text
/home/biblio/repos/sample-files
```

上流URLへ再接続できる場合は、通常cloneのorigin URLを取得します。

```bash
ORIGIN_URL="$(
  sudo -u biblio git \
    -C /home/biblio/repos/sample-files \
    remote get-url origin
)"
```

そのURLからmirror cloneします。

```bash
sudo -u biblio bash -c "
  umask 0007
  git clone --mirror \
    '${ORIGIN_URL}' \
    /srv/git/sample-files.git
"
```

上流へ接続できず、手元の通常cloneだけを利用する場合：

```bash
sudo -u biblio bash -c '
  umask 0007
  git clone \
    --bare \
    --no-hardlinks \
    /home/biblio/repos/sample-files \
    /srv/git/sample-files.git
'
```

ただし、通常cloneからの `--bare` では、すべてのremote-tracking branchが期待どおり公開ブランチにならない場合があります。

可能な限り、上流URLから `git clone --mirror` を実施してください。

---

# 9. 公開リポジトリの所有権設定

Apacheの `git-http-backend` は `www-data` として動作します。

Gitの `safe.directory` 判定はグループではなく、主に実行ユーザーと所有者UIDの違いを確認します。

そのため、公開用bareリポジトリの所有者を `www-data` にします。

```bash
sudo chown -R www-data:www-data \
  /srv/git/sample-files.git
```

ディレクトリ権限：

```bash
sudo find /srv/git/sample-files.git \
  -type d \
  -exec chmod 2770 {} \;
```

ファイル権限：

```bash
sudo find /srv/git/sample-files.git \
  -type f \
  -exec chmod 660 {} \;
```

確認：

```bash
ls -ld /srv/git/sample-files.git
ls -l /srv/git/sample-files.git
```

期待例：

```text
drwxrws--- www-data www-data sample-files.git
```

トップ階層は次のようになります。

```text
branches/
config
description
HEAD
hooks/
info/
objects/
packed-refs
refs/
```

---

# 10. bareリポジトリの確認

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  rev-parse --is-bare-repository
```

期待値：

```text
true
```

refを確認します。

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  show-ref
```

期待例：

```text
8643424bba73ceaa55b10c44a05f3f466483bc8f refs/heads/main
```

HEADを確認します。

```bash
cat /srv/git/sample-files.git/HEAD
```

期待例：

```text
ref: refs/heads/main
```

HEADが正しくない場合：

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  symbolic-ref HEAD refs/heads/main
```

---

# 11. 読み取り専用設定

Apache経由でcloneとfetchだけを許可し、pushを禁止します。

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  config http.receivepack false
```

確認：

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  config --get http.receivepack
```

期待値：

```text
false
```

---

# 12. Gitの `safe.directory` 設定

公開リポジトリの所有者は `www-data` です。

`biblio` ユーザーが直接mirror更新を行う場合、所有者不一致になるため、システム設定で対象リポジトリを許可します。

```bash
sudo git config --system --add \
  safe.directory /srv/git/sample-files.git
```

確認：

```bash
sudo git config --system --get-all safe.directory
```

期待値：

```text
/srv/git/sample-files.git
```

次の設定は使用しないでください。

```bash
sudo git config --system --add safe.directory '*'
```

すべてのリポジトリを無条件に信頼する設定になるためです。

---

# 13. Basic認証ファイルの作成

認証ファイル用ディレクトリを作ります。
パスワードの長さは16文字以上にしてください。

```bash
sudo mkdir -p /etc/apache2/git
```

認証ユーザー `biblio` を作成します。

初回作成時：

```bash
sudo htpasswd -cB \
  /etc/apache2/git/htpasswd \
  biblio
```

2回目以降のパスワード変更：

```bash
sudo htpasswd -B \
  /etc/apache2/git/htpasswd \
  biblio
```

`-c` は初回だけ使用してください。

既存ファイルに対して `-c` を付けると、他の登録ユーザーが削除される可能性があります。

パスワードを確認します。

```bash
sudo htpasswd -v \
  /etc/apache2/git/htpasswd \
  biblio
```

期待値：

```text
Password for user biblio correct.
```

認証ファイルの権限を設定します。

```bash
sudo chown root:www-data \
  /etc/apache2/git/htpasswd

sudo chmod 640 \
  /etc/apache2/git/htpasswd
```

Apacheから読み取れるか確認します。

```bash
sudo -u www-data test \
  -r /etc/apache2/git/htpasswd \
  && echo "htpasswd readable"
```

---

# 14. Apacheの待受ポート設定

`/etc/apache2/ports.conf` を編集します。

```bash
sudo vi /etc/apache2/ports.conf
```

以下を追加します。

```apache
Listen 50080
```

既に設定済みの場合は重複させないでください。

確認：

```bash
grep -n "50080" /etc/apache2/ports.conf
```

---

# 15. Apache VirtualHost設定

設定ファイルを作成します。

```bash
sudo vi /etc/apache2/sites-available/git-server.conf
```

以下を記載します。

```apache
<VirtualHost *:50080>
    ServerName 192.168.10.35

    SetEnv GIT_PROJECT_ROOT /srv/git
    SetEnv GIT_HTTP_EXPORT_ALL 1

    SetEnvIf Git-Protocol ".*" GIT_PROTOCOL=$0

    ScriptAlias /git/ /usr/lib/git-core/git-http-backend/

    <Directory "/usr/lib/git-core">
        Options +ExecCGI
        AcceptPathInfo On
        AllowOverride None
        Require all granted
    </Directory>

    <Location "/git/">
        AuthType Basic
        AuthName "Internal Git Server"
        AuthBasicProvider file
        AuthUserFile /etc/apache2/git/htpasswd
        Require valid-user
    </Location>

    ErrorLog ${APACHE_LOG_DIR}/git-server-error.log
    CustomLog ${APACHE_LOG_DIR}/git-server-access.log combined
</VirtualHost>
```

重要な設定は以下です。

```apache
SetEnv GIT_PROJECT_ROOT /srv/git
```

Gitリポジトリのルートディレクトリを指定します。

```apache
SetEnv GIT_HTTP_EXPORT_ALL 1
```

個別の `git-daemon-export-ok` ファイルがなくても公開可能にします。

```apache
ScriptAlias /git/ /usr/lib/git-core/git-http-backend/
```

URL `/git/` を `git-http-backend` CGIへ渡します。

末尾の `/` は両方に付けてください。

```apache
AcceptPathInfo On
```

`sample-files.git/info/refs` のような追加パス情報をCGIへ渡します。

---

# 16. Apacheサイトの有効化

```bash
sudo a2ensite git-server.conf
```

設定文法を確認します。

```bash
sudo apache2ctl configtest
```

期待値：

```text
Syntax OK
```

VirtualHostの適用状態を確認します。

```bash
sudo apache2ctl -S
```

Apacheを再起動します。

```bash
sudo systemctl restart apache2
```

状態確認：

```bash
sudo systemctl status apache2
```

ポート確認：

```bash
sudo ss -lntp | grep 50080
```

期待例：

```text
LISTEN 0 511 0.0.0.0:50080
```

---

# 17. サーバー上でGitリポジトリを検査

リポジトリ全体の整合性を確認します。

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  fsck --full
```

コミットオブジェクトを読めるか確認します。

```bash
COMMIT_ID="$(
  sudo -u www-data git \
    --git-dir=/srv/git/sample-files.git \
    rev-parse refs/heads/main
)"
```

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  cat-file -t "${COMMIT_ID}"
```

期待値：

```text
commit
```

読み取れないファイルを検査します。

```bash
sudo -u www-data find \
  /srv/git/sample-files.git \
  ! -readable \
  -print
```

何も表示されなければ正常です。

---

# 18. サーバー自身からHTTP確認

まず `curl` でGitのref広告を確認します。

```bash
curl -v \
  --user biblio \
  'http://127.0.0.1:50080/git/sample-files.git/info/refs?service=git-upload-pack' \
  --output /tmp/sample-files-info-refs.bin
```

パスワードを入力します。

正常時は以下が返ります。

```text
HTTP/1.1 200 OK
Content-Type: application/x-git-upload-pack-advertisement
```

内容確認：

```bash
strings /tmp/sample-files-info-refs.bin | head -20
```

以下が含まれます。

```text
HEAD
refs/heads/main
```

続いてGitコマンドで確認します。

```bash
git ls-remote \
  http://biblio@127.0.0.1:50080/git/sample-files.git
```

期待例：

```text
8643424bba73ceaa55b10c44a05f3f466483bc8f    HEAD
8643424bba73ceaa55b10c44a05f3f466483bc8f    refs/heads/main
```

---

# 19. Windowsクライアントからclone

PowerShellで実行します。

```powershell
git clone `
  http://biblio@192.168.10.35:50080/git/sample-files.git
```

パスワードを入力します。

正常時：

```text
Cloning into 'sample-files'...
remote: Enumerating objects: ...
Receiving objects: 100%
```

パスワードをURLへ直接含める方法：

```powershell
git clone `
  http://biblio:<password>@192.168.10.35:50080/git/sample-files.git
```

ただし、以下にパスワードが残る可能性があるため推奨しません。

```text
PowerShell履歴
Gitログ
プロセス一覧
監査ログ
```

---

# 20. Windowsに保存された誤った資格情報の削除

以前のパスワードがGit Credential Managerに保存されていると、正しいパスワードを入力する前に認証失敗する場合があります。

PowerShellで削除します。

```powershell
@"
protocol=http
host=192.168.10.35:50080
username=biblio

"@ | git credential reject
```

Windows Credential Managerも確認します。

```powershell
cmdkey /list | Select-String "192.168.10.35"
```

該当する資格情報があれば、Windowsの「資格情報マネージャー」から削除します。

---

# 21. 上流リポジトリとの手動同期

公開mirrorリポジトリを更新します。

```bash
sudo -u biblio bash -c '
  umask 0007
  git \
    --git-dir=/srv/git/sample-files.git \
    remote update --prune
'
```

確認：

```bash
sudo -u www-data git \
  --git-dir=/srv/git/sample-files.git \
  show-ref
```

`umask 0007` により、新規ファイルは原則として次の権限になります。

```text
ファイル       660
ディレクトリ   770
```

グループには `www-data` が継承されます。

---


# 22. 最終的な権限構成

推奨状態は以下です。

```text
/srv/git
  owner : root
  group : www-data
  mode  : 2770

/srv/git/sample-files.git
  owner : www-data
  group : www-data
  mode  : directory 2770
          file      660
```

ユーザー構成：

```text
biblio
  primary group : biblio
  supplementary : www-data

www-data
  Apache実行ユーザー
  公開bareリポジトリ所有者
```

運用方式：

```text
上流取得・同期 : biblio
HTTP公開       : www-data
共有グループ   : www-data
push           : 無効
clone/fetch    : 有効
```
