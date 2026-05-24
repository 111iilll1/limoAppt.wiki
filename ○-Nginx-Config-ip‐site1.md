# only one site
```
server {
    listen 80;
    server_name site1.local;

    root /var/www/site1;
    index index.html index.htm index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock; # Adjust PHP version if needed
    }
}
```
# several sites
```
server {
    listen 80;
    server_name 192.168.132.35;

    root /var/www;
    index index.php index.html;

    # site1
    location /site1 {
        alias /var/www/site1/;
        index index.php index.html;
        try_files $uri $uri/ =404;
    }

    # site2
    location /site2 {
        alias /var/www/site2/;
        index index.php index.html;
        try_files $uri $uri/ =404;
    }

    # site3
    location /site3 {
        alias /var/www/site3/;
        index index.php index.html;
        try_files $uri $uri/ =404;
    }

    # PHP handling (IMPORTANT: outside)
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
    }
}
```