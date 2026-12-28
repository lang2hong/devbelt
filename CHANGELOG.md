# Changelog

All notable changes to DevBelt DB Client are documented in this file.

本文件记录 DevBelt DB Client 的所有重要变更。

## [0.5.5] - 2026-12-28

### English

- **Sync: conflicts can be resolved from the sync panel.** The personal sync panel now lists each conflicting record by name with Keep local, Merge and Use cloud, plus Keep all local and Use cloud for all, so the sync doctor is no longer needed for this.
- **Sync: identical changes are no longer conflicts.** When a record was changed on both devices but the content is the same, it used to be reported as a conflict; it is now reconciled silently and only records with different content become conflicts.
- **Sync: one problematic record no longer blocks a pull.** When a record failed to apply or conflicted, the pull stopped at that record and every later pull failed on the same one, so nothing after it ever synced. A record that fails to apply is now set aside and retried on the next sync while the rest continue; conflicts are all collected in one run instead of stopping the pull. The sync doctor shows which record each conflict is about and offers Keep all local / Use cloud for all, and sync results report how many records were set aside.
- **IntelliJ: tree details and toolbar match VS Code.** Connections use the same per-engine icons as VS Code (grey when closed, coloured when open), groups show their connection count, environment labels and object details appear as grey secondary text, saved queries live under the Queries category of each database, and the toolbar is reduced to Views, New Connection, Search Objects, Queries, AI Chat, User, Refresh and Expand/Collapse.
- **IntelliJ: icons, dark-theme colours and panel details.** AI Chat uses a speech-bubble icon, MCP a gear and the Tools group a toolbox icon, matching VS Code. Webview hover and validation colours are derived from the panel background so dark themes no longer show a light hover card; every panel tab has a close button; Elasticsearch index nodes show their health colour and document count.
- **IntelliJ: the tool window tree follows the VS Code views.** The top level of the tree now has four groups, Connections, Tools, MCP and Feedback. Connections holds the groups, connections and saved queries as before; Tools opens AI Chat or the Authenticator; MCP and Feedback open their panels.
- **Sync: authenticator entries now sync, and secrets stay out of local storage.** In IntelliJ, authenticator entries never arrived from or were pushed to another device: the sync engine's callbacks could not reach the host's password store, so every sync that touched them rolled back. When an entry was received, its secret was also written to the local storage document in plain text; this affected both VS Code and IntelliJ and is fixed on both sides. Plaintext authenticator secrets left in local storage by older syncs are cleaned up, and IntelliJ can import authenticator entries from a QR-code image (ZXing). IntelliJ now also runs a background sync when the IDE window regains focus or the DevBelt tool window is shown (when automatic sync is on), like VS Code.
- **IntelliJ: engine-specific connection settings are kept.** Redis mode, sentinel and cluster nodes and the logical database, MongoDB auth settings, SQL Server TLS settings and timeouts are now preserved when a connection is saved in IntelliJ. They were dropped on save, which could make Redis sentinel, MongoDB or SQL Server connections fail.
- **IntelliJ: parity for the remaining engines.** Scripts run as execution units like in VS Code, so SQLite trigger bodies and SQL Server `GO` batches are no longer split into broken pieces; EXPLAIN works for OceanBase (text plan) and SQL Server; row-count monitoring, MCP and editor AI cover every engine VS Code supports; ClickHouse has an object tree, read-only queries, table data, export and a text plan in IntelliJ; context menus follow the VS Code conditions per engine; SQL Server, MariaDB and OceanBase connections and tree capabilities are aligned too, including SQL Server schema tools and copied connection details.
- **IntelliJ: Redis, Elasticsearch, MongoDB and ClickHouse parity.** The Redis, Elasticsearch and MongoDB panels and object trees are available in IntelliJ, including the MongoDB explain, GridFS, document import/export with masking, change-stream watch and AI query drafts. The AI chat lists connections of every engine VS Code supports, runs their read-only tools, and can run an AI-generated Redis command, MongoDB query or Elasticsearch DSL in the chat or in the matching panel. Personal sync now covers connections of every engine with their engine-specific settings.
- **IntelliJ: connection and sync state.** The tree shows whether a connection has an open session and offers only the applicable Open or Close Connection action. The More Actions menu runs sync actions directly and its auto-sync entry reflects and toggles the current switch. The status bar shows in-flight sync progress with the phase and the applied and pushed counts. Setting up a monitor with AI switches the AI chat to that table's connection and database. SQL Server TLS settings are no longer lost when the connection goes through the sidecar.
- **IntelliJ: experimental Windows support.** DevBelt can now run on Windows, where the plugin talks to the sidecar over a loopback TCP port on 127.0.0.1 that is protected by the sidecar's startup secret. It is disabled by default and has not been verified in a real Windows environment; enable "Enable DevBelt on Windows (experimental)" in settings and restart the IDE. When Node.js 20 or newer is not installed, the plugin offers to download the official Node.js zip package for Windows, as it already does on macOS and Linux. The port listens on 127.0.0.1 only, so other machines cannot reach it; using the sidecar is decided by authentication, because a loopback port cannot be restricted to the current user the way a socket file can on macOS and Linux.
- **Connection and group ordering.** Connection and group order now stays in sync across devices. The tree context menu adds Move Group Up and Move Group Down for groups. Older extension versions ignore the new ordering information and keep syncing normally, and existing local order is preserved or completed automatically when it is missing.
- **Diagnostics bundle upload removed.** The Generate Diagnostic Bundle command and its upload path have been removed. Local diagnostics log, Run Diagnostics and local diagnostics export remain available; the server-side upload endpoint, storage and database table are removed as well.
- **Deployment target selection.** `apps/server/deploy.sh` takes the target server as its first argument (`l2h` or `crewai`), uses the target's deploy directory and GeoIP database path, rewrites the GeoIP path when pushing `.env`, checks the admin console static route after restart, and warns when the GeoIP database is missing on the server.
- **SQL safety and audit hardening.** `SET PASSWORD` and other dangerous permission changes now ask for confirmation on development connections as well as production; EXPLAIN, MCP, AI and read-only agent errors are redacted; AI-proposed INSERT/REPLACE statements are no longer dry-run before approval; audit now covers query, schema, object, user, transfer, monitor, ops and data-diff actions with sensitive literals removed using the active SQL dialect (including MySQL `#` comments/backslash escapes and PostgreSQL dollar quotes/nested comments); transaction-control statements are recorded in query history; duplicate IntelliJ destructive confirmations and dead confirmation copy are removed; a host refusal to store a secret is now reported as a failure instead of success, confirmation dialogs default to Cancel, and destructive actions use operation-specific button labels.
- **Telemetry.** Heartbeats now upload the anonymous feature-usage fields (`installId`, app version, locale, engines and usage) plus the editor host name and versions (host product name and scheme, VS Code baseline version and host product version), operating system and architecture, remote-window type and install channel, all used for compatibility statistics; they no longer report activation time or foreground session duration; unused activation and active-session client code has been removed; the server preserves existing OS, architecture and install channel fields when a newer heartbeat omits them, and error details are trimmed to the first 20 entries before binding parameters. Feature calls are also counted per UTC hour, and the console's Usage & Quality page shows an hourly distribution for the most-used features. The IntelliJ plugin reports the same host and environment fields (IDE name, platform scheme, IDE version, OS and architecture, remote type `local`) and a new install channel value `jetbrains` for JetBrains Marketplace, which the server and admin console accept.
- **Admin console and feature-usage statistics.** JetBrains clients are no longer judged by the VS Code extension version rule: a missing host product version shows as not reported instead of legacy, and the VS Code baseline shows as not applicable in install details, install activity, daily combinations, version breakdowns and user details. The overview and usage pages now focus on feature-usage KPIs (feature calls and outcomes, AI turns, safety counters, error categories and performance buckets); error statistics keep driver error codes with a local classification fallback, and version distributions are split by collection flags.
- **IntelliJ: database terminal and entry parity.** The connection and database context menus add Open Terminal, which runs `mysql`, `psql` or `sqlite3` in a new IDE terminal tab with the password passed through an environment variable instead of the command line, matching the VS Code extension. IntelliJ-only entries with no VS Code counterpart are removed: the ops panel toolbar, the run-diagnosis button in the native fallback dialog, and the Edit table notes item in the object tree (notes are edited in AI Chat on both hosts). The native connection dialog reveals the saved database password only, as in VS Code.
- **AI chat panel opens immediately.** The AI chat panel no longer waits for the usage quota request before it appears; the quota is loaded in the background and shown once available.
- **IntelliJ: monitor flows and AI chat wording.** Creating a row-count monitor now follows the same steps as in VS Code (choose an interval, choose a condition, enter a value), and background tasks appear in a list that offers resume or pause, check now and remove. The Tools menu gains Resume All Monitoring Tasks, and the previous monitor management panel is removed. The table context menu adds Set Up Monitoring with AI…. The native AI chat fallback now uses the same wording as VS Code for sessions, credits, table and column notes and SQL fixes. Connection context menus add Open Connection and an MCP toggle for exposing the connection, and saved queries add Edit Query. MySQL-family database nodes add Sync Database, which copies the structure and data of the database to a database on another connection after confirmation. The IntelliJ plugin also ships an optional keymap named DevBelt (VS Code shortcuts) with the extension's default shortcuts for running, explaining and generating SQL and for searching objects and connections. The Tools menu gains Search Objects and Search Connections. A settings option, off by default, enables the same PostgreSQL cross-schema sync entry as in VS Code. Database sync runs as a background task that shows per-table progress and can be cancelled. The tool window title bar adds a More Actions menu with the same connection entries as in VS Code.
- **IntelliJ: AI chat and inline completion details.** Inline completion uses the IntelliJ 2024.1 native completion provider. In AI Chat, SQL from the assistant is checked with the connection's actual SQL scan options (falling back to engine defaults), generated SQL shares one row limit across hosts, a too-short agent timeout is called out when the chat starts, and a failed database connection says explicitly that the answer is given without database tools.
- **Correctness and UI state fixes.** PostgreSQL table grants accept only valid table privileges and exported CREATE TABLE SQL includes primary key, unique, foreign key and check constraints (backup dumps and schema sync request a constraint-free CREATE TABLE so restores do not duplicate them); primary-key index changes are rejected outside MySQL instead of sending invalid SQL; pull-only sync reports persisted conflicts instead of returning success; post-success cache/sync/monitor/MCP/telemetry side effects no longer turn successful connection saves or account login/logout into errors; concurrent first monitor requests share one context; switching AI Chat connection/scope is atomic and sending/regenerating uses one connection/scope snapshot; the result grid clears stale cell editing, the connection form hides revealed secrets on prefill/reset and discards late secret reveals, IntelliJ ignores stale page responses and sends AI panel close before disposing its gateway.
- **Security and reliability fixes.** Email verification now requires both the verification token and the account's current password, so an attacker who pre-registers a victim's email cannot activate their chosen password by having the victim click the verification link (older clients that omit the password receive explicit guidance to update or use password reset); duplicate registration no longer overwrites the password of an existing unverified account and sends the already-registered notice instead; Host Broker sync revisions now detect edits to existing connections, groups and saved queries; shared SQL session target/schema switching is serialized; deleting a connection revokes its MCP tokens and prunes stale exposure entries; the deploy site check matches the rendered shell; PostgreSQL dumps no longer require `session_replication_role`, and old dumps restore when that statement lacks privilege; AI SSE streams enforce post-header idle and total timeouts; diagnostic bundle capacity checks are serialized; and IntelliJ SQL exports honor the connection's MySQL `NO_BACKSLASH_ESCAPES` / PostgreSQL string-escaping dialect options; MCP Redis / Elasticsearch value samples are controlled by a separate `devbelt.mcp.includeSample` switch (off by default) instead of following the SQL row-value switch, and the IntelliJ MCP settings expose the same switch.

### 中文

- **同步：冲突可以直接在同步面板里处理。** 个人同步面板现在会列出每一条冲突及其记录名称，并提供保留本地、合并、使用云端，以及全部保留本地、全部使用云端，不必再切到数据体检。
- **同步：内容相同的修改不再算冲突。** 两台设备都改过同一条记录、但内容完全相同时，以前会被报告为冲突；现在会自动对齐，只有内容不同的记录才算冲突。
- **同步：一条有问题的记录不再卡住整次拉取。** 此前某条记录应用失败或产生冲突时，拉取会停在它上面，之后每次拉取都在同一条上再次失败，它后面的内容永远同步不过来。现在应用失败的记录会被单独暂存、下次同步自动重试，其余记录照常同步；冲突会在一次同步里全部收集起来。数据体检会显示每条冲突对应的是哪条记录，并提供「全部保留本地」「全部使用云端」；同步结果会提示有多少条记录被暂存。
- **IntelliJ：对象树细节与工具栏对齐 VS Code。** 连接使用与 VS Code 相同的各数据库图标（未打开为灰色、已打开为彩色），分组显示连接数，环境标签与对象说明以灰色小字显示，保存的查询放在各数据库的「查询」分类下，工具栏精简为视图、新建连接、搜索对象、查询、AI 对话、用户、刷新与展开 / 折叠。
- **IntelliJ：图标、深色主题与面板细节。** AI 对话改用与 VS Code 一致的对话气泡图标，MCP 改用齿轮，「工具」分组改用工具箱图标；网页面板的悬停与校验颜色根据面板背景推导，深色主题下不再出现浅色悬停卡片；每个面板标签页都有关闭按钮；Elasticsearch 索引节点显示健康状态颜色与文档数。
- **IntelliJ：工具窗口的树按 VS Code 的视图分组。** 树的最上层现在是「连接」「工具」「MCP」「反馈」四组：「连接」里仍是分组、连接与保存的查询；「工具」下打开 AI 对话或验证器；「MCP」与「反馈」打开对应面板。
- **同步：验证器条目可以同步，密钥不再写入本地存储。** 此前 IntelliJ 的验证器条目既收不到也推不出去：同步引擎的回调访问不到宿主密码库，涉及验证器的同步都会整体回滚。接收条目时，密钥还会以明文写进本地存储文档，VS Code 与 IntelliJ 两端都有这个问题，现已一并修复。旧版本同步遗留在本地存储里的验证器明文密钥也会被清理，IntelliJ 还支持从二维码图片导入验证器条目（ZXing）。IntelliJ 还新增了自动同步的触发时机：自动同步开启时，IDE 窗口重新获得焦点或 DevBelt 工具窗口显示会在后台静默同步，与 VS Code 一致。
- **IntelliJ：引擎专有连接设置不再丢失。** 在 IntelliJ 里保存连接时，Redis 的部署模式、哨兵与集群节点、逻辑库，MongoDB 的认证设置，SQL Server 的证书设置以及超时时间都会保留。此前这些设置在保存时被丢弃，可能导致 Redis 哨兵、MongoDB 或 SQL Server 连接失败。
- **IntelliJ：其余引擎对齐。** 脚本按执行单元运行（与 VS Code 一致），SQLite 的触发器和 SQL Server 的 `GO` 批不再被拆坏；OceanBase（文本计划）与 SQL Server 可以查看执行计划；行数监控、MCP 与编辑器 AI 覆盖 VS Code 支持的全部引擎；ClickHouse 在 IntelliJ 里有对象树、只读查询、表数据、导出和文本执行计划；右键菜单按引擎遵循 VS Code 的显示条件；SQL Server、MariaDB 与 OceanBase 的连接和对象树能力也已补齐，包括 SQL Server 表结构工具与 MariaDB / OceanBase 的连接信息复制。
- **IntelliJ：Redis、Elasticsearch、MongoDB 与 ClickHouse 对齐。** IntelliJ 里可以使用 Redis、Elasticsearch、MongoDB 的面板与对象树，包括 MongoDB 的执行计划、GridFS、带脱敏的文档导入导出、监视变更和 AI 查询草稿。AI 对话列出 VS Code 支持的全部引擎的连接并运行它们的只读工具；AI 生成的 Redis 命令、MongoDB 查询或 Elasticsearch DSL 可以在对话里或对应面板里执行。个人同步覆盖全部引擎的连接及其专用设置。
- **IntelliJ：连接与同步状态。** 对象树显示连接是否有打开的会话，并只显示可用的「打开连接」或「关闭连接」。「更多操作」菜单直接执行同步操作，自动同步入口显示并切换当前开关。状态栏显示同步进行中的阶段以及已处理和已推送的条数。让 AI 设置监控时会把 AI 对话切换到该表所在的连接和库。SQL Server 的 TLS 设置经过侧车时不再丢失。
- **IntelliJ：实验性的 Windows 支持。** DevBelt 可以在 Windows 上运行，插件通过本机回环端口（只监听 127.0.0.1，由启动密钥认证）与侧车通信。该功能默认关闭，并且尚未在真实的 Windows 环境里验证；请在设置里开启「在 Windows 上启用 DevBelt（实验性）」并重启 IDE。本机没有安装 Node.js 20 或更高版本时，插件会像在 macOS 和 Linux 上一样，询问后下载官方的 Windows 版 Node.js 压缩包。端口只监听本机 127.0.0.1，其它机器连不上；因为回环端口不能像 macOS 和 Linux 的套接字文件那样限制为当前用户专用，能否使用侧车由认证决定。
- **连接与分组排序。** 连接和分组顺序现在会跨设备同步；树的右键菜单新增「分组上移」「分组下移」。旧版本扩展会忽略新增的顺序信息并继续正常同步；本机已有顺序会保留，缺少顺序的旧数据会自动补齐。
- **诊断包上传入口移除。** 移除「生成诊断包」命令及其上传路径；本地诊断日志、运行诊断与本地诊断导出继续保留；服务端的上传接口、存储和数据表也已移除。
- **部署目标选择。** `apps/server/deploy.sh` 现在以第一个参数选择服务器（`l2h` 或 `crewai`），按目标确定部署目录与 GeoIP 库路径，推送 `.env` 时自动改写 GeoIP 路径；重启后增加控制台静态资源检查，服务器缺少 GeoIP 库时给出警告。
- **SQL 安全与审计加固。** 开发连接上的 `SET PASSWORD` 等危险权限变更现在也与生产连接一样需要确认；EXPLAIN、MCP、AI 与只读 Agent 错误均改为脱敏内容；AI 提议的 `INSERT`/`REPLACE` 不再预先试执行；审计覆盖查询、表结构、对象、用户、传输、监控、运维和数据对比等操作，并按当前 SQL 方言（含 MySQL `#` 注释/反斜杠转义、PostgreSQL 美元引用/嵌套注释）移除敏感字面量；显式事务控制语句也会进入查询历史；IntelliJ 移除重复的破坏性确认与失效确认文案；宿主拒绝保存机密时现在会明确报错而不再提示成功，确认框默认选择取消，破坏性操作使用具体操作按钮文案。
- **遥测。** 心跳上报匿名功能使用所需字段（`installId`、应用版本、语言、引擎和用量），以及用于兼容性统计的编辑器宿主名称与版本（宿主产品名/协议名、VS Code 基线版本、宿主产品版本）、操作系统与架构、远程类型和安装渠道；不再上报启动耗时或前台活跃时长；已移除未使用的激活与前台会话客户端代码；服务端在新版心跳未携带时保留已有操作系统、架构与安装渠道字段，错误明细先截断为前 20 条再绑定参数。功能调用同时按 UTC 小时累计次数，控制台「使用与质量」页新增功能使用时段分布表。IntelliJ 插件上报同名的宿主与环境字段（IDE 名称、平台标识、IDE 版本、系统与架构、远程类型固定为本地），并新增安装渠道取值 `jetbrains`（JetBrains Marketplace），服务端与控制台同步支持。
- **控制台与功能使用统计。** JetBrains 客户端不再按 VS Code 扩展的版本号规则判断：宿主产品版本为空时显示「未上报」而不是「旧版未采集」；VS Code 基线版本在安装明细、安装活动、每日组合、版本分布和用户详情中统一显示「—」。概览与使用质量页改为以功能使用为核心的 KPI（功能调用次数与结果、AI 发起、安全护栏、错误类别与性能分桶）；错误统计保留驱动错误码并在缺失时回退本地分类，版本分布按采集标志拆分。
- **IntelliJ：数据库终端与入口对齐。** 连接和数据库右键菜单新增「打开终端」，在 IDE 终端的新标签页中运行 `mysql`、`psql` 或 `sqlite3`，密码通过环境变量传递而不出现在命令行中，与 VS Code 扩展一致。移除 VS Code 中不存在的 IntelliJ 专属入口：运维诊断面板顶部工具条、原生回退对话框中的运行诊断按钮，以及对象树的「编辑表注记」菜单项（两端的注记都在 AI Chat 中编辑）。原生连接对话框只允许查看已保存的数据库密码，与 VS Code 一致。
- **AI 对话面板立即显示。** AI 对话面板不再等待额度请求返回后才显示；额度改为在后台加载，拿到后更新显示。
- **IntelliJ：监控流程与 AI 对话文案。** 创建行数监控改为与 VS Code 相同的步骤（选间隔、选条件、输入数值），「后台任务」以列表提供继续或暂停、立即检查、删除。工具菜单新增「继续所有监控任务」，原来的监控管理面板已移除。表右键菜单新增「让 AI 帮我设置监控…」。AI 对话原生回退在会话、积分、表/列说明和 SQL 修复上的措辞改为与 VS Code 一致。连接右键菜单新增「打开连接」和切换 MCP 暴露状态的入口，已保存查询新增「编辑查询」。MySQL 系数据库节点新增「同步数据库」，确认后可把当前库的结构和数据同步到另一连接上的库。IntelliJ 插件另附带一个名为 DevBelt (VS Code shortcuts) 的可选键位，包含扩展用于运行、解释、生成 SQL 以及搜索对象和搜索连接的默认快捷键。工具菜单新增「搜索对象」和「搜索连接」。设置页新增一个默认关闭的选项，开启后可在 PostgreSQL 的 schema 节点上使用与 VS Code 相同的跨 schema 同步入口。同步数据库改为在后台任务中执行，显示每张表的进度，并且可以取消。工具窗口标题栏新增「更多操作」菜单，连接相关的条目与 VS Code 一致。
- **IntelliJ：AI 对话与内联补全细节。** 内联补全使用 IntelliJ 2024.1 原生补全接口；AI 对话中执行 SQL 时按连接实际的 SQL 扫描选项判定（取不到时回退引擎默认值），各端共用同一生成 SQL 行数上限；智能体超时过短时在对话开始时提示；连接数据库失败时明确提示回答未使用数据库工具。
- **正确性与 UI 状态修复。** PostgreSQL 表权限仅接受合法表级权限，导出的 `CREATE TABLE` 语句包含主键、唯一、外键和检查约束（备份导出与结构同步使用不含约束的建表语句，避免恢复时重复约束）；主键索引增删在非 MySQL 引擎明确拒绝而不再发送非法 SQL；仅拉取同步存在已持久化冲突时返回冲突状态而非成功；连接保存/账号登录/登出成功后的缓存、同步、监控、MCP 与遥测后置动作失败不再把成功操作改为错误；并发首次监控请求共享同一上下文；AI Chat 切换连接/作用域原子提交，发送/重发固定同一连接与作用域快照；结果网格替换结果时清除旧编辑态，连接表单切换/重置时隐藏已显示密钥并丢弃迟到密钥，IntelliJ 丢弃过期翻页响应并在销毁 gateway 前发送 AI 面板关闭请求。
- **安全与可靠性修复。** 邮箱验证现在必须同时提交验证 token 与账号当前密码，攻击者先注册受害者邮箱后无法再借受害者点击验证链接激活自己设置的密码（未提交密码的旧客户端会收到明确的升级客户端或使用找回密码提示）；未验证账号重复注册不再覆盖既有密码，改为发送已注册提示；Host Broker 同步 revision 会检测已有连接、分组和保存查询的修改；共享 SQL 会话的库/schema 切换按会话串行执行；删除连接会撤销其 MCP token 并清理失效暴露项；部署站点静态检查匹配服务端渲染后的壳；PostgreSQL dump 不再依赖 `session_replication_role`，旧 dump 在无权限时跳过该语句继续恢复；AI SSE 流增加响应头后的空闲与总时长超时；诊断包容量检查串行化；IntelliJ SQL 导出按连接的 MySQL `NO_BACKSLASH_ESCAPES` / PostgreSQL 字符串转义方言选项生成字面量；MCP 的 Redis / Elasticsearch 值样本改由独立的 `devbelt.mcp.includeSample` 开关控制（默认关闭），不再随 SQL 行值开关开启，IntelliJ 的 MCP 设置也提供同一开关。

## [0.5.4] - 2026-12-16

### English

- **AI pricing tiers and cost accuracy.** Model pricing supports peak/off-peak rates and context-cache hit/miss input prices for upstream cost calculation, margin estimates and per-request cost snapshots (database schema updates 050/051). Request costs are stored with 4-decimal cent precision so small cached requests are not rounded to zero, finance summaries round consistently, and switching or disabling the active model's pricing is guarded to prevent accidental billing changes. User credit billing is unchanged.
- **Account devices.** Revoking a device from the web console now works reliably, and the VS Code account panel identifies the current device correctly and hides revoke actions for already revoked devices.
- **Expired Pro can renew.** The web console and the extension account panel now treat a Pro subscription past its period as expired: the status reads "Expired", the account, plans and checkout pages offer a renewal button, and renewal starts a new period from the current time. Previously an expired Pro still showed "Pro, active" with no way to renew. The server now reports an `active` flag on subscription endpoints; older clients ignore it.
- **AI Chat and Agent.** Conversation and result-card reliability is improved: reopened sessions restore results consistently, SQL matching handles dialect-specific quoting and comments, and long result previews adapt with clear truncation hints. Matched result cards now open by default, table cells stay single-line with horizontal scrolling, and remaining standalone results are labelled as other query results. When a final SQL is bound to a result, the other-query-results group is collapsed by default; each card shows its step purpose summary, while a unique result-column fallback binds rewritten final SQL to its result. If the final SQL has no bound result, the group and cards open so data is not hidden. The agent prompt discourages unnecessary exploratory queries. Agent answers now follow a consistent reading order, exclude tool-call preamble text from the final answer, fold common methodology and confirmation sections, and require verbatim SQL reuse and checked tables. AI Chat now uses one unified assistant mode: the Chat/Agent toggle is removed; data questions run through bounded read-only tools and return real results, while SQL-authoring requests return an unexecuted draft, and final SQL in replies never auto-runs. Production read-only tool queries no longer prompt for approval (writes and DDL still use the existing approval flow and proposal confirmation); relational read-only SQL uses a 60-second default statement timeout (a single query can be relaxed to 300 seconds; ClickHouse queries follow the same shared timeout settings); one agent task defaults to a 300-second budget, configurable from 10 to 1200 seconds. Because a data question may make a tool-call request plus a final-answer request, credit consumption per question is higher than in the previous single-turn chat flow. The old auto-run queue, auto-fix retry, PostgreSQL preflight, auto-run toasts/notices, related settings (`devbelt.ai.autoRunReadOnlySql`, `autoFixFailedSql`, `preflightReadOnlySql`, `agent.enabled`) and mode-switch hooks are removed; inline "Fix with AI" and manual Run in chat remain. Stop-reason notices appear once on the message instead of a duplicated persistent top banner. Empty and newly switched sessions reset scroll state and no longer show the jump-to-latest button on the welcome screen.
- **MCP and AI query timeouts.** MCP and AI Chat now share one read-only query timeout configuration (`devbelt.ai.agent.queryTimeoutSeconds`, default 60 seconds, and `devbelt.ai.agent.queryTimeoutMaxSeconds`, default 300 seconds; the legacy `devbelt.mcp.queryTimeoutSeconds` is only a compatibility fallback). ClickHouse AI read-only queries now default to 60 seconds. MCP can expose production connections for read-only tools only; writes and DDL remain unavailable.
- **Telemetry.** Host version reporting reads only unambiguous product.json fields for registered VS Code derivatives; unregistered hosts and unknown fields are reported as unavailable instead of guessed, and a transient product.json read failure preserves the last reported value.
- **Extension onboarding and metadata.** Updated English and Chinese READMEs, a new Getting Started walkthrough, cleaned Marketplace keywords, and SQL shortcuts limited to SQL editors.

### 中文

- **AI 计价分级与成本精度。** 模型计价支持忙/闲时价格与上下文缓存命中/未命中输入价，用于上游成本折算、毛利测算与逐笔成本快照（数据库结构更新 050/051）。请求成本按 4 位小数分保存，避免小额缓存请求被舍入成 0；财务汇总统一舍入；切换或停用当前生效模型的计价增加保护，避免误改扣费口径。用户积分扣费公式不变。
- **账户设备。** 修复 Web 控制台设备撤销；VS Code 账户中心正确识别当前设备，并对已撤销设备隐藏撤销操作。
- **过期 Pro 可以续费。** 网页控制台与扩展账户面板现在把已到期的 Pro 订阅显示为“已到期”，账户、套餐与收银台页面提供续费入口，续费从当前时间起算新周期；此前过期的 Pro 仍显示“Pro、生效中”且无法续费。服务端在订阅接口上新增 `active` 字段，旧客户端不受影响。
- **AI 对话与 Agent。** 改进会话与结果卡可靠性：重开会话后结果卡恢复一致，SQL 匹配按方言处理引号与注释，长结果预览按预算截断并给出明确提示。绑定到最终 SQL 的结果卡默认展开，表格保持单行并支持横向滚动，未绑定的其余结果标注为“其他查询结果”。有主结果绑定时，其他辅助查询结果分组默认收起，每张卡片显示对应步骤的查询用途摘要；最终 SQL 被改写时按结果列名唯一匹配兜底绑定。最终 SQL 没有绑定结果时自动展开分组与结果卡，避免数据被隐藏。Agent 提示词要求避免不必要的探索查询。Agent 回答统一阅读顺序，避免把工具调用过程文本混入最终答案，自动折叠常见口径与确认要点小节，并要求原样复用已执行 SQL、先核对再输出表格。AI 对话统一为单一助手模式：移除对话/智能体切换；数据问题通过有界只读工具查证并返回真实结果，写 SQL 的请求只返回未执行草稿，回复里的 SQL 不会自动执行。生产连接上的只读工具查询不再弹审批（写/DDL 仍保持现有审批流程与提案确认）；关系型只读 SQL 默认使用 60 秒语句超时（单条查询最多可放宽到 300 秒；ClickHouse 查询跟随同一组统一超时设置）；Agent 单回合默认预算 300 秒（可配置范围 10–1200 秒）。由于一个数据问题通常会产生工具调用与最终回答至少两次模型请求，单次提问的积分消耗会高于合并前的单轮问答流程。旧的自动执行队列、自动修正重试、PostgreSQL 预检、自动执行提示、相关设置（`devbelt.ai.autoRunReadOnlySql`、`autoFixFailedSql`、`preflightReadOnlySql`、`agent.enabled`）与模式切换逻辑一并移除；行内「让 AI 修正」与手动在对话中运行保留。停止原因只在消息内提示一次，不再额外常驻顶部横幅。空会话或切换会话时重置滚动状态，空欢迎页不再显示“回到底部”按钮。
- **MCP 与 AI 查询超时。** MCP 与 AI 对话共用一套只读查询超时配置（`devbelt.ai.agent.queryTimeoutSeconds` 默认 60 秒，`devbelt.ai.agent.queryTimeoutMaxSeconds` 默认 300 秒；旧 `devbelt.mcp.queryTimeoutSeconds` 仅作兼容回退）。ClickHouse AI 只读查询默认改为 60 秒。MCP 支持生产连接只读查询，仍不暴露写/DDL 工具。
- **遥测。** 宿主版本仅解析已登记 VS Code 衍生产品的明确 product.json 字段；未登记宿主或未知字段标记为未获取而非猜测；product.json 临时读取失败时保留上次成功值。
- **扩展入门与元数据。** 更新中英文 README，新增入门引导（walkthrough），清理 Marketplace 关键词，并将 SQL 快捷键限定在 SQL 编辑器内。

## [0.5.3] - 2026-12-13

> 更早版本（0.4.20 及以前）见 [历史更新日志](https://github.com/lang2hong/devbelt/blob/main/docs/历史更新日志.md)。

### English

- **SQL Server `GO` hardening.** Scripts that contain a non-read batch after `GO` now require confirmation on writable connections and are rejected on read-only connections. Agent/MCP read-only checks apply the same batch semantics.
- **Read-only SQL parsing hardening.** Agent, MCP and AI auto-run now use the same scan options, so MySQL backslash escapes and PostgreSQL `E'...'` strings are interpreted consistently. Sensitive-table and selected-table scope checks examine every possible interpretation.
- **Password literal false positive fixed.** Queries where `'password'` is string content are no longer treated as password statements; real password statements are still matched and redacted.
- **AI model access test safety.** Testing a new base URL no longer sends the saved API key to a different address; the dialog asks for a key for the current address.
- **Telemetry.** Foreground-duration reporting is more complete, AI turns are counted separately for server-proxy and bring-your-own-key modes, and diagnostic bundles use the same installation ID as heartbeats and identify. It still does not collect SQL, schema or table names, connection details, model names or endpoints, conversation content, or IP addresses. Heartbeats also report the host product's own version from product.json and keep the VS Code baseline version separate; no user data is added.
- **Setting descriptions.** AI auto-run and Agent descriptions now match actual behavior (production read-only SQL auto-run, agent write switches).

### 中文

- **SQL Server `GO` 加固。** 含 `GO` 且后续批次非只读的脚本，在可写连接上会要求确认，在只读连接上直接拒绝；Agent/MCP 只读检查按同一套批次语义执行。
- **只读 SQL 解析加固。** Agent、MCP 与 AI 自动执行使用同一套扫描选项，MySQL 反斜杠转义与 PostgreSQL `E'...'` 字符串按服务器语义解释；敏感表识别与选表范围检查覆盖所有可能解读。
- **口令字面量误判修复。** `'password'` 作为普通字符串内容时不再被当作口令语句；真实口令语句仍会被识别和脱敏。
- **AI 模型接入测试安全。** 测试新地址时不再把已保存的 Key 发往另一个地址；地址不一致时提示为当前地址填写 Key。
- **遥测。** 前台时长上报更完整，AI 回合按服务端代理与自带 Key 分别计数，诊断包与心跳、identify 使用同一个安装 ID。仍不采集 SQL、库表名、连接信息、模型名或地址、对话内容与 IP 地址。 心跳同时上报宿主产品自身版本（product.json）与 VS Code 基线版本，两者分开展示；不新增用户数据。
- **设置说明修正。** AI 自动执行与 Agent 的说明与真实行为一致（生产只读 SQL 自动执行、Agent 写开关）。

## [0.5.2] - 2026-12-11

### English

- **Brand refresh.** A new D + belt mark now replaces the old database-cylinder icon. The extension icon, activity-bar glyph and website assets share one canonical `brand/` source, with documented size tiers (16/32/128/512), color values and a sync check. No product logic changed.

### 中文

- **品牌图标更新。** 用新的 D + 皮带扣标识替换旧数据库圆柱图标；扩展图标、活动栏单色标和官网资源统一由 `brand/` 母版生成，并补充 16/32/128/512 尺寸梯度、色值与同步校验。无产品逻辑变更。

## [0.5.1] - 2026-12-11

### English

- **Marketplace metadata cleanup.** Removed unsupported competitor and memory claims from the extension README and package description, and documented the verified VS Code-compatible hosts. Antigravity and other compatible hosts may install the extension but are not verified per release; external AI tools such as Devin connect through MCP, not as editor hosts.

### 中文

- **市场文案修正。** 从扩展 README 和包描述中移除无依据的竞品与内存对比，并补充已验证的 VS Code 兼容宿主说明。Antigravity 等其他兼容宿主可安装，但未逐版本验证；Devin 等外部 AI 工具通过 MCP 接入，不属于编辑器宿主支持范围。

## [0.5.0] - 2026-12-11

### English

- **AI DBA Ops Diagnostics.** A read-only DBA/Ops surface for all 10 supported engines: 15 fixed evidence tools, five diagnostic packages (incident, performance, capacity, availability/recovery, security), safe local snapshots and baselines, risk tracking, DBA/owner views, and an entry from a monitoring anomaly into an on-the-spot diagnosis.
- **Evidence-first, read-only by design.** Tools return normalized statement shapes, bounded evidence, rule findings and explicit limitations. No automatic remediation, no continuous collection, and no MCP exposure.
- **Engine-aware Agent boundaries.** Agent mode now receives a matrix-derived note listing available and unavailable ops tools plus fixed external-system boundaries, so it does not claim capabilities the engine lacks.
- **Ordinal activity ranking.** Current activity is now ranked in tiers (blocking, resource-heavy, long-running, other), using the top quarter per resource dimension and an explicit confidence level; SQL Server and PostgreSQL report blocked-session counts without exposing host identities.
- **Operational follow-through.** Diagnostic reports now compare with the latest compatible snapshot, prompt for a baseline on first save, aggregate high-privilege account counts without exposing identities, link findings to the table designer, monitoring and SQL history, and include read-only next steps.
- **Foreground usage time.** Anonymous telemetry now reports per-window foreground active seconds through the existing heartbeat, so admin reporting can show average active time per active install-day without background monitoring.
- **Transactional account emails.** Plan payments, renewals, AI top-ups, admin plan changes and extensions are sent only after the change is saved; callback replays are deduplicated, so the same order or subscription change is not sent twice.
- **Admin subscription email control.** The subscription-change dialog now includes a checked-by-default "email the user" option; unchecking it applies the change without enqueueing a notification.
- **Evidence-boundary hardening.** Statement shapes are withheld when they cannot be safely normalized, critical evidence decides when a result is reported as unknown, snapshot comparison refuses snapshots it cannot read, and SQLite column checks use fixed system catalogs.
- **Ops diagnostics follow-ups.** MongoDB activity keeps the operation id and user, Elasticsearch wait rows hide real node names, ops quick entries are disabled when the Agent timeout is below 35 seconds, and ClickHouse SQL impact reports the start of the observed window.
- **Diagnostics correctness.** Health now reports `unknown` when critical evidence is empty or incomplete, including OceanBase when QPS or slow-query counters are absent. Diagnostic packages propagate a required tool's `unknown` instead of reporting healthy, missing metrics stay `unavailable` rather than 0, and lost snapshot files are pruned together with the baselines that point at them.
- **Reliability fixes.** Transactional emails now claim queued delivery rows correctly, so payment, renewal, top-up and plan-change emails are actually sent. Elasticsearch diagnostics keep their query parameters, read flat task lists and show the real thread-pool node name, and MongoDB log lines are parsed before cleaning.
- **Ops diagnostics correctness follow-up.** A connection without a default database no longer skips schema checks silently, SQL Server backup entries without a finish time are reported as failed, ClickHouse storage and schema reads are scoped to the current database, and the ops panel releases its subscriptions when disposed.
- **Chat answer density.** Ops answers start with a short summary block, default to a 12-line brief with at most three findings/actions, and long answers or tables over eight rows collapse behind an expand control.
- **Agent mode clarity.** The top bar now uses an explicit Chat/Agent switch, Agent mode shows a persistent read-only banner, tool-driven replies carry an Agent step badge, and quick entries show four at a time with a More control.
- **SQL preflight and repair.** Read-only AI queries can optionally run a PostgreSQL EXPLAIN preflight before auto-execution. Failed auto-run SQL can be fixed once and retried when enabled, and inline SQL errors offer "Fix with AI" without executing anything automatically. The two new settings are off by default: `devbelt.ai.preflightReadOnlySql` and `devbelt.ai.autoFixFailedSql`.
- **Type-aware SQL.** Generated SQL now follows the declared column type instead of the column name: text date/time columns use quoted ISO strings or explicit casts, and type errors include a localized hint.
- **Sync failure explanations.** Unlock and initialization state probe failures now show the classified reason with View Logs, re-login, retry, data-check or report actions instead of a generic "state invalid"; error reports include the last redacted diagnostic lines.
- **Statistics answers use tables.** Multi-group, multi-period or multi-metric statistics, comparisons and trends now put a compact Markdown table immediately after the result summary; single-number answers are unchanged.
- **Multi-window sign-in consistency.** Refresh-token rotation, login persistence and logout cleanup are serialized across windows; benign rotation races are retried instead of signing out; a window opened before sign-in adopts the account data scope; the status bar / command palette follow token changes made by another window.
- **Schema health expansion.** Duplicate-index prefixes, PostgreSQL XID age, PostgreSQL sequences, MySQL unused indexes, and PostgreSQL dead-tuple/autovacuum facts are now covered. Rules without a reliable 0.5.0 source were removed or marked planned.
- **Safer evidence handling.** Sensitive-table matches suppress statement shapes; client addresses, node identities, mount paths and replica host names are pseudonymized; Redis ops commands pass a second runtime allowlist.
- **SQL result export fix.** Exports now work for ordinary ad-hoc query results, not only for bound table views.
- **Engine-specific limits.** `db_schema_health` remains partial on MySQL/MariaDB/OceanBase/PostgreSQL/SQL Server/SQLite. ClickHouse falls back to its event counters when the query log is unavailable. OceanBase SQL_AUDIT returns aggregate impact without SQL text for non-SYS tenants. Supported version floors are unchanged.
- **AI Chat sessions are reliable.** Reopening AI Chat starts on a blank window, and only conversations with content appear in history. Asking the same sentence again, including after switching between Chat and Agent, is always kept instead of being dropped. If you close the window mid-answer, the finished steps and the partial answer are saved and marked as interrupted.
- **Agent results survive reopening.** Query result cards, the SQL, and the reason an answer stopped (step, tool-call or time limit) are saved with the conversation, so a reopened answer still shows its table and explains why it is incomplete.
- **Agent stops cleanly and always answers.** Stop and timeout now really cancel the model and the running tool, switching Chat/Agent while generating stops the current reply first, and when the step, tool-call or time limit is reached the Agent writes a conclusion from the evidence it already has and lists what it could not verify.
- **Selected tables apply to the Agent.** When you select tables, the Agent reads data only from them; reading any other table asks you to allow once, allow this turn, or deny. Table structure can still be explored. The table badge and the injected-tables drawer now show the same numbers.
- **Easier to reach message actions.** The copy and edit buttons next to your own messages no longer vanish while you move the mouse towards them.
- **Status bar.** The account and sync entry stays on the left and shows the database icon with `DB`; sync problems switch it to a warning, lock or spinner icon.
- **AI chat history storage.** Conversations now live in one local JSONL file per session instead of extension global state. Old-format chat history is not carried over and is cleared on first open; use `AI: Clear Chat History` to remove the new history.
- **MCP status bar entry removed.** The MCP panel and tree remain, but the status bar is back to `DB` + `AI`; exposed connections, ports and tokens are managed in the MCP panel.
- **MCP connection settings cleaned up.** The exposed-connection list is no longer a Settings item; it is managed by the MCP panel. The deprecated single-connection key is converted automatically and removed from Settings.
- **Local storage moved out of global state.** Query history and audit logs are now JSONL; AI context, ES saved queries, MCP state, operations indexes, feedback read state, connection path overrides and backup schedules are local JSON files. The move happens automatically on first launch and keeps data on the machine. History and audit files are compacted by their configured entry limit as well as by size.
- **Doctor state-size check.** `DevBelt: Run Doctor` now reports the largest extension `globalState` keys by JSON size (key names only, local report, not uploaded).
- **Minimum VS Code 1.100.** The extension now requires VS Code 1.100 (Node 20.19). The MongoDB driver is updated to 7.10.0 to close a critical SRV redirection advisory and a later connection-string error leak; hostless connection strings are rejected. Users on VS Code 1.90–1.99 need to upgrade VS Code first.
- **Email delivery hardening.** SMTP connection, greeting and socket calls now time out, and subscription dates are shown in the China business timezone instead of UTC.

### 中文

- **AI DBA 运维诊断。** 为全部 10 种已支持引擎提供只读 DBA/运维能力：15 个固定取证工具、5 个诊断包（实时故障、性能、容量、高可用恢复、安全）、安全的本地快照与基线、风险跟踪、DBA/负责人视图，以及从监控异常直接进入现场诊断的入口。
- **证据优先、默认只读。** 工具返回归一化语句形状、受限证据、规则命中和明确限制；不自动修复、不做持续采集、不进 MCP。
- **引擎感知的 Agent 边界。** Agent 模式会收到由矩阵生成的能力清单：哪些运维工具可用、哪些不可用，以及固定的外部系统边界，避免宣称引擎不具备的能力。
- **活动分层排名。** 当前活动按“阻塞 / 资源占用高 / 运行时间长 / 其他”分层排序，每个资源维度取前 25%，并给出明确的可信度；SQL Server 与 PostgreSQL 返回阻塞会话计数，不暴露主机身份。
- **运维闭环补强。** 诊断报告自动与最近兼容快照对比，首次保存提示设为基线；账号风险只回高权限账号计数，不暴露账号明细；finding 可直接跳到表设计器、监控和 SQL 历史；报告附带只读下一步。
- **前台使用时长。** 匿名遥测通过现有心跳上报每个窗口的前台活跃秒数，后台可统计每个活跃安装日的平均使用时长；不引入后台监控。
- **交易型账号邮件。** 套餐支付、续费、AI 加油包、管理员改套餐/延长到期时间在变更保存成功后才发送；回调重放会去重，同一订单或订阅变更不会重复发信。
- **订阅变更邮件开关。** 调整套餐弹窗新增默认勾选的“邮件通知用户”；取消勾选后只改订阅，不入邮件队列。
- **证据边界加固。** 无法安全归一化时不输出语句形状；关键证据决定结果是否标为“未知”；遇到无法读取的快照时明确拒绝比较；SQLite 列检查使用固定的系统目录。
- **运维诊断收尾。** MongoDB 活动保留操作 ID 与用户；Elasticsearch 等待信息隐藏真实节点名；智能体超时低于 35 秒时禁用运维快捷入口；ClickHouse SQL 影响返回实际观察窗口的起点。
- **诊断结论正确性。** 关键证据为空或不完整时，健康状态改为 `unknown`，包括 OceanBase 缺少 QPS/慢查询计数的情况；诊断包会把必需工具的 `unknown` 继续上报，不再报 healthy；缺失指标保持 `unavailable`，不再写成 0；快照文件丢失时会连同指向它的基线一起清理。
- **可靠性修复。** 交易邮件现在能正确认领待发行，支付、续费、加油包和套餐变更邮件会真正发出。Elasticsearch 诊断请求不再丢失查询参数，可读取扁平任务列表并显示线程池真实节点名；MongoDB 日志行在清洗前先解析。
- **运维诊断正确性补强。** 连接未设置默认库时不再静默跳过结构检查；SQL Server 没有完成时间的备份记录标为失败；ClickHouse 存储与结构读取按当前库过滤；运维面板销毁时释放订阅。
- **回答密度。** 运维回答以简短摘要开头，默认控制在 12 行、最多 3 条发现/下一步；超长回答和超过 8 行的表格默认折叠，可展开查看。
- **Agent 模式更明确。** 顶栏改为“对话 / Agent”两态开关；Agent 开启时显示只读提示条，工具回答带 Agent 步数角标；快捷入口默认只显示 4 个，其余收进“更多”。
- **SQL 预检与修复。** AI 的只读查询在自动执行前可选择先跑 PostgreSQL EXPLAIN 预检；开启后，自动执行失败的 SQL 可以自动修正并重试一次，行内 SQL 报错也提供「用 AI 修复」，不会自动执行。两个新设置默认关闭：`devbelt.ai.preflightReadOnlySql`、`devbelt.ai.autoFixFailedSql`。
- **按声明类型生成 SQL。** 生成 SQL 时按列的声明类型写字面量，不再从列名猜类型：文本日期/时间列使用带引号的 ISO 字符串或显式转换；类型错误会附带本地化提示。
- **同步失败说明。** 解锁/初始化的状态探测失败不再统一显示“状态无效”，而是给出分类原因，并提供查看日志、重新登录、重试、检查数据或反馈等操作；错误报告会附带最近脱敏诊断行。
- **统计回答带表格。** 多分组、多周期或多指标的统计、对比和趋势回答，会在结果摘要后立即给出一张紧凑 Markdown 表；单个数字的回答不变。
- **多窗口登录态一致性。** 跨窗口的 refresh token 轮换、登录落盘与登出清理改为串行；良性轮换竞态会重试而不是登出；登录前已打开的窗口会切换到账号数据作用域；状态栏 / 命令面板会跟随其他窗口的 token 变化。
- **结构健康扩展。** 新增重复索引前缀、PostgreSQL XID 年龄、PostgreSQL 序列、MySQL 未使用索引，以及 PostgreSQL 死元组/autovacuum 事实。没有可靠 0.5.0 数据源的规则已移除或标记为计划中。
- **更安全的证据处理。** 命中敏感表时不输出语句形状；客户端地址、节点标识、挂载路径和副本主机名假名化；Redis ops 命令增加运行时二次白名单。
- **SQL 查询结果导出修复。** 普通临时查询结果也可以导出，不再只支持绑定表视图。
- **引擎边界。** MySQL/MariaDB/OceanBase/PostgreSQL/SQL Server/SQLite 的 `db_schema_health` 仍为部分检查；ClickHouse 在查询日志不可用时回退到事件计数器；OceanBase 非 SYS 租户只返回 SQL_AUDIT 聚合影响，不返回 SQL 文本；支持版本下限不变。
- **AI 对话会话更可靠。** 重新打开 AI 对话是空白窗口，历史里只保留有内容的会话；同一句话再问一次（包括在对话与智能体之间切换后）一定会保存，不再被丢弃；回答过程中关闭窗口，已完成的步骤和写了一半的回答会保存并标注“已中断”。
- **智能体结果重开后还在。** 查询结果卡、SQL 以及回答停下的原因（步数、工具调用或时间上限）会随会话保存，重新打开后仍能看到表格，并知道为什么回答不完整。
- **智能体能干净地停止，并且总会给出回答。** 停止和超时会真正中止模型与正在运行的工具；生成中切换对话/智能体会先停止当前回复；到达步数、工具调用或时间上限时，智能体会基于已查到的证据写出结论，并列出没来得及验证的部分。
- **选中的表对智能体生效。** 选中表后，智能体只读取这些表的数据；要读取其他表时会询问“允许一次 / 允许本轮 / 拒绝”，表结构仍可浏览。顶部的表数量徽标与“实际注入的表”抽屉现在显示一致的数字。
- **消息操作更容易点到。** 自己消息旁边的复制、编辑按钮，在鼠标向它们移动的过程中不再消失。
- **状态栏。** 账号与同步入口保持在左侧，显示数据库图标和 `DB`；同步异常时切换为警告、锁定或转圈图标。
- **AI 对话历史存储。** 会话改为每个对话一个本地 JSONL 文件，不再写入扩展 globalState。旧格式历史不会带过来，首次打开新版 AI 对话时清空；可用 `AI: 清空对话历史` 删除新历史。
- **MCP 状态栏入口移除。** MCP 面板和树视图保留，状态栏恢复为 `DB` + `AI`；暴露连接、端口和令牌都在 MCP 面板管理。
- **MCP 连接设置清理。** 暴露连接列表不再出现在设置页，由 MCP 面板管理；废弃的单连接键会自动转换并从设置页移除。
- **本地存储移出 globalState。** 查询历史、审计日志改为 JSONL；AI 上下文、ES 保存查询、MCP 状态、运维索引、反馈已读水位、连接路径覆盖和备份计划改为本地 JSON 文件。首次启动自动完成，数据仍只在本机。历史和审计文件除了大小上限，也会按配置条数压缩。
- **Doctor 体积检查。** `DevBelt: 运行 Doctor` 增加扩展 globalState 最大键的 JSON 体积报告（只显示键名，本地报告，不上传）。
- **最低支持 VS Code 1.100。** 扩展最低要求提升到 VS Code 1.100（Node 20.19）；MongoDB 驱动升级到 7.10.0，修复 SRV 重定向的 critical 安全问题以及后续连接串错误泄露；没有主机名的连接串会被拒绝。VS Code 1.90–1.99 用户需要先升级 VS Code。
- **邮件投递加固。** SMTP 连接、握手和发送增加超时；订阅日期按中国业务时区显示，不再按 UTC 出现早一天。

## [0.4.26] - 2026-12-04

### English

- **OceanBase (MySQL mode) support.** OceanBase is now an independent engine with connection management, schema browsing, SQL execution, text `EXPLAIN`, table design, schema compare/sync, cross-device connection sync, AI Chat/Agent read-only tools, MCP tools and plan entitlements. Minimum supported version is 4.2; 4.4.2 is verified in CI.
- **SQL Server parameterized queries.** A unified parameter contract now covers SQL Server across query execution, row editing, previews and AI/MCP tools, so values are sent as parameters instead of being spliced into SQL.
- **SQL Server schema compare and sync.** Compare and synchronize tables, columns, indexes, constraints and comments, including stable ordering and single-connection metadata reads; schema-sensitive DDL is gated by the target version profile.
- **AI Chat, rebuilt for daily use.** Theme-aware cards and code surfaces, sticky result summaries, business-readable column aliases, explicit field notes, and an answer contract that separates physical columns, derived metrics and ambiguous business concepts. Data questions now lead with the conclusion; SQL and evidence stay below and can be expanded.
- **AI Chat Agent visibility and reliability.** The top bar shows whether Agent mode is on, production approvals are surfaced in Chat, and the app no longer re-runs SQL that Agent tools already executed. Regenerate is blocked while generating or while the input still contains an unsent draft, so it no longer looks unresponsive.
- **Real Agent results and safer charts.** Agent query results are bound to the SQL block as a collapsible “actual result” card, the 100-row notice only appears when the cap is actually reached, and bar charts now support negative values with a proper zero baseline.
- **Minimum VS Code 1.90.** The extension now requires VS Code 1.90 (Node 20) and CI uses the same Node 20 runtime.

### 中文

- **OceanBase（MySQL 模式）支持。** OceanBase 成为独立引擎，覆盖连接管理、结构浏览、SQL 执行、文本 `EXPLAIN`、表设计、结构对比/同步、跨设备连接同步、AI Chat/Agent 只读工具、MCP 工具与套餐权益。最低支持 4.2，CI 已验证 4.4.2。
- **SQL Server 参数化查询。** 统一参数契约覆盖 SQL Server 的查询执行、行编辑、表预览以及 AI/MCP 工具，值以参数发送，不再拼进 SQL 文本。
- **SQL Server 结构对比与同步。** 支持表、列、索引、约束和注释的对比与同步，包含稳定排序与单连接元数据读取；受版本影响的 DDL 按目标版本画像判断。
- **AI Chat 日常使用体验重做。** 卡片与代码块全面适配主题；结果摘要吸附在顶部；支持业务别名与字段说明；回答契约区分物理字段、派生指标和模糊业务概念。数据问题默认先给结论，SQL 与证据放在下方，可随时展开。
- **AI Chat Agent 可见性与可靠性。** 顶栏明确显示 Agent 是否开启；生产审批会在对话中提示；Agent 工具已执行的 SQL 不再被二次执行。生成中或输入框还有未发送草稿时不会静默重新生成，避免看起来“无响应”。
- **Agent 真实结果与更稳的图表。** Agent 查询结果会以可折叠的“真实执行结果”卡绑定到 SQL 块；只有真正达到 100 行上限时才提示限制；柱状图支持负值并按 0 轴上下绘制。
- **最低支持 VS Code 1.90。** 扩展最低要求提升到 VS Code 1.90（Node 20），CI 使用同一 Node 20 运行时。

## [0.4.25] - 2026-12-02

### English

- **Telemetry: install channel and product health.** The anonymous daily heartbeat now records the install channel (Marketplace / Open VSX / other / unknown), remote type, UI language, feature adoption, safety events (read-only blocks, production guards, approvals), error categories, latency and result-size buckets. It contains only fixed enums and counters; no SQL, schema/table names, hosts, paths, error messages or stack traces.
- **Structured error attribution.** Errors now carry the exact extension version at occurrence, driver/SQLSTATE code, phase, engine, operation and reproduction flags (read-only, production, SSH, TLS, MCP). The server computes a version-independent fingerprint for cross-version comparison, and the admin console shows error fingerprints with version distribution and affected installs. No messages, stacks or SQL.
- **Usage counters stay current.** The daily heartbeat now resends when accumulated usage changes (at most 8 extra times per day, 10 minutes apart) instead of only at activation/first connection, so query/error/AI counts are not lost.
- **Local Doctor.** "DevBelt: Run Diagnostics" checks the local runtime, remote type and recent error codes, then maps them to actionable suggestions (auth, port, TLS, permissions) without connecting to databases or uploading anything.
- **Manual diagnostic bundle.** "DevBelt: Generate Diagnostic Bundle" collects environment details and recent logs, shows a redacted preview, and uploads only after explicit confirmation. The server keeps bundles for 30 days and only platform admins can read them; logs are never uploaded automatically.

### 中文

- **遥测：安装渠道与产品健康。** 匿名日心跳新增安装渠道（Marketplace / Open VSX / 其他 / 未知）、远程类型、界面语言、功能采用、安全事件（只读拦截、生产保护、审批）、错误类别、耗时与结果集分桶。只包含固定枚举与计数；不含 SQL、库表名、主机、路径、错误消息或堆栈。
- **结构化错误归因。** 错误现在携带发生时的精确扩展版本、驱动码/SQLSTATE、阶段、引擎、操作与复现开关（只读、生产、SSH、TLS、MCP）；服务端计算与版本无关的指纹，管理端按指纹展示版本分布与影响安装数。不含 message、堆栈或 SQL。
- **使用计数及时上报。** 当天累计的功能/错误计数变化后会补发（每天最多 8 次、间隔 10 分钟），不再只在激活/首次连接时发送，避免查询、错误和 AI 计数丢失。
- **本地诊断。** 命令「DevBelt: 运行诊断」检查本地运行时、远程类型与最近错误码，并映射为认证、端口、TLS、权限等可操作建议；不自动连接数据库、不上传。
- **手动诊断包。** 命令「DevBelt: 生成诊断包」会收集环境信息与最近日志，展示脱敏后的预览，用户明确确认后才上传。服务端保留 30 天，仅平台管理员可读；日志不会自动上传。

## [0.4.24] - 2026-12-02

### English

- **Repacked release.** Same features as 0.4.23, rebuilt with the corrected embedded changelog and the normal three-package split (win32-x64 / win32-arm64 / universal). No functional changes; 0.4.23 remains available.

### 中文

- **重新打包发布。** 功能与 0.4.23 相同，修正内嵌 changelog 并按正常三平台分包（win32-x64 / win32-arm64 / 通用）重新构建；无功能变更，0.4.23 仍保留。

## [0.4.23] - 2026-12-02

### English

- **Long-idle sessions recover automatically.** SQL sessions idle for over 30 seconds are probed with a short `SELECT 1`; a stale socket after sleep/restart is discarded and reconnected instead of failing with “connection is in closed state”.

- **AI Chat Agent read-only loop.** While Agent mode is on, a single user message can trigger an in-turn loop that inspects schema, runs bounded read-only queries, observes results and answers the original intent across relational engines, ClickHouse, Redis, Elasticsearch and MongoDB. With Agent mode off, Chat is plain Q&A and runs no tools; switching it off also aborts an in-flight agent turn. Writes and DDL remain approval-gated. Read-only query results are sent to the selected AI provider, with bounded rows/cells; sensitive columns are masked by default.

- **ClickHouse Agent safety.** Chat queries are fixed to the selected database, results carry the untrusted envelope, row values are capped per cell and per result with the same limits as SQL tools, and cancelling a turn also cancels the running query.

- **AI Chat code-block folding.** Every non-streaming code block now has a top-right fold control, including short SQL blocks of 16 lines or fewer; long blocks still preview the first 16 lines.

- **Production read-only approval batching.** The first read-only query in an Agent turn can allow the remaining read-only queries for that turn; writes/DDL still ask every time, and the grant resets per turn/connection.

- **AI Chat Agent progress and result hierarchy.** Live steps sit below reasoning and above the answer, showing only the latest three with an expandable, scrollable full list; finished turns keep a compact execution log. Each query carries a short intent, and data answers start with a highlighted result-summary callout.

- **AI Chat execution log.** Agent turns keep a collapsible execution log with each tool call's redacted SQL, status, duration and row summary; final answers end with a short result summary.

- **ClickHouse support.** Connect over HTTP/HTTPS, browse databases and tables, run read-only queries, cancel, preview tables, export current page or full table (CSV/JSON/TSV/XML/XLSX streaming), use MCP read-only tools with sensitive-column and common-alias redaction, monitoring (manual entry; Agent proposal follows), AI schema/auto-run and text `EXPLAIN PLAN`. AST allowlist and canonical SQL keep writes and `FORMAT`/`SETTINGS` out. SSH + HTTP is verified by the probe; SSH + HTTPS remains refused because the driver cannot override the TLS server name.

### 中文

- **长空闲连接自动恢复。** SQL 会话空闲超过 30 秒会先做一次短 `SELECT 1` 探活；休眠/重启后失效的 socket 会被丢弃并重连，不再直接报 “connection is in closed state”。

- **AI Chat Agent 只读循环。** 只有 Agent 模式开启时，用户一句话才会触发内部循环：查看结构、执行有界只读查询、观察结果并按原意图回答，覆盖关系型引擎、ClickHouse、Redis、Elasticsearch 和 MongoDB。Agent 关闭后普通 Chat 不再执行任何工具；关闭时也会中止在途 Agent 回合。写入和 DDL 仍必须审批。只读查询结果会发送给所选 AI 提供方，行数/单元格有上限；敏感列默认脱敏。

- **ClickHouse Agent 安全。** Chat 查询固定在当前库，结果统一标记为不可信数据；行值按单元格和单次结果设上限（与 SQL 工具一致）；停止本轮也会取消在途查询。

- **AI Chat 代码块折叠。** 所有非流式代码块右上角都可收起，包括 16 行以内的短 SQL；长代码仍默认预览前 16 行。

- **生产只读审批批量授权。** Agent 回合内首次只读查询可授权本轮后续只读查询；写入/DDL 仍逐条确认，授权按回合/连接重置。

- **AI Chat Agent 过程与结果层级。** 实时步骤位于思考下方、回答上方，只显示最近 3 条、可展开滚动；结束后保留紧凑执行记录。每条查询带一句意图，数据回答以高亮的结果摘要开头。

- **AI Chat 执行记录。** Agent 回合保留可折叠的执行记录，包含每次工具调用的脱敏 SQL、状态、耗时和行数摘要；最终回答会给出简短结果总结。

- **ClickHouse 支持。** 支持 HTTP/HTTPS 连接、库表浏览、只读查询、取消、表预览、当前页/全表导出（CSV/JSON/TSV/XML/XLSX 流式）、MCP 只读工具（敏感列与常见别名脱敏）、监控（手工入口；Agent 提案后续）、AI schema/自动执行与文本 `EXPLAIN PLAN`。AST 白名单与 canonical SQL 阻止写入及 `FORMAT`/`SETTINGS`；SSH + HTTP 已通过探针验证；SSH + HTTPS 因驱动无法覆盖 TLS 主机名而明确拒绝。

## [0.4.22] - 2026-11-28

### English

- **MariaDB is now a first-class engine.** Create MariaDB connections directly (10.11 / 11.4 / 11.8 / 12.3 LTS); the tree, status panel, plans and MCP treat it as MariaDB while the engine reuses the MySQL implementation. Existing MySQL-type connections that are actually MariaDB are detected and can be switched with one click.
- **Browse and manage sequences.** A Sequences category lists MariaDB sequences with start/increment details; view the definition, create from a template, or delete with confirmation. `NEXT VALUE FOR`, `NEXTVAL` and `SETVAL` count as writes for read-only and AI auto-run.
- **Real execution plans on MariaDB.** The plan panel uses `ANALYZE FORMAT=JSON` for actual execution and understands MariaDB's filesort and temporary-table nodes.
- **Safer MariaDB specifics.** JSON columns stay text end-to-end; `ed25519` accounts fail with an actionable message instead of a driver TODO.
- **Connection details.** Reveal a saved password on demand in the edit form; copy connection info from the tree or form — summary without password by default, full connection string only after confirmation.
- **Anonymous engine statistics.** Heartbeats can include which engines were used that day (fixed enum; never hosts, databases, users or SQL). Controlled by the existing telemetry settings.
- **MCP and AI.** MariaDB connections can be exposed over MCP and used as AI schema context like MySQL.

> MariaDB connections require 0.4.22 or later to sync across devices.

### 中文

- **MariaDB 成为独立引擎。** 新建连接可直接选择 MariaDB（10.11 / 11.4 / 11.8 / 12.3 LTS）；连接树、状态面板、执行计划和 MCP 都按 MariaDB 展示，底层复用 MySQL 实现。已有的 MySQL 类型连接如果实际是 MariaDB，会自动识别并提示一键改为 MariaDB。
- **序列可浏览、可管理。** 连接树新增「序列」分类，显示起始值与步长；可查看定义、按模板新建、确认后删除。`NEXT VALUE FOR`、`NEXTVAL`、`SETVAL` 按写入处理，只读连接与 AI 自动执行都会拒绝。
- **MariaDB 实际执行计划。** 计划面板用 `ANALYZE FORMAT=JSON` 获取真实行数与耗时，并识别 MariaDB 的 filesort 与临时表节点。
- **MariaDB 细节处理。** JSON 列全程按文本处理；`ed25519` 账号会得到可操作的提示，而不是驱动的 TODO 报错。
- **连接信息。** 编辑连接时可按需显示已保存密码；连接树或表单可一键复制连接信息——默认不含密码，含密码连接串需二次确认。
- **匿名引擎统计。** 心跳可携带当天使用过的数据库类型（固定枚举，不含主机、库名、用户名或 SQL），受现有遥测开关控制。
- **MCP 与 AI。** MariaDB 连接可以像 MySQL 一样通过 MCP 暴露，并作为 AI schema 上下文。

> MariaDB 连接需要 0.4.22 及以上版本才能在设备间同步。

## [0.4.21] - 2026-11-27

### English

- **AI is now DevBelt AI.** The AI entry points (chat, agent, explain/optimize, MCP) now use the DevBelt AI name; behavior is unchanged.
- **Start with a sample database.** Run **Try Sample Database** from the command palette or the empty connection tree to open a bundled SQLite sample (customers, products, orders). You can run queries and ask AI about the schema without configuring MySQL or PostgreSQL first. The sample connection is local-only: it does not sync to other devices and does not count toward your saved-connection limit.
- **Safety is visible where it matters.** Production connections show a **Production read-only · 10s** badge in AI Chat. When AI auto-runs a query, the running indicator also states: read-only auto-run, 10s timeout, writes/DDL never auto-run.
- **AI Error Doctor.** When a query fails, click **Explain & fix** to get a plain-language cause and a corrected SQL, compare the original and fixed statements, then apply the fix to the editor or run it. Nothing runs automatically; if AI cannot produce a usable fix, it falls back to the existing AI diagnose flow.
- **MCP setup guide.** The MCP config page now walks through exposing a connection, choosing Cursor / Claude / VS Code or another client, and copying the generated config. Tokens stay read-only and can be revoked at any time.

### 中文

- **AI 统一为 DevBelt AI。** 对话、Agent、解释/优化、MCP 等入口统一使用 DevBelt AI 名称，功能行为不变。
- **内置示例库，打开就能用。** 命令面板或空连接树的「试用示例库」会打开内置 SQLite 示例库（customers / products / orders）。不用先配 MySQL 或 PostgreSQL，就能运行查询、让 AI 解释表结构。示例连接只在本机使用：不参与跨设备同步，也不占用保存连接配额。
- **安全模式只在关键处出现。** 生产连接在 AI Chat 顶栏显示「生产只读 · 10s」徽标；AI 自动执行查询时，执行中指示会同时说明：只读自动执行、10 秒超时、写/DDL 不自动执行。
- **AI 报错修复。** SQL 报错时点「解释并修复」，会得到原因和修复后的 SQL；可以对比原 SQL 与修复 SQL，再应用到编辑器或直接运行。不会自动执行；AI 无法给出可用修复时，回退到原有「AI 诊断」。
- **MCP 接入指引。** MCP 配置页增加三步说明：启动连接、选择 Cursor / Claude / VS Code 等客户端、生成并复制配置。token 仍是只读、可随时撤销。
