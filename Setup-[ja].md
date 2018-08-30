どのOSでも同じだと思うので詳細は省きます。難しければ分かる範囲でお答えします。

要件 (以下が動作する前提で)
- Java 8
- nginx (Apacheでも動くと思います)
- 接続したいクライアントで`userstream.twitter.com`を以下で設定するIPアドレスに向けることができること

1. config.jsonを作成します。  
```yml
{
    "host": "127.0.0.1",
    "port": 8080,
    "log_level": "info",
    "skip_auth": false,
    "accounts": [
        {
            "sn": "",
            "id": 1000000000000000,
            "ck": "CONSUMER_KEY",
            "cs": "CONSUMER_SECRET",
            "at": "ACCESS_TOKEN",
            "ats": "ACCESS_TOKEN_SECRET",
            "token": "YOUR_SECRET",
            "list_id": 200000000000,
            "sync_list_following": false,
            "sync_list_include_self": true,
            "mark_via": false,
            "mark_vote": false,
            "list_timeline_refresh_sec": 3,
            "home_timeline_refresh_sec": 90,
            "user_timeline_refresh_sec": 3,
            "mention_timeline_refresh_sec": 45
        }
    ]
}
```

| キー | 説明 | 必須 | デフォルト値 |
|:--|:--|:--:|:--:|
|host|サーバを起動するホスト|No|127.0.0.1|
|port|サーバを起動するポート番号|No|8080|
|log_level|ログレベル(※1)|No|info|
|skip_auth|UserStreamに接続する際, ユーザIDが一致していれば認証完了とみなします(※2)|No|`false`|
|accounts|アカウント定義の配列|Yes|-|

(※1) = 利用可能なログレベルは, `all`, `trace`, `debug`, `info`, `warn`, `error` で デフォルト値はinfoです。  
(※2) = これを`true`にする場合, 例えばアカウント定義にKrileの`ck`, `cs`, `at`, `ats`を設定していても, 同じアカウントであればTweenなど別クライアントからでも接続できるようになります。ただし, これはセキュリティ上の問題となりうるので接続したいクライアントの資格情報を直接確認できない場合以外は`false`のままにしておくことをおすすめします。

| キー | 説明 | 必須 | デフォルト値 |
|:--|:--|:--:|:--:|
|sn|アカウントのScreen Name (※3)|Yes|-|
|id|アカウントの数値ID|Yes|-|
|ck|Consumer Key (※4)|Yes|-|
|cs|Consumer Secret (※4)|Yes|-|
|at|Access Token (※4)|Yes|-|
|ats|Access Token Secret (※4)|Yes|-|
|token|Account-Token (※5)|No|null|
|list_id|タイムラインとみなすリストの数値ID (※6)|No|null|
|sync_list_following|リストにフォローユーザを同期するかどうか (※7)|No|`false`|
|sync_list_include_self|リストに自分も追加するかどうか (※7)|No|`true`|
|mark_via|UserStreamで配信するツイートのviaに`[Tweetstorm]`と付け加えるかどうか|No|`false`|
|mark_vote|UserStreamで配信するツイートが投票であれば投票の情報を付け加えるかどうか (公式キーでのみ動作)|No|`false`|
|list_timeline_refresh_sec|Listタイムラインの取得間隔(秒)|No|3|
|home_timeline_refresh_sec|Homeタイムラインの取得間隔(秒)|No|90|
|user_timeline_refresh_sec|Userタイムラインの取得間隔(秒)|No|3|
|mention_timeline_refresh_sec|Mentionタイムラインの取得間隔(秒)|No|45|

(※3) = ログで表示される名前なので何でも構わないです。Screen Nameと必ずしも一致する必要はありません。  
(※4) = DNSオーバライド等をする際 `ck`, `cs`, `at`, `ats`の資格情報は UserStreamを流したいクライアント内で使用する資格情報が必要です。つまりKrileで使うならKrileで使っている`ck`, `cs`, `at`, `ats`が必要です。ただし, 上述の通り`skip_auth`オプションを追加することで同一アカウントの資格情報であれば接続可能になります。  
(※5) = Account-Token認証で使用するトークンを指定します。skip_authが無効で 認証情報が一致しなかった場合トークンの入力を求められます。トークンはアカウントごとに指定します。`token`がnullの場合そのような状況でストリーミングすることはできません。    
(※6) = 指定されない場合はHomeタイムライン(15回/15分)を取得します。ただし更新頻度はかなり低いためおすすめできません。フォローしているユーザをリストに入れておき, そのリストを利用することをおすすめします。   
(※7) = リストIDが指定されている場合, 有効にするとフォローユーザをリストに同期します。また `sync_list_include_self` オプションを有効にすることでリストに自分も追加するようになります。(非公開アカウントでは追加できません)

2. 自己署名証明書を作成します。  
SAN使ってサブジェクト代替名に`userstream.twitter.com`が入っていればOK。OSに証明書(`userstream.crt`)をインストール後信頼します。  
サードパーティクライアントでエンドポイントを上書きして使用する際には 自己署名証明書が必要ですが, APIを自分で叩く際には不要です。Krileから使うなら必要です。  
Javaアプリケーションで使用する場合, 自己署名証明書の信頼について[こちら](https://qiita.com/nenokido2000/items/b36b6e5f0854d7d63ba6)に詳しい説明があります。

ssl.cnf
```
[v3_ca]
subjectAltName=@alt_names
basicConstraints=critical, CA:true
keyUsage=cRLSign, keyCertSign
subjectKeyIdentifier=hash

[v3_server]
subjectAltName=@alt_names
basicConstraints=CA:false
keyUsage=digitalSignature, keyEncipherment

[alt_names]
DNS.1=userstream.twitter.com
```

```bash
openssl genrsa -out ca.key 4096
openssl req -new -key ca.key -subj "/C=US/ST=California/L=San Francisco/O=Twitter, Inc./OU=Twitter Security/CN=Twitter, Inc. CA" > ca.csr
openssl x509 -req -days 3650 -sha256 -signkey ca.key -extensions v3_ca -extfile ssl.cnf < ca.csr > ca.crt

openssl genrsa -out userstream.key 4096
openssl req -new -key userstream.key -subj "/C=US/ST=California/L=San Francisco/O=Twitter, Inc./OU=Twitter Security/CN=Twitter, Inc." > userstream.csr
openssl x509 -req -days 3650 -sha256 -CA ca.crt -CAkey ca.key -CAcreateserial -signkey userstream.key -extensions v3_server -extfile ssl.cnf < userstream.csr > userstream.crt
```

3. nginxの設定ファイルを作成し, nginxを起動します。  
nginx.conf
```nginx
http {
    proxy_set_header X-Forwarded-For $remote_addr;

    server {
        listen 443 ssl;
        server_name userstream.twitter.com;

        ssl_certificate /etc/nginx/userstream.crt;  # 自己署名証明書
        ssl_certificate_key /etc/nginx/userstream.key;  # 秘密鍵

        location / {
            proxy_pass http://<host>:<port>;
        }
    }
}
```

設定ファイルを作成したらnginxを起動します。  
- Linux / macOS  
```bash
$ sudo nginx -t
$ sudo systemctl start nginx
```
- Windows
```bat
cd C:\nginx
start nginx
```

4. 起動！    
```bash
$ cd Tweetstorm
$ java -jar tweetstorm_main.jar
$ # or ./gradlew run
```

サードパーティクライアントで使用する場合, `/etc/hosts`等で `userstream.twitter.com` を設定したホストに向けてください。
iOS / Androidの場合は JailbreakやRoot化などが必要になります。
