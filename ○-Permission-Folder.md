3️⃣ Safer approach
* 7 → owner (full)
* 7 → group (full)
* 5 → others (read/execute only)
```
sudo chmod 775 gnuboard
sudo chown -R www-data:www-data /var/www/gnuboard
sudo chmod -R 775 /var/www/gnuboard/data
sudo chown -R luel:luel /var/www/gnuboard/
```

3️⃣ Use a temporary root file manager
```
root@luel-Think:/var/www# sudo nautilus
```
# Confirmed — it's a permission problem. 
PHP-FPM runs as www-data but cannot write to /var/www/gnuboard/data/.
# Fix
```
# Check current ownership
ls -la /var/www/gnuboard/data/

# Fix ownership so www-data can write
sudo chown -R www-data:www-data /var/www/gnuboard/data/

# Fix permissions
sudo chmod -R 775 /var/www/gnuboard/data/
```
# If you want to keep Guest as owner (optional)
```
sudo usermod -aG Guest www-data

# Make sure group has write permission
sudo chmod -R 775 /var/www/gnuboard/data/

# Restart PHP-FPM to apply group change
sudo systemctl restart php8.3-fpm
```
# Bonus — fix the other warning too
```
sudo chown -R www-data:www-data /var/www/gnuboard/
sudo chown www-data:www-data /var/www/gnuboard/
```











