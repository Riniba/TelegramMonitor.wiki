

本程序支持在 Ubuntu / Debian 等 Linux 系统中运行，推荐使用 1Panel 或 宝塔面板部署，操作简单，易于维护。

> ⚠️ 注意：服务器**必须可以直连 Telegram**，否则程序将无法运行。

---

##  第一步：下载程序

请前往 [Releases 页面](https://github.com/Riniba/TelegramMonitor/releases/latest)，根据服务器架构下载对应压缩包：

- ✅ Linux x64：`TelegramMonitor-linux-64.zip`
- 📱 Linux arm64：`TelegramMonitor-linux-arm64.zip`

---

##  第二步：使用 1Panel 部署（推荐）

###  安装 1Panel

参考官方文档：[1Panel 安装教程](https://1panel.cn/docs/installation/online_installation/)

---

###  部署流程：

####  安装OpenResty并创建网站

1. 登录 1Panel 后台 → 左侧「应用商店」

2. 找到OpenResty点击安装

3. 安装完成后依次点击

   1Panel 后台 → 左侧「网站」 → 创建 →  静态网站

```
主域名：填写你自己的域名（请提前做好解析） 如：riniba.net如没有域名那就填写ip:自定义端口
	
其他域名：自行补充
代号：自行补充
备注自行补充：自行补充

如果填写的是ip:自定义端口 那请自行在1panel防火墙和云服务器防火墙放通相应端口
```

#### 上传和解压程序包

1. 登录 1Panel 后台 → 左侧「网站」点击刚刚创建的网站的目录那一栏那个文件夹的图标进入网站目录

   如`/opt/1panel/apps/openresty/openresty/www/sites/riniba.net/index`

2. 上传 zip 包到 `/opt/1panel/apps/openresty/openresty/www/sites/riniba.net/index`

3. 解压后文件结构如下：

```
/opt/1panel/apps/openresty/openresty/www/sites/riniba.net/index
├── TelegramMonitor
├── appsettings.json	
```

#### 配置 `appsettings.json`

使用 1Panel 编辑器打开：

```
/opt/1panel/apps/openresty/openresty/www/sites/riniba.net/index/appsettings.json
```

```json
{
  "DbConnection": {
  "DbType": "Sqlite",
  "ConnectionString": "DataSource=telegrammonitor.db"
},
  "Urls": "http://*:5005"
}
```

`DbType` 是 **数据库类型**，默认是 `Sqlite`，如无特殊需求无需更改，可选值： `MySql、SqlServer、Sqlite、Oracle、PostgreSQL、Dm、Kdbndp、Oscar、MySqlConnector、Access、OpenGauss、QuestDB、HG、ClickHouse、GBase、Odbc、Custom`

`ConnectionString` 是数据库连接字符串，根据数据库类型填写

> 数据库存放的是监控的关键词数据，如无特殊需求，使用默认配置即可。

默认端口是 `5005`，如需修改端口，可在 `appsettings.json` 中修改 `"Urls"`：

```
"Urls": "http://*:5005"
```



> ⚠️ **重要说明**
>
> ```
> 默认管理后台如下：
> 关键词管理界面：http://localhost:5005/keywords.html
> Telegram 管理界面：http://localhost:5005/telegram.html
> ```
>
> 
>
> ```
> 如果端口号修改为 5008，则后台为：
> 关键词管理界面：http://localhost:5008/keywords.html
> Telegram 管理界面：http://localhost:5008/telegram.html
> ```
>
> 
>
> 程序如果多开，必须为每个实例分配不同端口号。

#### 设置文件权限

1. 回到文件管理器，进入目录如`/opt/1panel/apps/openresty/openresty/www/sites/riniba.net/index`选中所有文件
2. 点击「编辑权限」，设置如下：

| 项目     | 值   |
| -------- | ---- |
| 权限     | 0777 |
| 所属用户 | root |
| 用户组   | root |

#### 配置网站

1. 登录 1Panel 后台 → 左侧「网站」点击刚刚创建的网站后面那个配置

2. **运行用户/组**这边配置**用户：1000 用户组：1000**  然后点击保存

3. 点击左侧 **反向代理** →**创建** 

   ```
   名称：随便填
   匹配规则：^~
   前端请求路径：前端请求路径
   开启缓存：否
   回源 SNI：否
   后端代理地址：http://127.0.0.1:5005
   后端域名：$host
   
   这个5005需要和你设置的端口号保持一致
   ```

   然后点击确定

#### 使用进程守护启动程序

1. 打开「工具箱 → 进程守护」
2. 安装并启用 Supervisor（如未安装）请自行参考1panel教程安装-->[Supervisor教程](https://1panel.cn/docs/user_manual/toolbox/supervisor/?h=supervisor)
3. 创建守护进程：填写以下配置：

| 项目     | 内容                                                         |
| -------- | ------------------------------------------------------------ |
| 名称     | `TelegramStickerPorter`                                      |
| 启动用户 | `root`                                                       |
| 启动命令 | `/opt/1panel/apps/openresty/openresty/www/sites/riniba.net/index/TelegramStickerPorter` |
| 启动目录 | `/opt/1panel/apps/openresty/openresty/www/sites/riniba.net/index` |
| 进程数量 | `1`                                                          |

4. 启动

#### 登陆账号

1. 打开浏览器，进入 Telegram 管理界面：

   ```
   你的https://你绑定的域名/telegram.html
   如：https://riniba.net/telegram.html
   ```

2. 选择代理模式，填写代理后点击 **设置代理** 按钮。

   | 代理模式 | 说明                                          |
   | -------- | --------------------------------------------- |
   | 跟随系统 | 使用服务器自己的网络连接或者代理              |
   | SOCKS    | 格式：host:port 或host:port:username:password |
   | MTProxy  | `telegram格式代理 格式：http:/t.me/proxy..`   |

3. 点击左上角的 **登录** 按钮，然后根据提示填写你需要登录的 Telegram 账号的手机号 / 登录验证码 / 二级密码等，直到登录成功。

   > ⚠️ **重要说明**
   >
   > - 此账号作为监控号，可能会因 Telegram 政策变动或违规操作而被封禁，请**不要使用主号**
   > - 如果登录失败或遇到问题，请**重启程序并重复上述操作**

4. 登录成功后，点击 **加载对话**，然后在下拉框中选择 **你想要发布消息的群组或频道**。

   > 📌 所有监控到的关键词消息将会发布到你选择的群组或频道。

5. 最后点击 **开始监控** 按钮，如提示成功，即表示运行成功。

##  第三步：使用宝塔面板部署

### 安装宝塔

参考官网：[宝塔安装教程](https://www.bt.cn/new/download.html)

---

###  部署流程：

#### 安装nginx并创建网站

1. 登录 宝塔后台 → 左侧「应用商店」

2. 找到**nginx**点击安装

3. 安装完成后依次点击

   宝塔后台 → 左侧「网站」 → 创建 →  静态网站

```
主域名：填写你自己的域名（请提前做好解析） 如：riniba.net如没有域名那就填写ip:自定义端口
	

如果填写的是ip:自定义端口 那请自行在宝塔防火墙和云服务器防火墙放通相应端口
```

#### 上传和解压程序包

1. 登录 宝塔 后台 → 左侧「网站」点击刚刚创建的网站的目录那一栏那个文件夹的图标进入网站目录

   如`/www/wwwroot/riniba.net`

2. 上传 zip 包到 `/www/wwwroot/riniba.net`

3. 解压后文件结构如下：

```
/www/wwwroot/riniba.net
├── TelegramMonitor
├── appsettings.json	
```

#### 配置 `appsettings.json`

使用 1Panel 编辑器打开：

```
/www/wwwroot/riniba.net/appsettings.json
```

```json
{
  "DbConnection": {
  "DbType": "Sqlite",
  "ConnectionString": "DataSource=telegrammonitor.db"
},
  "Urls": "http://*:5005"
}
```

`DbType` 是 **数据库类型**，默认是 `Sqlite`，如无特殊需求无需更改，可选值： `MySql、SqlServer、Sqlite、Oracle、PostgreSQL、Dm、Kdbndp、Oscar、MySqlConnector、Access、OpenGauss、QuestDB、HG、ClickHouse、GBase、Odbc、Custom`

`ConnectionString` 是数据库连接字符串，根据数据库类型填写

> 数据库存放的是监控的关键词数据，如无特殊需求，使用默认配置即可。

默认端口是 `5005`，如需修改端口，可在 `appsettings.json` 中修改 `"Urls"`：

```
"Urls": "http://*:5005"
```



> ⚠️ **重要说明**
>
> ```
> 默认管理后台如下：
> 关键词管理界面：http://localhost:5005/keywords.html
> Telegram 管理界面：http://localhost:5005/telegram.html
> ```
>
> 
>
> ```
> 如果端口号修改为 5008，则后台为：
> 关键词管理界面：http://localhost:5008/keywords.html
> Telegram 管理界面：http://localhost:5008/telegram.html
> ```
>
> 
>
> 程序如果多开，必须为每个实例分配不同端口号。

#### 设置文件权限

1. 回到文件管理器，进入目录如`/www/wwwroot/riniba.net`选中所有文件
2. 点击「更多」→「编辑权限」，设置如下：

| 项目     | 值   |
| -------- | ---- |
| 权限     | 777  |
| 所属用户 | root |
| 用户组   | root |

#### 配置网站

1. 登录 宝塔后台 → 左侧「网站」点击刚刚创建的网站后面那个配置

2. 点击左侧 **反向代理** →**创建** 

   ```
   启用代理:开启
   代理名称：随便填
   开启缓存：否
   发送域名：$host
   目标URL：http://localhost:5005
   
   
   这个5005需要和你设置的端口号保持一致
   ```

   然后点击确定

####  使用 Supervisor 启动

1. 打开宝塔的【Supervisor 管理器】插件
2. 添加进程配置：

| 字段     | 值                                      |
| -------- | --------------------------------------- |
| 名称     | TelegramMonitor                         |
| 用户     | root                                    |
| 运行目录 | /www/wwwroot/riniba.net                 |
| 启动命令 | /www/wwwroot/riniba.net/TelegramMonitor |
| 进程数   | 1                                       |

3. 保存并启动

#### 登陆账号

1. 打开浏览器，进入 Telegram 管理界面：

   ```
   你的https://你绑定的域名/telegram.html
   如：https://riniba.net/telegram.html
   ```

2. 选择代理模式，填写代理后点击 **设置代理** 按钮。

   | 代理模式 | 说明                                          |
   | -------- | --------------------------------------------- |
   | 跟随系统 | 使用服务器自己的网络连接或者代理              |
   | SOCKS    | 格式：host:port 或host:port:username:password |
   | MTProxy  | `telegram格式代理 格式：http:/t.me/proxy..`   |

3. 点击左上角的 **登录** 按钮，然后根据提示填写你需要登录的 Telegram 账号的手机号 / 登录验证码 / 二级密码等，直到登录成功。

   > ⚠️ **重要说明**
   >
   > - 此账号作为监控号，可能会因 Telegram 政策变动或违规操作而被封禁，请**不要使用主号**
   > - 如果登录失败或遇到问题，请**重启程序并重复上述操作**

4. 登录成功后，点击 **加载对话**，然后在下拉框中选择 **你想要发布消息的群组或频道**。

   > 📌 所有监控到的关键词消息将会发布到你选择的群组或频道。

5. 最后点击 **开始监控** 按钮，如提示成功，即表示运行成功。

6. 配置关键词
    ```
   你的https://你绑定的域名/keywords.html
   如：https://riniba.net/keywords.html
   ```
7. 关键词教程
 * [关键词教程](./关键词使用教程) 

---

## 💬 联系与支持

- Telegram 私聊：[https://t.me/Riniba](https://t.me/Riniba)
- Telegram 群组：[https://t.me/RinibaGroup](https://t.me/RinibaGroup)
- Telegram 发布频道：[https://t.me/RinibaChannel](https://t.me/RinibaChannel)

如有问题欢迎提交 [Issues](https://github.com/Riniba/TelegramMonitor/issues)

🙏 感谢使用 TelegramMonitor！