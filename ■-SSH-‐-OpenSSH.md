Installing **OpenSSH** on Ubuntu is straightforward. I’ll walk you through it step by step, including both the **server** and **client** setup.

---

### 1. **Update your package list**

Open a terminal and run:

```bash
sudo apt update
```

This ensures your package manager has the latest info.

---

### 2. **Install OpenSSH Server**

If you want your Ubuntu machine to **accept SSH connections**:

```bash
sudo apt install openssh-server
```

* The server will automatically start after installation.
* You can check its status with:

```bash
sudo systemctl status ssh
```

* You should see `active (running)` if it's working correctly.

---

### 3. **Install OpenSSH Client**

Most Ubuntu systems already have the client installed, but if you need it:

```bash
sudo apt install openssh-client
```

This allows your machine to **connect to other SSH servers**.

---

### 4. **Adjust Firewall (Optional but Recommended)**

If you’re running `ufw` (Uncomplicated Firewall), allow SSH traffic:

```bash
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
```

---

### 5. **Connect via SSH**

From another machine, you can connect like this:

```bash
ssh username@server_ip_address
```

Replace `username` with your Ubuntu username and `server_ip_address` with your machine’s IP.

---

✅ That’s it! You now have OpenSSH installed and ready on Ubuntu.

---

If you want, I can also show a **secure setup with key-based authentication and disabling password login**, which is highly recommended for servers. It only takes a few extra steps. Do you want me to include that?


# ssh-keygen -R 192.168.132.11
```
C:\Users\lenov>ssh hana@192.168.132.11
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is 

C:\Users\a>ssh-keygen -R 192.168.132.11
```

# ssh-vscode Connection
[chatgpt](https://chatgpt.com/s/t_69fd4fb331808191b6e2bf09b880beeb)
```
// 파일 권한 확인
ls -l /var/www/gnuboard/theme/basic/head.php

// 그리고 상위 폴더:
ls -ld /var/www
ls -ld /var/www/gnuboard

// 새 파일도 그룹 유지되도록 설정 (중요)
sudo find /var/www/gnuboard -type d -exec chmod g+s {} \;

id
sudo usermod -aG www-data luel
sudo chown -R luel:www-data /var/www/gnuboard

// reboot (서버 머신에서 명령어 치면 더 잘됨)
```

# 이렇게 나와야 정상:
groups=1000(luel),33(www-data),...

```
id
sudo usermod -aG www-data luel
sudo chown -R luel:www-data /var/www/gnuboard
```