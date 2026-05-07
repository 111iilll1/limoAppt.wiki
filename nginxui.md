https://nginxui.com/guide/getting-started.html
https://github.com/0xJacky/nginx-ui

![alt](https://github.com/0xJacky/nginx-ui/blob/dev/resources/screenshots/dashboard_en.png)

# Install Docker
  138  # Update package index
  139  sudo apt update
  140  # Install Docker
  141  sudo apt install -y docker.io
  142  # Enable and start Docker service
  143  sudo systemctl enable docker
  144  sudo systemctl start docker
  145  # Install Docker Compose
  146  sudo apt install -y docker-compose
  147  docker --version
  148  docker-compose --version

# Install Nginx-Ui
  152  sudo docker pull nisarhassan12/nginx-ui:latest
  160  sudo docker run -d   --name nginx-uix   -p 9010:9000   -v /etc/nginx:/etc/nginx   -v /var/www:/var/www   -v /var/log/nginx:/var/log/nginx   -v /var/run/docker.sock:/var/run/docker.sock:ro   uozi/nginx-ui:latest

# Find Secret Code
  161  sudo find / -name ".install_secret" 2>/dev/null
  165  sudo cat /var/lib/docker/rootfs/overlayfs/c55e48ecafccacf72b141f544aa2dc187eb982e6827e8db25f3d631fa7ea38e6/etc/nginx-ui/.install_secret

# Nginx UI 설치 Install Secret 일회용 비밀번호 (Docker)
https://chatgpt.com/s/t_69fbf97dafbc8191b8580899563ea319

# Then you can connect to the website
http://localhost:9010/#/backup/backup-and-restore

# Advantage?
You can see system resources at once.
You can rearrange sites you manage.
You can manage domains you own.
You can backup and restore.