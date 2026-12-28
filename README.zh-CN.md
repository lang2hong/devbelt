# DevBelt - VS Code 数据库客户端

**数据库工作，回到一个窗口。**

[![Open VSX](https://img.shields.io/open-vsx/v/lang2hong/devbelt-db-client?label=Open%20VSX)](https://open-vsx.org/extension/lang2hong/devbelt-db-client)

[English](https://github.com/lang2hong/devbelt/blob/main/README.md) | 简体中文

DevBelt 是一款 VS Code 数据库客户端，兼容 Cursor 等编辑器。一个窗口连接 MySQL、PostgreSQL、SQL Server、SQLite、MariaDB、OceanBase、ClickHouse、Redis、Elasticsearch 与 MongoDB，查询、设计、诊断和监控都不用离开你每天使用的编辑器。DevBelt AI 会结合你的表结构生成和解释 SQL，改数据、改结构都必须经过你的批准。界面支持中文和英文。

![DevBelt SQL 工作台](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/01-sql-workbench.png)

**安装**：[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=lang2hong.devbelt-db-client) · [Open VSX](https://open-vsx.org/extension/lang2hong/devbelt-db-client) · [下载 VSIX](https://github.com/lang2hong/devbelt/releases/latest)

```bash
code --install-extension lang2hong.devbelt-db-client
```

## 60 秒上手

1. 安装 DevBelt 并重新加载窗口。
2. 在命令面板运行 **DevBelt: 试用示例数据库**。它会打开内置示例库和一份现成的查询文件，不用配置连接就能体验。
3. 把光标放在一条语句上，按 `Ctrl+Enter`。结果会显示在表格里，可以筛选、排序和编辑。
4. 用 **DevBelt: 添加连接** 接入你自己的数据库。

## 为什么选 DevBelt

- **一个窗口，十种数据库。** MySQL、MariaDB、OceanBase（4.2+，MySQL 模式）、ClickHouse、PostgreSQL、SQL Server、SQLite、Redis、Elasticsearch 和 MongoDB 共用连接、页签与安全设置。
- **按编辑器的方式工作。** 当前语句执行、选中执行、取消长查询、多结果表格，补全和快捷键都遵循 VS Code 的习惯。
- **AI 有边界。** DevBelt AI 能看结构、能查数据；读操作有上限，改数据、改结构不会在未经你批准的情况下执行。
- **只读运维诊断。** 用自然语言提问，Agent 会检查慢查询、大表、索引建议和安全状况，全程不改动任何东西。
- **数据留在你这边。** 密码和 Key 进入系统密钥库；同步只有你能读；生产保护、只读模式和脱敏导出都是内置的。

## 一个窗口，十种数据库

| 类型 | 数据库 | 你可以做什么 |
|---|---|---|
| 关系型 | MySQL · MariaDB · OceanBase（MySQL 模式）· PostgreSQL · SQL Server · SQLite | 查询、结果表格、表设计器、执行计划、导入导出 |
| 分析型（只读） | ClickHouse | 查询、结果表格、执行计划、库表浏览、导出 |
| 缓存与搜索 | Redis · Elasticsearch | 浏览键和文档、直接编辑、命令行与查询控制台 |
| 文档型 | MongoDB | 集合与索引、分页、聚合、实时变更、GridFS |

一个账号、一套快捷键、一份操作记录。

## 查询、结构与洞察

![关系图](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/02-er-diagram.png)

- **查询与结果**：连接分组、SSH 隧道、格式化、执行与取消、多结果表格、筛选排序、分页和受控编辑。
- **导入导出**：CSV、JSON、XML、XLSX 和 SQL，支持库到库传输和可选的脱敏导出。
- **结构工具**：表设计器、结构对比、SQL 预览和数据字典。关系图属于 Pro。
- **洞察与诊断**：可视化执行计划、风险提示、索引建议、慢查询分析和风险语句提示。
- **备份与测试数据**：定时备份、恢复和模拟数据生成。

## DevBelt AI：帮你看数据，但不会替你拍板

![DevBelt AI 与图表](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/05-ai-chat.png)

- **自然语言查询**：生成、解释、优化和诊断 SQL，自动带上相关表结构。
- **统一 AI 助手**：数据问题先看结构，用有界只读工具查询并总结真实结果；明确要求写 SQL 时只返回未执行草稿，由你点击运行。
- **不会自动提交修改**：可回滚的改数据操作（如 UPDATE / DELETE）会先在事务里试执行并回滚（有触发器的表跳过）；INSERT / REPLACE 会推进自增或序列，只做静态检查；改结构只做检查；只有你在原生确认框里批准后才会真正执行。
- **执行由你掌控**：回复里的 SQL 不会自动执行；写与 DDL 仍需你确认。
- **结果图表**：柱状、折线、面积、饼、堆叠和横向条形图。
- **自带模型 Key**：也可以使用服务端代理；Key 保存在系统密钥库。
- **MCP（Pro）**：把只读查询能力提供给 Claude、Cursor 等外部 AI 客户端。

无论使用服务端代理还是自带 Key，DevBelt AI 都需要登录后使用。

## Redis、Elasticsearch 与 MongoDB

![Redis 键浏览](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/03-redis.png)

- **Redis**：单机 / Cluster / Sentinel、SSH 与 TLS、键树、分页、五种常用类型、Stream 消费组和命令行。
- **Elasticsearch**：HTTP/HTTPS、Basic / API Key 认证、TLS / SSH、集群与索引浏览、mapping / settings / aliases、查询与 REST 控制台。
- **MongoDB**：`mongodb://` 与 Atlas、集合与索引、`_id` 分页、只读聚合、EJSON / JSONL、Change Streams、批量事务和 GridFS。

DevBelt AI 对这三种数据库只做只读操作，值和文档内容默认不发送给模型。SQL 与 ClickHouse 查询由只读工具返回结果行并发送给你所选的模型提供方；行数和单元格有上限，敏感列默认脱敏。

## 监控与提醒

- **三种检查**：表行数、关键指标或新数据。
- **AI 只提案**：监控任务以卡片形式提出，间隔和提醒条件由你确认。
- **后台检查**：每个任务都保留图表、检查历史、下次检查时间和失败次数。
- **单实例执行**：多窗口打开时只有一个窗口执行检查；切换账号会自动暂停。

## 免费与 Pro

**Free**：十种数据库本地使用、查询与结果表格，以及基础 DevBelt AI 额度。本地数据库使用不需要注册；DevBelt AI 需要登录后使用。

**Pro**：跨设备加密同步、关系图、连接配置导出、MCP 只读查询，以及更高的设备、连接和 AI 额度。

具体额度以[套餐页](https://devbelt.l2hi.com/plans)为准。

## 隐私

- 连接密码、模型 Key 和验证器密钥保存在操作系统安全存储。
- 跨设备同步是可选的，采用端到端加密，服务端只保存密文。
- 生产保护、只读模式、写操作记录和脱敏导出都是内置的。
- 使用遥测默认开启，可随时关闭；不包含 SQL、库表名、主机、路径、错误原文或 IP 地址。详见[隐私与遥测](https://devbelt.l2hi.com/db/docs/privacy)。

## 常见问题

**DevBelt 免费吗？**
本地使用免费，不需要注册。Pro 增加跨设备同步、关系图、连接配置导出、MCP 和更高额度。DevBelt AI 需要登录后使用。

**AI 会改我的数据吗？**
不会在你批准之前改动。只读查询受步数、行数和时间上限约束；可回滚的改数据操作（如 UPDATE / DELETE）会先在事务里试执行并回滚；INSERT / REPLACE 会推进自增或序列，只做静态检查；改结构只做检查，只有你在原生确认框里批准后才会真正执行。

**需要额外安装什么吗？**
不需要单独的运行时，驱动随扩展一起提供。SSH 隧道使用本机的 `ssh` 客户端；macOS 和 Linux 上的 SQLite 使用 `sqlite3` 命令行工具（Windows 已内置）。

**可以在哪些编辑器里使用？**
需要 VS Code 1.100.0 或更新版本。已在 VS Code、Cursor、VSCodium 和 Windsurf 上验证；Antigravity 等其他兼容宿主可以安装，但不会逐版本验证。遥测中的宿主版本只解析已登记的 VS Code 发行版与已知版本字段；Gitpod、Eclipse Theia 等未登记宿主会显示“未获取”，不会猜测。

**连接密码存在哪里？**
保存在操作系统的安全存储里。密码不会进入遥测，同步服务器也只会收到加密后的数据。

**可以自带模型 Key 吗？**
可以。支持自带 Key 或服务端代理，Key 保存在系统密钥库。两种方式都需要登录。

**MCP 服务是怎么用的？**
DevBelt 内置 MCP 服务，可以让 Cursor、Claude 等外部 AI 客户端执行只读查询。它属于 Pro，生产连接也可通过 MCP 进行只读查询。

## 安装与要求

| 渠道 | 适合 |
|---|---|
| [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=lang2hong.devbelt-db-client) | VS Code 及兼容编辑器（Cursor、Windsurf 等） |
| [Open VSX](https://open-vsx.org/extension/lang2hong/devbelt-db-client) | VSCodium、Gitpod、Eclipse Theia |
| [GitHub Releases](https://github.com/lang2hong/devbelt/releases/latest) | 离线 VSIX |

- VS Code 1.100.0 或更新版本，支持 Windows、macOS 和 Linux。
- SSH 隧道需要本机有 `ssh` 客户端；macOS 和 Linux 上的 SQLite 需要 `sqlite3` 命令行工具。

### 快捷键

下表为 Windows 和 Linux 按键，macOS 上把 `Ctrl` 换成 `Cmd`。

| 操作 | 快捷键 |
|---|---|
| 运行当前语句或选中内容 | `Ctrl+Enter` |
| 运行全部语句 | `Ctrl+Shift+Enter` |
| 查看执行计划 | `Ctrl+Shift+E` |
| 搜索数据库对象 | `Ctrl+Alt+F` |
| 搜索连接 | `Ctrl+Alt+C` |
| 用 AI 按选中内容生成 SQL | `Alt+A` |

## 了解更多

- [产品文档](https://devbelt.l2hi.com/db/docs)
- [更新日志](https://github.com/lang2hong/devbelt/blob/main/CHANGELOG.md)
- [问题反馈](https://github.com/lang2hong/devbelt/issues)
- [套餐与 Pro](https://devbelt.l2hi.com/plans)

MIT License · © DevBelt
