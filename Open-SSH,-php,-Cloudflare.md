# Open SSH 서버 설치 (리눅스 원격접속) 

dpkg -s openssh-server (openssh 이미 설치 했는지 확인) 

ps -ef | grep ssh (실행중인 프로그램 보기) 


ufw allow 22/tcp (Putty 포트) 


# 리눅스 기본 설치 파일목록 

apt -y install openssh-server net-tools vim ssh iputils-ping lsb curl systemd 


apt update && apt upgrade 

service ssh restart 

systemctl restart ssh

systemctl enable ssh

systemctl status ssh

ifconfig ens32 


# PHP 설치 (WordPress용) 

sudo apt install php php-fpm php-mysql php-curl php-gd \

php-mbstring php-xml php-zip -y 

php -v 


# 레노버 노트북 + Ubuntu 서버 + Nginx + PHP + Cloudflare + 포트포워딩 구조로 홈서버를 운영하는 전체 절차를 처음부터 끝까지 단계별로 정리해드릴게요.
# 1-1. 고정 내부 IP 설정 

ip a
sudo nano /etc/netplan/01-network-manager-all.yaml

network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp3s0:
      dhcp4: no
      addresses:
        - 192.168.0.15/24
      gateway4: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]


sudo netplan apply

■ 2-2 Nginx + PHP 설치

sudo apt install nginx -y
sudo systemctl status nginx

■ 2-3. PHP 설치
sudo apt install php-fpm php-mysql -y
php -v

■ 2-4. Nginx + PHP 연결 설정
sudo nano /etc/nginx/sites-available/default

server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}

sudo systemctl restart nginx



# 공유기 포트포워딩 설정
■ 3-1. 고정 내부 IP 설정

curl ifconfig.me

https://whatismyipaddress.com


192.168.0.1

HTTPS까지 하려면:

| 외부포트 | 443 |
| 내부포트 | 443 |

저장 후 재부팅



# ■ 4- Cloudflare에서 도메인 구매

https://cloudflare.com
 접속

회원가입

Domain Registration → 도메인 검색 후 구매



# ■ 5- Cloudflare DNS 설정

Cloudflare 대시보드 → 해당 도메인 → DNS

A 레코드 추가
타입 이름 값
A @ 공인IP
A www 공인IP



# ■ 6 TTPS (SSL) 설정
Cloudflare → SSL/TLS

설정:
SSL Mode: Full (Strict)

서버에 SSL 인증서 설치 (Let's Encrypt)
sudo apt install certbot python3-certbot-nginx -y


실행:

sudo certbot --nginx


도메인 선택 → 자동 설정

자동 갱신 테스트:

sudo certbot renew --dry-run



# ■ 7 방화벽 설정
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw status



# ■ 8 최종 테스트 순서

http://공인IP
 접속 테스트

http://도메인
 접속 테스트

https://도메인
 접속 테스트

Cloudflare 프록시 활성화 (주황구름)

Full(Strict) SSL 확인



# 추천 (2026년 기준)
요즘은 포트포워딩 대신 Cloudflare Tunnel 사용하는 게 더 안전합니다.

장점:

공인IP 노출 안됨

포트포워딩 필요 없음

DDOS 방어 자동

원하면 Tunnel 방식도 단계별로 정리해드릴게요.



# 전체 요약 순서
Ubuntu 설치

내부IP 고정

Nginx + PHP 설치

공유기 포트포워딩

Cloudflare 도메인 구매

A 레코드에 공인IP 연결

SSL 설정

방화벽 설정

테스트



# 3-2. 서비스 자동 실행 확인
sudo systemctl enable nginx
sudo systemctl enable php8.1-fpm



# 자동 보안 업데이트
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades



# 서버 모니터링 (필수 ⭐)
6-1. 간단 모니터링
htop

6-2. 디스크 상태 확인
sudo apt install smartmontools
sudo smartctl -a /dev/sda


SSD 수명 체크 가능

6-3. 웹 기반 모니터링 추천

Netdata (강력 추천)

bash <(curl -Ss https://my-netdata.io/kickstart.sh)


CPU / RAM / 네트워크 실시간 확인 가능



# 클라우드 백업 (Google Drive



# 정기 재부팅 (메모리 누수 방지)

노트북 서버는 가끔 재부팅이 좋습니다.

예:

sudo crontab -e


추가:

0 4 * * 0 /sbin/reboot


매주 일요일 새벽 4시 재부팅



# 보안 강화 (공격 엄청 들어옵니다)

홈서버는 하루에도 수천번 공격 시도 들어옵니다.

필수 설치
********** fail2ban
sudo apt install fail2ban

********** SSH 포트 변경
sudo nano /etc/ssh/sshd_config

Port 2222
PermitRootLogin no


재시작:

sudo systemctl restart ssh



# 네트워크 안정성

공유기 재부팅 자동 스케줄

공인IP 변하면 DDNS or Cloudflare Tunnel 사용 추천

솔직히 2026년 기준



# SSD 보호 설정
sudo nano /etc/fstab


루트 파티션에 noatime 옵션 추가

→ SSD 수명 증가



# 전력 관리 최적화

노트북 CPU governor 확인:

cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor


powersave 권장:

sudo apt install cpufrequtils
sudo cpufreq-set -g powersave



# 24시간 안정 운영 체크리스트
✔ UPS
✔ 자동 부팅 설정
✔ fail2ban
✔ 자동 보안 업데이트
✔ 정기 백업
✔ 온도 모니터링
✔ 주 1회 재부팅
✔ Cloudflare Tunnel 고려

원하시면 다음 단계로:




# 2026년 기준 트렌드 요약
요즘 인기 스택:

용도 가장 흔한 구성
개인 블로그 Ubuntu + Docker + WordPress
홈 자동화 Home Assistant + Tunnel
개발자 포트폴리오 Next.js + Node + Tunnel
개인 클라우드 Nextcloud + NAS + Tunnel
비밀번호 관리자 Vaultwarden + Tunnel



# 사업 관점에서 보면
만약 당신이 LA에서 호스팅 사업 한다면:

Cloudflare Tunnel 기반
초기 구축 쉬움

관리 단순

소규모 고객 적합

Route53 + Let's Encrypt 직접 운영
완전 통제

Cloudflare 의존 없음

기업 고객 대응 가능

확장성 좋음



# Ubuntu
ALt + F10 = Window Maxize



# sudo apt update
    sudo apt install ufw -y
    ufw --version