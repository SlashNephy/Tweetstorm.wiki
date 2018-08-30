どのOSでも同じだと思うので詳細は省きます。難しければ分かる範囲でお答えします。

要件 (以下が動作する前提で)
- Java 8
- nginx (Apacheでも動くと思います)
- 接続したいクライアントで`userstream.twitter.com`を以下で設定するIPアドレスに向けることができること

1. config.jsonの作成  
[こちら](https://github.com/SlashNephy/Tweetstorm/wiki/Configuration-%5Bja%5D)を参考にして `config.json` を作成します。

2. 自己署名証明書の作成  
SANを使ってサブジェクト代替名に少なくとも`userstream.twitter.com`が入っていればOK。OSに証明書(`userstream.crt`)をインストール後信頼します。  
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
