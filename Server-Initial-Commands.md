Update OS:
```bash
apt update && apt upgrade -y
```

Install neccessary packages:
```bash
bashCopyapt install -y curl wget git ufw
```

Config Firewall:
```bash
bashCopyufw allow ssh
ufw allow http
ufw allow https
ufw enable
```
Config Timezone:
```bash
bashCopytimedatectl set-timezone Asia/Tehran
```

Create a non-root user
```bash
bashCopyadduser username
usermod -aG sudo username
usermod -aG docker username
```

Change user permissions by allowing them to run sudo commands without entering a password. It modifies the sudoers configuration file.
```bash
echo "username ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/username
```

