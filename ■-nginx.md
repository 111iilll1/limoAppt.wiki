@ cat /etc/nginx/sites-available/default (latest)
```
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name localhost;

    root /var/www;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ @rewrite;
    }

    location @rewrite {
        rewrite ^/([^/]+)/content/([0-9a-zA-Z_]+)$ /$1/bbs/content.php?co_id=$2&rewrite=1 last;
        rewrite ^/([^/]+)/content/([^/]+)/$ /$1/bbs/content.php?co_seo_title=$2&rewrite=1 last;
        rewrite ^/([^/]+)/rss/([0-9a-zA-Z_]+)$ /$1/bbs/rss.php?bo_table=$2 last;
        rewrite ^/([^/]+)/([0-9a-zA-Z_]+)$ /$1/bbs/board.php?bo_table=$2&rewrite=1 last;
        rewrite ^/([^/]+)/([0-9a-zA-Z_]+)/write$ /$1/bbs/write.php?bo_table=$2&rewrite=1 last;
        rewrite ^/([^/]+)/([0-9a-zA-Z_]+)/([^/]+)/$ /$1/bbs/board.php?bo_table=$2&wr_seo_title=$3&rewrite=1 last;
        rewrite ^/([^/]+)/([0-9a-zA-Z_]+)/([0-9]+)$ /$1/bbs/board.php?bo_table=$2&wr_id=$3&rewrite=1 last;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;

        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~* \.(jpg|jpeg|gif|png|css|js|ico|xml|svg|webp|woff|woff2|ttf)$ {
        expires max;
        log_not_found off;
    }

    location ~ /\.(ht|git) {
        deny all;
    }
}
```
```
sudo nano /etc/nginx/sites-available/default
sudo systemctl restart nginx
```
2️⃣ Nginx 웹서버 설치
```
curl http://localhost
systemctl status nginx.service
sudo systemctl restart nginx
journalctl -xeu nginx.service
```
2️⃣ Nginx Log. NGINX 로그를 확인하기 위해 아래 명령어를 사용하면 됩니다:
```
    1. 접속 로그 (access.log) NGINX에서 클라이언트의 요청 로그를 확인하려면:
    sudo tail -f /var/log/nginx/access.log

    2. 에러 로그 (error.log) 에러 메시지나 문제 발생 이유를 분석하려면:
    sudo tail -f /var/log/nginx/error.log

    3. 모든 로그를 한 번에 확인하려면: 최근 NGINX와 관련된 로그를 빠르게 보려면:
    sudo journalctl -u nginx
```

4️⃣ Nginx + PHP 연동 설정
```
    sudo nano /etc/nginx/sites-available/default

    location ~ \.php$ 부분 찾아서 주석 해제하고 수정:

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php-fpm.sock;
    }
```
저장: Ctrl+O → Enter → Ctrl+X

Nginx 재시작:
```
sudo systemctl restart nginx
```
📁 파일 위치 정리

| 항목         | 경로                                 |
| ---------- | ---------------------------------- |
| 웹 파일       | /var/www/html/                     |
| Nginx 설정   | /etc/nginx/sites-available/default |
| PHP 설정     | /etc/php/버전/fpm/php.ini            |
| MariaDB 설정 | /etc/mysql/mariadb.conf.d/         |


🔥 자주 쓰는 명령어
```
# 서비스 상태 확인
sudo systemctl status nginx
sudo systemctl status php8.2-fpm
sudo systemctl status mariadb

# 서비스 재시작
sudo systemctl restart nginx
sudo systemctl restart php8.2-fpm
sudo systemctl restart mariadb

# 로그 확인
sudo tail -f /var/log/nginx/error.log 

# 백업 만들기
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.backup
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.$(date +%F-%H%M%S).bak
```

# nginx stream 모듈이 설치 안 됨 Error Fix 
https://chatgpt.com/s/t_69fc20d855f48191807e0184a378a996
```
nginx -V
```
```
sudo apt update
sudo apt install libnginx-mod-stream
```
```
sudo nginx -t
sudo systemctl restart nginx
```
추가로 중요한 점

stream {} 블록은 반드시 최상위(root)에 있어야 합니다.

이렇게 되어야 정상:

```
events {
}

http {
}

stream {
    server {
        listen 25565;
        proxy_pass 127.0.0.1:25565;
    }
}
```

설정 파일 빨리 확인하는 방법

85번째 줄 근처 보기:

```
sudo nano /etc/nginx/nginx.conf
```

# Option 2 — Multiple Static Websites

```
/var/www/
├── site1/
├── site2/
├── site3/
```


```
server {
    listen 80;
    server_name localhost;

    location /site1/ {
        alias /var/www/site1/;
        index index.html;
    }

    location /site2/ {
        alias /var/www/site2/;
        index index.html;
    }

    location /site3/ {
        alias /var/www/site3/;
        index index.html;
    }
}

# 백업 만들기
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.backup
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.$(date +%F-%H%M%S).bak
```
```
http://localhost/site1
http://localhost/site2
```

2️⃣ symlink and conf
```
sudo nginx -t
sudo systemctl reload nginx
# sudo unlink /etc/nginx/sites-enabled/default

# You can also find all duplicate default_server declarations with:
grep -R "default_server" /etc/nginx/sites-enabled/

# If you also want to delete the actual config file itself:
sudo rm /etc/nginx/sites-enabled/gnuboard

# To check whether gnuboard is a symlink and where it points:
ls -l /etc/nginx/sites-enabled/

# To see all nginx symlinks more clearly:
find -L /etc/nginx/sites-enabled -type l -ls

# To see all nginx symlinks more clearly:
file /etc/nginx/sites-enabled/gnuboard
/etc/nginx/sites-enabled/gnuboard: symbolic link to /etc/nginx/sites-available/gnuboard

# Create symlink:
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default

# You can also inspect exactly what nginx is loading with:
grep -R "listen 80 default_server" /etc/nginx/sites-enabled/

# Check the full nginx config tree:
grep -R "default_server" /etc/nginx/

# Also inspect loaded configs directly:
sudo nginx -T | grep default_server

# Check permissions (VERY common cause of 403)
namei -l /var/www/gnuboard
ls -ld /var/www /var/www/gnuboard
sudo chmod -R 755 /var/www/gnuboard

# /gnuboard folder probably has no index.php
ls -la /var/www/gnuboard

# 2. Ownership looks suspicious
sudo chown -R www-data:www-data /var/www/gnuboard
sudo chmod -R 755 /var/www/gnuboard

# 3. Confirm nginx user
ps aux | grep nginx
www-data

# Quick “most likely fix” (do this first)
sudo chown -R www-data:www-data /var/www/gnuboard
sudo chmod -R 755 /var/www/gnuboard
sudo systemctl reload nginx

# Fix (this is the real solution)
sudo find /var/www/gnuboard -type d -exec chmod 755 {} \;
sudo find /var/www/gnuboard -type f -exec chmod 644 {} \;

# If it still fails
ls -l /var/log/nginx/error.log | tail -50
sudo tail -50 /var/log/nginx/error.log
sudo tail -f /var/log/nginx/error.log
```
# cat /etc/nginx/sites-available/default
```
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    root /var/www;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~* \.(jpg|jpeg|gif|png|css|js|ico|xml|svg|webp|woff|woff2|ttf)$ {
        expires max;
        log_not_found off;
    }

    location ~ /\.(ht|git) {
        deny all;
    }
}
```












