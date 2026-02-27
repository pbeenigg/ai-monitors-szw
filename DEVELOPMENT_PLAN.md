# AI Monitors SZW — AI 智能爬虫平台 开发计划

## 项目概述

AI Monitors SZW 是一个基于微服务架构的智能爬虫平台，从多种数据源（新闻、博客、微信公众号、抖音、视频号等）自动采集内容，通过多源 LLM API 进行语义标签提取和多维度分类，支持频道定时爬取、关键词触发式异步爬取、向量相似度检索等功能。系统采用"传统爬虫优先 + Web Search API 降级"的双层采集策略，具备分布式增量爬取能力。

认证授权体系区分两种模式：
- **系统内部用户**：SSO + JWT（管理后台）
- **外部系统**：OAuth2 Client Credentials + API Key（第三方应用接入）

---

## 技术栈

| 层级 | 选型 |
|---|---|
| 后端语言 | **Python**（FastAPI） |
| 任务调度 | Celery + Redis Broker |
| 缓存 | Redis（多级 TTL，按 DB 编号隔离） |
| 数据库 | PostgreSQL + JSONB + pgvector |
| AI 标签提取 | **多源聚合**：硅基流动（主）→ DeepSeek → Qwen → 本地模型（兜底） |
| Web Search API | **多源聚合**：Brave Search → Tavily → SerpApi → Firecrawl |
| 文件存储 | **阿里云 OSS** + CDN |
| 监控 | Prometheus + Grafana |
| 认证 | JWT（系统用户 SSO）+ OAuth2 Client Credentials / API Key（外部系统） |
| 权限 | RBAC（基于角色的访问控制） |

---

## 系统架构

### 整体架构

系统采用 monorepo 多子服务架构，分为四个核心子服务和共享基础设施：

```
┌─────────────────────────────────────────────────────────┐
│                    API 网关层 (FastAPI)                  │
│            统一路由 + 限流 + 鉴权 + 请求追踪                │
└──────┬──────┬──────┬──────┬──────┬──────────────────────┘
       │      │      │      │      │
  ┌────▼──┐┌──▼───┐┌─▼──┐┌─▼───┐┌─▼────────┐
  │用户服务││认证授权││权限 ││AI爬虫││外部授权服务│
  │ User  ││ Auth ││Perm││Crawl││ ExtAuth  │
  └───┬───┘└──┬───┘└─┬──┘└─┬───┘└────┬─────┘
      │       │      │     │         │
  ┌───▼───────▼──────▼─────▼─────────▼──────┐
  │          共享基础设施 (shared/)            │
  │  DB / Cache / Auth / RateLimiter /       │
  │  Monitoring / Providers / Config         │
  └──────┬──────────┬──────────┬─────────────┘
         │          │          │
    ┌────▼───┐ ┌────▼───┐ ┌───▼────┐
    │PostgreSQL│ │ Redis  │ │阿里云OSS│
    │+pgvector│ │(db0-3) │ │+ CDN   │
    └────────┘ └────────┘ └────────┘
```

### 子服务职责

| 子服务 | 职责 |
|---|---|
| **Gateway** | API 网关，统一路由、限流、鉴权、请求追踪、异常处理 |
| **User Service** | 用户注册、登录、信息管理、账户锁定 |
| **Auth Service** | JWT Token 签发/校验/黑名单、外部应用授权管理 |
| **Permission Service** | RBAC 权限校验、角色管理、Scope 校验 |
| **Crawler Service** | 爬虫核心、标签提取、去重、调度、向量检索、通知 |

### Redis DB 隔离

| DB | 用途 |
|---|---|
| db0 | 缓存（搜索结果、频道、标签等） |
| db1 | Celery Broker（消息队列） |
| db2 | 分布式锁 |
| db3 | 限流计数器 |

---

## 项目目录结构

```
ai-monitors-szw/
├── services/
│   ├── gateway/                  # API 网关服务
│   │   ├── app/
│   │   │   ├── api/v1/           # REST API 路由
│   │   │   │   ├── auth.py       # 系统用户认证 API
│   │   │   │   ├── channels.py   # 频道 CRUD API
│   │   │   │   ├── contents.py   # 内容查询 API
│   │   │   │   ├── search.py     # 搜索 API（关键词 + 向量）
│   │   │   │   ├── subscriptions.py  # 订阅 API
│   │   │   │   ├── tags.py       # 标签管理 API
│   │   │   │   ├── external_apps.py  # 外部应用管理 API
│   │   │   │   └── ws.py         # WebSocket 端点
│   │   │   ├── middleware/       # 限流、鉴权、请求追踪中间件
│   │   │   └── main.py
│   │   └── Dockerfile
│   │
│   ├── user/                     # 用户服务
│   │   ├── app/
│   │   │   ├── services/         # 注册、登录、用户管理
│   │   │   ├── models/           # User 数据模型
│   │   │   └── schemas/
│   │   └── Dockerfile
│   │
│   ├── auth/                     # 认证授权服务
│   │   ├── app/
│   │   │   ├── services/         # Token 签发/校验、外部应用管理
│   │   │   ├── models/           # ExternalApp、AuthLog
│   │   │   └── schemas/
│   │   └── Dockerfile
│   │
│   ├── permission/               # 权限服务
│   │   ├── app/
│   │   │   ├── services/         # RBAC 权限校验
│   │   │   ├── models/           # Role、Permission
│   │   │   └── schemas/
│   │   └── Dockerfile
│   │
│   └── crawler/                  # AI 爬虫服务
│       ├── app/
│       │   ├── services/         # 频道、内容、标签、订阅业务逻辑
│       │   ├── models/           # Channel、Content、Tag 等
│       │   ├── vector/           # VectorSearchService
│       │   ├── notification/     # NotificationService（WebSocket + 轮询）
│       │   └── schemas/
│       ├── crawlers/             # 爬虫实现
│       │   ├── base.py           # BaseCrawler 抽象
│       │   ├── source_configs.py # SourceConfig 数据类体系
│       │   ├── incremental.py    # IncrementalDetector 增量检测
│       │   ├── news.py           # 新闻爬虫（RSS/NewsAPI）
│       │   ├── blog.py           # 博客爬虫（BS4/Playwright）
│       │   ├── wechat.py         # 微信公众号爬虫
│       │   ├── douyin.py         # 抖音爬虫（三级降级）
│       │   ├── websearch.py      # WebSearchCrawler
│       │   ├── orchestrator.py   # MultiSourceOrchestrator 多源编排
│       │   └── strategy.py       # CrawlStrategyManager 双层采集策略
│       ├── extractors/           # AI 标签提取器
│       │   ├── base.py           # TagExtractor 抽象接口
│       │   ├── siliconflow.py    # 硅基流动 API
│       │   ├── deepseek.py       # DeepSeek API
│       │   ├── qwen.py           # 通义千问 API
│       │   ├── local_model.py    # 本地模型（兜底）
│       │   └── provider_manager.py  # AIProviderManager 多源聚合
│       ├── workers/              # Celery 任务
│       │   ├── celery_app.py
│       │   ├── tasks.py
│       │   └── beat_schedule.py
│       ├── dedup/                # 去重模块
│       │   ├── bloom_filter.py   # Redis Bloom Filter
│       │   ├── simhash.py        # SimHash 近似去重
│       │   └── deduplicator.py   # 两级去重（BF + 精确）
│       ├── storage/
│       │   └── oss.py            # 阿里云 OSS 封装
│       └── Dockerfile
│
├── shared/                       # 共享公共库
│   ├── db/                       # 数据库连接、Session 管理
│   ├── cache/                    # Redis 缓存（CacheManager 分级 TTL）
│   ├── auth/                     # JWT 工具模块
│   ├── rate_limiter/             # 滑动窗口限流器
│   ├── monitoring/               # Prometheus 指标
│   ├── providers/                # 多源提供商管理基类 + WebSearchProviderManager
│   └── config/                   # Pydantic BaseSettings 环境配置
│
├── migrations/                   # Alembic 数据库迁移
├── tests/
│   ├── unit/
│   ├── property/                 # 属性测试
│   └── integration/
├── docker-compose.yml
├── pyproject.toml
└── .env
```

---

## 核心组件设计

### 1. 爬虫框架（BaseCrawler）

统一爬虫接口抽象，三阶段流程：`fetch()` → `parse()` → `normalize()`

```python
class BaseCrawler(ABC):
    async def fetch(self, source_config: SourceConfig) -> RawResponse: ...
    async def parse(self, raw: RawResponse) -> ParsedData: ...
    async def normalize(self, parsed: ParsedData) -> ContentItem: ...
    async def run(self, source_config: SourceConfig) -> ContentItem:
        raw = await self.fetch(source_config)
        parsed = await self.parse(raw)
        return await self.normalize(parsed)
```

配置：
- 限流：每数据源每秒 2 次请求，单 Worker 全局并发上限 10
- 重试：指数退避，最大 3 次（2s → 4s → 8s）
- 代理池：可选配置，自动轮换

### 2. AI 多源聚合（AIProviderManager）

管理多个 AI API 提供商的优先级、降级链和 Key 轮换：

| 优先级 | 提供商 | 用途 |
|---|---|---|
| 1 | 硅基流动（SiliconFlow） | 主提供商，标签提取 + embedding |
| 2 | DeepSeek | 备用提供商 |
| 3 | 通义千问（Qwen） | 备用提供商 |
| 4 | 本地模型 | 兜底，无需 API Key |

核心能力：
- `extract_tags()` — 按优先级链调用 AI API 提取标签
- `generate_embedding()` — 按优先级链生成 1536 维 embedding 向量
- `rotate_key()` — 同一提供商多 Key 轮换
- `reload_config()` — 从 Redis 热更新配置，无需重启

### 3. Web Search API 多源聚合（WebSearchProviderManager）

管理多个 Web Search API 提供商的优先级、降级链和 Key 轮换：

| 优先级 | 提供商 | 特点 |
|---|---|---|
| 1 | Brave Search | 免费额度较高，速度快 |
| 2 | Tavily | AI 优化搜索，结构化结果好 |
| 3 | SerpApi | Google 搜索结果，覆盖面广 |
| 4 | Firecrawl | 支持深度页面抓取和结构化提取 |

核心能力：
- `search()` — 按优先级链调用 Web Search API
- `rotate_key()` — 同一提供商多 Key 轮换
- `reload_config()` — 从 Redis 热更新配置

### 4. 双层采集策略（CrawlStrategyManager）

传统爬虫优先 + Web Search API 降级的双层采集策略：

```
传统爬虫（RSS/页面解析/第三方API）
    │
    ├── 成功且结果充足 → 直接返回
    │
    ├── 失败（错误/超时）→ 降级到 Web Search API
    │
    └── 结果不足（< 3 条）→ Web Search API 补充采集
```

配额控制：
- 全局每分钟最多 30 次 Web Search API 调用
- 单频道每小时最多 10 次
- 频道级 `enable_web_search_fallback` 开关

CrawlTask 采集来源标记：`traditional` / `web_search_api` / `mixed`

### 5. 去重模块（Deduplicator）

两级去重机制：
- **URL 精确去重**：Bloom Filter 快速判重 → Redis 精确确认
- **内容近似去重**：SimHash 算法，海明距离 ≤ 3 视为重复

Bloom Filter 配置：误判率 ≤ 0.1%，预期容量 1000 万条 URL，容量 ≥ 80% 触发告警

### 6. 增量爬取检测（IncrementalDetector）

- Content Hash（SHA256）对比检测内容变化
- HTTP 条件请求（ETag / Last-Modified）减少不必要下载
- 内容未变化时仅更新 `last_checked_at`（幂等性）
- 内容变化时更新记录并触发标签重新提取

### 7. 多级缓存（CacheManager）

| 层级 | 基础 TTL | 说明 |
|---|---|---|
| 热点数据 | 300s | 访问频率 ≥ 10次/小时 |
| 温数据 | 1800s | 访问频率 1-9次/小时 |
| 冷数据 | 7200s | 访问频率 < 1次/小时 |
| 频道列表 | 600s | — |
| 频道详情 | 300s | — |
| 热门标签 | 3600s | — |
| 空值缓存 | 60s | 穿透防护 |

防护策略：TTL ±10% 随机偏移（雪崩防护）+ 空值缓存（穿透防护）

### 8. 认证授权体系

**系统内部用户（SSO + JWT）：**
- Access Token 有效期 30 分钟，Refresh Token 7 天
- Token 黑名单（Redis 存储）
- 全局登出支持

**外部系统（OAuth2 + API Key）：**
- OAuth2 Client Credentials 模式（Access Token 1 小时）
- API Key 模式（X-API-Key 请求头）
- Scope 授权范围控制
- 调用配额管理（每分钟/每小时/每日）
- 凭证轮换（旧凭证立即失效）

**RBAC 权限：**
- 预置角色：super_admin、admin、user、guest
- 权限粒度到 API 路由级别

### 9. 动态调度器（DynamicScheduler）

- 动态注册/注销/暂停定时任务
- 闲时（01:00-07:00 UTC+8）频率提升 3 倍
- 忙时（07:00-01:00 UTC+8）优先响应实时爬取
- 大批量任务分片（≥100 URLs → 每片 ≤50 URLs）
- 分布式锁防止重复爬取（Redis，TTL 300s）
- Worker 心跳监控，故障 120s 内重新分配任务

### 10. 向量检索（VectorSearchService）

- 基于 pgvector 余弦距离检索相似内容
- 支持文本转 embedding 后检索
- 标签匹配 + 向量相似度双重校验
- embedding 生成失败标记为 pending_retry

---

## 数据模型

### 核心表

| 表名 | 说明 | 关键字段 |
|---|---|---|
| **User** | 用户表 | UUID PK, username UNIQUE, phone UNIQUE, password_hash(bcrypt), status, failed_login_count, locked_until |
| **Role** | 角色表 | name UNIQUE (super_admin/admin/user/guest) |
| **Permission** | 权限表 | resource + action（如 channel:create） |
| **UserRole** | 用户-角色关联 | (user_id, role_id) 联合主键 |
| **RolePermission** | 角色-权限关联 | (role_id, permission_id) 联合主键 |
| **Channel** | 频道表 | type ENUM(official/custom/keyword), crawl_config JSONB(含 enable_web_search_fallback 开关) |
| **Content** | 内容表 | embedding VECTOR(1536), content_hash(SHA256), etag, last_modified, last_checked_at, status ENUM(active/archived/pending_retry) |
| **Tag** | 标签表 | name UNIQUE, category, weight, usage_count |
| **TagSynonym** | 标签同义词表 | tag_id FK, synonym UNIQUE |
| **ContentTag** | 内容-标签关联 | (content_id, tag_id) 联合主键, weight, source(llm/manual) |
| **ChannelTag** | 频道-标签映射规则 | (channel_id, tag_id) 联合主键, match_mode(exact/contains/weight_threshold) |
| **Keyword** | 关键词表 | word UNIQUE, channel_id FK |
| **Subscription** | 订阅表 | (user_id, target_type, target_id) UNIQUE |
| **CrawlTask** | 爬取任务表 | source_type ENUM(traditional/web_search_api/mixed), status, error_log |
| **ExternalApp** | 外部应用表 | auth_mode ENUM(client_credentials/api_key), client_id UNIQUE, quota 配置, status ENUM(active/suspended/revoked) |
| **ExternalAppScope** | 外部应用授权范围 | (app_id, scope) 联合主键 |
| **AuthLog** | 授权操作日志 | app_id, operator_id, action, detail JSONB |
| **DataSourceHealth** | 数据源健康度 | success_count, failure_count, avg_response_ms, health_score |

### 关键索引

- `idx_content_source_url` UNIQUE ON (source_url)
- `idx_content_embedding` USING ivfflat ON (embedding vector_cosine_ops)
- `idx_content_hash` ON (content_hash)
- `idx_content_channel_id` ON (channel_id)

---

## API 接口设计

### 系统用户认证 API

| 方法 | 路径 | 说明 | 状态码 |
|---|---|---|---|
| POST | `/api/v1/auth/register` | 用户注册 | 201 |
| POST | `/api/v1/auth/login` | 用户登录 | 200 |
| POST | `/api/v1/auth/refresh` | 刷新 Token | 200 |
| POST | `/api/v1/auth/logout` | 登出 | 200 |
| GET | `/api/v1/auth/me` | 当前用户信息 | 200 |
| PUT | `/api/v1/auth/password` | 修改密码 | 200 |

### 频道 API

| 方法 | 路径 | 说明 | 状态码 |
|---|---|---|---|
| POST | `/api/v1/channels` | 创建频道 | 201 |
| GET | `/api/v1/channels` | 频道列表（分页、筛选、排序） | 200 |
| GET | `/api/v1/channels/{channel_id}` | 频道详情 | 200 |
| PUT | `/api/v1/channels/{channel_id}` | 更新频道 | 200 |
| DELETE | `/api/v1/channels/{channel_id}` | 删除频道 | 204 |

### 内容 API

| 方法 | 路径 | 说明 | 状态码 |
|---|---|---|---|
| GET | `/api/v1/channels/{channel_id}/contents` | 频道内容列表 | 200 |
| GET | `/api/v1/contents/{content_id}` | 内容详情 | 200 |
| GET | `/api/v1/contents/{content_id}/tags` | 内容标签列表 | 200 |

### 搜索 API

| 方法 | 路径 | 说明 | 状态码 |
|---|---|---|---|
| GET | `/api/v1/search` | 关键词搜索 | 200 |
| GET | `/api/v1/search/similar/{content_id}` | 向量相似度搜索 | 200 |

搜索触发爬取流程：
```
用户搜索 → 查 Redis 缓存 → 命中则直接返回
                         → 未命中 → 查 DB → 有则返回并回填缓存
                                          → 无则异步触发 Web Search API 爬取
                                             → 结果入库 + 写缓存
                                             → WebSocket/轮询通知前端
```

### 订阅 API

| 方法 | 路径 | 说明 | 状态码 |
|---|---|---|---|
| POST | `/api/v1/subscriptions` | 创建订阅 | 201 |
| GET | `/api/v1/subscriptions` | 订阅列表 | 200 |
| DELETE | `/api/v1/subscriptions/{subscription_id}` | 取消订阅 | 204 |

### 标签管理 API

| 方法 | 路径 | 说明 | 状态码 |
|---|---|---|---|
| GET | `/api/v1/tags` | 标签列表 | 200 |
| POST | `/api/v1/tags` | 创建标签（admin） | 201 |
| PUT | `/api/v1/tags/{tag_id}` | 更新标签（admin） | 200 |
| DELETE | `/api/v1/tags/{tag_id}` | 删除标签（super_admin） | 204 |
| GET | `/api/v1/tags/hot` | 热门标签 Top N | 200 |
| POST | `/api/v1/tags/{tag_id}/synonyms` | 管理同义词（admin） | 200 |

### 外部应用管理 API

| 方法 | 路径 | 说明 | 状态码 |
|---|---|---|---|
| POST | `/api/v1/external-apps` | 注册外部应用（admin） | 201 |
| GET | `/api/v1/external-apps` | 外部应用列表（admin） | 200 |
| GET | `/api/v1/external-apps/{app_id}` | 外部应用详情 | 200 |
| PUT | `/api/v1/external-apps/{app_id}` | 更新外部应用 | 200 |
| PUT | `/api/v1/external-apps/{app_id}/status` | 变更应用状态 | 200 |
| POST | `/api/v1/external-apps/{app_id}/rotate-secret` | 重新生成凭证 | 200 |
| POST | `/api/v1/external-auth/token` | 外部应用获取 Token（OAuth2） | 200 |
| GET | `/api/v1/external-apps/{app_id}/logs` | 调用日志 | 200 |

### WebSocket / 轮询

| 类型 | 路径 | 说明 |
|---|---|---|
| WebSocket | `ws://host/api/v1/ws/search-notify` | 搜索结果实时推送 |
| GET | `/api/v1/search/async-results` | 轮询异步爬取结果 |

### API 限流配置

| API | 认证用户 | 匿名用户 | 外部应用 |
|---|---|---|---|
| 搜索 API | 30次/分钟 | 10次/分钟 | 按 Quota |
| 频道/内容/标签 API | 60次/分钟 | 20次/分钟 | 按 Quota |
| 订阅 API | 30次/分钟 | — | — |
| 登录 | 10次/IP/分钟 | — | — |
| 注册 | 5次/IP/分钟 | — | — |

### 统一响应格式

```json
{
  "code": 200,
  "message": "success",
  "data": {}
}
```

---

## 具体爬虫实现

| 爬虫 | 数据源 | 采集方式 | 难度 |
|---|---|---|---|
| **NewsCrawler** | 新闻资讯 | RSS 解析 / NewsAPI 调用 | ⭐ |
| **BlogCrawler** | 博客文章 | BeautifulSoup / Playwright 页面解析 | ⭐⭐ |
| **WechatCrawler** | 微信公众号 | NewRank / 搜狗微信 API | ⭐⭐⭐ |
| **DouyinCrawler** | 抖音 | 自建爬虫 → 免费 API → 付费 API（三级降级） | ⭐⭐⭐⭐ |
| **WebSearchCrawler** | Web 搜索 | 多源 Web Search API（Brave/Tavily/SerpApi/Firecrawl） | ⭐⭐ |

### 视频类存储方案

- 元信息入 PostgreSQL（标题、简介、封面URL、播放链接、时长）
- 封面图/缩略图 → 阿里云 OSS，生成签名 URL
- 视频文件（按需）→ 阿里云 OSS + CDN 加速

---

## 监控指标

### 核心指标（Prometheus）

| 指标 | 说明 |
|---|---|
| `crawler_requests_total` | 爬取请求总数（按数据源、状态分标签） |
| `crawler_request_duration_seconds` | 爬取请求延迟直方图 |
| `crawler_success_rate` | 爬取成功率 |
| `celery_queue_depth` | Celery 队列堆积深度 |
| `cache_hit_rate` | 缓存命中率 |
| `api_request_duration_seconds` | API 请求延迟 |
| `bloom_filter_capacity_ratio` | Bloom Filter 容量使用率 |

### Web Search API 指标

| 指标 | 说明 |
|---|---|
| `web_search_api_calls_total` | 调用总数（按提供商分标签） |
| `web_search_api_duration_seconds` | 调用延迟直方图 |
| `web_search_api_daily_usage` | 每日调用量（费用估算） |
| `crawl_fallback_trigger_total` | 降级触发次数（按频道类型分标签） |

### 告警规则

- 爬取失败率超阈值
- 队列积压超阈值
- Bloom Filter 容量 ≥ 80%

---

## 实施阶段

### Phase 1：基础架构搭建

- 初始化 monorepo 项目结构和依赖管理
- 环境配置管理（Pydantic BaseSettings，多环境支持）
- 数据库连接与 Session 管理（SQLAlchemy async + pgvector）
- Redis 连接管理（按 DB 编号隔离）
- Alembic 数据库迁移框架

### Phase 2：数据模型层

- 用户体系数据模型（User、Role、Permission、UserRole、RolePermission）
- 爬虫体系数据模型（Channel、Content、Tag、TagSynonym、ContentTag、ChannelTag、Keyword、Subscription、CrawlTask、DataSourceHealth）
- 外部授权体系数据模型（ExternalApp、ExternalAppScope、AuthLog）
- Pydantic Schema 层
- 初始数据库迁移脚本（含预置角色和权限 seed）

### Phase 3：共享组件层

- 多级缓存管理器（分级 TTL + 穿透/雪崩防护）
- 滑动窗口限流器
- JWT 工具模块
- Prometheus 监控指标模块
- 多源提供商管理基类（BaseProviderManager）

### Phase 4：认证授权服务

- AuthService（JWT Token 签发/校验/刷新/黑名单）
- UserService（注册/登录/账户锁定/角色分配）
- PermissionService（RBAC 权限校验 + Scope 校验）
- ExternalAuthService（外部应用注册/OAuth2/API Key/配额/凭证轮换）

### Phase 5：爬虫核心框架

- BaseCrawler 抽象基类（限流/重试/代理池）
- SourceConfig 数据类体系
- Deduplicator 去重模块（Bloom Filter + SimHash）
- IncrementalDetector 增量检测器

### Phase 6：AI 多源聚合与标签体系

- TagExtractor 抽象接口和各提供商实现
- AIProviderManager 多源聚合管理
- 标签体系管理（同义词映射、热门标签缓存）
- RuleEngine 规则匹配引擎
- VectorSearchService 向量检索

### Phase 7：Web Search API 多源聚合

- WebSearchProviderManager 多源聚合管理
- WebSearchCrawler
- CrawlStrategyManager 双层采集策略
- MultiSourceOrchestrator 多源并行编排

### Phase 8：具体爬虫实现

- NewsCrawler（RSS/NewsAPI）
- BlogCrawler（BS4/Playwright）
- WechatCrawler（第三方 API）
- DouyinCrawler（三级降级）
- OSSStorage 文件存储

### Phase 9：任务调度与通知

- Celery 应用和任务定义
- DynamicScheduler 动态调度器
- 分布式锁与 Worker 状态管理
- NotificationService（WebSocket + 轮询）

### Phase 10：API 网关与路由

- FastAPI 主入口和中间件（CORS、请求追踪、统一异常处理）
- 鉴权中间件（JWT + API Key + OAuth2）
- 限流中间件
- 全部 REST API 路由实现
- WebSocket 端点

### Phase 11：业务流程串联

- 官方频道定时爬取完整流程
- 用户自定义频道爬取完整流程（含 Web Search API 降级）
- 关键词搜索触发爬取完整流程
- 关键词订阅与自动建频道完整流程
- 内容入库后处理流水线（标签提取 → 同义词归并 → 频道匹配 → embedding 生成）

### Phase 12：监控与部署

- Prometheus 指标暴露端点 + Grafana 看板
- Docker Compose 部署配置（FastAPI + Celery Worker + Celery Beat + PostgreSQL + Redis + Prometheus + Grafana）

---

## 里程碑 & 排期

| 阶段 | 内容 | 预估耗时 |
|---|---|---|
| **Week 1** | Phase 1-3：基础架构 + 数据模型 + 共享组件 | 5-7 天 |
| **Week 2** | Phase 4-5：认证授权 + 爬虫核心框架 | 5-7 天 |
| **Week 3** | Phase 6-8：AI 聚合 + Web Search + 具体爬虫 | 7-10 天 |
| **Week 4** | Phase 9-10：调度器 + API 网关与路由 | 5-7 天 |
| **Week 5** | Phase 11-12：业务串联 + 监控部署 | 5-7 天 |

**总估时：~27-38 人天，建议 1-2 人 5 周完成 MVP。**

> ⚠️ 视频类（抖音/视频号）如时间紧张可延后至第二期，优先保证文本类全链路跑通。
> ⚠️ 标记 `*` 的可选任务（属性测试、单元测试）可跳过以加速 MVP 交付。
