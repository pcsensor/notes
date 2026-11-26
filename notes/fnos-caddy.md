# 云服务器飞牛（fnOS）配置 Caddy HTTPS 反向代理与飞牛影视优化

> **目标**：使用 Caddy 反向代理本地 `127.0.0.1:5666`，通过自定义域名实现自动 HTTPS 访问，并针对飞牛影视的流媒体播放、转码推流与海报墙加载进行性能调优。
> **环境前提**：基于 Debian 的飞牛系统（fnOS），全程以 `root` 用户操作。

---

## 一、前置准备

在登录服务器操作前，先完成域名与云服务器控制台的网络配置：

1. **配置域名解析**

在域名服务商后台添加一条 **A 记录**，将域名（下文以 `nas.example.com` 为例）指向云服务器的公网 IP。

* **注意**：若使用 Cloudflare 等平台，务必将解析记录设为 **仅 DNS（关闭代理/灰色云朵）**。免费 CDN 代理大流量视频易引发高延迟、断流或触发服务商流量限制。

2. **配置安全组 / 防火墙**

在云服务器控制台放行以下端口：

* **TCP 80**：Caddy 自动申请/续签 Let's Encrypt 证书必需。
* **TCP 443**：HTTPS 访问主端口。
* **UDP 443**（可选）：用于启用基于 QUIC 的 HTTP/3，提升移动网络及弱网环境下的起播与抗丢包表现。

---

## 二、检查端口并安装 Caddy

### 1. 检查 80 / 443 端口占用

登录服务器，确认端口未被 Nginx 或其他服务占用：

```bash
ss -tulnp | grep -E ':80\b|:443\b'

```

输出为空即表示端口空闲；若有占用，需先停止对应服务或修改其监听端口。

### 2. 通过官方源安装 Caddy

```bash
apt update
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list
apt update
apt install -y caddy

```

验证安装结果：

```bash
caddy version

```

---

## 三、编写 Caddyfile（含飞牛影视优化）

飞牛影视的接口与媒体流默认复用主端口 `5666`。直接写入针对高码率流媒体与并发海报墙优化的配置（将 `nas.example.com` 替换为实际域名）：

```bash
cat << 'EOF' > /etc/caddy/Caddyfile
nas.example.com {
    reverse_proxy 127.0.0.1:5666 {
        # 关闭响应缓冲，实时向客户端推送视频流（优化起播、Seek 与转码推流）
        flush_interval -1

        # 透传真实客户端 IP，便于后台日志审计与限流识别
        header_up X-Real-IP {remote_host}

        # 流媒体与高并发海报墙底层传输优化
        transport http {
            # 本地回环关闭压缩，降低 CPU 占用并避免干扰视频 Range 分片请求
            compression off
            # 调大响应头超时，防止转码冷启动或挂载网盘预加载触发 502/504
            response_header_timeout 120s
            # 保持与后端长连接复用，加速海报墙封面与 HLS 切片并发加载
            keepalive 90s
            keepalive_idle_conns 100
            # 增大读写缓冲区，提升高码率（如 4K 原盘）吞吐效率
            read_buffer 64KB
            write_buffer 64KB
        }
    }
}
EOF

```

### 核心参数说明

| 配置项 | 作用与优化场景 |
| --- | --- |
| **`flush_interval -1`** | 禁用流式响应缓冲，后端每产生一帧数据立刻下发，显著降低实时转码（HLS/TS）和拖动进度条（Seek）的延迟。 |
| **不开启全局 `encode**` | 视频流本身已高度压缩，二次压缩浪费 CPU，且容易破坏客户端 `Range` 断点续传请求导致无法拖拽进度条。 |
| **`response_header_timeout 120s`** | 放宽首包等待时间，避免冷门影片触发后台转码或外部存储唤醒较慢时直接报 `504 Gateway Timeout`。 |
| **`keepalive` 与 `64KB` 缓冲区** | 减少海报墙图片与视频切片密集小请求的频繁建连开销，提高高码率视频吞吐效率。 |

---

## 四、校验配置并启动服务

### 1. 格式化并校验语法

```bash
caddy fmt --overwrite /etc/caddy/Caddyfile
caddy validate --config /etc/caddy/Caddyfile

```

终端输出 `Valid configuration` 表示配置无误。

### 2. 启动并设置开机自启

```bash
systemctl enable caddy
systemctl restart caddy
systemctl status caddy

```

确认状态为 `active (running)` 后，等待约 10–30 秒让 Caddy 自动签发证书。随后在浏览器访问 `[https://nas.example.com](https://nas.example.com)`，检查以下两项：

* 地址栏正常显示 HTTPS 安全锁，登录界面加载正常。
* 在飞牛影视中打开高码率影片并快速拖动进度条，起播与跳转流畅无卡顿。

---

## 五、安全加固与客户端配置

1. **关闭公网 5666 端口**
确认域名 HTTPS 访问稳定后，在云服务器安全组中**删除或关闭 5666 端口的外部放行规则**，防止通过 `IP:5666` 明文暴露服务。
2. **客户端连接地址**
在手机 App、TV 端或第三方播放器（如 Infuse、SenPlayer 等）中，服务器地址直接填写 `[https://nas.example.com](https://nas.example.com)`（端口填 `443` 或留空，开启 HTTPS），不再填写 `5666`。
3. **HTTP/3 运营商限速回退方案**
若放行 UDP 443 后在部分网络环境下遭遇运营商 UDP QoS 限速导致播放变卡，可在 `/etc/caddy/Caddyfile` **最顶部**加入全局块禁用 HTTP/3 并重载配置：

```caddyfile
{
    servers {
        protocols h1 h2
    }
}

```

*(注：在浏览器按 `F12` 打开 Network 面板勾选 `Protocol` 列，可查看当前协议为 `h3` 还是 `h2`。)*

---

## 六、常用维护与排错命令

```bash
# 修改配置后平滑重载（不中断当前连接）
systemctl reload caddy

# 查看最近 50 条运行与证书签发日志
journalctl -u caddy --no-pager -n 50

```

**常见证书申请失败原因**：

* 域名 DNS 解析尚未生效。
* 云服务器安全组未放行 TCP 80 / 443 端口。
* 国内服务器未备案导致 80 / 443 端口被拦截（需改用带 DNS 插件编译的 Caddy，通过 DNS-01 验证申请证书并监听非标准端口）。
