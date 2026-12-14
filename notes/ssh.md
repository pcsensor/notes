# ssh配置只允许密钥登录

## 一、给 `root` 建一个安装到用户目录的编辑器的软链接

```bash
sudo ln -s /home/pcsensor/.local/bin/fresh /usr/local/bin/fresh
```

## 二、在服务器上编辑 `SSH` 配置

```bash
sudo fresh /etc/ssh/sshd_config.d/00-hardening.conf
```

输入以下内容

```text
# 允许密钥认证
PubkeyAuthentication yes
# 禁止密码认证
PasswordAuthentication no
# 禁用键盘交互认证，防止绕过密码限制
KbdInteractiveAuthentication no
```

## 三、检查语法并应用配置

```bash
# 检查语法，如果没有输出就表示正确
sudo sshd -t

# 重载配置
sudo systemctl reload ssh
```
