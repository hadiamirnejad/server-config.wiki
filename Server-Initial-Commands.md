Update OS:
```bash
apt update && apt upgrade -y
```

Install neccessary packages:
```ruby
bashCopyapt install -y curl wget git ufw
```

Config Firewall:
```ruby
bashCopyufw allow ssh
ufw allow http
ufw allow https
ufw enable
```
Config Timezone:
```ruby
bashCopytimedatectl set-timezone Asia/Tehran
```

Create a non-root user
```ruby
bashCopyadduser username
usermod -aG sudo username
usermod -aG docker username
```

Change user permissions by allowing them to run sudo commands without entering a password. It modifies the sudoers configuration file.
```ruby
echo "username ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/username
```

