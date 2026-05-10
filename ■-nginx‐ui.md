https://github.com/0xJacky/nginx-ui

# Another

https://nginxui.com/guide/getting-started.html <br>
https://github.com/0xJacky/nginx-ui

![alt](https://github.com/0xJacky/nginx-ui/blob/dev/resources/screenshots/dashboard_en.png)

# Install Docker
```
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo apt install -y docker-compose
docker --version
docker-compose --version
```

# Install Nginx-Ui
```
sudo docker pull nisarhassan12/nginx-ui:latest
sudo docker run -d   --name nginx-uix   -p 9010:9000   -v /etc/nginx:/etc/nginx   -v /var/www:/var/www   -v /var/log/nginx:/var/log/nginx   -v /var/run/docker.sock:/var/run/docker.sock:ro   uozi/nginx-ui:latest
```

# Find Secret Code
```
sudo find / -name ".install_secret" 2>/dev/null
sudo cat /var/lib/docker/rootfs/overlayfs/c538e6/etc/nginx-ui/.install_secret
```

# Nginx UI 설치 Install Secret 일회용 비밀번호 (Docker)
https://chatgpt.com/s/t_69fbf97dafbc8191b8580899563ea319

# Then you can connect to the website
http://localhost:9010/#/backup/backup-and-restore

# Advantage?
* You can see system resources at once.
* You can rearrange sites you manage.
* You can manage domains you own.
* You can backup and restore.

# Docker restart after reboot
```
sudo docker ps
sudo docker update --restart unless-stopped nginx-uix
```