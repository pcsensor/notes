# 宿主机开启代理（wsl采用mirror模式），但wsl的Ubuntu apt无法使用代理解决办法

## 🛠️ 解决步骤

需要明确地给 `apt` 配置代理，并确保 `sudo` 时环境变量不丢失。

**1. 为 apt 单独配置代理**
在 WSL 终端中，创建一个专门的代理配置文件。将 `代理端口` 替换为 Windows 上代理软件的实际端口（常见如 7890、10809 等）。

```bash
sudo nano /etc/apt/apt.conf.d/proxy.conf
```

在打开的编辑器中，粘贴以下内容（注意替换端口号）：

```text
Acquire::http::Proxy "http://127.0.0.1:你的代理端口/";
Acquire::https::Proxy "http://127.0.0.1:你的代理端口/";
```

保存并退出（在 nano 中按 `Ctrl+X`，然后 `Y`，再回车）。

**2. 解决 `sudo` 导致的代理失效问题**
即使配置了文件，`sudo apt update` 有时也会因为 `sudo` 默认会清理环境变量而无法读取代理设置。为了保险起见，可以临时用 `-E` 参数来保留环境变量：

```bash
sudo -E apt update
```

或者，如果你希望一劳永逸，可以编辑 sudoers 文件（`sudo visudo`），添加一行配置来保留代理变量：`Defaults env_keep += "http_proxy https_proxy"`。
