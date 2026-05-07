# 서비스 수동 시작 필요:
```
sudo service nginx start
sudo service mariadb start
sudo service php8.3-fpm start
```

** WSL Ubuntu에서 SSH설치, 포트포워딩:

# SSH 서버 설치 (없으면)
```
sudo apt install openssh-server -y
```

# SSH 시작
sudo service ssh start

# 상태 확인
sudo service ssh status

### SSH 설정 수정 (필요시):
sudo nano /etc/ssh/sshd_config

확인할 것:
Port 22
PasswordAuthentication yes

저장 후:
sudo service ssh restart

** WSL Node.js 설치:
sudo apt install nodejs npm -y

또는 최신 버전 (추천):
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs -y

# 확인:
node --version
npm --version

# live-server 설치:
npm install -g live-server

# 확인:
live-server --version

# 사용: (이걸 실행해야 됩니다.)
cd /var/www/html
live-server --host=0.0.0.0 --port=5500 