cfsslを使って自己署名証明書を作成する方法について記述します。  

## 1. cfsslのインストール
`go`も必要に応じてインストールします。  
```bash
export PATH=$PATH:~/go/bin
go get -u github.com/cloudflare/cfssl/cmd/cfssl
go get -u github.com/cloudflare/cfssl/cmd/cfssljson
go get -u github.com/cloudflare/cfssl/cmd/mkbundle
```

## 2. CSRと設定JSONを作成
csr.json
```json
{
    "hosts": [
        "userstream.twitter.com"
    ],
    "key": {
        "algo": "rsa",
        "size": 4096
    },
    "CN": "Tweetstorm",
    "names": [
        {
            "C":  "US",
            "L":  "San Francisco",
            "O":  "Twitter, Inc.",
            "OU": "Twitter Security",
            "ST": "California"
        }
    ]
}
```

ca-config.json
```json
{
    "signing": {
        "default": {
            "expiry": "43800h"
        },
        "profiles": {
            "server": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "server auth"
                ]
            },
            "client": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            }
        }
    }
}
```

## 3. 自己署名ルートCA証明書を作成
```bash
cfssl genkey -initca csr.json | cfssljson -bare ca
```

## 4. 自己署名証明書をサーバ用,クライアント用で2種類作成
```bash
cfssl gencert -ca ca.pem -ca-key ca-key.pem -config ca-config.json -profile client csr.json | cfssljson -bare client
cfssl gencert -ca ca.pem -ca-key ca-key.pem -config ca-config.json -profile server csr.json | cfssljson -bare server
```

## 5. 自己署名証明書ルートCA証明書と自己署名証明書を結合
```bash
mkbundle ca.pem client.pem
```
`cert-bundle.crt`が生成されます。

## 6. 作成した自己署名証明書をインストール/信頼
Tweetstormに接続するOSに証明書(上の例では`cert-bundle.crt`)をインストール/信頼します。  
### Windows
`cert-bundle.crt`をダブルクリックし, 信頼されたルート証明書としてインストールします。
### macOS
キーチェーンアクセスに追加された`cert-bundle.crt`のプロパティから信頼します。
### iOS
Safari等から`cert-bundle.crt`を開き, プロファイルのインストールを行います。その後, 設定→一般→情報→証明書信頼設定に進み, 証明書にチェックを付けます。
### Java アプリケーション
```bash
sudo keytool -import -trustcacerts -file /path/to/cert-bundle.crt -keystore /etc/ssl/certs/java/cacerts -alias ca
```

Android以外でJavaアプリケーションでTweetstormに接続する場合, 自己署名証明書の信頼について[こちら](https://qiita.com/nenokido2000/items/b36b6e5f0854d7d63ba6)に詳しい説明があります。