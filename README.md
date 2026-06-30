# Asia Sports Data Integration Hub

Asia Sports Data Integration Hub (ASDIH) 是一个面向体育数据聚合、实时比分处理与多源赛事信息归一化的开源技术中台项目。项目定位于为开发者、数据工程师及中小型体育数据服务商提供一套标准化的数据接入与分发基础设施，解决亚洲地区多联赛、多格式、多频率体育数据源在采集、清洗、存储与输出过程中的异构性难题。

项目本身不直接提供终端用户界面，而是以可自部署的数据管道（Pipeline）和统一查询网关（Unified Query Gateway）为核心，支持用户将分散的体育数据源（如比分 API、赛程 CSV、实时流）转换为结构一致、可查询、可订阅的内部数据资产。目标用户包括体育数据爱好者、量化分析团队、体育博彩风控系统开发者以及赛事转播辅助工具开发者。

## 功能概览

- **多源数据归一化接入**：提供可插拔的 Source Adapter 体系，支持 HTTP REST、WebSocket、CSV 批量导入等常见数据源类型，可将不同结构的数据映射为项目内部统一的 MatchEvent 与 TeamStat 模型。

- **实时比分增量更新引擎**：基于事件时间（Event Time）与处理时间（Processing Time）双时间轴，实现比分变更的增量计算与推送，支持秒级延迟的比分同步。

- **联赛与赛季元数据管理**：内置亚洲地区主流足球、篮球联赛的元数据模板，支持自定义联赛层级、赛季阶段与队伍别名映射，降低数据清洗成本。

- **查询网关与视图组装**：提供 RESTful 查询接口与 GraphQL 端点，支持按联赛、队伍、日期范围、比分状态等多维度组合查询，并可组装为预设的比赛卡片或统计报表视图。

- **数据质量校验与告警**：在数据进入存储前进行字段级校验（如比分合法性、时间顺序）、频次监控与缺失率告警，支持通过 Webhook 将告警转发至外部监控系统。

- **历史数据回放与回溯**：支持按时间切片回放历史比分变化序列，便于策略回测或异常数据溯源，回放数据可导出为 JSON Lines 格式。

- **部署友好的配置热加载**：所有数据源连接参数、映射规则、查询缓存策略均通过 YAML 配置文件管理，支持在不重启服务的情况下热加载配置变更。

## 应用场景

- **体育数据聚合服务后端**：开发团队可使用本项目作为后端数据中台，将从多个公开比分网站或数据供应商获取的赛事数据归一化后，统一提供给前端 App、小程序或 Web 页面展示，避免为每个数据源单独开发适配逻辑。

- **量化分析与模型训练数据准备**：数据科学家可通过项目的历史数据导出功能，批量获取结构一致的赛事历史记录（含比分、射门、控球率等指标），用于训练比赛结果预测模型或球员表现评估模型。

- **实时风控监控系统**：博彩或金融风控团队可将本项目部署为内部数据源，利用其实时比分增量更新能力，结合自身风控规则引擎，对异常比分变动或非预期赛程变更进行快速响应。

- **赛事信息聚合门户**：媒体或内容聚合平台可使用项目提供的查询网关，按需组装不同联赛的当日赛程与实时比分，生成动态更新的赛事信息聚合页面，无需关注底层数据源的维护细节。

## 快速开始

以下步骤将在本地环境完成项目的克隆、依赖安装与服务启动。

```bash
# 1. 克隆项目仓库
git clone https://github.com/asiadb/asia-sports-data-hub.git
cd asia-sports-data-hub

# 2. 安装 Python 依赖（使用虚拟环境）
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. 初始化配置文件（复制示例配置）
cp config/application.example.yaml config/application.yaml
cp config/sources.example.yaml config/sources.yaml

# 4. 启动数据网关服务（默认监听 8080 端口）
python gateway/main.py --port 8080 --config config/application.yaml
```

启动成功后，可通过 `http://localhost:8080/health` 检查服务健康状态，通过 `http://localhost:8080/api/v1/matches?league=J1` 进行示例数据查询。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---|---|---|
| Python | 3.9 及以上 | 核心运行时，建议使用 3.10 或 3.11 以获得更好的性能与类型提示支持 |
| PostgreSQL | 13.0 及以上 | 主数据存储，用于存储赛事元数据、队伍信息及历史比分记录，需开启 JSONB 支持 |
| Redis | 6.0 及以上 | 实时缓存与增量状态存储，用于比分增量更新、会话缓存及分布式锁 |
| RabbitMQ | 3.8 及以上 | 可选组件，用于增量事件的消息队列分发，若关闭则使用内置内存队列 |
| Pydantic | 2.0 及以上 | 数据模型校验与配置解析，项目所有数据模型均基于 Pydantic BaseModel 定义 |
| SQLAlchemy | 2.0 及以上 | ORM 框架，用于数据库连接管理与查询构造，支持异步驱动 |
| httpx | 0.24 及以上 | 异步 HTTP 客户端，用于从外部数据源拉取数据，支持 HTTP/2 |
| pytest | 7.0 及以上 | 仅开发环境必需，用于单元测试与集成测试执行 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|---|---|---|
| 入门指南 | docs/getting-started/quick-install.md | 如何快速在本地或服务器上完成第一次部署并验证服务可用？ |
| 配置参考 | docs/configuration/source-adapters.md | 如何配置一个具体的 HTTP 数据源（URL、认证、解析规则、重试策略）？ |
| 数据模型 | docs/data-model/match-event.md | 内部归一化后的比赛事件结构包含哪些字段，时间戳与时区如何处理？ |
| 查询网关 | docs/api/query-examples.md | 如何通过 REST API 查询特定联赛、队伍或时间范围的比赛数据，返回格式有何选择？ |
| 运维监控 | docs/operations/health-checks.md | 服务提供了哪些健康检查端点、性能指标以及日志规范，如何接入 Prometheus？ |
| 扩展开发 | docs/development/writing-adapter.md | 如何编写一个自定义数据源适配器并注册到系统中，需要实现哪些接口？ |

## 资源列表

以下列出本项目在数据源配置、元数据补全及上游参考实现中涉及或推荐的公开信息资源，所有链接均按原始格式原样呈现。

数据源参考配置

betscore.asia

fbst.asia

fsc.asia

fsgo.asia

fsr.asia

ftbl.asia

## 项目结构

```
asia-sports-data-hub/
├── gateway/                         # 网关服务主入口，负责启动 API 服务与初始化所有组件
│   ├── main.py                      # 应用入口，执行配置加载、组件装配与服务器启动
│   └── routes/                      # 路由定义层，包含健康检查、查询接口与事件回放端点
│       ├── health.py                # 健康检查与就绪探针
│       ├── query.py                 # 比赛数据查询路由（REST + GraphQL）
│       └── replay.py                # 历史回放与导出路由
├── core/                            # 核心业务逻辑层，与外部依赖解耦
│   ├── models/                      # 数据模型定义（Pydantic 模型），含 Match、Team、League、Event
│   │   ├── match.py                 # 比赛聚合根，包含双方队伍、比分、状态、阶段
│   │   └── event.py                 # 比分变更事件，含时间戳、变更前/后值、变更来源
│   ├── pipelines/                   # 数据管道编排层，定义数据从拉取到存储的流程
│   │   ├── runner.py                # 管道调度器，管理每个数据源的拉取周期与并发
│   │   └── processor.py             # 数据处理节点，执行归一化、校验与去重
│   └── adapters/                    # 数据源适配器接口与内置实现
│       ├── base.py                  # 适配器基类，定义拉取、解析、映射抽象方法
│       ├── http_adapter.py          # HTTP REST 适配器，支持 JSON / XML / CSV 解析
│       └── websocket_adapter.py     # WebSocket 流式适配器，用于实时比分订阅
├── storage/                         # 存储层，封装数据库与缓存访问
│   ├── postgres/                    # PostgreSQL 具体实现，包含连接池与 SQL 构造
│   │   ├── client.py                # 异步数据库客户端，基于 asyncpg 或 SQLAlchemy
│   │   └── migrations/              # Alembic 迁移脚本，管理表结构版本
│   └── redis/                       # Redis 缓存操作，用于比分快照与增量状态
│       └── cache.py                 # 提供 get/set/delete 及过期策略封装
├── config/                          # 配置文件目录（YAML 格式）
│   ├── application.yaml             # 主配置文件：端口、数据库、缓存、日志级别
│   ├── sources.yaml                 # 数据源定义：每个源的 URL、类型、解析规则、更新频率
│   └── mapping/                     # 映射规则子目录：队伍别名、联赛标准化映射表
│       └── team_alias.csv           # 队伍名称标准化映射，用于多源队伍名统一
├── scripts/                         # 运维与辅助脚本
│   ├── bootstrap_db.sql             # 数据库初始化 SQL，创建基础表结构
│   └── load_sample_data.py          # 加载示例比赛数据用于本地测试
├── tests/                           # 测试目录，包含单元测试与集成测试
│   ├── unit/                        # 单元测试，覆盖 models、adapters、storage
│   └── integration/                 # 集成测试，需要启动真实 PostgreSQL 与 Redis
├── docs/                            # 完整文档，见上方文档导航说明
│   ├── getting-started/             # 入门指南
│   ├── configuration/               # 配置详解
│   ├── data-model/                  # 数据模型说明
│   ├── api/                         # API 参考手册
│   ├── operations/                  # 运维与监控
│   └── development/                 # 开发者指南与扩展开发
├── requirements.txt                 # 生产环境 Python 依赖列表
├── requirements-dev.txt             # 开发环境额外依赖（测试、代码检查、文档构建）
├── Makefile                         # 常用命令封装（如 make install, make test, make run）
└── README.md                        # 项目说明文档（本文件）
```

## 贡献指南

1. 讨论与问题反馈：在提交任何代码变更之前，请先在项目 Issue 列表中搜索是否已有相关讨论，若无则新建一个 Issue 描述您希望解决的问题或建议的新功能，并等待维护者确认方向。

2. 分支开发流程：请从 `main` 分支创建您的特性分支（feature/xxx 或 fix/xxx），并在分支上进行开发。所有提交信息请遵循 Conventional Commits 规范（如 `feat: add retry policy for http adapter`）。

3. 测试覆盖要求：新增或修改的功能必须附带对应的单元测试，集成测试按需补充。请确保在提交前本地执行 `pytest tests/` 并通过全部测试用例，同时保持测试覆盖率不低于 80%。

4. 文档同步更新：若您的变更涉及配置项变更、API 行为变化或新增数据模型字段，请同步更新 `docs/` 目录下对应的文档文件，并确保文档中的示例代码与实际行为一致。

5. 提交 Pull Request：完成开发与测试后，将分支推送到远程仓库并提交 Pull Request 到 `main` 分支，PR 描述中请关联相关 Issue 编号，并简要说明变更内容与测试结果。PR 需要至少一位维护者审核通过后方可合并。

## 常见问题

Q: 项目启动时提示 PostgreSQL 连接失败，如何排查？
A: 请首先检查 `config/application.yaml` 中的数据库连接字符串（dsn）是否正确，确保主机地址、端口、数据库名、用户名和密码无误。其次确认 PostgreSQL 服务已启动且允许外部连接（若使用 Docker，请检查容器端口映射）。如果使用 UNIX socket 连接，请确认 socket 路径正确。项目启动时会执行数据库连接健康检查，失败后会在日志中打印具体错误码，建议根据错误码查阅 PostgreSQL 官方文档。

Q: 如何添加一个自定义的 HTTP 数据源，例如另一个比分网站？
A: 您无需修改核心代码，只需在 `config/sources.yaml` 中按照示例格式添加一个新条目，包含数据源名称、请求 URL、请求头（如 API Key）、解析规则（如 JSON 路径表达式）和更新频率。项目启动后会自动加载该配置并生成对应的适配器实例。如果需要特殊的认证方式（如 OAuth2）或非标准响应格式，建议参考 `docs/development/writing-adapter.md` 编写一个自定义适配器类并注册。

Q: 实时比分增量更新有延迟，如何调优性能？
A: 增量延迟可能受多个因素影响：数据源本身的推送频率、网络 RTT、Redis 缓存写入速度、查询网关的线程池大小。建议首先检查 `config/sources.yaml` 中对应数据源的 `fetch_interval` 字段，适当调低（但需遵守数据源的访问频率限制）。其次，可在 `config/application.yaml` 中调整 `cache.ttl` 和 `gateway.worker_pool_size` 参数，增加并发处理能力。对于高频数据源，可考虑开启批量写入模式，减少数据库往返次数。详细调优参数说明请参阅 `docs/operations/performance-tuning.md`。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-29 23:26:00
