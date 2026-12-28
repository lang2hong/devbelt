# DevBelt - AI Database Client for VS Code

**Database work, back in one window.**

[![Open VSX](https://img.shields.io/open-vsx/v/lang2hong/devbelt-db-client?label=Open%20VSX)](https://open-vsx.org/extension/lang2hong/devbelt-db-client)

English | [简体中文](https://github.com/lang2hong/devbelt/blob/main/README.zh-CN.md)

DevBelt is a multi-database client for VS Code and compatible editors, with first-class MySQL and PostgreSQL support. Use its SQL editor, result grids, schema tools and AI assistance to query, design, diagnose and monitor your databases without leaving the editor. It also connects to SQL Server, SQLite, MariaDB, OceanBase, ClickHouse, Redis, Elasticsearch and MongoDB. DevBelt AI generates and explains SQL with your schema in context, and it never changes data or schema without your approval. The interface is available in English and Chinese.

![DevBelt SQL workspace](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/01-sql-workbench.png)

**Install**: [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=lang2hong.devbelt-db-client) · [Open VSX](https://open-vsx.org/extension/lang2hong/devbelt-db-client) · [Download VSIX](https://github.com/lang2hong/devbelt/releases/latest)

```bash
code --install-extension lang2hong.devbelt-db-client
```

## Quick start

1. Install DevBelt and reload the window.
2. Run **DevBelt: Try Sample Database** from the Command Palette. It opens a built-in sample database together with a ready-made query file, so you can try DevBelt before configuring a connection.
3. Place the cursor on a statement and press `Ctrl+Enter`. The result opens in a grid where you can filter, sort and edit.
4. Connect your own databases with **DevBelt: Add Connection**.

## Why DevBelt

- **One window, ten databases.** MySQL, MariaDB, OceanBase (4.2+, MySQL mode), ClickHouse, PostgreSQL, SQL Server, SQLite, Redis, Elasticsearch and MongoDB share connections, tabs and security settings.
- **Built for the editor.** Run the current statement or a selection, cancel long queries, work with several result grids, and use completion and shortcuts that follow VS Code conventions.
- **AI with boundaries.** DevBelt AI reads schemas and queries data. Reads are bounded, and no data or schema change runs without your approval.
- **Read-only DBA diagnostics.** Ask in natural language and the Agent checks slow queries, large tables, index suggestions and security posture without changing anything.
- **Your data stays yours.** Passwords and keys live in the system keychain, sync is readable only by you, and production protection, read-only mode and masked export are built in.

## One window, ten databases

| Type | Databases | What you can do |
|---|---|---|
| Relational | MySQL · MariaDB · OceanBase (MySQL mode) · PostgreSQL · SQL Server · SQLite | Queries, result grids, table designer, execution plans, import and export |
| Analytical (read-only) | ClickHouse | Queries, result grids, execution plans, browsing and export |
| Cache and search | Redis · Elasticsearch | Browse keys and documents, edit values, use the CLI and the query consoles |
| Document | MongoDB | Collections and indexes, paging, aggregation, change streams, GridFS |

One account, one set of shortcuts, one activity record.

## Query, schema and insight

![Relationship diagram](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/02-er-diagram.png)

- **Query and results**: connection groups, SSH tunnels, formatting, execution and cancellation, several result grids, filtering, sorting, paging and controlled editing.
- **Import and export**: CSV, JSON, XML, XLSX and SQL, plus database-to-database transfer and optional masked export.
- **Schema tools**: table designer, schema comparison, SQL preview and data dictionary. Relationship diagrams are part of Pro.
- **Insight**: visual execution plans, risk hints, index suggestions, slow-query analysis and warnings for risky statements.
- **Backup and test data**: scheduled backups, restore and mock data generation.

## DevBelt AI: it reads the data, you make the call

![DevBelt AI with charts](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/05-ai-chat.png)

- **Natural-language queries**: generate, explain, optimize and diagnose SQL with the relevant schema in context.
- **One AI assistant**: ask a data question and it inspects the schema, runs bounded read-only queries and summarizes real results; ask for SQL and it returns an unexecuted draft you can run.
- **No automatic commits**: a reversible data change such as UPDATE or DELETE first runs in a transaction that is rolled back (tables with triggers are skipped); INSERT and REPLACE only get a static check because auto-increment and sequence values are not rolled back, and a schema change is only checked. The real execution happens after you approve it in a native dialog.
- **You control execution**: SQL in replies is never run automatically; writes and DDL still require your confirmation.
- **Result charts**: bar, line, area, pie, stacked and horizontal bar.
- **Bring your own model key**: use your own key or the hosted proxy. Keys stay in the system keychain.
- **MCP (Pro)**: expose read-only queries to Claude, Cursor and other AI clients.

DevBelt AI requires signing in, whether you use the hosted proxy or your own key.

## Redis, Elasticsearch and MongoDB

![Redis key browser](https://raw.githubusercontent.com/lang2hong/devbelt/main/resources/screenshots/03-redis.png)

- **Redis**: standalone, Cluster and Sentinel, SSH and TLS, a key tree, paging, five common data types, Stream consumer groups and a CLI.
- **Elasticsearch**: HTTP/HTTPS, Basic and API key authentication, TLS/SSH, cluster and index browsing, mappings, settings and aliases, and query and REST consoles.
- **MongoDB**: `mongodb://` and Atlas, collections and indexes, `_id` paging, read-only aggregation, EJSON/JSONL, Change Streams, batch transactions and GridFS.

DevBelt AI uses read-only operations for all three and does not send values or document contents to the model by default. For SQL and ClickHouse queries, the assistant's read-only tools send query rows to the AI provider you chose; row and cell counts are limited and sensitive columns are masked by default.

## Monitor and alerts

- **Three check types**: table row count, a key metric or new data.
- **AI proposes, you confirm**: monitoring tasks arrive as cards, and you choose the interval and the alert condition.
- **Background checks**: each task keeps its chart, check history, next check time and failure count.
- **One executor**: when several VS Code windows are open, only one of them runs the checks. Switching accounts pauses them.

## Free and Pro

**Free**: all ten databases for local use, queries and result grids, and a basic DevBelt AI allowance. Local database use needs no account; DevBelt AI requires signing in.

**Pro**: encrypted cross-device sync, relationship diagrams, connection profile export, MCP read-only queries, and higher device, connection and AI limits.

See the [plans page](https://devbelt.l2hi.com/en/plans) for exact limits.

## Privacy

- Connection passwords, model keys and authenticator secrets are stored in your operating system's secure storage.
- Cross-device sync is optional and end-to-end encrypted. The server stores ciphertext only.
- Production protection, read-only mode, write activity records and masked export are built in.
- Usage telemetry is on by default and can be turned off at any time. It never includes SQL, schema or table names, hosts, paths, error messages or IP addresses. See [privacy and telemetry](https://devbelt.l2hi.com/en/db/docs/privacy).

## FAQ

**Is DevBelt free?**
Local use is free and needs no account. Pro adds cross-device sync, relationship diagrams, connection export, MCP and higher limits. DevBelt AI requires signing in.

**Will the AI change my data?**
Not unless you approve it. Read-only queries run within step, row and time limits. A reversible data change such as UPDATE or DELETE first runs in a transaction that is rolled back; INSERT and REPLACE only get a static check because auto-increment and sequence values are not rolled back; a schema change is only checked. The real execution happens only after you approve it in a native dialog.

**Do I need to install anything else?**
No separate runtime is needed: drivers ship with the extension. SSH tunnels use your local `ssh` client, and SQLite on macOS and Linux uses the `sqlite3` command line tool (it is bundled on Windows).

**Which editors can I use it in?**
VS Code 1.100.0 or later. DevBelt is verified on VS Code, Cursor, VSCodium and Windsurf. Other compatible hosts such as Antigravity can install it but are not verified for every release. Telemetry reports host versions only for registered VS Code distributions and known version fields; unregistered forks such as Gitpod and Eclipse Theia are reported as unavailable instead of being guessed.

**Where are my passwords stored?**
In your operating system's secure storage. They are never included in telemetry, and the sync server only receives encrypted copies.

**Can I use my own AI model key?**
Yes. Bring your own key or use the hosted proxy. The key is kept in the system keychain. Signing in is required either way.

**How does the MCP server work?**
DevBelt includes an MCP server that lets external AI clients such as Cursor and Claude run read-only queries. It is part of Pro, and production connections are available in read-only mode.

## Install and requirements

| Channel | Best for |
|---|---|
| [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=lang2hong.devbelt-db-client) | VS Code and compatible editors such as Cursor and Windsurf |
| [Open VSX](https://open-vsx.org/extension/lang2hong/devbelt-db-client) | VSCodium, Gitpod and Eclipse Theia |
| [GitHub Releases](https://github.com/lang2hong/devbelt/releases/latest) | Offline VSIX |

- VS Code 1.100.0 or later, on Windows, macOS or Linux.
- SSH tunnels need a local `ssh` client. SQLite on macOS and Linux needs the `sqlite3` command line tool.

### Keyboard shortcuts

Windows and Linux keys are shown. On macOS, use `Cmd` in place of `Ctrl`.

| Action | Shortcut |
|---|---|
| Run the current statement or selection | `Ctrl+Enter` |
| Run all statements | `Ctrl+Shift+Enter` |
| Show the execution plan | `Ctrl+Shift+E` |
| Search database objects | `Ctrl+Alt+F` |
| Search connections | `Ctrl+Alt+C` |
| Generate SQL from a selection with AI | `Alt+A` |

## Learn more

- [Documentation](https://devbelt.l2hi.com/en/db/docs)
- [Changelog](https://github.com/lang2hong/devbelt/blob/main/CHANGELOG.md)
- [Report an issue](https://github.com/lang2hong/devbelt/issues)
- [Plans and Pro](https://devbelt.l2hi.com/en/plans)

MIT License · © DevBelt
