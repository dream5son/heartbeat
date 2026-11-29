# Heartbeat

网站健康巡检与状态面板。按分钟探测你的服务心跳地址，自动聚合出当前是否健康、最近哪些天出过问题，并在异常时通过邮件通知你。

## 界面预览

![状态面板首页](static/status-screen.png)

## 核心能力

- **每分钟自动巡检**：内置调度器每分钟检查所有启用的服务，结果按分钟落库。
- **健康状态一目了然**：状态首页展示根服务与子服务的整体状态、最近失败提示。
- **历史可追溯**：按天 / 按年聚合，提供年度服务状态日历，一眼看清哪些天不稳定。
- **失败明细**：每次失败都会记录检查时间、HTTP 状态码与错误详情。
- **邮件报警**：每个心跳地址可独立开启邮件报警，支持收件人配置与发送频控（x 分钟内最多 n 次）。
- **服务层级**：服务支持父子层级，适合按站点 / 应用 / 子服务分组管理。
- **自定义成功规则**：支持 `status==200`（默认）或 `body_contains:OK` 等规则。

## 快速开始

```bash
# 1. 安装依赖
python -m venv .venv
. .venv/bin/activate
python -m pip install -e .

# 2. 准备环境变量
cp .env.example .env

# 3. 启动（默认端口 5100）
python app.py
```

打开 <http://localhost:5100/>，在 `/config` 页面添加你的服务与心跳地址即可。

## 文档

更详细的技术说明请前往 `docs/` 目录：

- [配置说明（环境变量、SMTP、日志、成功规则）](docs/configuration.md)
- [页面与 REST API（含数据模型、测试）](docs/api.md)
- [Docker 部署（镜像、编排、gunicorn 调优）](docs/deployment.md)
- [项目结构与技术栈](docs/architecture.md)
