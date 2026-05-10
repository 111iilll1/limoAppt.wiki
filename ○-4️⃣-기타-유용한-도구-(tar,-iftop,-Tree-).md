3️⃣ Use a temporary root file manager
```
root@luel-Think:/var/www# sudo nautilus
```

4️⃣ tar  
```
서버로 큰 용량의 파일을 전송할 때 압축해서 업로드하는 경우가 많습니다. 용량이 줄어드는 효과도 있지만, 여러 파일을 개별적으로 전송하는 것보다 하나의 압축 파일을 전송하고 압축을 푸는 게 더 시간이 짧게 걸리기 때문입니다.

우분투(Ubuntu)에서 ZIP 파일을 압축 해제하려면 unzip을 설치하고, RAR 파일을 압축 해제하려면 unrar를 설치하면 됩니다. 설치는 다음과 같이 합니다.

apt-get install unzip unrar
xxx.zip 파일을 풀려면 다음과 같이 명령합니다.

unzip xxx.zip
xxx.rar 파일을 풀려면 다음과 같이 명령합니다.

unrar e xxx.rar

C:\xampp\mysql\bin> mysql -u root -p -h localhost aaa< aaa.sql

$ tar cvfp aaa.tar aaa

$ tar xvf aaa.tar

> mysql -u root -p

> mysql -u root -p -h localhost aaa < aaa.sql (unzip)

# 현재 폴더
ss

```
4️⃣ iftop 
```
# 디스크 사용량
sudo apt install ncdu -y
ncdu /

# 네트워크 모니터링
sudo apt install iftop -y
sudo iftop

# 시스템 요약
sudo apt install fastfetch -y
fastfetch
```

4️⃣ Tree 명령어
```
sudo apt install tree -y
# 현재 폴더
tree

# 특정 폴더
tree /var/www/html

# 2단계 깊이만
tree -L 2

# 폴더만 보기
tree -d

# 숨김파일 포함
tree -a

# 용량 표시
tree -h

/var/www/html
├── gnuboard
│   ├── adm
│   ├── bbs
│   ├── data
│   ├── theme
│   └── config.php
├── index.html
└── pi-setup.sh

💡 자주 쓰는 조합:

# 2단계 + 폴더만
tree -L 2 -d /var/www/html

# 용량 포함
tree -L 2 -h /var/www/html
```