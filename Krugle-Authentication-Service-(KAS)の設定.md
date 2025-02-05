## KAS概要
Krugle SearchやKrugleAI-Web,KLiPなどのKrugleのサービスでは、デフォルトではユーザー認証は無効になっています。
それに対し、KASによるユーザー認証を設定することにより、ユーザー属性ごとに検索／参照ができるプロジェクトを制限することができます。
認証には外部のLDAPサーバを使用します。

## KASによる認証/認可
KASによる認証/認可を設定することにより、各サービスは以下のように稼働します。

#**1. Krugle Search**
* URLにアクセスした際、ログイン認証画面が表示されます
* ログインしたユーザーの属性に応じて検索/参照できるプロジェクトが制限されます
* 管理画面から、プロジェクト毎にユーザー属性との関連付けをすることができます。

#**2. KrugleAI-Web**
* KrugleAI-Webではシステム設定として固定のユーザーを設定します。
* そのユーザーに許可されたプロジェクトに対してのみAI-Jobの実行が可能です。

#**3. KLiP**
* 端末毎に拡張機能の設定にてユーザー名を指定することができます
* Krugle Search同様、ログインしたユーザーの属性に応じて検索／参照できるプロジェクトが制限されます。


## **KASの設定手順**

**前提：**
外部のLDAPサーバをご用意ください。
今回の例では以下のような設定が投入されていることを前提とします。

*   LDAPサーバ構成： OpenLDAP,phpLDAPadmin
*   管理ログイン: cn=admin,dc=krugle,dc=com
*   パスワード: password
* 　使用ポート： 389/tcp

**サンプルデータ構造 
ユーザー名 -- 所属グループ
* test_user1 - developers、qa
* test_user2 - developers
* test_user3 - developers
* test_user4 - qa
* test_user5 - qa
* test_user6 - qa、pm

  グループ設定
* developers  (cn=developers,ou=groups,dc=krugle,dc=com)
* qa (cn=qa,ou=groups,dc=krugle,dc=com)
* pm (cn=pm,ou=groups,dc=krugle,dc=com)

  OU設定
* groups
* users



LDAP KAS 構成
Krugle サービスを停止:sudo systemctl stop krugle

Docker 構成を編集します。

vi /opt/krugle/docker-compose.yml
filesystem-scmi サービス ボリュームに追加:

- /opt/krugle/scmi/filesystem-scmi/ldap1.properties:/opt/scmi/filesystem-scmi-runtime/ldap1.properties
LDAP 設定を構成します。
vi /opt/krugle/scmi/filesystem-scmi/ldapkas.properties
# Use this switch to enable or disable this plugin (default is enabled=true)
enabled=true

# The domain that should be added to the email value if it doesn't contain the @ sign
# email.defaultdomain=domain.com

# Comma separated list of groups that should be included (you can use the wildcards * and ?)
#includeGroups=group1,group2,user*
# Comma separated list of groups that should be excluded (you can use the wildcards * and ?)
#excludeGroups=group1,group2,user*

ldap.systems=ldap1
LDAP 接続プロパティを設定します。
vi /opt/krugle/scmi/filesystem-scmi/ldap1.properties
ldapHost=YOUR_LDAP_SERVER_HOST
ldapPort=389
ldapRootContext=OU=users,DC=krugle,DC=org
ldapGroupBase=OU=groups,DC=krugle,dc=org
ldapMailAttributeName=mail
ldapManagerDn=CN=admin,DC=krugle,DC=org
ldapManagerPassword=admin
ldapAuthenticationTypes=SIMPLE
ldapAllowMultipleOus=false
ldapSsl=false
ldapUserNameFormat=cn={0}
Krugle サービスを開始します:sudo systemctl start krugle
ハブ構成
認証方法として「Krugle認証サービス（KAS）」を選択します
KASコネクタURLを入力
有効な資格情報を使用して構成をテストし、保存します
画像

KrugleAI Web 構成
編集/opt/krugle/ai-core/settings_live.py：

KE_USERNAME = "test_user2"
KE_PASSWORD = "test_user2"
KLiP 構成
返信: https://github.com/krugle2/Krugle-AI/blob/main/KLiP/user_guide.md#invalid-credentials-for

メッセージを編集
この変更を説明する短いメッセージをここに記入してください。(オプション)
