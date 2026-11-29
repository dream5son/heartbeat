# Docker 部署

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `deploy/Dockerfile` | 镜像构建：Python 3.12-slim + gunicorn，源码以 editable 模式安装 |
| `deploy/docker-compose.yml` | 单机编排：端口、卷挂载、健康检查 |
| `deploy/config.env` | **应用运行配置**（数据库、时区、token、SMTP 等），以只读方式挂载到容器内 `/app/.env`，启动时被 `python-dotenv` 自动读取 |
| `deploy/gunicorn.conf.py` | gunicorn 配置，并在 master 的 `when_ready` 钩子中启动每分钟巡检调度器 |
| `deploy/export/` | 宿主机持久化目录：`data/` 存 SQLite，`log/` 存应用与 gunicorn 日志 |

> 构建上下文是仓库根目录，所有命令都在仓库根目录执行，并通过 `-f deploy/docker-compose.yml` 指定编排文件。

## 快速开始

```bash
# 1. 准备持久化目录
mkdir -p deploy/export/data deploy/export/log

# 2. 按需修改 deploy/config.env（数据库、SMTP、HEARTBEAT_MANAGE_TOKEN 等）

# 3. 构建并后台启动
docker compose -f deploy/docker-compose.yml up -d --build

# 4. 查看状态 / 日志
docker compose -f deploy/docker-compose.yml ps
tail -f deploy/export/log/*.log
```

启动后访问 <http://localhost:5100/>。管理页 `/config`、`/alarm-records` 需在 URL 后追加 `?token=你的token`（token 定义在 `config.env` 的 `HEARTBEAT_MANAGE_TOKEN`）。

常用操作：

```bash
# 停止（数据与日志保留在 deploy/export/）
docker compose -f deploy/docker-compose.yml down

# 改代码后重新构建
docker compose -f deploy/docker-compose.yml up -d --build

# 改完 config.env 后重启生效
docker compose -f deploy/docker-compose.yml restart heartbeat

# 备份数据库
docker compose -f deploy/docker-compose.yml stop heartbeat
cp deploy/export/data/heartbeat.db deploy/export/data/heartbeat-$(date +%F).db.bak
docker compose -f deploy/docker-compose.yml start heartbeat
```

## 配置层级

容器内环境变量优先级：**compose 的 `environment` > `/app/.env`（即 `config.env`）> 镜像内置默认值**。

应用层配置集中在 [`deploy/config.env`](../deploy/config.env)：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `HEARTBEAT_DB` | `sqlite:////data/heartbeat.db` | SQLAlchemy 连接串；多副本改指向 PostgreSQL DSN |
| `HEARTBEAT_TZ` | `Asia/Shanghai` | 巡检与记录所用本地时区 |
| `PORT` | `5000` | 容器内 gunicorn 监听端口（固定，与 healthcheck 一致） |
| `START_SCHEDULER` | `1` | 是否启动每分钟巡检调度器；`0` 时需外部调用 `POST /api/check-now` |
| `LOG_LEVEL` | `INFO` | 应用日志级别 |
| `LOG_DIR` | `/app/logs` | 应用日志目录（挂载卷） |
| `HEARTBEAT_MANAGE_TOKEN` | 空 | 管理页访问 token；留空时 `/config`、`/alarm-records` 一律返回 403 |
| `SMTP_*` | 空 | 邮件告警 SMTP 参数；`SMTP_HOST` 留空则仅记录发送失败，不实际发信 |

compose 层（通过 shell 环境变量覆盖）：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `HEARTBEAT_PORT` | `5100` | 映射到宿主机的端口 |
| `TZ` | `Asia/Shanghai` | 容器系统时区 |
| `GUNICORN_WORKERS` | `1` | gunicorn worker 数，SQLite 场景建议保持 `1` |
| `GUNICORN_THREADS` | `4` | 每个 worker 的线程数 |
| `GUNICORN_LOG_LEVEL` | `info` | gunicorn 日志级别 |

示例：换宿主机端口、关闭内置调度器。

```bash
# 端口通过 shell 变量覆盖
HEARTBEAT_PORT=8080 docker compose -f deploy/docker-compose.yml up -d

# 关闭调度器：编辑 deploy/config.env 将 START_SCHEDULER=0，然后重启
docker compose -f deploy/docker-compose.yml restart heartbeat
```

## 数据与日志持久化

容器以非 root 用户（UID `10001`）运行，挂载目录需可写：

| 容器路径 | 宿主机路径 | 内容 |
| --- | --- | --- |
| `/data` | `deploy/export/data/` | SQLite 数据库 `heartbeat.db` |
| `/app/logs` | `deploy/export/log/` | gunicorn `access.log` / `error.log`、应用 `heartbeat.log` / `heartbeat-error.log` |

若宿主机目录属主不一致导致写入失败：

```bash
sudo chown -R 10001:10001 deploy/export/data deploy/export/log
```

## 运行方式

- **进程模型**：`gunicorn` + `gthread`，默认 `1 worker × 4 threads`，入口 `heartbeat.app:app`。
- **巡检调度器**：在 gunicorn master 的 `when_ready` 钩子中只启动一份，多 worker 也不会重复巡检。
- **健康检查**：镜像与 compose 均内置 `HEALTHCHECK`，请求 `http://127.0.0.1:5000/healthz`，使用 Python 标准库，无需 curl。

## 常见问题

- **容器不断重启**：查看 `deploy/export/log/error.log`，最常见原因是数据目录不可写（见上面的 `chown`）。
- **页面有服务但没有检查数据**：确认 `config.env` 中 `START_SCHEDULER=1`；若为 `0`，需外部定时调用 `POST /api/check-now`。
- **多副本 / 高并发写入**：默认 SQLite 适合单实例。多副本请改用 PostgreSQL：自定义镜像安装 `psycopg2`，并将 `HEARTBEAT_DB` 指向 PostgreSQL DSN。
