# 配置说明

应用启动时通过 `python-dotenv` 自动读取仓库根目录的 `.env`。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `HEARTBEAT_DB` | `sqlite:///heartbeat.db` | SQLAlchemy 数据库连接串。也可以使用 PostgreSQL DSN（如 `postgresql+psycopg2://user:password@localhost:5432/heartbeat`），但需自行安装 `psycopg2` 驱动。 |
| `PORT` | `5000` | 直接运行 `python app.py` 时的监听端口（`.env.example` 中为 5100）。 |
| `START_SCHEDULER` | `1` | 设为 `1` 启用每分钟巡检调度器；设为 `0` 关闭（本地调试或由外部触发时使用）。 |
| `LOG_LEVEL` | `INFO` | Loguru 日志级别（`TRACE/DEBUG/INFO/WARNING/ERROR/CRITICAL`）。 |
| `LOG_DIR` | `logs` | 日志文件目录；容器内为 `/app/logs`。 |
| `SMTP_HOST` | 空 | SMTP 服务器地址；为空时邮件报警发送会失败并记录原因。 |
| `SMTP_PORT` | `587` | SMTP 端口。 |
| `SMTP_USERNAME` | 空 | SMTP 登录账号，可留空。 |
| `SMTP_PASSWORD` | 空 | SMTP 登录密码。 |
| `SMTP_FROM` | `SMTP_USERNAME` | 报警邮件发件人地址。 |
| `SMTP_USE_TLS` | `1` | 非 SSL 连接是否使用 STARTTLS。 |
| `SMTP_USE_SSL` | `0` | 是否直接使用 SSL 连接（如 465 端口）。 |
| `SMTP_TIMEOUT` | `10` | SMTP 连接与发送超时（秒）。 |

## 成功规则

成功规则（`success_rule`）示例：

```text
status==200
status==204
body_contains:OK
```

- `status==200`（默认）：HTTP 状态码等于期望值即成功；
- `body_contains:OK`：响应体包含指定文本即成功。

## 日志

应用通过 Loguru 统一记录关键事件与异常，同时输出到控制台与按大小轮转的文件：

- `heartbeat.log`：全量日志（启动、巡检开始/结束、服务配置变更、巡检失败明细等）；
- `heartbeat-error.log`：仅 ERROR 及以上，包含完整异常堆栈。

默认写入仓库根目录 `logs/`（容器内为 `/app/logs`），单文件 10 MB 轮转、保留 30 天、zip 压缩。Flask、Werkzeug、SQLAlchemy、schedule 的标准库日志会被自动接管。可通过 `LOG_LEVEL` 调整级别、`LOG_DIR` 调整目录。

## 时区

检查结果使用本地时区（默认 `Asia/Shanghai`，可通过 `HEARTBEAT_TZ` 或 `TZ` 覆盖）写入分钟/日期字段并展示时间。
