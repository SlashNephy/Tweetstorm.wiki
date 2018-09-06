## 1. 設定ファイルの編集
nginx.conf
```nginx
http {
    keepalive_timeout 10;  # 短すぎない程度に長くします
    client_header_timeout 10;
    client_body_timeout 10;
    reset_timedout_connection on;
    send_timeout 10;

    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_buffering off;
    proxy_cache off;

    server {
        listen 443 ssl;
        server_name userstream.twitter.com;

        ssl_certificate /path/to/server.pem;  # 自己署名証明書
        ssl_certificate_key /path/to/server-key.pem;  # 秘密鍵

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