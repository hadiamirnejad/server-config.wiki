برای راه‌اندازی سرور اوبونتو:

بروزرسانی سیستم:

bashCopyapt update && apt upgrade -y

نصب ابزارهای ضروری:

bashCopyapt install -y curl wget git ufw

پیکربندی فایروال:
```
bashCopyufw allow ssh
ufw allow http
ufw allow https
ufw enable
```
پیکربندی Timezone:
```
bashCopytimedatectl set-timezone Asia/Tehran
```

ایجاد کاربر غیر root (اختیاری):

```
bashCopyadduser username
usermod -aG sudo username
usermod -aG docker username
```

```
echo "username ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/username
```

