설치환경

ubuntu 22.04lts

oracle cloud free-tier

 

유튜브에 너무 친절하게 잘 알려주셔서 쉽게 따라한 것 같다.

sudo apt-get install git

#pwd: /home/ubuntu
git clone <https://github.com/gnuboard/g6.git>

cd g6

# python version 3.8~3.12까지 지원
python3 --version

sudo apt-get update -y
sudo apt-get upgrade -y

apt list | grep python3.
sudo apt-get install python3.11

ls /usr/bin/ | grep python3*

sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 1
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 2
sudo update-alternatives --config python3

사용하려는 버전이 *으로 선택돼있으면 된다.

# python venv
python3 -m venv venv

# 모듈이 없으면 설치
apt install python3.11-venv

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

uvicorn main:app --reload --host 0.0.0.0
접속 안될때 방화벽 설정 확인
# 서버 및 클라우드 방화벽 확인
sudo dpkg --get-selections | grep -E "iptables|ufw"

sudo ufw status

sudo iptables -L

sudo iptables -I INPUT -p tcp --dport 8000 -j ACCEPT

# 서버 종료 시 iptables 불러올 수 있도록 세이브
sudo netfilter-persistent save
sudo netfilter-persistent reload
Uvicorn Service 등록
cd /etc/systemd/system

vim uvicorn.service

# /etc/systemd/system/uvicorn.service
[Unit]
Description=Uvicorn server with virtual environment
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/g6
Environment="PATH=/home/ubuntu/g6/venv/bin"
ExecStart=/home/ubuntu/g6/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 --log-config log_config.ini

[Install]
WantedBy=multi-user.target 
log_config.ini 생성
cd /home/ubuntu/g6

# log_config 파일이 앞으로 log 폴더에 로그를 저장할 수 있도록 폴더 생성
mkdir log

vim log_config.ini

# /home/ubuntu/g6/log_config.ini
[loggers]
keys=root

[handlers]
keys=console,timedFile

[formatters]
keys=generic

[logger_root]
level=INFO
handlers=console,timedFile

[handler_console]
class=StreamHandler
level=INFO
formatter=generic
args=(sys.stderr,)

[handler_timedFile]
class=logging.handlers.TimedRotatingFileHandler
level=INFO
formatter=generic
args=('log/uvicorn.log', 'midnight', 1, 365, 'utf-8')

[formatter_generic]
format=%(asctime)s - %(name)s - %(levelname)s - %(message)s
 

참고

https://www.youtube.com/watch?v=YBCmmyGKqgQ


커뮤니티 제작
그누보드 설치 2
by 100xoo 2024. 5. 10.
도메인 연결을 위한 설정(서버와 도메인을 연결해둔 상태에서 진행)

이 상태에서 8000번 포트로 연결하면 접속할 수 있지만

일반 사용자들이 매번 접속할때마다 8000번 포트를 입력해서 들어오긴 불편함이 있으니

nginx에서 80번 포트로 접속하여 uvicorn의 8000번 포트로 연결해준다.


Nginx 설치 및 설정
mydomain은 본인의 도메인으로 진행하면 된다.

apt install nginx

cd /etc/nginx/sites-enabled

vim mydomain.com

# /etc/nginx/sites-enabled/mydomain.com
server {
        listen 80;
        server_name mydomain.com www.mydomain.com;                                                                                                                                                                                                                                                                                                                                                                                        location / {
                proxy_pass <http://127.0.0.1:8000>;
                proxy_set_header Host $host;                                                                                                                                                                                     proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;                                                                                                                                                     proxy_set_header X-Forwarded-Proto $scheme;
        }
}
systemctl start nginx
systemctl status nginx

# 혹시라도 연결이 안된다면 iptables 80번 포트 확인 후 없으면 등록
sudo iptables -nL

sudo iptables -I INPUT -p tcp --dport 80 -j ACCEPT

sudo netfilter-persistent save
sudo netfilter-persistent reload 