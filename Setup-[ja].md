どのOSでも同じだと思うので詳細は省きます。難しければ分かる範囲でお答えします。

要件 (以下が動作する前提で)
- Java 8
- nginx (Apacheでも動くと思います)
- 接続したいクライアントで`userstream.twitter.com`を以下で設定するIPアドレスに向けることができること

## 1. config.jsonの作成  
[こちら](https://github.com/SlashNephy/Tweetstorm/wiki/Configuration-%5Bja%5D)を参考にして `config.json` を作成します。

## 2. 自己署名証明書の作成  
[こちら](https://github.com/SlashNephy/Tweetstorm/wiki/Self-Signed-Certificate-%5Bja%5D)を参考にして `userstream.crt`, `userstream.key` を作成します。  

## 3. nginxの設定ファイルを作成し, nginxを起動します。  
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

## 4. 起動！    
```bash
$ cd Tweetstorm
$ java -jar tweetstorm_main.jar
$ # or ./gradlew run
```

サードパーティクライアントで使用する場合, `/etc/hosts`等で `userstream.twitter.com` を設定したホストに向けてください。
iOS / Androidの場合は JailbreakやRoot化などが必要になります。
