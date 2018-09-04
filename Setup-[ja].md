要件
- Java 8
- nginx (Apacheは未テストです)
- UserStreamに接続したいデバイスで`userstream.twitter.com`をTweetstormのIPアドレスに向けること

## 1. config.jsonの作成  
[Configuration [ja]](https://github.com/SlashNephy/Tweetstorm/wiki/Configuration-%5Bja%5D) を参考にして `config.json` を作成します。

## 2. 自己署名証明書の作成  
[Self Signed Certificate [ja]](https://github.com/SlashNephy/Tweetstorm/wiki/Self-Signed-Certificate-%5Bja%5D) を参考にして `server.pem`, `server-key.pem`, `cert-bundle.crt` を作成します。  

## 3. nginxのセットアップ  
[nginx Setup [ja]](https://github.com/SlashNephy/Tweetstorm/wiki/nginx-Setup-%5Bja%5D)

## 4. ホストの書き換え
[Host Mapping [ja]](https://github.com/SlashNephy/Tweetstorm/wiki/Host-Mapping-%5Bja%5D)

## 5. Tweetstormの起動    
```bash
$ cd Tweetstorm
$ java -jar tweetstorm-full.jar
$ # or ./gradlew run
```