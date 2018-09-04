OpenSSLを使って自己署名証明書を作成する方法について記述します。  
ディストリビューションによって差異がある可能性があります。  


Chrome 58以降はSANの記述が必須ですので, SANを使ってサブジェクト代替名に少なくとも`userstream.twitter.com`が入っている必要があります。

## 1. extfileの作成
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

## 2. 自己署名ルートCA証明書を作成
```bash
openssl genrsa -out ca.key 4096
openssl req -new -key ca.key -subj "/C=US/ST=California/L=San Francisco/O=Twitter, Inc./OU=Twitter Security/CN=Twitter, Inc. CA" > ca.csr
openssl x509 -req -days 3650 -sha256 -signkey ca.key -extensions v3_ca -extfile ssl.cnf < ca.csr > ca.crt
```

## 3. 自己署名証明書を作成
```bash
openssl genrsa -out userstream.key 4096
openssl req -new -key userstream.key -subj "/C=US/ST=California/L=San Francisco/O=Twitter, Inc./OU=Twitter Security/CN=Twitter, Inc." > userstream.csr
openssl x509 -req -days 3650 -sha256 -CA ca.crt -CAkey ca.key -CAcreateserial -signkey userstream.key -extensions v3_server -extfile ssl.cnf < userstream.csr > userstream.crt
```

## 4. 作成した自己署名証明書をインストール/信頼
Tweetstormに接続するOSに証明書(上の例では`userstream.crt`)をインストール/信頼します。  
### Windows
`userstream.crt`をダブルクリックし, 信頼されたルート証明書としてインストールします。
### macOS
キーチェーンアクセスに追加された`userstream.crt`のプロパティから信頼します。
### iOS
Safariから`userstream.crt`を開き, プロファイルのインストールを行います。その後, 設定→一般→情報→証明書信頼設定に進み, 証明書にチェックを付けます。
### Java アプリケーション
Android以外でJavaアプリケーションでTweetstormに接続する場合, 自己署名証明書の信頼について[こちら](https://qiita.com/nenokido2000/items/b36b6e5f0854d7d63ba6)に詳しい説明があります。