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
# Option 1: Start completely fresh
```
sudo mysql -u root -p -e "DROP DATABASE IF EXISTS zzz;"
sudo mysql -u root -p -e "CREATE DATABASE zzz CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
sudo mysql -u root -p zzz < eeeee.sql

sudo chown -R www-data:www-data /var/www/zzz && sudo chmod -R 775 /var/www/zzz/data
```
# How to fix it Option 1: Use INSERT IGNORE 
```
sed -i 's/INSERT INTO g5_board/INSERT IGNORE INTO g5_board/g' eeeee.sql
sudo mysql -u root -p zzz < eeeee.sql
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

# Remove mariadb, install mysql instead
```
310  sudo nautilus
311  snap list | grep dbeaver

# Move it somewhere intended for backups:
327  sudo mkdir -p /backup/mysql
328  sudo mv gnu333.sql /backup/mysql/

# Then verify:
329  ls -lh /backup/mysql/

# Copy to another folder
332  sudo cp Untitled.zip /backup/mysql/

# Restore
345  sudo mariadb -u root -p kkk < gnu333.sql
360  mariadb -u luel -p kkk < gnuboard.sql 
363  sudo mysql -u root -p

# Backup
348  sudo mysql -u root -p gnuboard > gnuboard.sql
315  sudo mariadb-dump -u luel -p kkk > kkkk26.sql
349  sudo mariadb-dump -u root -p gnuboard > ~/gnuboard.sql
357  sudo sh -c 'mariadb-dump -u root -p gnuboard > /backup/mysql/gnuboard.sql'

# If the database kkkk does not exist yet:
sudo mysql -u root -p -e "CREATE DATABASE kkkk CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"

# Then restore:
sudo mysql -u root -p kkkk < kkkk26.sql

# You can also quickly check remaining incompatible collations:
grep -n "0900" kkkk26.sql

380  sudo cp /home/luel/Downloads/kkkk26.sql /var/www/
384  sudo mysql -u root -p kkkk < kkkk26.sql

# 1. Check current DB packages
385  mysql --version
386  mariadb --version
387  dpkg -l | grep -E 'mariadb|mysql'

# 2. Backup existing databases first
388  sudo mariadb-dump --all-databases --single-transaction > ~/all-db-backup.sql
397  gzip ~/all-db-backup.sql

# 3. Remove MariaDB
401  sudo systemctl stop mariadb
402  sudo apt remove --purge mariadb-server mariadb-client mariadb-common -y
403  sudo apt autoremove -y
404  sudo rm -rf /var/lib/mysql
405  sudo rm -rf /etc/mysql

# 4. Add MySQL 8 repository
406  cd /tmp
407  wget https://dev.mysql.com/get/mysql-apt-config_0.8.33-1_all.deb
408  sudo dpkg -i mysql-apt-config_0.8.33-1_all.deb

# Choose:
MySQL Server & Cluster → mysql-8.0

409  sudo apt update
410  sudo apt install mysql-server -y
411  mysql --version
412  sudo mysql_secure_installation
420  sudo mysql -u root -p kkkk < kkkk26.sql

# 7. Create database
CREATE DATABASE kkkk CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
EXIT;
```
# change the MySQL root password
```
# You can change the MySQL root password
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'asdf';
FLUSH PRIVILEGES;

# If ALTER USER fails, try:
UPDATE mysql.user
SET authentication_string = PASSWORD('NewStrongPassword')
WHERE User = 'root' AND Host = 'localhost';

FLUSH PRIVILEGES;

# Check which authentication plugin root is using:
SELECT user, host, plugin FROM mysql.user WHERE user='root';

# Recommended approach on Ubuntu
CREATE USER 'adminuser'@'localhost' IDENTIFIED BY 'StrongPassword';
GRANT ALL PRIVILEGES ON *.* TO 'adminuser'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;

# You can also check the current password policy settings:
SHOW VARIABLES LIKE 'validate_password%';

# If you want to reduce the password policy temporarily:
SET GLOBAL validate_password.policy=LOW;
SET GLOBAL validate_password.length=4;
```
# Add a user
```
SET GLOBAL validate_password.policy=LOW;
SET GLOBAL validate_password.length=4;

CREATE USER 'admin'@'localhost' IDENTIFIED BY 'asdf';
GRANT ALL PRIVILEGES ON kiss3.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;

sudo chown -R luel:luel /var/www/kissold
ls -la /var/www/kissold/.git
```