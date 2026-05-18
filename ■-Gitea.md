https://docs.gitea.com/enterprise/installation/linux

https://oneuptime.com/blog/post/2026-01-15-install-configure-gitea-ubuntu/view

# Install Git
```
sudo apt update
sudo apt install -y git ca-certificates
```
```
# Add new origin
git remote add origin http://192.168.132.58:3000/Angel/kissold.git

# If origin already exists, replace it with:
git remote set-url origin http://192.168.132.58:3000/Angel/kissold.git

# Verify branch
git remote -v

```