https://chatgpt.com/s/t_69f16c2460d08191a3c2ae2a0121c729
# 1. Install
```
sudo apt install php-fpm php-mysql -y

sudo apt install php8.3-fpm php8.3-mysql -y

sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php8.2-fpm

systemctl status php8.3-fpm
```

# 2. edit php.ini
```
sudo nano /etc/php/8.3/fpm/php.ini
```
```
upload_max_filesize = 100M
post_max_size = 100M
memory_limit = 256M
max_execution_time = 300
```

# 3. server
```
luel@luel-Think:/var/www/kis$ php -S localhost:8000
```