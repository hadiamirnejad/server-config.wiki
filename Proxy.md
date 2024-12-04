1. Install Squid:
```bash
sudo apt update
sudo apt install squid
```

2. Config Squid:
```bash
sudo nano /etc/squid/squid.conf
```

add:
```bash
http_port 3128
http_access allow all
```

3. Restart service
```bash
sudo systemctl restart squid
sudo systemctl enable squid
```

4. Open Port in firewall
```bash
sudo ufw allow 3128
```

5. Use proxy
```bash
your_ip:3128
```
> [!WARNING]
> For enhanced security, it's recommended to:
> * Restrict access to specific IPs
> * Enable authentication
> * Implement SSL encryption
> * Set bandwidth limits

These can be configured in the Squid configuration file:
1. IP restrictions:
```bash
acl allowed_ips src 192.168.1.0/24
http_access allow allowed_ips
http_access deny all
```
2. User authentication:
```bash
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
acl authenticated proxy_auth REQUIRED
http_access allow authenticated
```

3. SSL encryption:
```bash
https_port 3129 cert=/path/to/certificate.pem
```

4. Bandwidth limits:
```bash
delay_pools 1
delay_class 1 1
delay_parameters 1 16000/64000
delay_access 1 allow all
```

Remember to restart Squid after making these changes:
```bash
sudo systemctl restart squid
```
