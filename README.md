<div align="center">
  <img src="assets/banner.png" alt="三张石头 · Full-Stack Developer" width="100%" />
</div>

<div align="center">

### 你好，我是三张石头 👋

**全栈开发者**，喜欢用不同的语言把同一件事再做一遍。

[![GitHub](https://img.shields.io/badge/GitHub-sanzhangshitou-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sanzhangshitou)
[![Email](https://img.shields.io/badge/Email-18264315%40qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:18264315@qq.com)
![Profile Views](https://komarev.com/ghpvc/?username=sanzhangshitou&style=flat-square&color=2575FC&label=Profile%20Views)

<br />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=2575FC&center=true&vCenter=true&width=680&lines=Full-Stack+Developer;PHP+%C2%B7+Go+%C2%B7+Java+%C2%B7+C%23+%C2%B7+Rust+%C2%B7+TypeScript;AI+Agent+Tooling+%C2%B7+MCP+Servers;Same+idea%2C+many+languages" alt="Typing SVG" />

</div>

---

## 🧭 关于我

- 🔭 **全栈开发**：PHP / Go / Java / C# / Rust / TypeScript，覆盖 Web、桌面与移动端
- 🧩 **多语言实践**：用 Go、.NET、Webman 重写同一套 RuoYi 后台；数据库 CLI 同时提供 Go 与 Rust 版本
- 🤖 **AI 工程化**：维护 MySQL / Redis MCP Server 与面向 AI Agent 的 db-cli，让模型安全、可控地访问数据
- 🎨 **好玩的项目**：儿童在线涂色、Pygame 坦克大战、Godot 3D 飞碟靶场
- 🌱 **代码信条**：可运行、可复现、有测试、有文档

## 🔥 精选项目

| 项目 | 亮点 |
| :--- | :--- |
| **db-cli**（[Go](https://github.com/sanzhangshitou/db-cli-go) / [Rust](https://github.com/sanzhangshitou/db-cli-rust)） | 面向 AI Agent 的数据库 CLI：统一 MySQL / PostgreSQL / Redis / SQLite 参数，SQL 默认只读，稳定 JSON 输出，单文件分发 |
| **[mysql-mcp-server](https://github.com/sanzhangshitou/mysql-mcp-server)** / **[redis-mcp-server](https://github.com/sanzhangshitou/redis-mcp-server)** | 已发布 npm 的 MCP 服务器：参数化查询、写操作保护、连接池；Redis 用单个 `redis_execute` 执行任意命令 |
| **RuoYi-Vue 重写系列** | 同一套 RuoYi-Vue 3.9.2 后台，分别用 [Go](https://github.com/sanzhangshitou/RuoYi-Vue-Go)、[.NET](https://github.com/sanzhangshitou/RuoYi-Vue-Net)、[Webman](https://github.com/sanzhangshitou/RuoYi-Vue-Webman) 实现，接口与权限保持一致 |
| **[predump](https://github.com/sanzhangshitou/predump)** · [在线文档](https://sanzhangshitou.github.io/predump/) | PHP 变量格式化打印：CLI / 浏览器自动适配、HTML 自动转义、零依赖，已发布 Composer 包 |
| **[design-patterns](https://github.com/sanzhangshitou/design-patterns)** | 15 个 GoF 设计模式 × 8 种语言，每份实现都附意图、场景与语言惯用法注释 |

## 🧰 技术栈

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,go,java,cs,rust,ts,js,python,vue,react,nodejs,mysql,redis,sqlite,postgres,docker,linux,git,electron,vite,cloudflare,dotnet,godot&perline=12" alt="Tech Stack" />
</p>

## 🧬 多语言矩阵

> 同一套系统，换一种语言再实现一次 —— 这是我最喜欢的工程练习方式。

| 项目 | Go | Rust | Java | C# / .NET | PHP | TypeScript |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| RuoYi-Vue 后端重写 | ✅ | | | ✅ | ✅ | |
| MySQL MCP Server | ✅ | | ✅ | | ✅ ×2 | ✅ |
| Redis MCP Server | | | | | | ✅ |
| 数据库查询 CLI | ✅ | ✅ | | | | |
| 商城系统 | ✅ | | ✅ | ✅ | | |
| 15 种设计模式 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

> `design-patterns` 还包含 Python 与 C++ 实现；MySQL MCP 的 PHP 版有 stdio JSON-RPC 与官方 `mcp/sdk` 两种实现。

## 🚀 项目地图

25 个公开原创仓库（不含 Fork，也不含本介绍仓库），按方向整理如下。

### 🛠️ 开发者工具

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[predump](https://github.com/sanzhangshitou/predump)** · [在线文档](https://sanzhangshitou.github.io/predump/) | PHP 变量格式化打印：CLI / 浏览器自动适配、HTML 自动转义、UTF-8 安全截断，零第三方依赖 | `PHP 7.2+` `Composer` |
| **[db-cli-go](https://github.com/sanzhangshitou/db-cli-go)** · [文档](https://sanzhangshitou.github.io/db-cli-go/) | 面向 AI Agent 的通用数据库查询 CLI，支持 MySQL / PostgreSQL / Redis / SQLite；SQL 默认只读、按操作类别显式放行，Redis 命令全量支持 | `Go` |
| **[db-cli-rust](https://github.com/sanzhangshitou/db-cli-rust)** · [文档](https://sanzhangshitou.github.io/db-cli-rust/) | db-cli 的 Rust 实现，与 Go 版功能对齐，`rusqlite` bundled 构建单文件二进制 | `Rust` |
| **[redis-ide-helper](https://github.com/sanzhangshitou/redis-ide-helper)** | 按 phpredis 扩展版本（6.1 / 6.2 / 6.3）提供 IDE 自动补全提示 | `PHP` `Composer` |

### 🤖 AI · MCP

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[mysql-mcp-server](https://github.com/sanzhangshitou/mysql-mcp-server)** | MySQL MCP Server：参数化查询、写操作保护、多语句开关、连接池；已发布 npm 包 | `TypeScript` `npm` |
| **[mysql-mcp-server-go](https://github.com/sanzhangshitou/mysql-mcp-server-go)** | Go 版 MySQL MCP Server，连接池与超时管理，可配置只读模式 | `Go` |
| **[mysql-mcp-server-java](https://github.com/sanzhangshitou/mysql-mcp-server-java)** | Java 版 MySQL MCP Server，请求参数 > 环境变量 / `.env` > 默认值的配置优先级，日志轮转与密码脱敏 | `Java` |
| **[mysql-mcp-server-php](https://github.com/sanzhangshitou/mysql-mcp-server-php)** | 基于 stdio JSON-RPC 的轻量实现，PDO 预处理语句、默认只读、危险 SQL 检测 | `PHP 8.2+` |
| **[mysql-mcp-server-mcp-php](https://github.com/sanzhangshitou/mysql-mcp-server-mcp-php)** | 基于官方 `mcp/sdk` 的实现，支持参数化查询与多语句模式 | `PHP 8.1+` |
| **[redis-mcp-server](https://github.com/sanzhangshitou/redis-mcp-server)** | 通用 Redis MCP：单个 `redis_execute` 执行任意命令，自动重连、5 秒连接超时，危险命令需确认；已发布 npm 包 | `TypeScript` `npm` |

### 🧱 框架与架构

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[RuoYi-Vue-Go](https://github.com/sanzhangshitou/RuoYi-Vue-Go)** | 基于 Gin + GORM 重写 RuoYi-Vue 3.9.2：JWT（HS512）+ Redis 会话、图形验证码、五种数据权限、Excel 导入导出 | `Go` |
| **[RuoYi-Vue-Net](https://github.com/sanzhangshitou/RuoYi-Vue-Net)** | 基于 .NET 11（ASP.NET Core + Dapper + MySqlConnector）重写，接口、权限、表结构与返回结构完全兼容原版前端 | `C#` |
| **[RuoYi-Vue-Webman](https://github.com/sanzhangshitou/RuoYi-Vue-Webman)** | Webman 2.x 后端迁移，覆盖 89 / 97 个核心端点，权限链路完整，核心 CRUD 可运行 | `PHP` |
| **[design-patterns](https://github.com/sanzhangshitou/design-patterns)** | 15 个 GoF 设计模式 × 8 种语言实现，附意图、场景与语言惯用法注释 | `PHP` `Java` `Go` `Python` `TS` `C#` `C++` `Rust` |
| **[state-machine](https://github.com/sanzhangshitou/state-machine)** | 商城状态机：商品 / 下单 / 支付 / 售后 / 物流五大模块，原生 PHP 与 Symfony Workflow 双实现 | `PHP` |

### 🛒 全栈应用

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[mall_go](https://github.com/sanzhangshitou/mall_go)** | Gin + GORM + Redis 商城 API，H5 与 Admin 双入口，Laravel 风格目录结构 | `Go` |
| **[MyMultiModule](https://github.com/sanzhangshitou/MyMultiModule)** | .NET 10 多模块分层商城系统，多 SKU、分类树、EF Core、Redis 缓存 | `C#` |
| **[MyMultiModuleJava](https://github.com/sanzhangshitou/MyMultiModuleJava)** | Spring Boot 3.5 + MyBatis + Redis 多模块商品系统，Admin 与 API 双启动模块 | `Java` |
| **[quick-notes-kit](https://github.com/sanzhangshitou/quick-notes-kit)** | Electron + Vue 3 本地桌面工具箱：SQLite 记事本、TOTP、格式转换、开发辅助，支持 Windows 安装包与自动更新 | `TypeScript` `Electron` |
| **[video-player](https://github.com/sanzhangshitou/video-player)** | Noir：OLED 暗色风格本地视频播放器，React Native 双端，支持 8 种格式、5 种语言、沉浸式播放 | `TypeScript` `React Native` |

### 🎨 创意与实验

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[er_paint](https://github.com/sanzhangshitou/er_paint)** · [在线体验](https://sanzhangshitou.github.io/er_paint/) | 儿童涂色乐园：12 生肖 + 6 恐龙线稿、12 种蜡笔色、三种笔刷粗细与作品导出 | `Vue 3` `TypeScript` |
| **[ironsight](https://github.com/sanzhangshitou/ironsight)** | Godot 4.7 + C# 3D 战术射击主界面与 60 秒飞碟靶场，模型全部程序化生成 | `C#` `Godot` |
| **[tank_war_python](https://github.com/sanzhangshitou/tank_war_python)** | Pygame 经典坦克大战：6 个关卡、4 类地形、7 种道具、4 种敌方坦克 | `Python` |
| **[cf_hone](https://github.com/sanzhangshitou/cf_hone)** · [在线体验](https://rcp.qzz.io/) | Cloudflare Workers + Hono + Vue 3 + Element Plus 全栈管理后台示例，含登录、动态菜单、用户 / 角色 / 日志 | `TypeScript` `Cloudflare` |

### 🌐 站点

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| **[sanzhangshitou.github.io](https://github.com/sanzhangshitou/sanzhangshitou.github.io)** · [访问](https://sanzhangshitou.github.io/) | 个人主页站点，纯静态 HTML / CSS / JS，GitHub Pages 分支发布 | `HTML` |

> 此外还有 8 个公开 Fork 仓库，集中在框架源码、分布式事务、任务调度与 NAS / Docker 生态。

## 🌐 在线访问

- 🏠 [个人主页](https://sanzhangshitou.github.io/)
- 🎨 [儿童涂色乐园](https://sanzhangshitou.github.io/er_paint/) —— 12 生肖 + 6 恐龙线稿
- 🐘 [predump 在线文档](https://sanzhangshitou.github.io/predump/)
- 🗄️ [db-cli Go 文档](https://sanzhangshitou.github.io/db-cli-go/) · [db-cli Rust 文档](https://sanzhangshitou.github.io/db-cli-rust/)
- 🧪 [cf_hone 管理后台 Demo](https://rcp.qzz.io/) —— Cloudflare Workers + Hono + Vue 3

## 📦 快速安装

```bash
# PHP：变量格式化打印（PHP >= 7.2）
composer require dswl/predump

# PHP：按 phpredis 扩展版本安装 IDE 补全（示例 6.3.x，可执行 php --ri redis 查看版本）
composer require --dev sanzhangshitou/redis-ide-helper:~6.3.0

# Node.js >= 22：MySQL / Redis MCP Server
npm install -g @sanzhangshitou/mysql-mcp-server
npm install -g @sanzhangshitou/redis-mcp-server
```

> db-cli 提供 Linux（amd64 / arm64）与 Windows（amd64）单文件二进制，见 [Go Releases](https://github.com/sanzhangshitou/db-cli-go/releases) 与 [Rust Releases](https://github.com/sanzhangshitou/db-cli-rust/releases)。

## 📊 GitHub 数据

<p align="center">
  <img src="https://img.shields.io/github/followers/sanzhangshitou?style=for-the-badge&logo=github&label=Followers&color=2575FC" alt="Followers" />
  <img src="https://img.shields.io/github/stars/sanzhangshitou?style=for-the-badge&logo=github&label=Stars&color=8B5CF6" alt="Stars" />
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fsanzhangshitou&query=%24.public_repos&label=Repos&style=for-the-badge&logo=github&color=06B6D4" alt="Repos" />
  <img src="https://img.shields.io/github/last-commit/sanzhangshitou/sanzhangshitou?style=for-the-badge&logo=git&label=Last%20Commit&color=22C55E" alt="Last Commit" />
</p>

<p align="center">
  <img width="72%" src="https://streak-stats.demolab.com?user=sanzhangshitou&theme=tokyonight&hide_border=true&background=0D1117&ring=8B5CF6&fire=2575FC&currStreakLabel=61DAFB#gh-dark-mode-only" alt="GitHub Streak" />
  <img width="72%" src="https://streak-stats.demolab.com?user=sanzhangshitou&hide_border=true&background=FFFFFF&ring=2575FC&fire=EA580C&currStreakLabel=2575FC#gh-light-mode-only" alt="GitHub Streak" />
</p>

<p align="center">
  <img width="90%" src="https://ghchart.rshah.org/2575FC/sanzhangshitou" alt="GitHub Contributions" />
</p>

## 📫 联系我

- **GitHub**：[sanzhangshitou](https://github.com/sanzhangshitou)
- **Email**：[18264315@qq.com](mailto:18264315@qq.com)
- **坐标**：China

---

<div align="center">
  <sub>「 把复杂留给自己，把简单留给用户。 」</sub>
  <br /><br />
  <sub>⭐ 如果某个项目对你有帮助，欢迎 Star 支持</sub>
</div>
