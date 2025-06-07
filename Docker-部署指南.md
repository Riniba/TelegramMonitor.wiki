TelegramMonitor 支持通过 Docker 容器化部署，提供 **linux/amd64** 和 **linux/arm64** 多架构支持。

## 目录

- [快速开始](#快速开始)
- [Docker 安装](#docker-安装)
- [部署方式](#部署方式)
- [配置说明](#配置说明)
- [管理命令](#管理命令)
- [故障排除](#故障排除)

## 快速开始

```bash
docker pull ghcr.io/riniba/telegrammonitor:latest

docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5005:5005 \
  ghcr.io/riniba/telegrammonitor:latest

docker logs telegram-monitor
```

启动成功后访问：`http://localhost:5005`

## Docker 安装

### Windows 用户

1. 下载并安装 [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)
2. 按提示完成安装并重启电脑
3. 启动 Docker Desktop

系统要求：

- Windows 10/11 64位
- 需要启用 WSL 2 或 Hyper-V

### macOS 用户

1. 下载 Docker Desktop for Mac
   - Intel 芯片：选择 Intel 版本
   - Apple Silicon：选择 Apple Chip 版本
2. 拖拽到 Applications 文件夹
3. 启动 Docker Desktop

### Linux 用户

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

#### CentOS/RHEL/Rocky Linux

```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

#### 验证安装

```bash
docker --version
docker run hello-world
```

## 部署方式

### 基础部署

```bash
docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5005:5005 \
  ghcr.io/riniba/telegrammonitor:latest
```

### 数据持久化部署

```bash
mkdir -p ~/telegram-monitor-data

docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5005:5005 \
  -v ~/telegram-monitor-data:/app \
  ghcr.io/riniba/telegrammonitor:latest
```

### Docker Compose 部署

```yaml
version: '3.8'

services:
  telegram-monitor:
    image: ghcr.io/riniba/telegrammonitor:latest
    container_name: telegram-monitor
    restart: unless-stopped
    ports:
      - "5005:5005"
    volumes:
      - ./data:/app
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
```

```bash
docker-compose up -d
```

## 配置说明

### 默认配置

- 监听端口: 5005
- 数据库: SQLite (`telegrammonitor.db`)
- 环境: Production

### 自定义配置

#### 方法1：环境变量

```bash
docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5005:5005 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e DbConnection__ConnectionString="DataSource=/app/data/custom.db" \
  ghcr.io/riniba/telegrammonitor:latest
```

#### 方法2：配置文件挂载

```bash
cat > appsettings.Production.json << EOF
{
  "Urls": "http://*:5005",
  "DbConnection": {
    "DbType": "Sqlite",
    "ConnectionString": "DataSource=/app/data/telegrammonitor.db"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
EOF

docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5005:5005 \
  -v $(pwd)/appsettings.Production.json:/app/appsettings.Production.json \
  -v ~/telegram-monitor-data:/app/data \
  ghcr.io/riniba/telegrammonitor:latest
```

## 管理命令

```bash
docker ps
docker logs telegram-monitor
docker logs -f telegram-monitor
docker exec -it telegram-monitor /bin/sh
docker restart telegram-monitor
docker stop telegram-monitor
docker start telegram-monitor
docker rm telegram-monitor
```

### 更新应用

```bash
docker pull ghcr.io/riniba/telegrammonitor:latest
docker stop telegram-monitor
docker rm telegram-monitor
docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5005:5005 \
  -v ~/telegram-monitor-data:/app \
  ghcr.io/riniba/telegrammonitor:latest
```

## 故障排除

```bash
netstat -tulpn | grep :5005
docker logs telegram-monitor
docker pull ghcr.io/riniba/telegrammonitor:latest
docker stats telegram-monitor
docker system prune
```

## 支持

- GitHub Issues: https://github.com/Riniba/TelegramMonitor/issues
- 项目 Wiki: https://github.com/Riniba/TelegramMonitor/wiki
- Telegram 联系作者: https://t.me/Riniba
- Telegram 用户交流群: https://t.me/RinibaGroup
- Telegram 发布频道: https://t.me/RinibaChannel

## 许可证

本项目基于 MIT 许可证开源。详情请查看 [LICENSE](https://github.com/Riniba/TelegramMonitor/blob/main/LICENSE)。