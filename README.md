## 目标

访问某些 api 时因为地区 ip 限制导致无法访问，所以需要增加一台服务器作为跳板服务器，突破 ip 的限制，从而让服务器能够访问该地区无法访问的 api。

## 步骤

1. 将 docker-compose.yml 放到任意目录
2. 执行 docker compose up -d
3. 进入 Nginx Proxy Manager 界面
4. 点击 Proxy Host，点击添加

![Proxy Host](./doc/1.jpg)

5. Domain Names 填 你的域名
6. Forward Hostname / IP 填 127.0.0.1
7. Forward Port 填 80

![Details](./doc/2.jpg)

8. 点击右边的 Settings 图标，粘贴以下代码

![Settings](./doc/3.jpg)

```nginx
# === 通用 Proxy /proxy/https://... 动态反代规则 ===
location ~ ^/proxy/(https?:)/(/?.*)$ {
    set $proto $1;
    set $target_full $2;

    # 拼接完整URL (例如 https://api.binance.com/xxx)
    set $dest $proto//$target_full;

    # 从URL中提取host
    if ($target_full ~* ^([^/]+)) {
        set $target_host $1;
    }

    # 去掉前缀 /proxy/
    rewrite ^/proxy/(.*)$ /$1 break;

    proxy_pass $dest$is_args$args;
    proxy_redirect off;

    # --- CloudFront / Binance 兼容 ---
    proxy_ssl_server_name on;
    proxy_ssl_name $target_host;
    proxy_set_header Host $target_host;

    # --- Header ---
    proxy_http_version 1.1;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    # --- 可选: 伪装浏览器 ---
    proxy_set_header User-Agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120 Safari/537.36";

    # --- 可选: CORS 支持 ---
    add_header Access-Control-Allow-Origin *;
    add_header Access-Control-Allow-Methods 'GET, POST, OPTIONS';
    add_header Access-Control-Allow-Headers '*';
}
```

9. 然后保存就行了
10. 后面可以在界面上申请自动 ssl 证书

最后，

访问的链接格式为 `https://xxx.com/proxy/https://ddd.com?q=x` 

其中 `xxx.com` 为你的域名， `https://ddd.com?q=x` 为目标 url。