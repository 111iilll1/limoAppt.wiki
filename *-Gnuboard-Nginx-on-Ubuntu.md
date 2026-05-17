https://github.com/copilot/share/405f52b6-0120-8c61-a910-ec4b242f0022

https://blog.naver.com/webhackyo/224059319408?trackingCode=rss


# Auto Install
```
sudo apt update && sudo apt upgrade -y
sudo apt install curl lsb-release -y
curl -O https://raw.githubusercontent.com/111iilll1/limoAppt/refs/heads/main/script0506.sh
chmod +x script0506.sh
./script0506.sh
```

# Install Samba
```
sudo apt update
sudo apt install samba
smbd --version
```

Recommended after install:

run 
```
sudo mysql_secure_installation
```

if Gnuboard asks for additional writable folders, set them with: 
```
sudo chmod 775 gnuboard
sudo chown -R www-data:www-data /var/www/gnuboard
sudo chmod -R 775 /var/www/gnuboard/data
sudo chown -R luel:luel /var/www/gnuboard/
```

# Install mariaDB:
https://github.com/111iilll1/limoAppt/wiki/%E2%96%A0-mariadb%E2%80%90server

# Download Gnuboard5 master.zip
```
# https://blog.naver.com/webhackyo/224059319408?trackingCode=rss
  463  sudo wget https://github.com/gnuboard/gnuboard5/archive/refs/heads/master.zip
  466  sudo unzip master.zip
  470  mv gnuboard5-master-error
  472  sudo chown -R www-data:www-data gnuboard5-master
  474  sudo rm -rf master.zip gnuboard-master
```