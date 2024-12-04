### Update OS:
```bash
apt update && apt upgrade -y
```

### Change SSH port:
1. Edit sshd config:
```bash
sudo nano /etc/ssh/sshd_config
```
2. Find line with `#Port 22`, uncomment and change port number:
```bash
Port 2222  # Use your preferred port
```
3. Allow new port in firewall:
```bash
sudo ufw allow 2222/tcp
```

4. Restart SSH service:
```rubby
sudo systemctl restart sshd
```
```bash
sudo systemctl restart sshd
```
Test the new connection before closing current session: `ssh user@ip -p 2222`

### Install neccessary packages:
```bash
apt install -y curl wget git ufw
```

### Get all ports:
To scan and list all open ports:
```bash
sudo netstat -tulpn
```

### Config Firewall:
```bash
ufw allow ssh
ufw allow http
ufw allow https
ufw enable
```

### Config Timezone:
```bash
timedatectl set-timezone Asia/Tehran
```

### Create a non-root user
```bash
adduser username
usermod -aG sudo username
usermod -aG docker username
```

### Change user permissions by allowing them to run sudo commands without entering a password. It modifies the sudoers configuration file.
```bash
echo "username ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/username
```

