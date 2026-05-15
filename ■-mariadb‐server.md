``` 
sudo apt install mariadb-server

sudo systemctl enable mariadb
sudo systemctl start mariadb
```
# Backup & Restore
```
root@luel-Think:/var/www# sudo mariadb-dump -u luel -p gnuboard > gnu33.sql
Enter password: 
root@luel-Think:/var/www# ls
aaa  gnu33.sql
```
# mySql commends
```
CREATE DATABASE mydatabase;
SHOW DATABASES;

MariaDB [(none)]> USE gnuboard;
Database changed

MariaDB [gnuboard]> SHOW TABLES;

CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';
GRANT ALL PRIVILEGES ON mydatabase.* TO 'myuser'@'localhost';
FLUSH PRIVILEGES;
```

# DBeaver Community
```
App Center -> DBeaver 
```

# phpMyAdmin install
[ChatGPT](https://chatgpt.com/s/t_69fd558c647c8191b726697b45c5a5db)

