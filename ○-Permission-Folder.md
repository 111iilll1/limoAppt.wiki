3️⃣ Safer approach
* 7 → owner (full)
* 7 → group (full)
* 5 → others (read/execute only)
```
chown -R www-data:www-data gnuboard
chmod 755 gnuboard
chmod 775 gnuboard
```

3️⃣ Use a temporary root file manager
```
root@luel-Think:/var/www# sudo nautilus
```
