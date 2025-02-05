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

* LDAPサーバ構成： OpenLDAP,phpLDAPadmin
* 管理ログイン: cn=admin,dc=krugle,dc=com
* パスワード: password
* 使用ポート： 389/tcp

**サンプルデータ構造 
> ユーザ設定　(ユーザー名 -- 所属グループ)
* test_user1 - developers、qa
* test_user2 - developers
* test_user3 - developers
* test_user4 - qa
* test_user5 - qa
* test_user6 - qa、pm

> グループ設定
* developers  (cn=developers,ou=groups,dc=krugle,dc=com)
* qa (cn=qa,ou=groups,dc=krugle,dc=com)
* pm (cn=pm,ou=groups,dc=krugle,dc=com)

> OU設定
* groups
* users



## KASの設定

1. AiOサーバにて、Krugleサービスを停止:
　`sudo systemctl stop krugle`


2. Docker設定の変更:
```shell
vi /opt/krugle/docker-compose.yml
```

'filesystem-scmi'サービスの'volumes'配下（160行〜）に以下の項目を追加

```yaml
- /opt/krugle/scmi/filesystem-scmi/ldap1.properties:/opt/scmi/filesystem-scmi-runtime/ldap1.properties
```

3. LDAP設定の投入:
```shell
vi /opt/krugle/scmi/filesystem-scmi/ldapkas.properties
```

```properties
# Use this switch to enable or disable this plugin (default is enabled=true)
enabled=true

# The domain that should be added to the email value if it doesn't contain the @ sign
# email.defaultdomain=domain.com

# Comma separated list of groups that should be included (you can use the wildcards * and ?)
#includeGroups=group1,group2,user*
# Comma separated list of groups that should be excluded (you can use the wildcards * and ?)
#excludeGroups=group1,group2,user*

ldap.systems=ldap1
```

4. LDAPコネクションプロパティの作成:
```shell
vi /opt/krugle/scmi/filesystem-scmi/ldap1.properties
```

```properties
ldapHost=YOUR_LDAP_SERVER_HOST
ldapPort=389
ldapRootContext=OU=users,DC=krugle,DC=com
ldapGroupBase=OU=groups,DC=krugle,dc=com
ldapMailAttributeName=mail
ldapManagerDn=CN=admin,DC=krugle,DC=com
ldapManagerPassword=YOUR_ADMIN_PASSWORD
ldapAuthenticationTypes=SIMPLE
ldapAllowMultipleOus=false
ldapSsl=false
ldapUserNameFormat=cn={0}
```

5. KrugleAI-Webで使用するユーザーを設定
```shell
vi /opt/krugle/ai-core/settings_live.py
```

```python
27  KE_USERNAME = "test_user2"
28  KE_PASSWORD = "password"
```


5. Krugleサービスを再起動: `sudo systemctl start krugle`


## 管理者UIからの設定
1. ConfigurationタブのAuthenticationメニューに移動
2. Editボタンを押下
3. Krugle Authentication Service(KAS)を選択
4. LDAP KAS URLには、'http://YOUR_AIO_SERVER:8748/kas' を指定 
5. テスト用ユーザー名とパスワードを指定してSave
![image](https://github.com/user-attachments/assets/17a63b9c-7d4c-4705-b61e-c0321807ee2b)

6. 以下の画面にてテスト結果を確認
<img width="697" alt="image" src="https://github.com/user-attachments/assets/6defd82b-effc-4847-9104-d8464df14485" />

 


## KLiPの設定
![image](https://github.com/user-attachments/assets/4f12fc8d-7ab1-450f-8bf6-ef90d02e4310)


## プロジェクトのアクセス制御を設定
1. 管理UIのProjectsタブに移動
<img width="798" alt="image" src="https://github.com/user-attachments/assets/82576369-af1a-41a2-8f32-1ba8417475b0" />
2. 任意のプロジェクトのProject Nameをクリック
3. Project Details画面中、最下段に'Access control:'の項目があることを確認
4. ’Edit'ボタンから編集画面に移動
5. 最下段の'Set Groups'にて、LDAPサーバで設定したグループを選択
<img width="810" alt="image" src="https://github.com/user-attachments/assets/c16f9c24-aa72-4d65-8de6-1341689a3a62" />
6. 'Save' -> 'Next' -> 'Finish'で設定を反映


以上で設定は完了です。

Krugle Search (k7)にアクセスすると、以下のログイン画面が出ることをご確認ください。
<img width="618" alt="image" src="https://github.com/user-attachments/assets/e318a025-a2dc-442c-9138-4214a59a6ec1" />



