# 部署说明

## Docker 部署

### 镜像与编排

部署文件位于 `deploy/`，构建上下文为仓库根目录（因此 `.dockerignore` 放在根目录）：

```bash
# 构建镜像
docker build -f deploy/Dockerfile -t heartbeat:latest .

# 启动（后台运行并构建）
docker compose -f deploy/docker-compose.yml up -d --build

# 查看日志（gunicorn 访问/错误日志写入 deploy/export/log/）
tail -f deploy/export/log/*.log

# 停止并移除容器（deploy/export/ 下的数据与日志会保留）
docker compose -f deploy/docker-compose.yml down
```

启动后访问 <http://localhost:5100/>（宿主机端口可用 `HEARTBEAT_PORT` 覆盖）。

### 容器运行方式

- 使用 `gunicorn` 配合 `gthread`：默认 `1 worker × 4 threads`，入口为 `heartbeat.app:app`。
- 1 分钟巡检调度器在 gunicorn master 的 `when_ready` 钩子中启动，只启动一份；修改 `GUNICORN_WORKERS` 也无需担心重复巡检。
- 容器内监听 `5000`，数据库固定为 `/data/heartbeat.db`，由 compose 挂载到宿主机 `deploy/export/data/` 持久化。
- 健康检查通过 Python 标准库请求 `http://127.0.0.1:5000/`，镜像内无需额外安装 curl。

### 可调环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `HEARTBEAT_PORT` | `5100` | compose 映射到宿主机的端口 |
| `START_SCHEDULER` | `1` | 是否在容器内启动巡检调度器 |
| `LOG_LEVEL` | `INFO` | 应用日志级别 |
| `LOG_DIR` | `/app/logs` | 应用日志目录（与 gunicorn 日志共用挂载卷） |
| `GUNICORN_WORKERS` | `1` | gunicorn worker 数；SQLite 场景建议保持 1 |
| `GUNICORN_THREADS` | `4` | 每个 worker 的线程数 |
| `GUNICORN_LOG_LEVEL` | `info` | gunicorn 日志级别 |

示例（改端口并关闭内置调度，改由外部定时触发 `/api/check-now`）：

```bash
HEARTBEAT_PORT=8080 START_SCHEDULER=0 docker compose -f deploy/docker-compose.yml up -d
```

## 注意事项

- 当前默认数据库为 SQLite，适合单实例部署；如需多副本或高并发写入，请切换到 PostgreSQL 并补充驱动依赖。
- 关闭内置调度器（`START_SCHEDULER=0`）后，需要由外部定时任务调用 `POST /api/check-now` 才会产生检查数据。
- 模板目录位于仓库根级 `templates/`，应用通过包内相对路径 `../templates` 查找；部署时需保留源码目录结构（Docker 镜像已按此方式构建）。
