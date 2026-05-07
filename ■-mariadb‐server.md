sudo apt install mariadb-server

``` 
luel@luel-Think:~$ systemctl enable mariadb
Synchronizing state of mariadb.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable mariadb
Reload daemon failed: Access denied
Reload daemon failed: Access denied
Failed to enable unit: Access denied
luel@luel-Think:~$ sudo systemctl enable mariadb
Synchronizing state of mariadb.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable mariadb
luel@luel-Think:~$ sudo systemctl start mariadb
luel@luel-Think:~$ 
``