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
