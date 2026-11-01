**Ubuntu 运行私有 EasyTier 节点，fnOS 和 iPhone 加入同一个网络；能够直连时走 P2P，直连失败时由 Ubuntu 中转。**

我核对了最新官方资料：**截至 2026-11-01，官方下载页和 GitHub Latest 稳定版均为 v2.6.4**，下面固定使用该版本。[官方下载页](https://www.easytier.cn/guide/download.html)、[官方稳定版](https://github.com/EasyTier/EasyTier/releases/tag/v2.6.4)。

另一个需要提前知道的变化是：**EasyTier 原生 iOS 客户端已经上架 App Store，但官方说明不在中国大陆区提供。**下面同时给出原生客户端和 WireGuard 两种接入方式。[官方 iOS 安装说明](https://github.com/EasyTier/EasyTier-iOS/blob/main/README_CN.md)

按顺序操作即可；每条命令成功后，再执行下一条。

1. **先统一地址、密钥和端口。**

   本文使用下面这组示例。虚拟网段应避开你家、云服务器及其他 VPN 已经使用的网段。

   | 项目 | 本文示例 | 如何处理 |
   |---|---|---|
   | Ubuntu 公网 IPv4 | `203.0.113.10` | 必须替换成你的真实公网 IP |
   | 网络名称 | `myhome-7c9a` | 可以自定义，所有 EasyTier 端一致 |
   | 网络密钥 | `REPLACE_WITH_YOUR_RANDOM_SECRET` | 必须替换，所有 EasyTier 端一致 |
   | EasyTier 虚拟网段 | `10.144.144.0/24` | 不冲突时可直接使用 |
   | Ubuntu 虚拟 IP | `10.144.144.1` | 可直接使用 |
   | fnOS 虚拟 IP | `10.144.144.2` | 可直接使用 |
   | iPhone 原生客户端虚拟 IP | `10.144.144.3` | 可直接使用 |
   | fnOS 家中局域网 IP | `192.168.50.10` | 替换成实际地址 |
   | 家中局域网网段 | `192.168.50.0/24` | 仅配置子网访问时使用 |

   `203.0.113.10` 是文档示例地址，不能实际连接。

   在云服务商控制台的**安全组／轻量服务器防火墙**中添加：

   | 入站端口 | 协议 | 用途 |
   |---|---|---|
   | `11010` | TCP | EasyTier 节点连接 |
   | `11010` | UDP | EasyTier 节点连接 |
   | `22022` | UDP | 仅选择 WireGuard 方案时开放 |
   | 你的 SSH 端口 | TCP | 管理 Ubuntu |

   iPhone 的公网地址会变化，因此 EasyTier 入口通常需要允许来自任意公网地址的连接，认证交给后面的私有模式和密钥。

   **不要向公网开放 `15888` 管理端口，也不需要开放 fnOS 的管理、SMB 等业务端口。**如果云安全组限制出站，先保证服务器能够正常访问互联网。

2. **在 Ubuntu 下载并安装 EasyTier。**

   以下按 Ubuntu 22.04／24.04、具有 `sudo` 权限的账户编写。

   连接服务器：

   ```bash
   ssh ubuntu@203.0.113.10
   ```

   将用户名、IP 和 SSH 端口改成实际值。安装工具：

   ```bash
   sudo apt update
   sudo apt install -y ca-certificates curl unzip openssl ufw nano
   ```

   检查 TUN 设备：

   ```bash
   ls -l /dev/net/tun
   ```

   如果不存在，尝试：

   ```bash
   sudo modprobe tun
   ls -l /dev/net/tun
   ```

   如果仍然没有，需要让云服务商为该实例提供 TUN；常规 Ubuntu 云主机一般可以使用。

   下面的命令会自动选择 x86_64 或 ARM64 下载包，并校验官方 Release 提供的 SHA-256：

   ```bash
   (
     set -eu

     ET_VER="v2.6.4"

     case "$(uname -m)" in
       x86_64)
         ET_ARCH="x86_64"
         ET_SHA="61b659eaedba658fa66fe47d17e1426cdd77e5d02fa15fed447bb4357c09dfd6"
         ;;
       aarch64|arm64)
         ET_ARCH="aarch64"
         ET_SHA="f533ec25a7ea714e09f645615012200278058525795cc3bb690ff011aec1a70f"
         ;;
       *)
         echo "请到官方下载页选择当前 CPU 架构对应的软件包"
         exit 1
         ;;
     esac

     ET_TMP="$(mktemp -d)"
     trap 'rm -rf "$ET_TMP"' EXIT

     curl -fL --retry 3 \
       "https://github.com/EasyTier/EasyTier/releases/download/${ET_VER}/easytier-linux-${ET_ARCH}-${ET_VER}.zip" \
       -o "$ET_TMP/easytier.zip"

     printf '%s  %s\n' "$ET_SHA" "$ET_TMP/easytier.zip" |
       sha256sum -c -

     unzip -q "$ET_TMP/easytier.zip" -d "$ET_TMP/unpack"

     ET_CORE="$(find "$ET_TMP/unpack" -type f -name easytier-core -print -quit)"
     ET_BIN_DIR="$(dirname "$ET_CORE")"

     sudo install -d -m 755 /opt/easytier
     sudo install -m 755 \
       "$ET_BIN_DIR/easytier-core" \
       "$ET_BIN_DIR/easytier-cli" \
       /opt/easytier/
   )
   ```

   验证：

   ```bash
   /opt/easytier/easytier-core --version
   /opt/easytier/easytier-cli --version
   ```

   应显示 `2.6.4`。如果服务器无法访问 GitHub，可以从前面的官方下载页在电脑上下载对应 ZIP，再上传到服务器安装。[官方 CLI 安装说明](https://www.easytier.cn/guide/installation.html)

3. **配置 Ubuntu 私有节点，并设置开机启动。**

   先生成随机密钥：

   ```bash
   openssl rand -hex 32
   ```

   保存输出的整串字符，后面在 fnOS、iPhone 填同一串。

   **只设置网络名和密码，并不等于关闭对其他网络的服务。官方明确说明，个人自用可通过 `private_mode` 限制接入。**本文同时把中转白名单限定为自己的网络名。[官方私有模式说明](https://www.easytier.cn/guide/network/host-public-server.html)

   创建配置目录并编辑文件：

   ```bash
   sudo install -d -m 700 /etc/easytier
   sudo nano /etc/easytier/server.toml
   ```

   写入：

   ```toml
   instance_name = "home"
   hostname = "ubuntu-relay"
   ipv4 = "10.144.144.1/24"
   dhcp = false

   listeners = [
     "tcp://0.0.0.0:11010",
     "udp://0.0.0.0:11010"
   ]

   [network_identity]
   network_name = "myhome-7c9a"
   network_secret = "REPLACE_WITH_YOUR_RANDOM_SECRET"

   [flags]
   private_mode = true
   relay_network_whitelist = "myhome-7c9a"
   ```

   修改密钥；如果修改网络名称，也要同步修改最后一行白名单中的名称。

   在 nano 中按 `Ctrl+O`、回车保存，再按 `Ctrl+X` 退出。然后执行：

   ```bash
   sudo chmod 600 /etc/easytier/server.toml

   sudo /opt/easytier/easytier-core \
     --check-config \
     -c /etc/easytier/server.toml
   ```

   检查通过后，创建 systemd 服务：

   ```bash
   sudo nano /etc/systemd/system/easytier-self.service
   ```

   写入：

   ```ini
   [Unit]
   Description=Private EasyTier Node
   Wants=network-online.target
   After=network-online.target

   [Service]
   Type=simple
   User=root
   WorkingDirectory=/opt/easytier
   ExecStart=/opt/easytier/easytier-core -c /etc/easytier/server.toml --rpc-portal 127.0.0.1:15888 --console-log-level info
   Restart=always
   RestartSec=3
   LimitNOFILE=1048576

   [Install]
   WantedBy=multi-user.target
   ```

   启动并设置自启：

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now easytier-self
   sudo systemctl status easytier-self --no-pager
   ```

   应看到 `active (running)`。

   配置 Ubuntu 本机防火墙。下面假设 SSH 使用 `22`，如果改过，先替换：

   ```bash
   sudo ufw allow 22/tcp
   sudo ufw allow 11010/tcp
   sudo ufw allow 11010/udp
   sudo ufw status verbose
   ```

   如果这是专用于 EasyTier 的新服务器，确认 SSH 端口已放行后，可以启用 UFW：

   ```bash
   sudo ufw enable
   ```

   已有其他业务的服务器，应同时保留那些业务需要的规则。[Ubuntu 防火墙说明](https://wiki.ubuntu.com/UFW)

   检查监听端口：

   ```bash
   sudo ss -lntup
   ```

   应能找到 TCP、UDP `11010`，以及仅监听在 `127.0.0.1` 的 TCP `15888`。

   此时云节点已经部署完成。它也拥有一个虚拟 IP，便于后面检查网络、提供 WireGuard 接入。

4. **在 fnOS 安装 Docker，并运行 EasyTier。**

   在 fnOS 应用中心安装并启动 **Docker**。

   在“设置 → SSH”开启 SSH，使用具有 SSH 权限的管理员账户连接；首位管理员默认具有 SSH 权限。[飞牛官方账户权限说明](https://help.fnnas.com/articles/v1/contact/user-role)

   ```bash
   ssh 你的管理员用户名@192.168.50.10
   ```

   进入 root shell：

   ```bash
   sudo -i
   ```

   检查 Docker、Compose 和 TUN：

   ```bash
   docker version
   docker compose version
   ls -l /dev/net/tun
   ```

   如果缺少 TUN，先尝试 `modprobe tun`。如果没有 `docker compose`，先在 fnOS 应用中心更新 Docker 应用。

   在 fnOS 的文件管理中准备一个持久保存配置的文件夹，并查看它的实际路径。下面假设是：

   ```text
   /vol1/1000/docker/easytier
   ```

   **这里的卷号、用户编号只是示例，按实际路径替换。**

   ```bash
   ET_NAS_DIR="/vol1/1000/docker/easytier"

   mkdir -p "$ET_NAS_DIR/conf"
   cd "$ET_NAS_DIR"
   umask 077
   ```

   创建配置。**粘贴前替换公网 IP 和密钥，并保持网络名称与 Ubuntu 一致：**

   ```bash
   cat > conf/easytier.toml <<'EOF'
   instance_name = "home"
   hostname = "fnos"
   ipv4 = "10.144.144.2/24"
   dhcp = false

   listeners = [
     "tcp://0.0.0.0:11010",
     "udp://0.0.0.0:11010"
   ]

   [network_identity]
   network_name = "myhome-7c9a"
   network_secret = "REPLACE_WITH_YOUR_RANDOM_SECRET"

   [[peer]]
   uri = "tcp://203.0.113.10:11010"

   [[peer]]
   uri = "udp://203.0.113.10:11010"

   [flags]
   private_mode = true
   relay_network_whitelist = "myhome-7c9a"
   EOF
   ```

   创建 Compose 文件：

   ```bash
   cat > compose.yaml <<'EOF'
   services:
     easytier:
       image: ghcr.io/easytier/easytier:v2.6.4
       container_name: easytier-fnos
       hostname: fnos
       restart: unless-stopped
       network_mode: host
       cap_add:
         - NET_ADMIN
         - NET_RAW
       devices:
         - /dev/net/tun:/dev/net/tun
       environment:
         TZ: Asia/Shanghai
       volumes:
         - /etc/machine-id:/etc/machine-id:ro
         - ./conf:/config:ro
       command:
         - --config-file
         - /config/easytier.toml
         - --rpc-portal
         - 127.0.0.1:15888
         - --console-log-level
         - info
       logging:
         driver: json-file
         options:
           max-size: "10m"
           max-file: "3"
   EOF
   ```

   这是按官方 Docker 配置方式整理的部署文件，使用已核实存在的官方 `v2.6.4` 镜像。[官方 Docker 配置](https://www.easytier.cn/guide/installation.html)、[官方镜像版本](https://github.com/EasyTier/EasyTier/pkgs/container/easytier/859150933?tag=v2.6.4)

   下载镜像、检查配置并启动：

   ```bash
   docker compose pull

   docker compose run --rm --no-deps easytier \
     --check-config -c /config/easytier.toml

   docker compose up -d
   docker compose ps
   docker compose logs --tail 100 easytier
   ```

   如果 GHCR 下载失败，可把 `image` 改为官方文档使用的 Docker Hub 仓库对应版本：

   ```yaml
   image: easytier/easytier:v2.6.4
   ```

   然后重新 `docker compose pull`。

   检查节点：

   ```bash
   docker exec easytier-fnos easytier-core --version
   docker exec easytier-fnos easytier-cli peer
   docker exec easytier-fnos easytier-cli route
   ```

   正常情况下应能看到 `ubuntu-relay`，虚拟 IP 为 `10.144.144.1`。

   这里使用 host 网络，EasyTier 虚拟网卡会建立在 fnOS 主机网络中，后面可以直接通过 `10.144.144.2` 访问 fnOS。**不需要在家庭路由器上转发 fnOS 的管理端口。**

5. **在 iPhone 安装并配置原生 EasyTier 客户端。**

   使用官方项目提供的 [EasyTier App Store 链接](https://apps.apple.com/app/easytier/id6788989728)安装。

   如果你的商店地区无法获取，直接使用第 8 步的 WireGuard 方案。

   打开 App，新建一个手动配置的网络，填写：

   | 设置项 | 填写内容 |
   |---|---|
   | 网络名称 | `myhome-7c9a`，与 Ubuntu 一致 |
   | 网络密钥 | 前面生成的同一串随机密钥 |
   | 主机名 | `iphone` |
   | DHCP／自动分配 IPv4 | 关闭 |
   | 虚拟 IPv4 地址 | `10.144.144.3` |
   | 前缀长度／掩码 | `24` |
   | 初始节点 1 | `tcp://你的Ubuntu公网IP:11010` |
   | 初始节点 2 | `udp://你的Ubuntu公网IP:11010` |

   如果地址只有一个输入框，就填写：

   ```text
   10.144.144.3/24
   ```

   删除配置中可能预填的公共初始节点，只保留你自己的 Ubuntu。

   高级选项先保持默认，保留加密和自动路由，允许使用中转。保存并启动网络，iOS 弹出添加 VPN 配置时选择“允许”。上述字段已按官方客户端当前配置界面核对。[官方 iOS 配置界面源码](https://github.com/EasyTier/EasyTier-iOS/blob/main/EasyTier/Views/NetworkEditView.swift)

   首次测试时，先关闭其他 App 建立的 VPN 隧道，并把 iPhone 切换到移动数据，避免实际上仍通过家中 Wi-Fi 访问。

6. **配置 fnOS 防火墙，并验证远程访问。**

   如果 fnOS 开启了防火墙，为 EasyTier 中的可信来源添加允许规则，放在相关拒绝规则之前：

   | 来源 | 允许的服务 |
   |---|---|
   | `10.144.144.1/32` | 云服务器需要测试的服务 |
   | `10.144.144.3/32` | iPhone 需要访问的 fnOS 服务 |
   | `10.14.14.0/24` | 仅使用第 8 步 WireGuard 时按需添加 |

   例如，按实际使用允许：

   - TCP `5666`：fnOS HTTP 管理页面。
   - TCP `5667`：fnOS HTTPS 管理页面。
   - TCP `445`：SMB 文件共享。
   - 其他应用的实际端口。

   端口如果已经修改，就使用修改后的值。飞牛当前默认管理端口为 HTTP `5666`、HTTPS `5667`。[飞牛帮助中心端口说明](https://help.fnnas.com/articles/fnos?search=%E7%AB%AF%E5%8F%A3)

   在 Ubuntu 上检查：

   ```bash
   sudo /opt/easytier/easytier-cli peer
   sudo /opt/easytier/easytier-cli route

   ping -c 4 10.144.144.2
   curl -I --connect-timeout 5 http://10.144.144.2:5666/
   ```

   收到 HTTP 响应，即使是跳转或登录相关响应，也说明该端口已经可以访问。单独 ping 不通时，还应检查 ICMP 是否被防火墙阻止。

   在 iPhone Safari 中打开：

   ```text
   http://10.144.144.2:5666
   ```

   也可以在飞牛 App 中手动添加服务器，填写 `10.144.144.2` 和实际端口。

   如果要访问 SMB，先在 fnOS 开启 SMB 并授权共享文件夹，然后在 iPhone：

   ```text
   文件 → 右上角菜单 → 连接服务器
   ```

   输入：

   ```text
   smb://10.144.144.2
   ```

   使用有共享权限的 fnOS 账户登录。

   **原生客户端能够 P2P 时，数据可以直接在 iPhone 与 fnOS 之间传输；P2P 失败时由 Ubuntu 中转。**看到直连状态是正常行为。[官方组网原理](https://www.easytier.cn/guide/network/quick-networking.html)

7. **如果还要访问家中其他设备，再配置子网代理。**

   仅访问 fnOS 自身时，可以停在上一步。

   如果要访问家中的路由器、打印机或其他主机，在 fnOS 的 `conf/easytier.toml` **末尾**增加：

   ```toml
   [[proxy_network]]
   cidr = "192.168.50.0/24"
   ```

   替换成你家的真实网段。

   如果某些应用只监听 fnOS 的局域网地址，且只想开放 fnOS 这一台，也可以把上面的 CIDR 改成：

   ```toml
   [[proxy_network]]
   cidr = "192.168.50.10/32"
   ```

   修改后，在 Compose 文件所在目录执行：

   ```bash
   docker compose restart easytier
   docker exec easytier-fnos easytier-cli route
   ```

   Ubuntu 上也可以检查：

   ```bash
   sudo /opt/easytier/easytier-cli route
   ```

   应看到对应的 `proxy_cidrs`。

   原生 EasyTier 客户端会接收子网路由。iPhone 重新连接后，就可以尝试访问实际局域网地址，例如：

   ```text
   http://192.168.50.1
   ```

   默认子网代理具有内置 NAT，通常无需在家庭路由器上添加回程路由。若代理 TCP 流量被 fnOS 防火墙影响，可以先配置虚拟网卡放行规则；也可以在**已有的 `[flags]` 段内**增加：

   ```toml
   use_smoltcp = true
   ```

   用户态 TCP 协议栈能减少这类防火墙配置需求，但性能可能有所下降。[官方子网代理说明](https://www.easytier.cn/guide/network/point-to-networking.html)

   注意：iPhone 当前 Wi-Fi 的网段若与家中被代理网段相同，可能发生路由冲突。先用移动数据验证；长期遇到冲突时可调整家中网段，或使用官方文档中的网段映射。

8. **无法安装原生 iOS 客户端时，使用 WireGuard 接入。**

   这是 EasyTier 官方支持的方式，拓扑为：

   ```text
   iPhone WireGuard
          │
          │ UDP 22022
          ▼
   Ubuntu EasyTier VPN Portal
          │
          │ EasyTier
          ▼
        fnOS
   ```

   **这种方式中，iPhone 访问 EasyTier 网络的流量始终经过 Ubuntu。**它不会获得原生 EasyTier 客户端与 fnOS 直接建立 P2P 的能力。[官方 WireGuard 接入说明](https://www.easytier.cn/guide/network/use-easytier-with-wireguard-client.html)

   在 Ubuntu 编辑配置：

   ```bash
   sudo nano /etc/easytier/server.toml
   ```

   在文件末尾追加：

   ```toml
   [vpn_portal_config]
   client_cidr = "10.14.14.0/24"
   wireguard_listen = "0.0.0.0:22022"
   ```

   `10.14.14.0/24` 也必须避开已有网段。检查并重启：

   ```bash
   sudo /opt/easytier/easytier-core \
     --check-config \
     -c /etc/easytier/server.toml

   sudo systemctl restart easytier-self
   sudo ufw allow 22022/udp
   ```

   同时在云安全组中开放 **UDP `22022`**。这里使用 EasyTier 自带的 VPN Portal，无需另行部署 WireGuard 服务端。

   等 fnOS 已连接、子网路由已经同步后，导出客户端配置：

   ```bash
   sudo /opt/easytier/easytier-cli \
     --rpc-portal 127.0.0.1:15888 \
     vpn-portal
   ```

   从输出中复制 `[Interface]` 开始的 WireGuard 配置，**不要复制输出的标题、分隔标记和 `connected_clients`**。

   创建文件：

   ```bash
   sudo nano /root/iphone.conf
   ```

   配置应整理成类似下面这样：

   ```ini
   [Interface]
   PrivateKey = 保留EasyTier导出的PrivateKey
   Address = 10.14.14.1/32

   [Peer]
   PublicKey = 保留EasyTier导出的PublicKey
   AllowedIPs = 10.144.144.0/24
   Endpoint = 203.0.113.10:22022
   PersistentKeepalive = 25
   ```

   要点如下：

   - `PrivateKey`、`PublicKey` 使用刚刚导出的实际值。
   - `Address` 改为客户端地址 `10.14.14.1/32`。
   - `Endpoint` 改为 Ubuntu 真实公网 IP 或域名，以及端口 `22022`。
   - 如果配置了家中子网代理，并希望访问它，将 `AllowedIPs` 改为：

     ```ini
     AllowedIPs = 10.144.144.0/24, 192.168.50.0/24
     ```

   这里仅把指定网段送入隧道；访问 NAS 无需添加 `0.0.0.0/0`。上述配置格式也已与 v2.6.4 的实际导出实现交叉核对。[v2.6.4 官方 Portal 实现](https://github.com/EasyTier/EasyTier/blob/v2.6.4/easytier/src/vpn_portal/wireguard.rs)

   保存后保护文件，并生成终端二维码：

   ```bash
   sudo chmod 600 /root/iphone.conf
   sudo apt install -y qrencode
   sudo qrencode -t ANSIUTF8 -r /root/iphone.conf
   ```

   二维码包含私钥，只用于你自己的设备导入。

   在 iPhone 安装官方 WireGuard；可从 [WireGuard 官方下载页](https://www.wireguard.com/install/)进入 App Store。打开后选择添加隧道、扫描二维码，保存并允许添加 VPN 配置。

   如果终端二维码显示不完整，也可以通过 SFTP 把 `iphone.conf` 传到自己的设备，再在 WireGuard 中从文件导入。

   启用隧道、切换移动数据，然后访问：

   ```text
   http://10.144.144.2:5666
   ```

   此时 iPhone 使用的是 `10.14.14.1`，不需要再配置原生方案中的 `10.144.144.3`。如果使用子网代理，后续新增的网段还需要手动补入 WireGuard 的 `AllowedIPs`。

9. **遇到问题时，按下面顺序排查。**

   | 现象 | 优先检查 |
   |---|---|
   | Ubuntu 服务启动失败 | `journalctl` 日志、TOML 检查、TUN、端口是否被占用 |
   | fnOS 看不到 Ubuntu | 公网 IP、云安全组、本机 UFW、`11010` 的 TCP/UDP、网络名和密钥 |
   | `easytier-cli` 连接被拒绝 | 核心是否运行，RPC 是否为 `127.0.0.1:15888`，是否存在多个实例 |
   | iOS VPN 已连接，fnOS 页面打不开 | fnOS 防火墙、实际业务端口、应用监听地址 |
   | `10.144.144.2` 能访问，家中其他 IP 不行 | `proxy_network`、路由是否同步、目标设备是否允许访问 |
   | 移动数据能用，某个 Wi-Fi 下不能用 | 当前 Wi-Fi 与虚拟网段／家中网段是否重叠 |
   | WireGuard 已开启但无法访问 | UDP `22022`、Endpoint、密钥、AllowedIPs；开启开关本身不代表握手成功 |
   | 经常使用云中转 | 查看客户端所在网络的 NAT、UDP 和防火墙条件；中转本身是预期的兜底方式 |

   Ubuntu 查看日志：

   ```bash
   sudo journalctl -u easytier-self -n 100 --no-pager
   ```

   实时查看：

   ```bash
   sudo journalctl -u easytier-self -f
   ```

   fnOS 查看日志和状态：

   ```bash
   docker logs --tail 100 easytier-fnos
   docker exec easytier-fnos easytier-cli peer
   docker exec easytier-fnos easytier-cli route
   ```

   如果虚拟 IP 可以连通，但某个 fnOS 应用打不开，可以在 fnOS 本机检查其监听地址：

   ```bash
   ss -lntup
   ```

   如果应用只监听 `192.168.50.10`，可以调整应用监听地址，或使用第 7 步的 `/32` 子网代理访问原局域网 IP。

10. **最后验证重启恢复，并保存配置。**

   确认能够远程访问后，分别重启 Ubuntu 和 fnOS，检查 EasyTier 是否自动恢复。重启 NAS 会影响其正在运行的其他任务，选空闲时间进行。

   Ubuntu 常用管理命令：

   ```bash
   sudo systemctl status easytier-self --no-pager
   sudo systemctl restart easytier-self
   sudo systemctl stop easytier-self
   ```

   fnOS 在 Compose 文件目录中管理：

   ```bash
   docker compose ps
   docker compose restart easytier
   docker compose stop easytier
   ```

   保存 Ubuntu 的 `/etc/easytier/server.toml`、systemd 服务文件，以及 fnOS 的整个 EasyTier 配置目录。升级时先备份配置，按新稳定版替换二进制或镜像版本，检查配置后再重启。

   密钥如果泄露，需要在所有原生 EasyTier 节点同步更换；使用本指南的 v2.6.4 WireGuard Portal 时，还应重新导出并导入 WireGuard 配置。中转产生的传输会消耗云服务器流量，实际速度也会受到家庭上行带宽和云服务器带宽的限制。