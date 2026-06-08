Welcome to the limoAppt wiki!

* 서버포럼   
https://svrforum.com

* Ubuntu와의 동고동락<br>
https://ubuntu.jeasu.kim/24.04/

> # Folder permission
> Here we go

```
sudo chown -R luel:www-data /var/www/kakaob/blog
sudo chmod -R 2775 /var/www/kakaob/blog
sudo chown -R luel:www-data /var/www/kakaob/distribute /var/www/kakaob/data /var/www/kakaob/nurses
sudo chmod -R 2775 /var/www/kakaob/distribute /var/www/kakaob/data /var/www/kakaob/nurses


sudo find /var/www/kakaob/blog -type f -exec chmod 664 {} \;

ls -ld /var/www/kakaob/blog

sudo cp -rv /srv/samba/share/la/* /var/www/kakaob/distribute/images/
```

- [x] zzz bbb zz
- [ ] ww ffff ccc
- [ ] xxxx rrrr qqqq

```mermaid
graph TD;
/json/ --> aaa;
aaa --> ccc;
bbb --> ccc;
```

| main | main | main | main |
| ---- | ---- | ---- | ---- |
| Cell | Cell | Cell | Cell |
| Cell | Cell | Cell | Cell |
