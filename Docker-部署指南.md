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

> **注意**：如果遇到权限错误 `permission denied while trying to connect to the Docker daemon socket`，请执行以下命令后重新登录：
> 
> ```bash
> # 重新登录以应用用户组变更
> newgrp docker
> # 或者注销后重新登录系统
> ```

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

### Docker Compose 部署（推荐）

创建 `docker-compose.yml` 文件：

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

启动服务：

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

### 基本操作

```bash
# 查看运行中的容器
docker ps

# 查看日志
docker logs telegram-monitor

# 实时查看日志
docker logs -f telegram-monitor

# 进入容器
docker exec -it telegram-monitor /bin/sh

# 重启容器
docker restart telegram-monitor

# 停止容器
docker stop telegram-monitor

# 启动容器
docker start telegram-monitor

# 删除容器
docker rm telegram-monitor
```

### 更新应用

```bash
# 拉取最新镜像
docker pull ghcr.io/riniba/telegrammonitor:latest

# 停止并删除旧容器
docker stop telegram-monitor
docker rm telegram-monitor

# 运行新容器
docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5005:5005 \
  -v ~/telegram-monitor-data:/app \
  ghcr.io/riniba/telegrammonitor:latest
```

### 使用 Docker Compose 更新

```bash
# 拉取最新镜像并重启服务
docker-compose pull
docker-compose up -d
```

## 故障排除

### 常见问题及解决方案

#### 1. 端口占用问题

```bash
# 检查端口占用
netstat -tulpn | grep :5005
# 或使用 ss 命令
ss -tulpn | grep :5005

# 解决方案：更换端口
docker run -d \
  --name telegram-monitor \
  --restart unless-stopped \
  -p 5006:5005 \
  ghcr.io/riniba/telegrammonitor:latest
```

#### 2. 容器启动失败

```bash
# 查看详细日志
docker logs telegram-monitor

# 检查容器状态
docker ps -a

# 检查镜像是否正确
docker images | grep telegrammonitor
```

#### 3. Docker 服务状态问题

```bash
# 检查 Docker 服务状态
sudo systemctl status docker

# 启动 Docker 服务
sudo systemctl start docker

# 设置开机自启
sudo systemctl enable docker

# 检查 Docker socket 权限
ls -la /var/run/docker.sock
```

#### 4. Docker 权限问题

如果遇到 `permission denied while trying to connect to the Docker daemon socket` 错误：

```bash
# 检查当前用户是否在 docker 组中
groups $USER

# 如果没有显示 docker 组，重新添加用户到 docker 组
sudo usermod -aG docker $USER

# 重新应用用户组变更（无需重启）
newgrp docker

# 或者重启 Docker 服务
sudo systemctl restart docker

# 验证修复
docker run hello-world
```

#### 5. 资源不足

```bash
# 检查容器资源使用情况
docker stats telegram-monitor

# 清理 Docker 资源
docker system prune

# 清理未使用的镜像
docker image prune
```

## 支持

- GitHub Issues: https://github.com/Riniba/TelegramMonitor/issues
- 项目 Wiki: https://github.com/Riniba/TelegramMonitor/wiki
- Telegram 联系作者: https://t.me/Riniba
- Telegram 用户交流群: https://t.me/RinibaGroup
- Telegram 发布频道: https://t.me/RinibaChannel

## 许可证

本项目基于 MIT 许可证开源。详情请查看 [LICENSE](https://github.com/Riniba/TelegramMonitor/blob/main/LICENSE)。