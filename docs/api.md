# 页面与 API

## 页面

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/` | 状态首页：根服务及其子服务健康状态、最近失败提示 |
| GET | `/config` | 服务检测配置页 |
| GET | `/services/<service_id>/service-status-calendar` | 年度服务状态日历，可用查询参数 `year` 指定年份 |
| GET | `/alarm-records` | 报警记录页，可按服务、日期范围、发送状态筛选 |

## REST API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/services` | 列出全部服务及其心跳配置 |
| POST | `/api/services` | 创建服务。请求体：`name`（必填）、`parent_id`、`enabled`，以及 `heartbeat_configs: [{"heartbeat_url", "success_rule", "alarm_enabled", "alarm_channels", "alarm_recipients", "alarm_window_minutes", "alarm_max_per_window"}]`（或兼容的 `heartbeat_urls: []`，此时报警默认关闭） |
| PATCH | `/api/services/<service_id>` | 更新服务；传入 `heartbeat_configs` / `heartbeat_urls` 时会整体替换心跳地址 |
| DELETE | `/api/services/<service_id>` | 删除叶子服务；存在子服务时返回 409，并清理该服务的历史检测/报警数据 |
| POST | `/api/check-now` | 立即执行一次巡检 |
| GET | `/api/status-tree` | 根服务 + 子服务的状态树，含最近失败提示 |
| GET | `/api/services/<service_id>/status/current` | 当前状态与最近检查时间 |
| GET | `/api/services/<service_id>/status/recent` | 最近若干天的日状态，`days` 默认 7 |
| GET | `/api/services/<service_id>/status/recent-daily-detail` | 每日明细（健康/不健康/未知分钟数、失败时间点）。支持 `days`（默认 90，最大 180），或 `start_date` + `end_date`（`YYYY-MM-DD`，最大跨度 180 天） |
| GET | `/api/services/<service_id>/status/recent-hours` | 最近若干小时的分钟级状态，`hours` 默认 12，范围 1–24 |
| GET | `/api/services/<service_id>/children/status/recent` | 子服务最近若干天的日状态，`days` 默认 7 |
| GET | `/api/services/<service_id>/failures` | 指定日期的失败记录，必填 `date=YYYY-MM-DD` |
| GET | `/api/alarm-records` | 报警记录查询。支持 `service_id`、`start_date` + `end_date`（默认最近 7 天，最大 180 天）、`send_status`（`sent`/`failed`）、`limit`（默认 100，最大 500）、`offset` |

## 数据模型

| 表 | 说明 |
| --- | --- |
| `services` | 服务定义：名称、父服务 `parent_id`、是否启用 |
| `service_endpoints` | 服务的检测地址、成功规则，以及报警开关、报警渠道（当前仅 `email`）、收件人、频控窗口与窗口内次数上限 |
| `daily_checks` | 每个服务每天一行，`minute_0000`–`minute_1439` 记录每分钟结果（1 健康 / 0 不健康 / NULL 未检查） |
| `yearly_checks` | 每个服务每年一行，`day_MMDD` 记录每日结果，用于服务状态日历 |
| `failure_records` | 失败明细：检查时间、HTTP 状态码、日志（URL、规则、错误详情） |
| `alarm_records` | 报警发送记录：服务/地址快照、发送时间、渠道、收件人、发送状态与错误，以及当次检测状态和全部 endpoint 明细（JSON） |

## 测试

测试使用内存 SQLite，不会影响本地数据库：

```bash
python -m unittest discover -s tests -v
```
