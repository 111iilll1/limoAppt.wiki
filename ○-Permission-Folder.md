# Safer approach
* 7 → owner (full)
* 7 → group (full)
* 5 → others (read/execute only)
```
chown -R www-data:www-data gnuboard
chmod 755 gnuboard
chmod 775 gnuboard
```