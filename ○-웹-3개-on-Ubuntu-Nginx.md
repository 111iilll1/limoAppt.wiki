https://chatgpt.com/s/t_69f00ff6b50481918bd3368da8521eac

우분투에서 Nginx + PHP + MySQL 조합으로 웹사이트 3개를 동시에 운영하려면 핵심은 서버 블록(server block, 가상 호스트) 을 나누는 겁니다. 아래에 실전 예제를 단계별로 보여드릴게요.



1️⃣ 기본 패키지 설치

sudo apt update

sudo apt install nginx mysql-server php-fpm php-mysql -y



서비스 실행 확인:



sudo systemctl status nginx

sudo systemctl status mysql

sudo systemctl status php8.2-fpm

2️⃣ 웹사이트 디렉토리 3개 생성

sudo mkdir -p /var/www/site1

sudo mkdir -p /var/www/site2

sudo mkdir -p /var/www/site3



권한 설정:



sudo chown -R $USER:$USER /var/www/site1 /var/www/site2 /var/www/site3



테스트용 PHP 파일:



echo "<?php phpinfo();" > /var/www/site1/index.php

echo "<?php phpinfo();" > /var/www/site2/index.php

echo "<?php phpinfo();" > /var/www/site3/index.php

3️⃣ Nginx 서버 블록 설정 (핵심)

site1 설정

sudo nano /etc/nginx/sites-available/site1

server {

    listen 80;

    server_name site1.com www.site1.com;



    root /var/www/site1;

    index index.php index.html;



    location / {

        try_files $uri $uri/ =404;

    }



    location ~ \.php$ {

        include snippets/fastcgi-php.conf;

        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;

    }



    location ~ /\.ht {

        deny all;

    }

}

site2 설정

server {

    listen 80;

    server_name site2.com;



    root /var/www/site2;

    index index.php index.html;



    location / {

        try_files $uri $uri/ =404;

    }



    location ~ \.php$ {

        include snippets/fastcgi-php.conf;

        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;

    }

}

site3 설정

server {

    listen 80;

    server_name site3.com;



    root /var/www/site3;

    index index.php index.html;



    location / {

        try_files $uri $uri/ =404;

    }



    location ~ \.php$ {

        include snippets/fastcgi-php.conf;

        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;

    }

}