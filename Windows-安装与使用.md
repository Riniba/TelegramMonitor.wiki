#  Windows 安装与使用指南

本页将指导你如何在 Windows 系统中部署和运行 TelegramMonitor 项目。

> ✅ 支持平台：Windows 10/11（x64 / x86 / ARM64）

---

##  1. 下载程序

请根据你的系统架构选择对应版本的压缩包，从 [Releases 页面](https://github.com/Riniba/TelegramMonitor/releases/latest) 下载：

| 系统架构   | 下载文件名                          |
| ---------- | ----------------------------------- |
| 64 位系统  | `TelegramMonitor-windows-64.zip`    |
| 32 位系统  | `TelegramMonitor-windows-32.zip`    |
| ARM64 系统 | `TelegramMonitor-windows-arm64.zip` |

下载完成后，将压缩包解压到任意目录，例如：

```
D:\TelegramMonitor\
```

---

##  2. 运行程序

1. 双击运行程序如: `D:\TelegramMonitor\TelegramMonitor.exe`

2. 修改数据库配置在`appsettings.json`文件中修改`"DbConnection"`节点下面的内容

   `DbType`是**数据库类型** 默认是`Sqlite`，如无特殊需求不需要更改，可选：`MySql、SqlServer、Sqlite、Oracle、PostgreSQL、Dm、Kdbndp、Oscar、MySqlConnector、Access、OpenGauss、QuestDB、HG、ClickHouse、GBase、Odbc、Custom`

   `ConnectionString `是数据库链接字符串 根据不同的数据库类型填写相应的数据库连接字符串

   ```
    "DbConnection": {
     "DbType": "Sqlite", 
     "ConnectionString": "DataSource=telegrammonitor.db"
    }
   ```

   数据库存放的是监控的关键词数据，如果没特殊需求，使用默认的即可

3. 默认端口是5005，如需修改端口可在`appsettings.json`文件中修改`"Urls": "http://*:5005",`

   > ⚠️ **重要说明**
   >
   > ```
   > 默认管理后台如下
   > 关键词管理界面：http://localhost:5005/keywords.html
   > Telegram管理界面：http://localhost:5005/telegram.html
   > ```
   >
   > ```
   > 如果端口号修改为5008 则后台为
   > 关键词管理界面：http://localhost:5008/keywords.html
   > Telegram管理界面：http://localhost:5008/telegram.html
   > ```
   >
   > 程序如果多开 必须每个程序一个端口号

   

4. 打开浏览器 进入Telegram管理界面：http://localhost:5005/telegram.html

5. 选择代理模式 填写代理 后点击**设置代理**按钮

   > ⚠️ **重要说明**
   >
   > 如果你使用了 [v2rayN](https://github.com/2dust/v2rayN) 并希望通过系统代理（而不启用 TUN 模式）：
   >
   > 请在代理设置中选择 `SOCKS5` 模式，代理地址填写：
   >
   > ```
   > 127.0.0.1:10808
   > ```
   >
   > `10808` 是 v2rayN 默认的本地代理端口，具体以软件界面显示为准。

   

6. 点击左上角的**登录**按钮 然后根据提示填写你需要登录的telegram账号的手机号/登录验证/二级密码等直至登录成功

   > ⚠️ **重要说明**
   >
   > *此账号作为监控号可能会随时随着telegram政策更改或者违规操作被封禁 请不要使用主号*
   >
   > *如果登录失败或者自行无法解决 请重启程序并重复上述动作*

   

7. 登录成功后，点击加载对话，然后在下拉框中选择**你想要发布消息的群组或者频道** 请注意 你所有的监控到的消息都会发布到你选择的群组或者频道

8. 最后点击**开始监控**按钮 如果提示成功则运行成功

---

##  附加说明

- 程序为绿色版，无需安装，解压即用
- 如需后台运行，可配合：
  - [nssm 工具](https://nssm.cc/) 以服务形式运行
  - 将程序快捷方式放入 `shell:startup` 实现开机自启

---

##  联系与支持

- Telegram 联系作者：[https://t.me/Riniba](https://t.me/Riniba)
- Telegram 交流群：[https://t.me/RinibaGroup](https://t.me/RinibaGroup)
- Telegram 发布频道：[https://t.me/RinibaChannel](https://t.me/RinibaChannel)

感谢使用 TelegramMonitor 🙏