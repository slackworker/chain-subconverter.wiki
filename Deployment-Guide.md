# 部署指南 (Deployment Guide)

本指南将引导您完成 `chain-subconverter` 服务的 Docker 部署过程。

## 📝 前提条件

在开始之前，请确保您满足以下条件：

* **已安装 Docker 的设备**：您需要在您的 amd64 / arm64 服务器、NAS、软路由（如 OpenWrt）或任何可以运行 Docker 的设备上安装 Docker。
* **网络可访问性**：运行 Docker 的设备需要能够被您使用订阅链接的Mihomo内核客户端（例如 OpenClash/Mihomo-Party/Clash-Verge）通过网络访问。同时，Docker设备也需要能够访问您计划使用的原始订阅链接。

## 🐳 Docker 部署命令

推荐使用以下 Docker 命令部署 `chain-subconverter` 服务：

```bash
docker run -d \
  --name chain-subconverter \
  -p 11200:11200 \
  --restart unless-stopped \
  ghcr.io/slackworker/chain-subconverter:latest
```
* **重要提示**：某些终端可能不支持使用 `\` (反斜杠) 作为多行命令的连接符！如果遇到问题，请将命令中的 `\` 删除，并将所有内容合并为一行再执行：

```bash
docker run -d --name chain-subconverter -p 11200:11200 --restart unless-stopped ghcr.io/slackworker/chain-subconverter:latest
```

### 命令参数详解

* `docker run -d`:
    * `-d` 参数表示以 "detached" 模式（后台模式）运行容器。容器启动后会返回容器ID，并且不会占用当前终端。
* `--name chain-subconverter`:
    * 为您的容器指定一个易于识别的名称，例如 `chain-subconverter`。这样便于后续管理容器（如查看日志、停止、重启等）。
* `-p 11200:11200`:
    * 此参数用于进行端口映射，格式为 `-p <宿主机端口>:<容器端口>`。
    * `chain-subconverter` 服务在容器内部默认监听 `11200` 端口。
    * 上述示例将宿主机的 `11200` 端口映射到容器的 `11200` 端口。
    * 自定义端口：如果您希望通过宿主机的其他端口（例如 `8080`）访问服务，可以将此部分修改为 `-p 8080:11200`。请确保您选择的宿主机端口未被其他应用程序占用。
* `--restart unless-stopped`:
    * 设置容器的重启策略。`unless-stopped` 表示除非容器被用户明确停止，否则在 Docker 服务启动时或容器因故障退出时，Docker 会自动尝试重新启动该容器。这有助于保证服务的持续可用性。
* `ghcr.io/slackworker/chain-subconverter:latest`:
    * 这是要运行的 Docker 镜像的完整名称。
    * `ghcr.io/slackworker/chain-subconverter` 指向 GitHub Container Registry 上的官方镜像仓库。
    * `:latest` 表示拉取最新发布的稳定版本镜像。您也可以将其替换为特定的版本号，例如 `:v2.3.0`，以部署特定版本的服务。

### (可选) 环境变量配置

您可以通过在 `docker run` 命令中使用 `-e` 或 `--env` 参数来传递环境变量，以自定义服务行为。

* **`PORT`**:
    * **作用**: 指定服务在容器内部监听的端口。
    * **默认值**: `11200`
    * **示例**: 如果您想让容器内服务监听端口 `8080` (同时需要修改 `-p` 参数，例如 `-p <宿主机任意端口>:8080`)，可以添加 `-e PORT=8080`。

* **`LOG_LEVEL`**:
    * **作用**: 设置应用程序的日志记录级别。
    * **默认值**: `INFO`
    * **可选值**: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` (不区分大小写)
    * **示例**: 要启用更详细的调试日志，可以添加 `-e LOG_LEVEL=DEBUG`。

* **`REQUESTS_SSL_VERIFY`**:
    * **作用**: 配置服务在请求外部订阅链接 (即您在前端输入的“原始订阅链接”) 时如何验证 SSL 证书。
    * **默认值**: `true` (启用 SSL 验证)
    * **可选值**:
        * `true`: 启用标准的 SSL 证书验证。
        * `false`: 完全禁用 SSL 证书验证。 **警告：这可能存在安全风险，仅在您完全了解后果并信任目标源时使用。**
        * `<path_to_ca_bundle_file>`: 指定一个容器内 CA 证书包文件的路径，用于自定义证书验证。
    * **示例**:
        * 禁用 SSL 验证: `-e REQUESTS_SSL_VERIFY=false`
        * 使用自定义 CA 包 (假设您已通过卷挂载等方式将 `myca.pem` 放入容器的 `/certs/` 目录): `-e REQUESTS_SSL_VERIFY=/certs/myca.pem`

* **`SHOW_SERVICE_ADDRESS_CONFIG`**:
    * **作用**: 控制是否在前端界面显示“服务根地址”配置区块。
    * **默认值**: `false` (不显示该区块，服务根地址将基于当前访问的 origin 或回退到 `http://localhost:11200` 自动填充)
    * **可选值**:
        * `true` 或 `1`: 在前端显示“服务根地址”配置区块，允许用户手动修改。
        * `false` (或其他任何非 `true`/`1` 的值): 隐藏该区块。
    * **示例**: 如果您需要在复杂反向代理环境下，让用户能够手动指定后端服务的实际访问地址，可以添加 `-e SHOW_SERVICE_ADDRESS_CONFIG=true`。

**包含所有可选环境变量的 `docker run` 命令示例：**

```bash
docker run -d \
  --name chain-subconverter \
  -p 11200:8080 \
  -e PORT=8080 \
  -e LOG_LEVEL=DEBUG \
  -e REQUESTS_SSL_VERIFY=false \
  -e SHOW_SERVICE_ADDRESS_CONFIG=true \
  --restart unless-stopped \
  ghcr.io/slackworker/chain-subconverter:latest
```

## 🚀 部署步骤与验证

1.  **复制并执行命令**：
    * 将配置好的 `docker run` 命令完整复制到您的设备终端或 SSH 控制台中。
    * 按下回车键执行。Docker 将开始从 `ghcr.io` 拉取镜像（如果本地尚无该镜像或该版本），然后创建并启动容器。
    
2.  **检查容器状态**：
    * 执行以下命令查看正在运行的容器：
        ```bash
        docker ps
        ```
    * 如果您在列表中看到名为 `chain-subconverter` (或您自定义的名称) 的容器，并且其 `STATUS` 列显示为 `Up` (通常会附带运行时间，例如 `Up 2 minutes`)，则表示服务已成功启动。
3.  **查看初始日志 (可选)**：
    * 如果需要查看容器的启动日志或后续运行日志，可以使用以下命令：
        ```bash
        docker logs chain-subconverter
        ```
        (如果您使用了自定义的容器名称，请替换 `chain-subconverter`)

## 🌐 访问前端界面

服务成功部署并运行后，您可以通过浏览器访问其内置的前端配置界面。

* **访问地址**：`http://<运行Docker设备的IP地址或域名>:<您映射的宿主机端口>/`
    * 例如，如果运行 Docker 的设备在您局域网内的 IP 地址是 `192.168.1.100`，并且您将容器端口映射到了宿主机的 `11200` 端口，则访问地址为 `http://192.168.1.100:11200/`。

## 🔄 (可选) 更新服务版本

当 `chain-subconverter` 发布新版本后，您可以按照以下步骤更新：

1.  **拉取最新镜像**：
    ```bash
    docker pull ghcr.io/slackworker/chain-subconverter:latest
    ```
    (或者指定特定版本号： `docker pull ghcr.io/slackworker/chain-subconverter:vX.Y.Z`)
2.  **停止并删除旧容器**：
    ```bash
    docker stop chain-subconverter
    docker rm chain-subconverter
    ```
    (请使用您实际的容器名称)
3.  **使用新的镜像重新部署**：
    * 使用与初次部署时**相同参数**（特别是端口映射 `-p` 和任何您自定义的环境变量）的 `docker run` 命令来启动新版本的容器。例如：
        ```bash
        docker run -d \
          --name chain-subconverter \
          -p 11200:11200 \
          --restart unless-stopped \
          ghcr.io/slackworker/chain-subconverter:latest
        ```

## 🔒 公网部署安全提示

如果您计划将 `chain-subconverter` 部署在公网可访问的服务器上，强烈建议您采取额外的安全措施：

* **使用反向代理**：例如 Nginx, Caddy, Traefik 等，将服务暴露在标准端口 (如 80, 443) 之后。
* **启用 HTTPS**：通过反向代理配置 SSL/TLS 证书 (例如使用 Let's Encrypt)，确保数据传输加密。
* **身份验证**：在反向代理层面添加基础身份验证 (Basic Auth) 或其他更强的认证机制，限制未授权访问。
* **防火墙规则**：仅开放必要的端口。

本项目当前设计主要面向本地或受信任网络环境部署。 公网部署时请务必自行加强安全防护。