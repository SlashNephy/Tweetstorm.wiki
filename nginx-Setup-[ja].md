## 1. 設定ファイルの編集
nginx.conf
```nginx
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    # 各種タイムアウト値, クライアントに合わせて短すぎない程度に長くします
    keepalive_timeout 15;
    send_timeout 15;
    client_header_timeout 15;
    client_body_timeout 15;
    reset_timedout_connection on;

    server {
        listen 443 ssl;
        server_name userstream.twitter.com;

        ssl_certificate /Users/nephy/Desktop/samekan.crt;  # 自己署名証明書
        ssl_certificate_key /Users/nephy/Desktop/samekan.key;  # 秘密鍵

        gzip off;

        location / {
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_buffering off;
            proxy_cache off;
            proxy_pass http://127.0.0.1:8080;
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