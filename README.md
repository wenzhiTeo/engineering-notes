# Engineering Notes

Curated engineering notes, command snippets, and troubleshooting playbooks across Python, Django, PostgreSQL, Docker, Elasticsearch, Git, WSL2, and frontend tooling.

> 日常开发过程中沉淀的技术笔记、排错速查与常用命令集（涵盖 11 个主题、共 19 篇）。

---

## Topics Overview

| Category | Notes | Highlights |
| :--- | :---: | :--- |
| [Python](#python-5) | 5 | Dependency pinning, PDB debugging, Docker/Redis test runners, class vs. instance dispatch, variable interpolation |
| [Django & DRF](#django--drf-4) | 4 | Migrations & Postgres permissions, Redis in Docker, dynamic Admin choices, custom DRF arguments |
| [Database & Search](#database--search-2) | 2 | PostgreSQL Docker shell/backup/restore, Elasticsearch `ESTestCase` & index operations |
| [Docker & WSL2](#docker--wsl2-3) | 3 | `docker-compose` patterns, Windows WSL2 + SSH + Docker setup, virtual disk compaction |
| [Git & GitHub](#git--github-2) | 2 | `revert`, `cherry-pick` base swaps, Windows submodule checkout |
| [Frontend, JS & Apollo](#frontend-javascript--apollo-3) | 3 | Node version management, combined debounce/throttle utility, Apollo config cache inspection |

---

## Full Index

### Python (5)
- [Environment_and_Dependencies.md](Python/Environment_and_Dependencies.md) — Package version pinning & dependency management · 包版本指定与依赖管理
- [Python PDB.md](Python/Python%20PDB.md) — Common PDB debugger commands · PDB 调试器常用命令
- [Test Related.md](Python/Test%20Related.md) — Running tests in Docker, targeted cases, loop runs & Redis tests · Docker 下跑测试与 Redis 测试
- [same function different logic for class & instance.md](Python/same%20function%20different%20logic%20for%20class%20%26%20instance.md) — Dispatching distinct logic on class vs. instance calls · 类调用与实例调用走不同逻辑
- [Python simple variable inserter.md](Python/Python%20simple%20variable%20inserter.md) — Lightweight variable interpolation helper · 变量插值工具

### Django & DRF (4)
- [Migration Related.md](Django/Migration%20Related.md) — Permissions, PostgreSQL access & migration status checks · 权限、Postgres 访问与 migration 检查
- [redis_related.md](Django/redis_related.md) — Accessing Redis inside Docker, keyspaces & `django-redis` · Docker 内 Redis 访问与键空间
- [Dynamic Django Admin.md](Django/Dynamic%20Django%20Admin.md) — Dynamically populating Django Admin choices · Admin 动态添加 choice
- [DRF custom argument.md](Django%20Rest%20Framework/DRF%20custom%20argument.md) — Passing custom arguments in Django REST Framework · DRF 自定义参数

### Database & Search (2)
- [postgres_related.md](Database/postgres_related.md) — Docker Postgres shell, port exposure, diagnostics & backup/restore · Docker DB 终端、分析与备份恢复
- [Elasticsearch Relevant.md](Elasticsearch/Elasticsearch%20Relevant.md) — Default query size, `ESTestCase`, fixes & index deletion · 默认 size、`ESTestCase` 与索引操作

### Docker & WSL2 (3)
- [docker-compose-yml.md](Docker/docker-compose-yml.md) — `docker-compose` configuration patterns · `docker-compose` 常用配置
- [Window WSL2 Development Setup.md](WSL2/Window%20WSL2%20Development%20Setup.md) — WSL2 dev environment, SSH & Docker setup · WSL2 开发环境、SSH 与 Docker 搭建
- [Clean virtual disk.md](WSL2/Clean%20virtual%20disk.md) — Reclaiming WSL2 virtual disk space (`vhdx`) · 清理虚拟磁盘释放空间

### Git & GitHub (2)
- [git technique.md](Git%20or%20Github/git%20technique.md) — `revert`, moving files & rebasing via `cherry-pick` · revert、移动文件与 cherry-pick 换 base
- [Window pull Linux code.md](Git%20or%20Github/Window%20pull%20Linux%20code.md) — Pulling Linux submodules cleanly on Windows · Windows 拉取 submodule

### Frontend, JavaScript & Apollo (3)
- [Node.md](Frontend/Node.md) — Switching Node.js versions · Node 版本切换
- [Debounce throttle combination function.md](Javascript/Debounce%20throttle%20combination%20function.md) — Combined debounce + throttle helper · 防抖与节流组合函数
- [Apollo Related.md](Apollo/Apollo%20Related.md) — Inspecting Apollo config center cache state · Apollo 配置中心缓存状态查看

---

## Structure

- Organized by technology topic; each note targets a single concrete problem or command playbook.
- Kept concise (snippets + brief commentary) for fast lookup during day-to-day debugging.
