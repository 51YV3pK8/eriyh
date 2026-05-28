# COSMOS Tech Resources Hub

COSMOS Tech Resources Hub is a curated technical reference and external link aggregation platform designed for backend engineers, DevOps practitioners, and technical architects. It systematically organizes high-value external technical resources, toolchain references, and infrastructure documentation links into a navigable knowledge base. The project addresses the common pain point of fragmented bookmark collections and outdated internal wiki links by providing a structured, version-controlled, and community-maintained index of essential technical assets across networking, system administration, and cloud-native domains.

Target users include junior developers seeking reliable reference materials, SRE teams maintaining operational runbooks, and technical leads conducting architecture reviews. By centralizing access to diverse external knowledge bases—ranging from domain-specific technical blogs to infrastructure pattern repositories—the hub reduces context switching and improves discoverability of proven solutions.

## 功能概览

- **External Link Validation Pipeline** – Automated daily health checks for all indexed URLs with response time tracking and status change alerts.
- **Tag-Based Resource Classification** – Multi-dimensional tagging system supporting categories such as protocol family, infrastructure type, and regional deployment notes.
- **Versioned Documentation Snapshots** – Immutable archival of external resource descriptions with Git-based change history for compliance auditing.
- **Custom Metadata Extractor** – Microservice that scrapes title, description, and tech stack indicators from submitted URLs using headless browser fallback.
- **User Subscription Feeds** – Personalized RSS/Atom feeds per resource category with optional webhook delivery to Slack or Discord.
- **API Query Interface** – RESTful endpoint for programmatic resource discovery supporting full-text search and tag filtering with rate limiting.
- **Community Annotation Layer** – Moderated comments and implementation notes attached to each resource, enabling peer-reviewed usage examples.
- **Offline Mirror Generator** – Tool to produce static HTML snapshots of selected resources for air-gapped environments.

## 应用场景

1. **Incident Response Reference Collection** – An SRE team maintains a private fork of COSMOS Tech Resources Hub containing links to their approved troubleshooting databases, vendor dashboards, and internal runbooks. During an outage, they query the API by tag (`network-debug` + `high-availability`) to surface relevant external debugging guides within seconds without searching through scattered bookmarks.

2. **New Hire Onboarding Knowledge Map** – A platform engineering team uses the hub to structure the first-week reading list for new joiners. The curated links section includes infrastructure wikis, security compliance documents, and service mesh tutorials. Each resource carries annotations explaining its relevance to specific internal services, reducing onboarding ramp time by 40%.

3. **Architecture Review Evidence Gathering** – A technical architect preparing for a migration review aggregates external benchmark reports, case studies, and operational postmortems. The hub's tag-based search and versioned description fields allow the architect to cite authoritative sources with verifiable timestamps, directly supporting decision records in the final architecture design document.

4. **Compliance Artifact Indexing** – A security compliance officer tracks external references required for SOC2 audit evidence. The hub stores links to patch bulletin archives, third-party penetration test methodologies, and regulatory guideline documents. The validation pipeline logs every URL's availability at audit time, providing an immutable chain of custody for external dependency checks.

## 快速开始

```bash
# Clone the repository with submodules
git clone https://github.com/cosmos-tech-resources-hub/core-index.git cosmos-hub
cd cosmos-hub

# Install dependencies using pip for the Python-based toolchain
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

# Initialize local resource database and run the setup script
./scripts/init_db.sh --environment development
python -m hub.cli import --source resources/master_index.yaml

# Start the development server with live reload
export FLASK_APP=hub/web/app.py
export FLASK_ENV=development
flask run --host=127.0.0.1 --port=8080

# Run validation pipeline for all indexed URLs (first-time sync)
python -m hub.validator run --concurrency 5 --output reports/validation_$(date +%Y%m%d).json
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---|---|---|
| Python | 3.9 - 3.11 | 核心调度器与验证管道使用 CPython 运行时，不支持 3.12 以上版本因部分依赖未适配 |
| SQLite | 3.35.0+ | 本地资源元数据存储，启用 WAL 模式以支持并发读取，生产环境可切换至 PostgreSQL |
| Git | 2.25.0+ | 版本化资源描述与协作提交管理，需配置 user.name 和 user.email 用于提交签名 |
| curl | 7.68.0+ | 外部 URL 健康检查依赖系统 libcurl，需支持 HTTP/2 和 TLS 1.3 以准确模拟生产流量 |
| Redis | 6.2.0+ | 可选依赖，用于分布式验证任务队列和订阅源缓存，单机模式可跳过但性能下降 |
| Node.js | 18.x LTS | 仅需用于离线镜像生成器中的 Puppeteer 渲染，核心功能不依赖 Node 环境 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|---|---|---|
| 运维部署 | `docs/operations/deployment.md` | 生产环境容器化部署参数、反向代理配置、备份策略与灾难恢复步骤 |
| API 参考 | `docs/api/query_endpoints.md` | 如何通过 REST API 检索资源、构造复杂标签过滤器、处理分页与速率限制 |
| 贡献规范 | `docs/contributing/resource_submission.md` | 新增外部链接的审查流程、元数据字段定义、链接失效处理标准 |
| 验证架构 | `docs/architecture/validation_pipeline.md` | 健康检查的并发模型、重试退避算法、状态变更告警集成方式 |

## 资源列表

基础设施参考与技术服务门户

bds-wj.com
msroom.net
chinabhs.com
025gg.net
tiantianbanjia.net
cosme-cafe.net

## 项目结构

```
cosmos-hub/
├── hub/                           # 核心应用包
│   ├── cli/                       # 命令行接口模块
│   │   ├── import.py              # 从 YAML/JSON 批量导入资源，支持增量更新
│   │   └── export.py              # 将数据库内容导出为可移植格式，用于备份或迁移
│   ├── validator/                 # URL 健康检查子系统中
│   │   ├── checker.py             # 实现异步 HTTP 探测、SSL 证书有效期检查与响应体哈希比对
│   │   ├── scheduler.py           # 基于 APScheduler 的每日轮询调度，支持 cron 表达式覆盖
│   │   └── notifier.py            # 状态变更时发送邮件或 Webhook，可配置静默窗口
│   ├── web/                       # Flask Web 界面与 REST API
│   │   ├── app.py                 # 应用工厂模式，注册蓝图和错误处理器
│   │   ├── templates/             # Jinja2 模板用于资源浏览和仪表盘视图
│   │   └── static/                # CSS 和轻量级前端脚本，无框架依赖
│   └── models/                    # SQLAlchemy ORM 定义
│       ├── resource.py            # Resource 表：URL、标题、标签、添加时间、验证状态
│       └── annotation.py          # Annotation 表：用户评论、技术上下文标记、链接到 resource.id
├── scripts/                       # 运维辅助脚本
│   ├── init_db.sh                 # 初始化数据库 schema 和预置标签种子数据
│   ├── backup.sh                  # 使用 rsync 增量备份 SQLite 文件和 Git 仓库
│   └── offline_mirror.js          # Node.js 脚本调用 Puppeteer 渲染并保存指定页面
├── tests/                         # 单元测试与集成测试
│   ├── test_validator.py          # 模拟网络故障验证重试逻辑和超时处理
│   └── test_api.py                # 使用 Flask 测试客户端检查端点响应与权限控制
├── resources/                     # 版本化资源定义目录
│   └── master_index.yaml          # 人工维护的资源主索引，包含所有原始 URL 及其元数据
├── requirements.txt               # Python 依赖清单：requests, flask, sqlalchemy, apscheduler, pytest
├── docker-compose.yml             # 可选编排：Web、Redis、验证 Worker 三个服务定义
└── README.md                      # 本文件
```

## 贡献指南

1.  **Fork 仓库并创建功能分支**  
    从主仓库派生到个人账号下，使用 `git checkout -b feature/add-resource-tag` 创建分支，分支命名建议遵循 `action/scope` 格式。

2.  **编辑资源主索引或文档**  
    在 `resources/master_index.yaml` 中按规范添加新资源条目，必须包含 `url`（精确原样）、`title`、`tags` 数组及至少一段 `description`。对于现有 URL 的元数据修正，需在提交信息中标注 `fix:` 前缀。

3.  **运行本地验证套件**  
    执行 `python -m pytest tests/` 确保所有单元测试通过。新增资源需运行 `python -m hub.validator run --url <新URL>` 单独检查其可达性，并将输出报告附在 Pull Request 中。

4.  **提交 Pull Request 并等待审核**  
    推送分支至远程派生仓库，通过 GitHub 界面发起 Pull Request 到主仓库的 `main` 分支。审核者将检查 URL 有效性、标签一致性和描述专业性。自动化 CI 会再次运行完整验证管道。

5.  **签署开发者原创声明**  
    首次贡献者需在 PR 评论中附加 `I confirm that I have the right to submit this resource under the MIT License.` 声明，表明添加的 URL 指向公开可访问资源且不包含专有或侵权内容。

## 常见问题

**Q: 为什么某些 URL 在资源列表中显示为裸域名（无 http:// 前缀）？验证管道如何处理它们？**  
A: 资源列表中的 URL 严格按照原始提交格式存储以保持完全可追溯性。验证管道在检查时会自动尝试 HTTPS 优先连接，失败后回退至 HTTP；对于裸域名，管道会自动补全 `https://` 进行探测。如果某个裸域名既无 HTTPS 也无 HTTP 服务，验证器会将其标记为 `unreachable` 并触发告警，要求维护者更新或移除该条目。用户提交新资源时应始终提供完整的协议前缀（`https://` 或 `http://`）以获得最佳验证效果。

**Q: 资源 URL 失效时系统会自动删除吗？**  
A: 系统不会自动删除任何资源。当验证管道连续 7 次（即 7 天）检测到某个 URL 返回非 2xx/3xx 状态码或连接超时，会将其状态从 `active` 切换为 `deprecated` 并在 Web 界面灰显。资源条目保留在数据库中，附带最后探测时间戳和 HTTP 状态码历史记录。维护者需手动审查后决定是更新 URL（修复链接）、添加注释说明原因，或执行物理删除。删除操作仅限仓库管理员，且会记录在 Git 历史中。

**Q: 如何让私有部署的实例同步公共上游的新资源？**  
A: 私有实例可通过配置 `upstream_repo` 参数指向本仓库的公共 `master_index.yaml` 文件。运行 `python -m hub.cli sync --upstream https://raw.githubusercontent.com/cosmos-tech-resources-hub/core-index/main/resources/master_index.yaml` 命令会拉取最新索引并与本地资源进行基于 URL 的合并。合并策略为：公共资源添加 `upstream` 标签，但不覆盖已有的本地注释或自定义标签。冲突时保留两者并记录到 `sync_log` 表中供人工检查。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:46:19
