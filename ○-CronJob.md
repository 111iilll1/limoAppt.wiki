# WakeUp & ShutDown
https://chatgpt.com/s/t_6a091b0e52f88191aa885fbec9451afb

# Here’s a cleaner and safer version:
```
#!/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

set -e

# ===== SETTINGS =====
DB_NAME="gnuboard"
DB_USER="root
DB_PASS="password"

WEB_ROOT="/var/www/gnuboard"
BACKUP_ROOT="/home/backup"

DB_BACKUP_DIR="$BACKUP_ROOT/db"
FILES_BACKUP_DIR="$BACKUP_ROOT/files"

DATE=$(date +"%Y-%m-%d_%H-%M-%S")

# ===== CREATE DIRECTORIES =====
mkdir -p "$DB_BACKUP_DIR"
mkdir -p "$FILES_BACKUP_DIR"

# ===== DATABASE BACKUP =====
echo "Starting database backup..."

mysqldump \
    --single-transaction \
    --quick \
    --lock-tables=false \
    -u"$DB_USER" \
    -p"$DB_PASS" \
    "$DB_NAME" \
| gzip > "$DB_BACKUP_DIR/${DB_NAME}_${DATE}.sql.gz"

echo "Database backup completed."

# ===== WEBSITE FILES BACKUP =====
echo "Starting website files backup..."

tar -czf \
    "$FILES_BACKUP_DIR/gnuboard_files_${DATE}.tar.gz" \
    "$WEB_ROOT"

echo "Files backup completed."

# ===== DELETE OLD BACKUPS (7 DAYS) =====
echo "Deleting old backups..."

find "$DB_BACKUP_DIR" -type f -mtime +7 -delete
find "$FILES_BACKUP_DIR" -type f -mtime +7 -delete

echo "Cleanup completed."

echo "All backups finished successfully."
```
# Test it manually:
```
sudo /home/scripts/backup_gnuboard.sh
```
/home/scripts/backup_gnuboard.sh
```
#!/bin/bash

# Settings
DB_NAME="gnuboard"
DB_USER="user"
DB_PASS="password"

WEB_ROOT="/var/www/gnuboard"
BACKUP_ROOT="/home/backup"

BACKUP_DIR="/home/backup/mysql"
DATE=$(date +"%Y-%m-%d_%H-%M-%S")

DB_BACKUP_DIR="$BACKUP_ROOT/db"
FILES_BACKUP_DIR="$BACKUP_ROOT/files"

mkdir -p $BACKUP_DIR
mkdir -p $DB_BACKUP_DIR
mkdir -p $FILES_BACKUP_DIR
 
# ===== DATABASE BACKUP =====
# Backup database
mysqldump -u$DB_USER -p$DB_PASS $DB_NAME \
    > $BACKUP_DIR/${DB_NAME}_${DATE}.sql

# Optional: gzip compress
gzip $BACKUP_DIR/${DB_NAME}_${DATE}.sql
mysqldump --single-transaction --quick --lock-tables=false $DB_NAME \
| gzip > $DB_BACKUP_DIR/${DB_NAME}_${DATE}.sql.gz

# ===== WEBSITE FILES BACKUP =====
tar -czf $FILES_BACKUP_DIR/gnuboard_files_${DATE}.tar.gz $WEB_ROOT

# ===== DELETE OLD BACKUPS (7 DAYS) =====
find $BACKUP_DIR -type f -mtime +7 -name "*.gz" -delete
find $DB_BACKUP_DIR -type f -mtime +7 -delete
find $FILES_BACKUP_DIR -type f -mtime +7 -delete
```
# Verify cronjob
```
luel@luel-Think:~$ ls -l /home/scripts/backup_gnuboard.sh
-rwxr-xr-x 1 root root 960 May 16 18:01 /home/scripts/backup_gnuboard.sh
luel@luel-Think:~$ crontab -l

```
https://chatgpt.com/s/t_6a09158d583c8191bef7258b7afd6e16
# Example full backup script:
```
#!/bin/bash

# Settings
DB_NAME="gnuboard"
DB_USER="your_mysql_user"
DB_PASS="your_mysql_password"

BACKUP_DIR="/home/backup/mysql"
DATE=$(date +"%Y-%m-%d_%H-%M-%S")

mkdir -p $BACKUP_DIR

# Backup database
mysqldump -u$DB_USER -p$DB_PASS $DB_NAME \
    > $BACKUP_DIR/${DB_NAME}_${DATE}.sql

# Optional: gzip compress
gzip $BACKUP_DIR/${DB_NAME}_${DATE}.sql

# Optional: delete backups older than 7 days
find $BACKUP_DIR -type f -mtime +7 -name "*.gz" -delete
```

```
mysqldump -uUSER -pPASSWORD gnuboard your_table_name > backup.sql
mysqldump -uroot -psecret gnuboard g5_member > member_backup.sql
```

# 5. Verify cron is working
```
grep CRON /var/log/syslog
cat /home/scripts/backup.log
mysqldump --single-transaction --quick --lock-tables=false gnuboard \
| gzip > /backup/gnuboard_$(date +\%F).sql.gz
```

https://chatgpt.com/s/t_6a0915a7a9008191960ff283b91636ee
# Example full backup script:
```
#!/bin/bash

# ===== SETTINGS =====
DB_NAME="gnuboard"

WEB_ROOT="/var/www/gnuboard"
BACKUP_ROOT="/home/backup"

DATE=$(date +"%Y-%m-%d_%H-%M-%S")

DB_BACKUP_DIR="$BACKUP_ROOT/db"
FILES_BACKUP_DIR="$BACKUP_ROOT/files"

mkdir -p $DB_BACKUP_DIR
mkdir -p $FILES_BACKUP_DIR

# ===== DATABASE BACKUP =====
mysqldump --single-transaction --quick --lock-tables=false $DB_NAME \
| gzip > $DB_BACKUP_DIR/${DB_NAME}_${DATE}.sql.gz

# ===== WEBSITE FILES BACKUP =====
tar -czf $FILES_BACKUP_DIR/gnuboard_files_${DATE}.tar.gz $WEB_ROOT

# ===== DELETE OLD BACKUPS (7 DAYS) =====
find $DB_BACKUP_DIR -type f -mtime +7 -delete
find $FILES_BACKUP_DIR -type f -mtime +7 -delete
```
```
/home/scripts/backup_gnuboard.sh
chmod +x /home/scripts/backup_gnuboard.sh
crontab -e
```
# Restore examples
```
# Restore database
gunzip < gnuboard_2026-05-16_01-00-00.sql.gz | mysql -u root -p gnuboard

# Restore database
tar -xzf gnuboard_files_2026-05-16_01-00-00.tar.gz -C /
```