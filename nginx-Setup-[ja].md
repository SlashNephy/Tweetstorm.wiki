## 1. 設定ファイルの作成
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

## 2. nginxの設定ファイルテスト/起動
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