```
🔧 Pi 파이설치 ko_KR ufw NGINX MariaDB PHP
 
🐧 Raspberry Pi PHP + MariaDB 설치 가이드 

1. 한국어 로케일 설정. 시스템 언어를 한국어(ko_KR.UTF-8)로 설정했습니다.
2. 필수 패키지 설치. 다음 명령어를 사용하여 한국어 폰트(fonts-nanum)와 입력기(ibus-hangul)를 설치
3. 추가 폰트 설치. 이모티콘이 제대로 표시되게 하려면 추가적인 Noto 폰트를 설치

    sudo locale-gen ko_KR.UTF-8 && sudo update-locale LANG=ko_KR.UTF-8

    sudo apt update && sudo apt upgrade -y
    sudo apt update && sudo apt install fonts-nanum ibus-hangul -y 
    sudo apt install fonts-noto-color-emoji -y 

2. 방화벽 설정하기: 필요한 포트(예: 22번 포트)가 열려야 합니다.

    sudo apt update
    sudo apt install ufw -y
    ufw --version
    
    sudo ufw allow 22
    sudo ufw allow ssh
    sudo ufw enable
    
    sudo ufw status

  
    sudo ufw status
    sudo ufw disable
    sudo ufw enable
    sudo ufw allow 80/tcp
    sudo ufw allow 443/tcp
    sudo ufw allow 22/tcp
    sudo ufw status

───

3. 비정상 접속 차단하기:
    sudo apt install fail2ban -y  

───

3. 네트워크 상태 확인. 원격 접근이 가능하도록 설정되어 있는지 확인하세요:
    • Ping 명령어로 서버와 연결이 원활한지 확인:
    ping 192.168.4.86

───  

2️⃣ Nginx 웹서버 설치

    sudo apt install nginx -y
    sudo systemctl enable nginx
    sudo systemctl start nginx

    curl http://localhost

    // 로컬호스트에서 체크
    테스트: 브라우저에서 http://Pi의IP주소 접속 → Nginx 페이지 나오면 성공


2️⃣ Nginx Log. NGINX 로그를 확인하기 위해 아래 명령어를 사용하면 됩니다:

    1. 접속 로그 (access.log) NGINX에서 클라이언트의 요청 로그를 확인하려면:
    sudo tail -f /var/log/nginx/access.log

    2. 에러 로그 (error.log) 에러 메시지나 문제 발생 이유를 분석하려면:
    sudo tail -f /var/log/nginx/error.log

    3. 모든 로그를 한 번에 확인하려면: 최근 NGINX와 관련된 로그를 빠르게 보려면:
    sudo journalctl -u nginx


3️⃣ PHP 설치

    sudo apt install php-fpm php-mysql php-cli php-curl php-gd php-mbstring php-xml php-zip -y
    php -v


4️⃣ Nginx + PHP 연동 설정

    sudo nano /etc/nginx/sites-available/default

    location ~ \.php$ 부분 찾아서 주석 해제하고 수정:

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php-fpm.sock;
    }

저장: Ctrl+O → Enter → Ctrl+X

Nginx 재시작:

sudo systemctl restart nginx


5️⃣ PHP 테스트

echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php

브라우저에서 http://Pi의IP주소/info.php → PHP 정보 페이지 나오면 성공!


6️⃣ MariaDB 설치

    sudo apt install mariadb-server mariadb-client -y
    sudo systemctl enable mariadb
    sudo systemctl start mariadb


7️⃣ MariaDB 보안 설정

    sudo mariadb-secure-installation

    질문들:

    • Enter current password for root: 그냥 Enter
    • Switch to unix_socket authentication: N
    • Set root password?: Y → 비밀번호 입력
    • Remove anonymous users?: Y
    • Disallow root login remotely?: Y
    • Remove test database?: Y
    • Reload privilege tables?: Y

8️⃣ MariaDB 접속 테스트

    sudo mysql -u root -p

    비밀번호 입력 후:

    SHOW DATABASES;
    exit;


9️⃣ 웹사이트용 DB & 유저 생성

    sudo mysql -u root -p

    CREATE DATABASE mysite;
    CREATE USER 'myuser'@'localhost' IDENTIFIED BY '비밀번호여기';
    GRANT ALL PRIVILEGES ON mysite.* TO 'myuser'@'localhost';
    FLUSH PRIVILEGES;
    exit;


🔟 PHP에서 DB 연결 테스트

    sudo nano /var/www/html/dbtest.php

    내용:

    <?php
    $conn = new mysqli('localhost', 'myuser', '비밀번호여기', 'mysite');
    if ($conn->connect_error) {
        die('연결 실패: ' . $conn->connect_error);
    }
    echo '✅ MariaDB 연결 성공!';
    ?>

    브라우저에서 http://Pi의IP주소/dbtest.php → 성공 메시지 나오면 완료!


📁 파일 위치 정리

| 항목         | 경로                                 |
| ---------- | ---------------------------------- |
| 웹 파일       | /var/www/html/                     |
| Nginx 설정   | /etc/nginx/sites-available/default |
| PHP 설정     | /etc/php/버전/fpm/php.ini            |
| MariaDB 설정 | /etc/mysql/mariadb.conf.d/         |


🔥 자주 쓰는 명령어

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
```