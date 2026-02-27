# 技术设计文档 — AI Monitors SZW

## 概述

AI Monitors SZW 是一个基于微服务架构的智能爬虫平台，采用多子服务协作模式，覆盖用户体系、AI 爬虫体系、认证授权体系和权限体系四大核心域。系统从多种数据源（新闻、博客、微信公众号、抖音、视频号等）自动采集内容，通过 LLM 进行语义标签提取和多维度分类，支持频道定时爬取、关键词触发式异步爬取、向量相似度检索等功能。

核心技术栈：Python FastAPI + Celery/Redis + PostgreSQL(JSONB + pgvector) + 硅基流动 API + 阿里云 OSS。

系统采用分布式增量爬虫架构，通过布隆过滤器、内容哈希检测、HTTP 缓存头、分布式锁和任务分片等机制保障爬取效率和数据一致性。认证授权体系区分系统内部用户（SSO + JWT）和外部系统（OAuth2 Client Credentials + API Key）两种模式。

## 架构

### 整体架构

系统采用分层微服务架构，划分为四个核心子服务和若干共享基础设施：

```mermaid
graph TB
    subgraph "API 网关层"
        GW[FastAPI API Gateway<br/>统一路由 + 限流 + 鉴权]
    end

    subgraph "子服务层"
        US[用户服务<br/>User Service]
        AS[认证授权服务<br/>Auth Service + SSO]
        PS[权限服务<br/>Permission Service]
        CS[AI 爬虫服务<br/>Crawler Service]
        EAS[外部授权服务<br/>External Auth Service]
    end

    subgraph "异步任务层"
        CB[Celery Beat<br/>定时调度]
        CW[Celery Workers<br/>分布式爬取 + 标签提取]
    end

    subgraph "数据层"
        PG[(PostgreSQL<br/>+ pgvector)]
        RD[(Redis<br/>缓存 + 消息队列 + 分布式锁)]
        OSS[(阿里云 OSS<br/>媒体文件存储)]
    end

    subgraph "外部服务"
        SF[硅基流动 API]
        LM[本地 LLM<br/>Qwen/DeepSeek]
        DS[数据源<br/>RSS/NewsAPI/微信/抖音]
    end

    subgraph "监控"
        PM[Prometheus]
        GF[Grafana]
    end

    GW --> US
    GW --> AS
    GW --> PS
    GW --> CS
    GW --> EAS
    CS --> CB
    CS --> CW
    CW --> DS
    CW --> SF
    CW --> LM
    CW --> OSS
    US --> PG
    AS --> PG
    AS --> RD
    PS --> PG
    PS --> RD
    CS --> PG
    CS --> RD
    EAS --> PG
    EAS --> RD
    CW --> PG
    CW --> RD
    PM --> GF
```

### 项目目录结构

系统采用 monorepo 多子服务架构，共享公共库：

```
ai-monitors-szw/
├── services/
│   ├── gateway/                  # API 网关服务（FastAPI 主入口）
│   │   ├── app/
│   │   │   ├── api/v1/           # REST API 路由
│   │   │   │   ├── channels.py
│   │   │   │   ├── contents.py
│   │   │   │   ├── search.py
│   │   │   │   ├── subscriptions.py
│   │   │   │   ├── tags.py
│   │   │   │   ├── auth.py
│   │   │   │   ├── external_apps.py
│   │   │   │   └── ws.py            # WebSocket 端点（搜索通知等）
│   │   │   ├── middleware/       # 限流、鉴权、请求追踪中间件
│   │   │   └── main.py
│   │   └── Dockerfile
│   │
│   ├── user/                     # 用户服务
│   │   ├── app/
│   │   │   ├── services/         # 注册、登录、用户管理
│   │   │   ├── models/           # User 数据模型
│   │   │   └── schemas/          # Pydantic 模型
│   │   └── Dockerfile
│   │
│   ├── auth/                     # 认证授权服务（SSO + JWT + 外部授权）
│   │   ├── app/
│   │   │   ├── services/         # Token 签发/校验、黑名单、外部应用管理
│   │   │   ├── models/           # ExternalApp、AuthLog 数据模型
│   │   │   └── schemas/
│   │   └── Dockerfile
│   │
│   ├── permission/               # 权限服务
│   │   ├── app/
│   │   │   ├── services/         # RBAC 权限校验
│   │   │   ├── models/           # Role、Permission、RolePermission
│   │   │   └── schemas/
│   │   └── Dockerfile
│   │
│   └── crawler/                  # AI 爬虫服务
│       ├── app/
│       │   ├── services/         # 频道、内容、标签、订阅业务逻辑
│       │   ├── models/           # Channel、Content、Tag 等数据模型
│       │   ├── vector/           # VectorSearchService 向量检索
│       │   ├── notification/     # NotificationService 实时通知
│       │   └── schemas/
│       ├── crawlers/             # 爬虫实现
│       │   ├── base.py           # BaseCrawler 抽象
│       │   ├── source_configs.py # 各数据源 SourceConfig 定义
│       │   ├── news.py
│       │   ├── blog.py
│       │   ├── wechat.py
│       │   ├── douyin.py
│       │   ├── websearch.py
│       │   ├── orchestrator.py   # MultiSourceOrchestrator 多源编排
│       │   └── strategy.py       # CrawlStrategyManager 双层采集策略
│       ├── extractors/           # 标签提取器
│       │   ├── base.py           # TagExtractor 抽象
│       │   ├── siliconflow.py    # 硅基流动实现
│       │   ├── deepseek.py       # DeepSeek 实现
│       │   ├── qwen.py           # 通义千问实现
│       │   ├── local_model.py    # 本地模型实现
│       │   └── provider_manager.py  # AIProviderManager 多源聚合
│       ├── workers/              # Celery 任务
│       │   ├── celery_app.py
│       │   ├── tasks.py
│       │   └── beat_schedule.py
│       ├── dedup/                # 去重模块
│       │   ├── bloom_filter.py
│       │   ├── simhash.py
│       │   └── deduplicator.py
│       ├── storage/              # OSS 存储
│       │   └── oss.py
│       └── Dockerfile
│
├── shared/                       # 共享公共库
│   ├── db/                       # 数据库连接、Session 管理
│   ├── cache/                    # Redis 缓存封装（分级 TTL）
│   ├── auth/                     # JWT 工具、Token 校验
│   ├── rate_limiter/             # 滑动窗口限流器
│   ├── monitoring/               # Prometheus 指标
│   ├── providers/                # 多源提供商管理（AI API + Web Search）
│   └── config/                   # 环境配置管理
│
├── migrations/                   # Alembic 数据库迁移
├── tests/                        # 测试
│   ├── unit/
│   ├── property/                 # 属性测试
│   └── integration/
├── docker-compose.yml
├── pyproject.toml
└── .env
```

### 子服务通信

各子服务在同一进程内通过 Python 模块直接调用（单体部署阶段），后续可拆分为独立微服务通过 HTTP/gRPC 通信。API 网关作为统一入口，负责路由分发、鉴权和限流。

### 关键设计决策

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 部署模式 | 单体优先，预留微服务拆分能力 | 1-2 人团队，降低运维复杂度 |
| 数据库 | 单 PostgreSQL 实例，逻辑分 schema | 减少跨库事务，简化部署 |
| 缓存/队列 | 单 Redis 实例，按 DB 编号隔离 | 缓存(db0)、Celery Broker(db1)、分布式锁(db2)、限流(db3) |
| 向量检索 | pgvector 扩展 | 避免引入独立向量数据库，降低架构复杂度 |
| LLM 调用 | 硅基流动 API 主 + 本地模型备 | 成本可控，降级保障可用性 |
| 文件存储 | 阿里云 OSS | 国内访问速度快，CDN 加速 |

## 组件与接口

### 1. 爬虫框架（Crawler）

```python
class BaseCrawler(ABC):
    """统一爬虫接口抽象"""

    @abstractmethod
    async def fetch(self, source_config: SourceConfig) -> RawResponse:
        """抓取原始数据，支持限流、重试、代理轮换"""
        ...

    @abstractmethod
    async def parse(self, raw: RawResponse) -> ParsedData:
        """解析原始数据为结构化数据"""
        ...

    @abstractmethod
    async def normalize(self, parsed: ParsedData) -> ContentItem:
        """标准化为统一的 ContentItem 对象"""
        ...

    async def run(self, source_config: SourceConfig) -> ContentItem:
        """执行完整的 fetch → parse → normalize 流程"""
        raw = await self.fetch(source_config)
        parsed = await self.parse(raw)
        return await self.normalize(parsed)
```

爬虫配置：
- 默认限流：每数据源每秒 2 次请求，单 Worker 全局并发上限 10
- 重试策略：指数退避，最大 3 次，初始间隔 2s，退避因子 2
- 代理池：可选配置，自动轮换

### 2. 去重器（Deduplicator）

```python
class Deduplicator:
    """内容去重模块，支持 URL 精确去重 + SimHash 近似去重"""

    async def is_url_duplicate(self, url: str) -> bool:
        """两级 URL 去重：Bloom Filter 快速判重 → Redis 精确确认"""
        ...

    async def is_content_duplicate(self, content: str) -> bool:
        """SimHash 近似去重，海明距离 ≤ 3 视为重复"""
        ...

    async def register_url(self, url: str) -> None:
        """将 URL 写入 Bloom Filter 和 Redis 精确集合"""
        ...

    async def register_content(self, content: str, content_id: str) -> None:
        """注册内容 SimHash 指纹"""
        ...
```

Bloom Filter 配置：误判率 ≤ 0.1%，预期容量 1000 万条 URL，容量 ≥ 80% 时触发告警。

### 3. 增量爬取检测器（IncrementalDetector）

```python
class IncrementalDetector:
    """内容更新检测，基于 Content Hash + HTTP 缓存头"""

    def compute_hash(self, content_body: str) -> str:
        """计算内容正文的 SHA256 哈希"""
        ...

    async def check_http_cache(self, url: str, stored_etag: str | None,
                                stored_last_modified: str | None) -> HttpCacheResult:
        """发送条件请求，检查 HTTP 304"""
        ...

    async def detect_change(self, url: str, new_content: str,
                            stored_hash: str) -> ChangeResult:
        """对比新旧 Content Hash，判断内容是否变化"""
        ...
```

### 4. 标签提取器（TagExtractor）— 多源 AI API 聚合

```python
class TagExtractor(ABC):
    """统一标签提取接口"""

    @abstractmethod
    async def extract_tags(self, content: str) -> list[TagResult]:
        """输入内容文本，输出结构化标签列表"""
        ...

class SiliconFlowExtractor(TagExtractor):
    """硅基流动 API 实现"""
    ...

class DeepSeekExtractor(TagExtractor):
    """DeepSeek API 实现"""
    ...

class QwenExtractor(TagExtractor):
    """通义千问（Qwen）API 实现"""
    ...

class LocalModelExtractor(TagExtractor):
    """本地模型实现（兜底）"""
    ...

class AIProviderManager:
    """AI API 多源聚合管理器
    
    管理多个 AI API 提供商的优先级、降级链和 Key 轮换。
    通过配置定义提供商优先级列表，按序尝试调用，
    当前提供商不可用时自动切换到下一个。
    """

    def __init__(self, provider_configs: list[AIProviderConfig]):
        ...

    async def extract_tags(self, content: str) -> list[TagResult]:
        """按优先级链调用 AI API 提取标签
        
        流程：遍历 provider_configs 优先级列表，
        依次尝试调用，成功则返回，失败则切换下一个提供商。
        所有提供商均失败时抛出异常。
        """
        ...

    async def generate_embedding(self, content: str) -> list[float]:
        """按优先级链调用 AI API 生成 embedding 向量"""
        ...

    def rotate_key(self, provider_name: str) -> str:
        """同一提供商多 Key 轮换，当前 Key 超限时切换到下一个"""
        ...

    async def reload_config(self) -> None:
        """从 Redis 热更新提供商配置，无需重启服务"""
        ...
```

AI API 提供商配置：

```python
@dataclass
class AIProviderConfig:
    """AI API 提供商配置"""
    name: str                        # 提供商标识：siliconflow / deepseek / qwen / local
    enabled: bool = True             # 是否启用
    priority: int = 0                # 优先级（数字越小优先级越高）
    api_keys: list[str] = field(default_factory=list)  # 多个 API Key，支持轮换
    api_endpoint: str = ""           # API 端点
    model_name: str = ""             # 模型名称
    max_rpm: int = 60                # 每分钟最大请求数
    timeout_seconds: int = 30        # 请求超时时间
```

默认提供商优先级链：

| 优先级 | 提供商 | 用途 |
| --- | --- | --- |
| 1 | 硅基流动（SiliconFlow） | 主提供商，标签提取 + embedding |
| 2 | DeepSeek | 备用提供商 |
| 3 | 通义千问（Qwen） | 备用提供商 |
| 4 | 本地模型 | 兜底，无需 API Key |

### 5. 规则匹配引擎（RuleEngine）

```python
class RuleEngine:
    """内容-频道规则匹配引擎"""

    async def match(self, content_tags: list[TagResult],
                    rules: list[ChannelTagRule]) -> list[ChannelMatch]:
        """基于标签匹配内容到频道，支持精确/包含/权重阈值三种模式"""
        ...
```

匹配模式：
- 精确匹配：内容标签与频道标签完全一致
- 包含匹配：内容标签包含频道标签中的任意一个
- 权重阈值：内容标签权重之和超过频道设定的阈值

### 6. 缓存层（CacheManager）

```python
class CacheManager:
    """多级 TTL 缓存管理器"""

    async def get(self, key: str) -> Any | None:
        """获取缓存，命中时直接返回"""
        ...

    async def set(self, key: str, value: Any, tier: CacheTier) -> None:
        """设置缓存，根据层级应用不同 TTL + 随机偏移"""
        ...

    async def set_null(self, key: str) -> None:
        """设置空值缓存（穿透防护），TTL 60s"""
        ...

    def compute_ttl(self, tier: CacheTier) -> int:
        """计算带 ±10% 随机偏移的 TTL（雪崩防护）"""
        ...
```

缓存层级：
| 层级 | 条件 | 基础 TTL |
| --- | --- | --- |
| 热点数据 | 访问频率 ≥ 10次/小时 | 300s |
| 温数据 | 访问频率 1-9次/小时 | 1800s |
| 冷数据 | 访问频率 < 1次/小时 | 7200s |
| 频道列表 | - | 600s |
| 频道详情 | - | 300s |
| 热门标签 | - | 3600s |
| 空值缓存 | key 不存在 | 60s |

### 7. 限流器（RateLimiter）

```python
class RateLimiter:
    """基于 Redis 滑动窗口的 API 限流器"""

    async def check_rate_limit(self, identifier: str, limit: int,
                                window_seconds: int) -> RateLimitResult:
        """检查请求是否超过限流阈值"""
        ...
```

限流配置：
| API | 认证用户 | 匿名用户 | 外部应用 |
| --- | --- | --- | --- |
| 搜索 API | 30次/分钟 | 10次/分钟 | 按 Quota 配置 |
| 频道 API | 60次/分钟 | 20次/分钟 | 按 Quota 配置 |
| 内容 API | 60次/分钟 | 20次/分钟 | 按 Quota 配置 |
| 订阅 API | 30次/分钟 | - | - |
| 标签 API | 60次/分钟 | 20次/分钟 | 按 Quota 配置 |
| 登录 | 10次/IP/分钟 | - | - |
| 注册 | 5次/IP/分钟 | - | - |

搜索触发爬取限流（独立于 API 限流）：

| 维度 | 限制 |
| --- | --- |
| 同一用户搜索触发爬取 | 5次/分钟 |
| 同一关键词全局触发爬取 | 10次/分钟 |

### 8. 认证授权服务（AuthService）

```python
class AuthService:
    """JWT 认证服务，支持系统用户 SSO"""

    async def create_tokens(self, user: User) -> TokenPair:
        """签发 Access Token (30min) + Refresh Token (7天)"""
        ...

    async def verify_token(self, token: str) -> TokenPayload:
        """验证 JWT 签名、有效期、黑名单"""
        ...

    async def refresh_access_token(self, refresh_token: str) -> str:
        """通过 Refresh Token 刷新 Access Token"""
        ...

    async def revoke_token(self, token: str) -> None:
        """将 Token 加入 Redis 黑名单"""
        ...
```

Token 结构（JWT Payload）：
```json
{
  "sub": "user_id",
  "roles": ["admin", "user"],
  "permissions": ["channel:create", "content:read"],
  "exp": 1700000000,
  "iat": 1699998200,
  "jti": "unique-token-id"
}
```

### 9. 外部授权服务（ExternalAuthService）

```python
class ExternalAuthService:
    """外部系统授权管理"""

    async def register_app(self, app_info: ExternalAppCreate) -> ExternalApp:
        """注册外部应用，生成 client_id/client_secret 或 API Key"""
        ...

    async def authenticate_client_credentials(self, client_id: str,
                                               client_secret: str) -> AccessToken:
        """OAuth2 Client Credentials 认证，签发 Access Token (1小时)"""
        ...

    async def authenticate_api_key(self, api_key: str) -> ExternalApp:
        """API Key 认证"""
        ...

    async def rotate_credentials(self, app_id: str) -> NewCredentials:
        """轮换凭证，旧凭证立即失效"""
        ...

    async def check_quota(self, app_id: str) -> QuotaResult:
        """检查外部应用调用配额"""
        ...
```

### 10. 权限服务（PermissionService）

```python
class PermissionService:
    """RBAC 权限管理"""

    async def check_permission(self, user_id: str, resource: str,
                                action: str) -> bool:
        """校验用户是否具有指定资源的操作权限"""
        ...

    async def check_scope(self, app_id: str, endpoint: str) -> bool:
        """校验外部应用是否在授权 Scope 范围内"""
        ...
```

预置角色：
| 角色 | 权限范围 |
| --- | --- |
| super_admin | 全部权限 |
| admin | 频道/内容/标签/用户管理 |
| user | 频道浏览、内容查看、搜索、订阅 |
| guest | 公开内容只读 |

### 11. 调度器（Scheduler）

```python
class DynamicScheduler:
    """动态任务调度器，基于 Celery Beat"""

    async def register_task(self, task_config: TaskConfig) -> str:
        """动态注册定时任务"""
        ...

    async def unregister_task(self, task_id: str) -> None:
        """注销定时任务"""
        ...

    async def pause_task(self, task_id: str) -> None:
        """暂停定时任务"""
        ...

    async def adjust_for_time_period(self) -> None:
        """根据闲时/忙时调整任务频率和优先级"""
        ...

    async def shard_task(self, urls: list[str], shard_size: int = 50) -> list[TaskShard]:
        """将大批量 URL 拆分为任务分片"""
        ...
```

时段策略：
- 闲时（01:00-07:00 UTC+8）：爬取频率提升至忙时的 3 倍，执行批量更新和全量同步
- 忙时（07:00-01:00 UTC+8）：优先响应用户实时爬取，定时任务降至基准频率
- 时段切换在 60 秒内完成调整

### 12. OSS 存储服务（OSSStorage）

```python
class OSSStorage:
    """阿里云 OSS 文件存储封装"""

    async def upload(self, key: str, data: bytes) -> str:
        """上传文件，返回可访问 URL"""
        ...

    async def generate_signed_url(self, key: str, expires: int = 3600) -> str:
        """生成带有效期的签名 URL"""
        ...
```

### 14. 向量检索服务（VectorSearchService）

```python
class VectorSearchService:
    """基于 pgvector 的向量检索服务"""

    async def generate_embedding(self, content: str) -> list[float]:
        """通过 AIProviderManager 按优先级链调用 AI API 生成 1536 维 embedding 向量
        
        复用 AIProviderManager 的多源降级逻辑（硅基流动 → DeepSeek → Qwen → 本地模型）
        失败时记录错误日志并标记内容为 pending_retry 状态
        """
        ...

    async def search_similar(self, content_id: str, top_n: int = 10) -> list[SimilarResult]:
        """基于余弦距离检索相似内容
        
        SQL: SELECT id, title, 1 - (embedding <=> query_embedding) AS similarity
             FROM content ORDER BY embedding <=> query_embedding LIMIT top_n
        top_n 默认 10，最大 50
        """
        ...

    async def search_by_text(self, query_text: str, top_n: int = 10) -> list[SimilarResult]:
        """将查询文本转为 embedding 后检索相似内容"""
        ...

    async def hybrid_search(self, content_id: str, content_tags: list[TagResult],
                            top_n: int = 10) -> list[SimilarResult]:
        """标签匹配 + 向量相似度双重校验，提升分类精度"""
        ...
```

### 15. 实时通知服务（NotificationService）

```python
class NotificationService:
    """异步爬取结果实时通知，支持 WebSocket 和轮询两种模式"""

    async def register_ws_connection(self, user_id: str, websocket: WebSocket) -> None:
        """注册 WebSocket 连接，用于实时推送爬取结果"""
        ...

    async def unregister_ws_connection(self, user_id: str) -> None:
        """注销 WebSocket 连接"""
        ...

    async def notify_crawl_complete(self, user_id: str, keyword: str,
                                     results: list[ContentItem]) -> None:
        """爬取完成后通知前端
        
        优先通过 WebSocket 推送；若 WebSocket 不可用，
        将结果写入 Redis 通知队列，前端通过轮询 API 获取
        """
        ...

    async def poll_results(self, user_id: str, keyword: str) -> PollResponse:
        """轮询接口：查询指定关键词的异步爬取结果状态和数据"""
        ...
```

WebSocket 端点：`ws://host/api/v1/ws/search-notify`

轮询端点：`GET /api/v1/search/async-results?keyword={keyword}`

通知消息格式：

```json
{
  "type": "crawl_complete",
  "keyword": "搜索关键词",
  "status": "success",
  "result_count": 5,
  "results": [...]
}
```

### 16. 多源编排器（MultiSourceOrchestrator）

```python
class MultiSourceOrchestrator:
    """多数据源并行采集编排器，支持竞速策略和健康度评分"""

    async def parallel_fetch(self, source_configs: list[SourceConfig]) -> ContentItem:
        """并行发起多数据源抓取，采用竞速策略返回最先成功的有效结果
        
        使用 asyncio.as_completed() 实现竞速，
        第一个有效结果返回后取消其余请求
        """
        ...

    async def update_health_score(self, source_name: str, success: bool,
                                   response_ms: float) -> None:
        """更新数据源健康度评分
        
        评分算法：health_score = success_rate * 0.7 + (1 - normalized_latency) * 0.3
        success_rate = success_count / (success_count + failure_count)
        normalized_latency = min(avg_response_ms / 5000, 1.0)
        """
        ...

    async def get_weighted_sources(self, content_type: str) -> list[SourceConfig]:
        """按健康度评分排序返回数据源列表，低于阈值（0.3）的数据源自动降权"""
        ...
```

### 17. 具体爬虫实现与 SourceConfig 差异化

各数据源爬虫继承 BaseCrawler，通过不同的 SourceConfig 子类型区分采集方式：

```python
@dataclass
class RSSSourceConfig(SourceConfig):
    """RSS/新闻聚合数据源配置"""
    feed_url: str                    # RSS Feed URL
    api_key: str | None = None       # NewsAPI 等聚合 API 的密钥

@dataclass
class WebPageSourceConfig(SourceConfig):
    """网页解析数据源配置（博客等）"""
    target_url: str                  # 目标页面 URL
    parser_type: str = "bs4"         # 解析器类型：bs4（BeautifulSoup）或 playwright
    selectors: dict = field(default_factory=dict)  # CSS/XPath 选择器配置

@dataclass
class ThirdPartyAPISourceConfig(SourceConfig):
    """第三方 API 数据源配置（微信公众号、视频号等）"""
    api_provider: str                # API 提供商：newrank / sogou_wechat 等
    api_key: str                     # API 密钥
    api_endpoint: str                # API 端点

@dataclass
class VideoSourceConfig(SourceConfig):
    """视频平台数据源配置（抖音等）"""
    platform: str                    # 平台标识：douyin / wechat_video
    crawl_mode: str = "self_built"   # 采集模式：self_built / free_api / paid_api
    fallback_chain: list[str] = field(default_factory=lambda: ["self_built", "free_api", "paid_api"])
```

各爬虫实现概要：

| 爬虫 | 数据源 | SourceConfig | 采集方式 |
| --- | --- | --- | --- |
| NewsCrawler | 新闻资讯 | RSSSourceConfig | RSS 解析 / NewsAPI 调用 |
| BlogCrawler | 博客文章 | WebPageSourceConfig | BeautifulSoup / Playwright 页面解析 |
| WechatCrawler | 微信公众号 | ThirdPartyAPISourceConfig | NewRank / 搜狗微信 API |
| DouyinCrawler | 抖音 | VideoSourceConfig | 自建爬虫 → 免费 API → 付费 API 三级降级 |
| WebSearchCrawler | Web 搜索 | WebSearchSourceConfig | 多源 Web Search API 调用 |

Web Search API 多源聚合：

```python
@dataclass
class WebSearchSourceConfig(SourceConfig):
    """Web Search API 数据源配置（多提供商）"""
    query: str                       # 搜索关键词
    max_results: int = 10            # 最大结果数
    search_type: str = "web"         # 搜索类型：web / news / images

@dataclass
class WebSearchProviderConfig:
    """Web Search API 提供商配置"""
    name: str                        # 提供商标识：brave / tavily / serpapi / firecrawl
    enabled: bool = True             # 是否启用
    priority: int = 0                # 优先级（数字越小优先级越高）
    api_keys: list[str] = field(default_factory=list)  # 多个 API Key，支持轮换
    api_endpoint: str = ""           # API 端点
    max_rpm: int = 30                # 每分钟最大请求数
    daily_quota: int = 1000          # 每日调用配额
    timeout_seconds: int = 15        # 请求超时时间

class WebSearchProviderManager:
    """Web Search API 多源聚合管理器
    
    管理多个 Web Search 提供商的优先级、降级链和 Key 轮换。
    """

    def __init__(self, provider_configs: list[WebSearchProviderConfig]):
        ...

    async def search(self, query: str, max_results: int = 10) -> list[SearchResult]:
        """按优先级链调用 Web Search API
        
        流程：遍历 provider_configs 优先级列表，
        依次尝试调用，成功则返回，失败/超限则切换下一个提供商。
        """
        ...

    def rotate_key(self, provider_name: str) -> str:
        """同一提供商多 Key 轮换"""
        ...

    async def reload_config(self) -> None:
        """从 Redis 热更新提供商配置，无需重启服务"""
        ...
```

默认 Web Search 提供商优先级链：

| 优先级 | 提供商 | 特点 |
| --- | --- | --- |
| 1 | Brave Search | 免费额度较高，速度快 |
| 2 | Tavily | AI 优化搜索，结构化结果好 |
| 3 | SerpApi | Google 搜索结果，覆盖面广 |
| 4 | Firecrawl | 支持深度页面抓取和结构化提取 |

### 19. 采集策略管理器（CrawlStrategyManager）

```python
class CrawlStrategyManager:
    """传统爬虫 + Web Search API 双层采集策略管理器
    
    核心策略：传统爬虫优先，失败或结果不足时自动降级到 Web Search API 补充采集。
    适用于用户自定义频道爬取和关键词订阅频道的定时爬取场景。
    """

    def __init__(self, orchestrator: MultiSourceOrchestrator,
                 web_search_crawler: WebSearchCrawler,
                 config: WebSearchFallbackConfig):
        ...

    async def crawl_with_fallback(self, channel: Channel,
                                   source_configs: list[SourceConfig]) -> list[ContentItem]:
        """执行双层采集策略
        
        流程：
        1. 使用传统爬虫（通过 MultiSourceOrchestrator）执行采集
        2. 检查结果：
           - 传统爬虫失败（错误/超时） → 降级到 Web Search API
           - 传统爬虫结果数量 < min_results_threshold（默认 3） → Web Search API 补充
           - 传统爬虫结果充足 → 直接返回，不调用 Web Search API
        3. Web Search API 结果经过相同的标准化流程（parse → normalize → 去重 → 入库）
        4. 合并两个来源的结果返回
        """
        ...

    async def check_web_search_quota(self, channel_id: str) -> bool:
        """检查 Web Search API 调用配额
        
        限制：全局每分钟 30 次，单个频道每小时 10 次
        """
        ...

    def should_fallback(self, traditional_results: list[ContentItem],
                        error: Exception | None) -> bool:
        """判断是否需要降级到 Web Search API
        
        触发条件：
        - traditional_results 为空且 error 不为 None（传统爬虫失败）
        - len(traditional_results) < min_results_threshold（结果不足）
        - channel.enable_web_search_fallback 为 True（频道级开关）
        """
        ...
```

Web Search API 降级策略配置：

```python
@dataclass
class WebSearchFallbackConfig:
    """Web Search API 降级策略配置"""
    enabled: bool = True                    # 全局开关
    min_results_threshold: int = 3          # 触发降级的最小结果数阈值
    max_results_per_search: int = 10        # 单次搜索最大结果数
    global_rate_limit_per_minute: int = 30  # 全局每分钟调用上限
    channel_rate_limit_per_hour: int = 10   # 单频道每小时调用上限
    daily_quota: int = 1000                 # 每日调用配额上限
    provider_manager: WebSearchProviderManager  # 多源提供商管理器（Brave/Tavily/SerpApi/Firecrawl）
```

采集来源标记：CrawlTask 表的 `source_type` 字段新增枚举值：

| 值 | 说明 |
| --- | --- |
| traditional | 仅通过传统爬虫采集 |
| web_search_api | 仅通过 Web Search API 采集 |
| mixed | 传统爬虫 + Web Search API 混合采集 |

### 20. 监控模块（Monitor）

通过 Prometheus client 暴露以下核心指标：

- `crawler_requests_total`：爬取请求总数（按数据源、状态分标签）
- `crawler_request_duration_seconds`：爬取请求延迟直方图
- `crawler_success_rate`：爬取成功率
- `celery_queue_depth`：Celery 队列堆积深度
- `cache_hit_rate`：缓存命中率
- `api_request_duration_seconds`：API 请求延迟
- `bloom_filter_capacity_ratio`：Bloom Filter 容量使用率
- `web_search_api_calls_total`：Web Search API 调用总数（按提供商、状态分标签）
- `web_search_api_duration_seconds`：Web Search API 调用延迟直方图
- `web_search_api_daily_usage`：Web Search API 每日调用量（用于费用估算）
- `crawl_fallback_trigger_total`：降级到 Web Search API 的触发次数（按频道类型分标签）

### 分布式爬取流程

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant R as Redis
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant BF as Bloom Filter
    participant DB as PostgreSQL

    S->>S: 检测大批量任务(≥100 URLs)
    S->>S: 拆分为 Task Shards (每片≤50 URLs)
    S->>R: 分发 Shard 到不同 Queue
    
    par Worker 1 处理 Shard A
        W1->>BF: 查询 URL 是否已爬取
        BF-->>W1: 可能存在
        W1->>R: 精确 URL 集合二次确认
        R-->>W1: 未爬取
        W1->>R: 获取分布式锁(TTL=300s)
        R-->>W1: 锁获取成功
        W1->>W1: 执行爬取
        W1->>DB: 内容入库
        W1->>BF: 注册 URL
        W1->>R: 释放锁 + 更新进度
    and Worker 2 处理 Shard B
        W2->>BF: 查询 URL
        W2->>R: 获取锁
        W2->>W2: 执行爬取
        W2->>DB: 内容入库
    end
```

## 数据模型

### ER 关系图

```mermaid
erDiagram
    User ||--o{ Subscription : "订阅"
    User ||--o{ UserRole : "拥有角色"
    Role ||--o{ UserRole : "分配给用户"
    Role ||--o{ RolePermission : "拥有权限"
    Permission ||--o{ RolePermission : "分配给角色"
    
    Channel ||--o{ Content : "包含"
    Channel ||--o{ ChannelTag : "标签规则"
    Channel ||--o{ Subscription : "被订阅"
    Channel ||--o{ CrawlTask : "爬取任务"
    
    Content ||--o{ ContentTag : "标签关联"
    Tag ||--o{ ContentTag : "关联内容"
    Tag ||--o{ ChannelTag : "关联频道"
    Tag ||--o{ TagSynonym : "同义词"
    
    Keyword ||--o| Channel : "自动建频道"
    Keyword ||--o{ Subscription : "被订阅"
    
    ExternalApp ||--o{ ExternalAppScope : "授权范围"
    ExternalApp ||--o{ AuthLog : "操作日志"
```

### 核心表结构

#### User（用户表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 用户 ID |
| username | VARCHAR(64), UNIQUE | 用户名 |
| phone | VARCHAR(20), UNIQUE, NULLABLE | 手机号 |
| password_hash | VARCHAR(128) | bcrypt 哈希（cost=12） |
| status | ENUM(active, locked) | 账户状态 |
| failed_login_count | INT, DEFAULT 0 | 连续登录失败次数 |
| locked_until | TIMESTAMP, NULLABLE | 锁定截止时间 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### Role（角色表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 角色 ID |
| name | VARCHAR(32), UNIQUE | 角色标识（super_admin, admin, user, guest） |
| display_name | VARCHAR(64) | 显示名称 |
| description | TEXT | 角色描述 |
| created_at | TIMESTAMP | 创建时间 |

#### Permission（权限表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 权限 ID |
| resource | VARCHAR(64) | 资源标识（channel, content, tag 等） |
| action | VARCHAR(32) | 操作标识（create, read, update, delete） |
| description | TEXT | 权限描述 |

#### UserRole（用户-角色关联表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| user_id | UUID, FK → User | 用户 ID |
| role_id | UUID, FK → Role | 角色 ID |
| PK | (user_id, role_id) | 联合主键 |

#### RolePermission（角色-权限关联表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| role_id | UUID, FK → Role | 角色 ID |
| permission_id | UUID, FK → Permission | 权限 ID |
| PK | (role_id, permission_id) | 联合主键 |

#### Channel（频道表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 频道 ID |
| name | VARCHAR(128) | 频道名称 |
| type | ENUM(official, custom, keyword) | 频道类型 |
| description | TEXT | 频道描述 |
| status | ENUM(active, paused, deleted) | 频道状态 |
| crawl_config | JSONB | 爬取规则配置（cron、数据源、抓取规则、enable_web_search_fallback 开关） |
| owner_id | UUID, FK → User, NULLABLE | 创建者（自定义频道） |
| keyword_id | UUID, FK → Keyword, NULLABLE | 关联关键词（关键词频道） |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### Content（内容表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 内容 ID |
| channel_id | UUID, FK → Channel | 所属频道 |
| title | VARCHAR(512) | 标题 |
| summary | TEXT | 摘要 |
| body | TEXT | 正文 |
| source_url | VARCHAR(2048), UNIQUE | 来源 URL |
| content_type | ENUM(article, video, image) | 内容类型 |
| media_info | JSONB | 媒体信息（封面URL、视频时长等） |
| embedding | VECTOR(1536) | pgvector 向量字段 |
| content_hash | VARCHAR(64) | 正文 SHA256 哈希 |
| etag | VARCHAR(256), NULLABLE | HTTP ETag |
| last_modified | VARCHAR(128), NULLABLE | HTTP Last-Modified |
| last_checked_at | TIMESTAMP | 最后检查时间 |
| status | ENUM(active, archived, pending_retry) | 内容状态 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

索引：
- `idx_content_source_url` UNIQUE ON (source_url)
- `idx_content_channel_id` ON (channel_id)
- `idx_content_embedding` USING ivfflat ON (embedding vector_cosine_ops)
- `idx_content_hash` ON (content_hash)

#### Tag（标签表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 标签 ID |
| name | VARCHAR(64), UNIQUE | 标签名称（标准名） |
| category | VARCHAR(32) | 标签分类 |
| weight | FLOAT, DEFAULT 1.0 | 默认权重 |
| usage_count | INT, DEFAULT 0 | 使用次数（热度） |
| created_at | TIMESTAMP | 创建时间 |

#### TagSynonym（标签同义词表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 同义词 ID |
| tag_id | UUID, FK → Tag | 标准标签 ID |
| synonym | VARCHAR(64), UNIQUE | 同义词/别名 |

#### ContentTag（内容-标签关联表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| content_id | UUID, FK → Content | 内容 ID |
| tag_id | UUID, FK → Tag | 标签 ID |
| weight | FLOAT | 标签权重（LLM 提取的置信度） |
| source | ENUM(llm, manual) | 标签来源 |
| PK | (content_id, tag_id) | 联合主键 |

#### ChannelTag（频道-标签映射规则表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| channel_id | UUID, FK → Channel | 频道 ID |
| tag_id | UUID, FK → Tag | 标签 ID |
| match_mode | ENUM(exact, contains, weight_threshold) | 匹配模式 |
| threshold | FLOAT, NULLABLE | 权重阈值（weight_threshold 模式） |
| PK | (channel_id, tag_id) | 联合主键 |

#### Keyword（关键词表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 关键词 ID |
| word | VARCHAR(128), UNIQUE | 关键词文本 |
| channel_id | UUID, FK → Channel, NULLABLE | 关联的自动生成频道 |
| status | ENUM(active, archived) | 状态 |
| created_at | TIMESTAMP | 创建时间 |

#### Subscription（订阅表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 订阅 ID |
| user_id | UUID, FK → User | 用户 ID |
| target_type | ENUM(channel, keyword) | 订阅类型 |
| target_id | UUID | 目标 ID（频道或关键词） |
| created_at | TIMESTAMP | 创建时间 |
| UNIQUE | (user_id, target_type, target_id) | 防重复订阅 |

#### CrawlTask（爬取任务表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 任务 ID |
| channel_id | UUID, FK → Channel | 关联频道 |
| status | ENUM(pending, running, success, failed) | 任务状态 |
| source_type | ENUM(traditional, web_search_api, mixed), DEFAULT traditional | 采集来源类型 |
| cron_expression | VARCHAR(64), NULLABLE | cron 调度规则 |
| celery_task_id | VARCHAR(128), NULLABLE | Celery 任务 ID |
| error_log | TEXT, NULLABLE | 错误日志 |
| started_at | TIMESTAMP, NULLABLE | 开始时间 |
| finished_at | TIMESTAMP, NULLABLE | 完成时间 |
| created_at | TIMESTAMP | 创建时间 |

#### ExternalApp（外部应用表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 应用 ID |
| name | VARCHAR(128) | 应用名称 |
| description | TEXT | 应用描述 |
| auth_mode | ENUM(client_credentials, api_key) | 授权模式 |
| client_id | VARCHAR(64), UNIQUE | OAuth2 client_id |
| client_secret_hash | VARCHAR(128) | client_secret 哈希 |
| api_key_hash | VARCHAR(128), NULLABLE | API Key 哈希 |
| callback_url | VARCHAR(2048), NULLABLE | 回调地址 |
| contact_info | VARCHAR(256) | 联系人信息 |
| status | ENUM(active, suspended, revoked) | 应用状态 |
| quota_per_minute | INT | 每分钟请求上限 |
| quota_per_hour | INT | 每小时请求上限 |
| quota_per_day | INT | 每日请求上限 |
| token_ttl | INT, DEFAULT 3600 | Access Token 有效期（秒） |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### ExternalAppScope（外部应用授权范围表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| app_id | UUID, FK → ExternalApp | 应用 ID |
| scope | VARCHAR(64) | 授权范围（如 content:read） |
| PK | (app_id, scope) | 联合主键 |

#### AuthLog（授权操作日志表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 日志 ID |
| app_id | UUID, FK → ExternalApp, NULLABLE | 外部应用 ID |
| operator_id | UUID, FK → User, NULLABLE | 操作人 ID |
| action | VARCHAR(64) | 操作类型 |
| detail | JSONB | 变更详情 |
| created_at | TIMESTAMP | 操作时间 |

#### DataSourceHealth（数据源健康度表）
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | UUID, PK | 记录 ID |
| source_name | VARCHAR(128) | 数据源名称 |
| success_count | INT | 成功次数 |
| failure_count | INT | 失败次数 |
| avg_response_ms | FLOAT | 平均响应时间（毫秒） |
| health_score | FLOAT | 健康度评分（0-1） |
| updated_at | TIMESTAMP | 更新时间 |
