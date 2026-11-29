# 项目结构

```
heartbeat/
├── app.py                        # 启动入口：调用 heartbeat.app.main()
├── heartbeat/
│   ├── __init__.py               # 导出 main
│   ├── app.py                    # create_app()、调度器启动、应用入口；导入时自动建表
│   ├── alarm.py                  # 邮件报警发送、频控判断、报警记录写入
│   ├── config.py                 # 读取 .env 中的运行配置
│   ├── logging_config.py         # Loguru 初始化、标准库日志接管与文件轮转
│   ├── model.py                  # SQLAlchemy 模型、engine、session 与建表逻辑
│   ├── router.py                 # 页面路由与 REST API
│   └── service.py                # 巡检逻辑、成功规则判定、状态聚合
├── templates/
│   ├── layout.html               # 公共布局与导航
│   ├── status_home.html          # 状态首页
│   ├── service_config.html       # 服务检测配置页
│   ├── service_status_calendar.html # 年度服务状态日历
│   └── alarm_records.html        # 报警记录页
├── tests/
│   └── test_heartbeat.py         # unittest 测试（内存 SQLite）
├── deploy/
│   ├── Dockerfile                # 镜像构建定义
│   ├── docker-compose.yml        # 单机编排（端口、环境变量、数据卷、健康检查）
│   └── gunicorn.conf.py          # gunicorn 配置与调度器启动钩子
├── .dockerignore                 # Docker 构建上下文忽略规则（必须位于仓库根目录）
├── .env.example                  # 环境变量模板
├── pyproject.toml                # 依赖与打包配置
└── uv.lock                       # uv 锁定的依赖版本
```

## 技术栈

- Python >= 3.9
- Flask 3.x（Jinja2 模板渲染）
- SQLAlchemy 2.x（ORM + SQLite）
- schedule（分钟级后台调度）
- python-dotenv（读取 `.env`）
- Loguru（结构化日志、控制台与文件轮转输出）
