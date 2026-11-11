下面把所有内容直接放在这里，按顺序手动执行。**云服务器完成 frps 和 Caddy 配置；飞牛端只提供完整 frpc 配置，不展开安装。**

采用的方案是：保留你现有四个 Caddy 入口，为飞牛新增 **`https://203.0.113.10:15666`**。

截至 **2026-11-02**，frp 最新稳定版是 **v0.71.1**，下面两端都按这个版本配置。[官方发布页](https://github.com/fatedier/frp/releases/tag/v0.71.1)

1. **先明确端口和访问链路。**

   ```text
   外网浏览器
       │ HTTPS：203.0.113.10:15666
       ▼
   云服务器 Caddy
       │ HTTP：127.0.0.1:25666
       ▼
   云服务器 frps
       │ frp TLS 隧道，经 TCP 7000 建立连接
       ▼
   飞牛 frpc
       │ HTTP：127.0.0.1:5666
       ▼
   飞牛管理页面
   ```

   | 端口 | 用途 | 公网是否放行 |
   |---|---|---|
   | TCP 7000 | 飞牛 frpc 连接 frps | 放行 |
   | TCP 15666 | 飞牛公网 HTTPS 入口 | 放行 |
   | TCP 25666 | Caddy 连接 frps 的本机转发端口 | 不需要 |
   | 现有四个 HTTPS 端口 | 原有服务入口 | 保留原规则 |

   飞牛默认 HTTP 端口为 **5666**、HTTPS 端口为 **5667**；本方案使用 HTTP 5666，由云服务器 Caddy 提供公网 HTTPS。[飞牛官方端口说明](https://help.fnnas.com/articles/v1/settings/port-customization)

   以下假定：

   - 公网 IP 以示例地址 `203.0.113.10` 表示（RFC 5737 文档专用地址），实际部署时请替换为你的公网 IP。
   - Caddy 已安装，并通过 Ubuntu 原生 systemd 服务运行。
   - 飞牛 HTTP 端口为 5666；改过端口的，后面对应修改。
   - Ubuntu 命令全部使用 root 执行，你当前终端已经是 root。

   先在 Ubuntu 检查：

   ```bash
   systemctl status caddy --no-pager
   ```

   ```bash
   caddy version
   ```

   ```bash
   ss -lntp | grep -E ':(7000|15666|25666)\b'
   ```

   最后一条没有输出，通常说明计划使用的端口未被占用。

2. **放行云安全组和 Ubuntu 防火墙。**

   在云厂商控制台，给这台服务器添加两条入站规则：

   | 协议 | 端口 | 来源 |
   |---|---|---|
   | TCP | 7000 | 家庭出口 IP；没有固定 IP 时可先允许所有 IPv4 |
   | TCP | 15666 | 需要访问飞牛的来源；移动网络访问可先允许所有 IPv4 |

   保留原有 SSH 和四个 HTTPS 入口的规则。

   **25666 不需要公网放行。**后面会让它只监听 `127.0.0.1`。

   在 Ubuntu 检查 UFW：

   ```bash
   ufw status verbose
   ```

   如果显示 `Status: active`，执行：

   ```bash
   ufw allow 7000/tcp comment 'frpc to frps'
   ```

   ```bash
   ufw allow 15666/tcp comment 'fnOS HTTPS'
   ```

   ```bash
   ufw status verbose
   ```

   如果没有安装 UFW，或者显示 `inactive`，这一步可以跳过。不要在尚未确认 SSH 放行规则时直接启用防火墙。

3. **下载并安装 frps。**

   frp 官方提供可直接运行的二进制程序，不需要安装 Go。[官方安装说明](https://gofrp.org/zh-cn/docs/setup/)

   在 Ubuntu 安装所需工具：

   ```bash
   apt-get update
   ```

   ```bash
   apt-get install -y ca-certificates curl tar openssl nano
   ```

   创建下载目录：

   ```bash
   mkdir -p /opt/frp
   ```

   ```bash
   cd /opt/frp
   ```

   查看服务器架构：

   ```bash
   uname -m
   ```

   **输出为 `x86_64`，执行下面这一组：**

   ```bash
   curl -fL --retry 3 --connect-timeout 15 \
     https://github.com/fatedier/frp/releases/download/v0.71.1/frp_0.71.1_linux_amd64.tar.gz \
     -o frp_0.71.1_linux_amd64.tar.gz
   ```

   校验下载包：

   ```bash
   printf '%s\n' \
     '1d9875210972a5d1a62b2dc4c48df45ab0af05d3ca1b5e494a014428259df803  frp_0.71.1_linux_amd64.tar.gz' \
     | sha256sum -c -
   ```

   应显示 `OK`。然后解压、安装：

   ```bash
   tar -xzf frp_0.71.1_linux_amd64.tar.gz
   ```

   ```bash
   install -m 0755 \
     /opt/frp/frp_0.71.1_linux_amd64/frps \
     /usr/local/bin/frps
   ```

   **输出为 `aarch64` 或 `arm64`，改为执行下面这一组：**

   ```bash
   curl -fL --retry 3 --connect-timeout 15 \
     https://github.com/fatedier/frp/releases/download/v0.71.1/frp_0.71.1_linux_arm64.tar.gz \
     -o frp_0.71.1_linux_arm64.tar.gz
   ```

   ```bash
   printf '%s\n' \
     '8edf590b0c396fa42f9c147121a76af83cfc2002b08f5aef0ea1008c43482019  frp_0.71.1_linux_arm64.tar.gz' \
     | sha256sum -c -
   ```

   ```bash
   tar -xzf frp_0.71.1_linux_arm64.tar.gz
   ```

   ```bash
   install -m 0755 \
     /opt/frp/frp_0.71.1_linux_arm64/frps \
     /usr/local/bin/frps
   ```

   两种架构选择对应的一组即可。安装完成后检查：

   ```bash
   /usr/local/bin/frps --version
   ```

   应输出：

   ```text
   0.71.1
   ```

   如果云服务器无法下载 GitHub 文件，可以在个人电脑从上述官方发布页下载相应 **Linux 架构**的安装包，通过 SFTP 上传到 `/opt/frp`，再执行对应的校验、解压和安装命令。

4. **创建运行账号和 frps 配置。**

   创建专用系统账号：

   ```bash
   id -u frps >/dev/null 2>&1 || useradd \
     --system \
     --user-group \
     --home-dir /nonexistent \
     --shell /usr/sbin/nologin \
     frps
   ```

   创建配置目录：

   ```bash
   install -d -m 0750 -o root -g frps /etc/frp
   ```

   生成随机 token：

   ```bash
   openssl rand -hex 32
   ```

   **保存输出的 64 位字符串。服务端和飞牛端必须使用同一个 token。**

   编辑配置：

   ```bash
   nano /etc/frp/frps.toml
   ```

   写入以下完整内容，把 `REPLACE_WITH_YOUR_TOKEN` 替换为刚才生成的 token：

   ```toml
   # 接收飞牛 frpc 的连接
   bindAddr = "0.0.0.0"
   bindPort = 7000

   # 代理端口只监听云服务器本机
   proxyBindAddr = "127.0.0.1"

   # 只允许客户端申请这个代理端口
   allowPorts = [{ single = 25666 }]

   # 客户端鉴权
   auth.method = "token"
   auth.token = "REPLACE_WITH_YOUR_TOKEN"
   auth.additionalScopes = ["HeartBeats", "NewWorkConns"]

   # 强制 frpc 使用 TLS 连接
   transport.tls.force = true

   # 日志交给 systemd journal
   log.to = "console"
   log.level = "info"
   log.disablePrintColor = true
   ```

   nano 中按 **Ctrl+O、回车**保存，按 **Ctrl+X**退出。

   设置权限：

   ```bash
   chown root:frps /etc/frp/frps.toml
   ```

   ```bash
   chmod 640 /etc/frp/frps.toml
   ```

   校验：

   ```bash
   /usr/local/bin/frps verify -c /etc/frp/frps.toml
   ```

   应显示：

   ```text
   frps: the configuration file /etc/frp/frps.toml syntax is ok
   ```

   这里的 `bindAddr` 接收 frpc 连接，`proxyBindAddr` 控制转发端口监听地址。保留上述设置，才能使 HTTP 转发入口只对服务器本机开放。[官方服务端配置说明](https://gofrp.org/zh-cn/docs/reference/server-configures/)

5. **配置 frps 后台运行和开机自启。**

   编辑 systemd 服务：

   ```bash
   nano /etc/systemd/system/frps.service
   ```

   写入完整内容：

   ```ini
   [Unit]
   Description=frp server for fnOS
   Wants=network-online.target
   After=network-online.target

   [Service]
   Type=simple
   User=frps
   Group=frps

   ExecStartPre=/usr/local/bin/frps verify -c /etc/frp/frps.toml
   ExecStart=/usr/local/bin/frps -c /etc/frp/frps.toml

   Restart=on-failure
   RestartSec=5s

   LimitNOFILE=65536
   NoNewPrivileges=true
   PrivateTmp=true
   ProtectHome=true
   ProtectSystem=strict

   [Install]
   WantedBy=multi-user.target
   ```

   保存后加载服务：

   ```bash
   systemctl daemon-reload
   ```

   设置开机启动并立即运行：

   ```bash
   systemctl enable --now frps
   ```

   查看状态：

   ```bash
   systemctl status frps --no-pager
   ```

   应出现：

   ```text
   Active: active (running)
   ```

   查看日志：

   ```bash
   journalctl -u frps -n 50 --no-pager
   ```

   检查监听：

   ```bash
   ss -lntp | grep ':7000\b'
   ```

   应看到 `0.0.0.0:7000`。

   **此时没有 25666 监听是正常的，飞牛 frpc 注册代理后才会出现。**

   这是在官方 systemd 部署方式上增加专用账号和失败重启。[官方 systemd 手册](https://gofrp.org/zh-cn/docs/setup/systemd/)

6. **修改 Caddy，完整保留你的四个入口。**

   先备份当前配置：

   ```bash
   cp -a /etc/caddy/Caddyfile \
     "/etc/caddy/Caddyfile.bak.$(date +%Y%m%d-%H%M%S)"
   ```

   编辑：

   ```bash
   nano /etc/caddy/Caddyfile
   ```

   按你提供的现有配置，文件完整内容改为：

   ```caddyfile
   {
       default_sni 203.0.113.10
   }

   https://203.0.113.10:18080 {
       tls internal

       reverse_proxy 127.0.0.1:8080 {
           flush_interval -1

           transport http {
               read_buffer 0
               write_buffer 0
           }

           header_up X-Real-IP {remote_host}
       }
   }

   https://203.0.113.10:15244 {
       tls internal

       reverse_proxy 127.0.0.1:5244 {
           flush_interval -1

           transport http {
               read_buffer 0
               write_buffer 0
           }

           header_up X-Real-IP {remote_host}
       }
   }

   https://203.0.113.10:18383 {
       tls internal

       reverse_proxy 127.0.0.1:8383 {
           flush_interval -1

           transport http {
               read_buffer 0
               write_buffer 0
           }

           header_up X-Real-IP {remote_host}
       }
   }

   https://203.0.113.10:19090 {
       tls internal

       reverse_proxy 127.0.0.1:9090 {
           flush_interval -1

           transport http {
               read_buffer 0
               write_buffer 0
           }

           header_up X-Real-IP {remote_host}
       }
   }

   https://203.0.113.10:15666 {
       tls internal

       reverse_proxy 127.0.0.1:25666 {
           flush_interval -1

           transport http {
               read_buffer 0
               write_buffer 0
           }

           header_up X-Real-IP {remote_host}
       }
   }
   ```

   最后一个站点是新增飞牛入口。前四个站点继续使用原来的后端。

   顶部 `default_sni` 用于兼容不发送 SNI 的 IP 直连客户端；如果你的实际文件还有其他全局选项，需要合并到同一个顶部全局块中。[官方 default_sni 说明](https://caddyserver.com/docs/caddyfile/options#default-sni)

   Caddy 默认支持 WebSocket，并设置 `X-Forwarded-Proto`、`X-Forwarded-Host` 和 `X-Forwarded-For`。[官方反向代理手册](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)

   保存后格式化：

   ```bash
   caddy fmt --overwrite /etc/caddy/Caddyfile
   ```

   按官方 `caddy` 系统账号校验：

   ```bash
   runuser -u caddy -- caddy validate \
     --config /etc/caddy/Caddyfile \
     --adapter caddyfile
   ```

   **看到配置有效后，再执行重载：**

   ```bash
   systemctl reload caddy
   ```

   查看状态和日志：

   ```bash
   systemctl status caddy --no-pager
   ```

   ```bash
   journalctl -u caddy -n 50 --no-pager
   ```

   飞牛 frpc 尚未启动时，访问新增入口出现 502，通常是因为 25666 后端还没有注册。

7. **飞牛端使用下面这份完整 frpc.toml。**

   让飞牛上已有的 **frpc v0.71.1** 读取以下 TOML 配置，把 token 替换为第 4 步生成的同一个值：

   ```toml
   # 云服务器地址
   serverAddr = "203.0.113.10"
   serverPort = 7000

   # 初次连接失败后继续重试
   loginFailExit = false

   # 必须与 frps 完全一致
   auth.method = "token"
   auth.token = "REPLACE_WITH_YOUR_TOKEN"
   auth.additionalScopes = ["HeartBeats", "NewWorkConns"]

   # 使用 TCP + TLS 隧道
   transport.protocol = "tcp"
   transport.tls.enable = true

   # 日志输出到控制台
   log.to = "console"
   log.level = "info"
   log.disablePrintColor = true

   # 飞牛管理页面
   [[proxies]]
   name = "fnos-web"
   type = "tcp"

   localIP = "127.0.0.1"
   localPort = 5666

   remotePort = 25666
   ```

   对 `localIP` 做一次确认：

   | frpc 运行方式 | `localIP` |
   |---|---|
   | 直接运行在飞牛系统中 | `127.0.0.1` |
   | Docker 使用 host 网络 | `127.0.0.1` |
   | Docker 使用 bridge 网络 | 改成飞牛局域网 IP，例如 `192.168.1.10` |

   如果飞牛修改过 HTTP 端口，修改 `localPort`。这里转发的是 HTTP 服务，不能直接填 HTTPS 5667。

   家中路由器无需配置公网入站端口映射，飞牛只需要能主动连接服务器 TCP 7000。[官方客户端配置说明](https://gofrp.org/zh-cn/docs/reference/client-configures/)

   另外，两段 TLS 相互独立：

   - 浏览器到 Caddy：使用 Caddy 私有 CA 证书。
   - frpc 到 frps：使用 frp TLS 隧道。

   本配置强制隧道加密。frp 默认 TLS 模式不校验 frps 证书；如需进一步验证服务端身份，需要额外配置服务端证书及客户端 `transport.tls.trustedCaFile`。[官方 TLS 手册](https://gofrp.org/zh-cn/docs/features/common/network/network-tls/)

8. **导出 Caddy 根证书，在访问设备上信任。**

   你要求的 `tls internal` 可以提供 HTTPS，但访问设备不会自动信任该私有 CA。服务器位于中国大陆，本身不是 TLS 技术上必须自签的原因；这里按你选定的方案配置。

   官方 systemd 安装方式下，Caddy 根证书通常在：

   ```text
   /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt
   ```

   官方也明确要求其他访问设备安装这个根证书。[Caddy 官方说明](https://caddyserver.com/docs/running#local-https-with-systemd)

   在 Ubuntu 确认：

   ```bash
   ls -l /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt
   ```

   然后在你的**个人电脑终端**执行：

   ```bash
   scp root@203.0.113.10:/var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt ./caddy-root.crt
   ```

   如果 SSH 端口不是 22，例如 2222，则使用：

   ```bash
   scp -P 2222 \
     root@203.0.113.10:/var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt \
     ./caddy-root.crt
   ```

   只复制公开的 `root.crt`，不要复制 `root.key` 或 `intermediate.key`。

   根据访问设备安装：

   | 设备 | 操作 |
   |---|---|
   | Windows | 双击证书，选择安装到“受信任的根证书颁发机构” |
   | macOS | 导入“钥匙串访问”，打开证书，将信任设为“始终信任” |
   | iPhone/iPad | 安装证书描述文件后，在“设置 → 通用 → 关于本机 → 证书信任设置”开启完全信任 |
   | Android | 在系统安全设置中安装 CA 证书；具体菜单随系统变化 |

   如果访问电脑也是 Ubuntu，可以在该电脑执行：

   ```bash
   sudo install -m 0644 \
     ./caddy-root.crt \
     /usr/local/share/ca-certificates/caddy-root.crt
   ```

   ```bash
   sudo update-ca-certificates
   ```

   浏览器若使用独立证书库，还需要在浏览器内导入。

   **部分 App、TV 客户端不接受用户安装的 CA。**即使浏览器已经正常，飞牛 App 是否兼容仍取决于其证书策略。

   保留 Caddy 的数据目录，避免重建 CA 后所有设备都要重新信任。

9. **验证隧道和公网 HTTPS。**

   飞牛端 frpc 启动后，在 Ubuntu 查看监听：

   ```bash
   ss -lntp | grep -E ':(7000|15666|25666)\b'
   ```

   应能看到：

   ```text
   0.0.0.0:7000
   127.0.0.1:25666
   ```

   以及 Caddy 的 15666 监听，可能显示为 `*:15666`。

   在 Ubuntu 测试 frp 转发：

   ```bash
   curl -v --max-time 10 http://127.0.0.1:25666/
   ```

   能返回飞牛页面或合理跳转，说明隧道已工作。

   再在**个人电脑**用下载的根证书测试：

   ```bash
   curl --cacert ./caddy-root.crt \
     -v --max-time 15 \
     https://203.0.113.10:15666/
   ```

   然后通过浏览器访问：

   **[https://203.0.113.10:15666](https://203.0.113.10:15666)**

   最后用手机关闭 Wi-Fi、切换移动网络，测试登录、文件上传和下载。

   如果访问时跳到 `:5667`、内网 IP 或出现循环跳转，检查飞牛是否开启了强制 HTTPS。此方案由 Caddy 处理公网 HTTPS，应确保飞牛 HTTP 后端不会强制把请求跳转到另一个不可访问的地址。

10. **后续修改和排障。**

    修改 frps 配置后，先校验：

    ```bash
    /usr/local/bin/frps verify -c /etc/frp/frps.toml
    ```

    成功后重启：

    ```bash
    systemctl restart frps
    ```

    修改 Caddy 后，先校验：

    ```bash
    runuser -u caddy -- caddy validate \
      --config /etc/caddy/Caddyfile \
      --adapter caddyfile
    ```

    成功后重载：

    ```bash
    systemctl reload caddy
    ```

    持续查看 frps 日志：

    ```bash
    journalctl -u frps -f
    ```

    持续查看 Caddy 日志：

    ```bash
    journalctl -u caddy -f
    ```

    两个日志命令分别运行，按 **Ctrl+C** 退出查看。

    | 现象 | 优先检查 |
    |---|---|
    | frpc 连接 7000 超时 | 安全组、UFW、frps 状态、飞牛出站网络 |
    | token/authentication 错误 | 两端 token、`additionalScopes` 是否一致 |
    | `port not allowed` | frpc 的 `remotePort` 是否在 frps 的 `allowPorts` 中 |
    | `port already used` | 25666 是否被其他进程或代理占用 |
    | Caddy 502，且没有 25666 监听 | frpc 是否成功连接并注册代理 |
    | 有 25666 监听，但请求断开 | frpc 是否能访问正确的飞牛 IP 和 HTTP 端口 |
    | Docker 中连接本地服务失败 | bridge 网络下应使用飞牛局域网 IP |
    | 浏览器证书不可信 | 是否安装了实际 Caddy 服务使用的根 CA |
    | TLS 握手报无证书可用 | 检查 Caddy 日志、站点 IP 和顶部 `default_sni` |
    | 跳到内网地址或 5667 | 飞牛强制 HTTPS 或应用外部访问地址设置 |
    | 浏览器能用，App 不能用 | App 地址、HTTPS 选项和私有 CA 信任策略 |