# 实施计划：AI Monitors SZW 智能爬虫平台

## 概述

按照从基础设施到上层服务的顺序，逐步构建完整的 AI 智能爬虫平台。采用 Python FastAPI + Celery + Redis + PostgreSQL + pgvector 技术栈，monorepo 多子服务架构。每个任务增量构建，确保前序任务完成后后续任务可正常衔接。

## 任务列表

- [ ] 1. 项目基础设施搭建
  - [ ] 1.1 初始化 monorepo 项目结构和依赖管理
    - 创建 `ai-monitors-szw/` 根目录及 `services/gateway/`、`services/user/`、`services/auth/`、`services/permission/`、`services/crawler/`、`shared/`、`migrations/`、`tests/` 目录结构
    - 创建 `pyproject.toml`，配置 FastAPI、Celery、Redis、SQLAlchemy、pgvector、alembic、pydantic、httpx、bcrypt、PyJWT 等核心依赖
    - 创建 `.env.example` 模板文件，包含数据库连接、Redis 地址、OSS 凭证、AI API Key 等配置项占位
    - _需求: 20.1, 20.2, 20.3_

  - [ ] 1.2 实现环境配置管理模块（`shared/config/`）
    - 创建 `shared/config/settings.py`，使用 Pydantic BaseSettings 从 `.env` 加载配置
    - 支持多环境配置（dev/test/prod），通过 `APP_ENV` 环境变量切换
    - 确保敏感配置（API Key、密码等）不硬编码，全部从环境变量读取
    - _需求: 20.1, 20.2, 20.3_

  - [ ] 1.3 实现数据库连接与 Session 管理（`shared/db/`）
    - 创建 `shared/db/session.py`，配置 SQLAlchemy async engine 和 async session factory
    - 创建 `shared/db/base.py`，定义 SQLAlchemy declarative base 和通用字段 mixin（id, created_at, updated_at）
    - 启用 pgvector 扩展（`CREATE EXTENSION IF NOT EXISTS vector`）
    - _需求: 4.1, 4.3_

  - [ ] 1.4 实现 Redis 连接管理（`shared/cache/redis_client.py`）
    - 创建 Redis 连接池，按 DB 编号隔离：缓存(db0)、Celery Broker(db1)、分布式锁(db2)、限流(db3)
    - 提供统一的 `get_redis(db: int)` 工厂方法
    - _需求: 3.1, 14.7_

  - [ ] 1.5 配置 Alembic 数据库迁移框架
    - 初始化 `migrations/` 目录，配置 `alembic.ini` 和 `env.py`
    - 确保迁移脚本支持 pgvector 扩展
    - _需求: 4.1, 4.3_


- [ ] 2. 数据模型层实现
  - [ ] 2.1 创建用户体系数据模型
    - 在 `services/user/app/models/` 中创建 User 模型（UUID PK、username、phone、password_hash、status、failed_login_count、locked_until 等字段）
    - 在 `services/permission/app/models/` 中创建 Role、Permission、UserRole、RolePermission 模型
    - 定义表关系和索引（username UNIQUE、phone UNIQUE）
    - _需求: 4.1, 22.1, 22.2, 23.1, 23.2_

  - [ ] 2.2 创建爬虫体系数据模型
    - 在 `services/crawler/app/models/` 中创建 Channel 模型（type ENUM: official/custom/keyword、crawl_config JSONB、enable_web_search_fallback 开关）
    - 创建 Content 模型（embedding VECTOR(1536)、content_hash、etag、last_modified、last_checked_at、status ENUM: active/archived/pending_retry）
    - 创建 Tag、TagSynonym、ContentTag、ChannelTag 模型
    - 创建 Keyword、Subscription、CrawlTask 模型（CrawlTask 含 source_type ENUM: traditional/web_search_api/mixed）
    - 创建 DataSourceHealth 模型
    - 定义所有表关系、索引（source_url UNIQUE、embedding ivfflat 索引、content_hash 索引）
    - _需求: 4.1, 4.2, 4.3, 4.4, 4.5, 33.8_

  - [ ] 2.3 创建外部授权体系数据模型
    - 在 `services/auth/app/models/` 中创建 ExternalApp 模型（auth_mode ENUM: client_credentials/api_key、client_id、client_secret_hash、api_key_hash、quota 配置、status ENUM: active/suspended/revoked）
    - 创建 ExternalAppScope 模型（app_id + scope 联合主键）
    - 创建 AuthLog 模型（操作日志，JSONB detail 字段）
    - _需求: 31.1, 31.2, 31.3, 31.4, 31.5, 31.6, 31.9_

  - [ ] 2.4 创建 Pydantic Schema 层
    - 为所有模型创建对应的 Pydantic request/response schema（`schemas/` 目录）
    - 包含 Channel、Content、Tag、Keyword、Subscription、CrawlTask、User、Role、Permission、ExternalApp 等
    - 实现统一响应格式 `{"code": int, "message": str, "data": object|array|null}`
    - _需求: 29.1_

  - [ ] 2.5 生成初始数据库迁移脚本
    - 运行 `alembic revision --autogenerate` 生成包含所有表的初始迁移
    - 包含 pgvector 扩展启用、预置角色（super_admin、admin、user、guest）和权限数据的 seed
    - _需求: 4.1, 4.2, 4.3, 4.4, 4.5, 23.2_

  - [ ]* 2.6 编写数据模型属性测试
    - **属性: Content 模型 source_url 唯一性约束验证**
    - **验证: 需求 4.2, 7.1**

- [ ] 3. 检查点 — 基础设施与数据模型验证
  - 确保所有数据库迁移可正常执行，表结构与设计文档一致。确保所有测试通过，如有问题请向用户确认。

- [ ] 4. 共享组件层实现
  - [ ] 4.1 实现多级缓存管理器（`shared/cache/cache_manager.py`）
    - 实现 `CacheManager` 类，支持 `get()`、`set()`、`set_null()` 方法
    - 实现分级 TTL 策略：热点数据 300s、温数据 1800s、冷数据 7200s
    - 实现缓存穿透防护（空值缓存 TTL 60s）
    - 实现缓存雪崩防护（TTL ±10% 随机偏移）
    - 实现频道列表缓存 600s、频道详情缓存 300s、热门标签缓存 3600s
    - _需求: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7_

  - [ ]* 4.2 编写缓存管理器属性测试
    - **属性 1: TTL 随机偏移量始终在基础 TTL 的 ±10% 范围内**
    - **验证: 需求 3.4**
    - **属性 2: 空值缓存 TTL 固定为 60 秒**
    - **验证: 需求 3.3**

  - [ ] 4.3 实现滑动窗口限流器（`shared/rate_limiter/`）
    - 实现 `RateLimiter` 类，基于 Redis 滑动窗口算法
    - 支持按 identifier（用户ID/IP/外部应用ID）和不同限流配置进行限流
    - 超限时返回 429 状态码和 `Retry-After` 响应头
    - _需求: 8.5, 8.6, 29.8, 31.10_

  - [ ] 4.4 实现 JWT 工具模块（`shared/auth/`）
    - 实现 JWT Token 签发（Access Token 30min、Refresh Token 7天）
    - 实现 JWT 签名验证、有效期校验
    - 实现 Token 黑名单（Redis 存储，TTL 与 Token 剩余有效期一致）
    - Token Payload 包含 sub(user_id)、roles、permissions、exp、iat、jti
    - _需求: 21.1, 21.2, 21.7_

  - [ ] 4.5 实现 Prometheus 监控指标模块（`shared/monitoring/`）
    - 使用 prometheus_client 定义核心指标：crawler_requests_total、crawler_request_duration_seconds、crawler_success_rate、celery_queue_depth、cache_hit_rate、api_request_duration_seconds、bloom_filter_capacity_ratio
    - 定义 Web Search API 相关指标：web_search_api_calls_total、web_search_api_duration_seconds、web_search_api_daily_usage、crawl_fallback_trigger_total
    - _需求: 16.1, 16.2, 34.14_

  - [ ] 4.6 实现多源提供商管理基类（`shared/providers/`）
    - 创建 `BaseProviderManager` 抽象基类，封装优先级链遍历、Key 轮换、降级切换、配置热更新逻辑
    - 定义 `ProviderConfig` 基础数据类（name、enabled、priority、api_keys、max_rpm、timeout_seconds）
    - 该基类将被 AIProviderManager 和 WebSearchProviderManager 复用
    - _需求: 10.3, 10.5, 10.6, 34.3, 34.4, 34.5_


- [ ] 5. 认证授权服务实现
  - [ ] 5.1 实现 AuthService（`services/auth/app/services/auth_service.py`）
    - 实现 `create_tokens()` 签发 Access Token + Refresh Token
    - 实现 `verify_token()` 验证 JWT 签名、有效期、黑名单检查
    - 实现 `refresh_access_token()` 通过 Refresh Token 无感刷新
    - 实现 `revoke_token()` 将 Token 加入 Redis 黑名单
    - _需求: 21.1, 21.2, 21.3, 21.4, 21.5, 21.6, 21.7, 21.8_

  - [ ] 5.2 实现 UserService（`services/user/app/services/user_service.py`）
    - 实现用户名+密码注册，bcrypt 哈希（cost=12）
    - 实现手机号+验证码注册（验证码接口预留）
    - 实现登录逻辑：验证密码、签发 Token、返回用户信息
    - 实现账户锁定：连续失败 5 次锁定 900 秒
    - 实现用户信息查询和修改接口
    - 注册成功自动分配默认角色（user）
    - _需求: 22.1, 22.2, 22.3, 22.4, 22.5, 22.6_

  - [ ]* 5.3 编写 UserService 单元测试
    - 测试密码哈希验证正确性
    - 测试账户锁定逻辑（连续失败 5 次后锁定 900 秒）
    - 测试注册后自动分配默认角色
    - _需求: 22.2, 22.5, 22.3_

  - [ ] 5.4 实现 PermissionService（`services/permission/app/services/permission_service.py`）
    - 实现 RBAC 权限校验 `check_permission(user_id, resource, action)`
    - 实现外部应用 Scope 校验 `check_scope(app_id, endpoint)`
    - 实现角色 CRUD 和角色-权限关联管理
    - 实现权限缓存（Redis TTL 300s），权限变更时主动清除缓存
    - 实现外部应用 Scope 缓存（Redis TTL 300s），Scope 变更时主动清除缓存
    - _需求: 23.1, 23.2, 23.3, 23.4, 23.5, 23.6, 23.7, 23.8, 23.9, 23.10_

  - [ ] 5.5 实现 ExternalAuthService（`services/auth/app/services/external_auth_service.py`）
    - 实现外部应用注册（生成 client_id/client_secret 或 API Key）
    - 实现 OAuth2 Client Credentials 认证（签发 Access Token，默认有效期 1 小时）
    - 实现 API Key 认证
    - 实现凭证轮换（旧凭证立即失效）
    - 实现调用配额检查（每分钟/每小时/每日上限）
    - 实现应用状态管理（active/suspended/revoked），停用/吊销后立即拒绝请求
    - 记录所有授权变更操作日志到 AuthLog 表
    - _需求: 31.1, 31.2, 31.3, 31.4, 31.5, 31.6, 31.7, 31.8, 31.9, 31.10_

  - [ ]* 5.6 编写 ExternalAuthService 单元测试
    - 测试 client_credentials 认证流程
    - 测试 API Key 认证流程
    - 测试凭证轮换后旧凭证失效
    - 测试配额超限拒绝请求
    - _需求: 31.2, 31.3, 31.8, 31.10_

- [ ] 6. 检查点 — 认证授权服务验证
  - 确保所有测试通过，如有问题请向用户确认。

- [ ] 7. 爬虫核心框架实现
  - [ ] 7.1 实现 BaseCrawler 抽象基类（`services/crawler/crawlers/base.py`）
    - 定义 `fetch()`、`parse()`、`normalize()` 三阶段抽象方法
    - 实现 `run()` 方法执行完整的 fetch → parse → normalize 流程
    - 实现请求限流：每数据源每秒 2 次请求，单 Worker 全局并发上限 10
    - 实现指数退避重试：最大 3 次，初始间隔 2s，退避因子 2（2s→4s→8s）
    - 实现代理池自动轮换（可选配置）
    - 所有重试耗尽后记录错误日志并标记任务失败
    - _需求: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

  - [ ] 7.2 定义 SourceConfig 数据类体系（`services/crawler/crawlers/source_configs.py`）
    - 创建 `SourceConfig` 基类和子类型：RSSSourceConfig、WebPageSourceConfig、ThirdPartyAPISourceConfig、VideoSourceConfig、WebSearchSourceConfig
    - 创建 `ContentItem` 标准化输出数据类（标题、摘要、正文、来源URL、类型、媒体信息）
    - _需求: 1.1, 1.2_

  - [ ] 7.3 实现 Deduplicator 去重模块（`services/crawler/dedup/`）
    - 实现 `bloom_filter.py`：基于 Redis 的 Bloom Filter，误判率 ≤ 0.1%，预期容量 1000 万条 URL
    - 实现 `simhash.py`：SimHash 算法，海明距离 ≤ 3 视为重复
    - 实现 `deduplicator.py`：两级 URL 去重（Bloom Filter 快速判重 → Redis 精确确认）+ SimHash 近似去重
    - URL 指纹缓存 TTL 604800s（7天），SimHash 指纹缓存 TTL 259200s（3天）
    - Bloom Filter 容量 ≥ 80% 时触发告警
    - _需求: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8, 7.9, 7.10_

  - [ ]* 7.4 编写 Deduplicator 属性测试
    - **属性 1: 已注册的 URL 必定被判定为重复（无漏判）**
    - **验证: 需求 7.1, 7.6, 7.7**
    - **属性 2: SimHash 海明距离 ≤ 3 的内容对必定被判定为近似重复**
    - **验证: 需求 7.2**

  - [ ] 7.5 实现 IncrementalDetector 增量检测器（`services/crawler/crawlers/incremental.py`）
    - 实现 `compute_hash()` 计算内容正文 SHA256 哈希
    - 实现 `check_http_cache()` 发送条件请求（If-None-Match / If-Modified-Since），处理 304 响应
    - 实现 `detect_change()` 对比新旧 Content Hash，判断内容是否变化
    - 内容未变化时仅更新 last_checked_at，不修改内容记录（幂等性）
    - 内容变化时更新内容、content_hash、updated_at，并触发标签重新提取
    - _需求: 33.1, 33.2, 33.3, 33.4, 33.5, 33.6, 33.7, 33.8, 33.9_

  - [ ]* 7.6 编写 IncrementalDetector 属性测试
    - **属性 3: 相同内容的 SHA256 哈希值始终一致（确定性）**
    - **验证: 需求 33.1, 33.9**
    - **属性 4: 内容未变化时数据库记录保持不变（幂等性）**
    - **验证: 需求 33.3, 33.9**


- [ ] 8. AI 多源聚合与标签体系实现
  - [ ] 8.1 实现 TagExtractor 抽象接口和各提供商实现（`services/crawler/extractors/`）
    - 创建 `base.py`：定义 `TagExtractor` 抽象接口和 `TagResult` 数据类
    - 创建 `siliconflow.py`：硅基流动 API 实现
    - 创建 `deepseek.py`：DeepSeek API 实现
    - 创建 `qwen.py`：通义千问 API 实现
    - 创建 `local_model.py`：本地模型兜底实现
    - 所有实现遵循统一的 `TagExtractor` 接口规范
    - _需求: 10.2, 10.4_

  - [ ] 8.2 实现 AIProviderManager（`services/crawler/extractors/provider_manager.py`）
    - 继承 `BaseProviderManager`，实现 AI API 多源聚合管理
    - 实现 `extract_tags()` 按优先级链调用（硅基流动 → DeepSeek → Qwen → 本地模型）
    - 实现 `generate_embedding()` 按优先级链生成 1536 维 embedding 向量
    - 实现 `rotate_key()` 同一提供商多 Key 轮换
    - 实现 `reload_config()` 从 Redis 热更新配置
    - 记录每次调用使用的提供商和 Key 标识
    - _需求: 10.2, 10.3, 10.5, 10.6, 10.8_

  - [ ]* 8.3 编写 AIProviderManager 属性测试
    - **属性 5: 当高优先级提供商可用时，始终使用最高优先级提供商**
    - **验证: 需求 10.3**
    - **属性 6: 标签提取结果序列化再反序列化产生等价的标签列表（往返一致性）**
    - **验证: 需求 10.9**

  - [ ] 8.4 实现标签体系管理逻辑
    - 在 `services/crawler/app/services/` 中实现标签 CRUD 服务
    - 实现标签同义词映射（如 "人工智能" ↔ "AI"）
    - 标签提取结果包含已有同义词时自动归并到标准标签
    - 缓存热门标签到 Redis
    - 标签提取完成后写入 Tag 表并建立 ContentTag 关联
    - _需求: 10.7, 11.1, 11.2, 11.3, 11.4_

  - [ ] 8.5 实现 RuleEngine 规则匹配引擎（`services/crawler/app/services/rule_engine.py`）
    - 实现基于 ChannelTag 映射规则的内容-频道匹配
    - 支持精确匹配、包含匹配、权重阈值三种模式
    - 标签提取完成后执行规则匹配，一条内容可匹配多个频道
    - _需求: 12.1, 12.2, 12.3, 12.4_

  - [ ] 8.6 实现 VectorSearchService（`services/crawler/app/vector/`）
    - 实现 `generate_embedding()` 通过 AIProviderManager 生成 embedding
    - 实现 `search_similar()` 基于 pgvector 余弦距离检索相似内容（top_n 默认 10，最大 50）
    - 实现 `search_by_text()` 文本转 embedding 后检索
    - 实现 `hybrid_search()` 标签匹配 + 向量相似度双重校验
    - embedding 生成失败时记录错误日志并标记内容为 pending_retry
    - _需求: 13.1, 13.2, 13.3, 13.4, 13.5_

- [ ] 9. 检查点 — AI 聚合与标签体系验证
  - 确保所有测试通过，如有问题请向用户确认。

- [ ] 10. Web Search API 多源聚合与采集策略实现
  - [ ] 10.1 实现 WebSearchProviderManager（`shared/providers/web_search_provider_manager.py`）
    - 继承 `BaseProviderManager`，实现 Web Search API 多源聚合管理
    - 实现 `search()` 按优先级链调用（Brave Search → Tavily → SerpApi → Firecrawl）
    - 实现 `rotate_key()` 同一提供商多 Key 轮换
    - 实现 `reload_config()` 从 Redis 热更新配置
    - 记录每次调用使用的提供商和 Key 标识
    - _需求: 34.1, 34.3, 34.4, 34.5, 34.13_

  - [ ] 10.2 实现 WebSearchCrawler（`services/crawler/crawlers/websearch.py`）
    - 继承 BaseCrawler，通过 WebSearchProviderManager 调用 Web Search API
    - 搜索结果经过标准化流程（parse → normalize → 去重 → 标签提取 → 入库）
    - _需求: 34.1, 34.8_

  - [ ] 10.3 实现 CrawlStrategyManager（`services/crawler/crawlers/strategy.py`）
    - 实现 `crawl_with_fallback()` 双层采集策略：传统爬虫优先 + Web Search API 降级
    - 实现 `should_fallback()` 降级判断：传统爬虫失败或结果数量 < min_results_threshold（默认 3）
    - 实现 `check_web_search_quota()` 配额检查：全局每分钟 30 次，单频道每小时 10 次
    - 支持频道级 `enable_web_search_fallback` 开关和全局开关
    - CrawlTask 记录标注采集来源（traditional/web_search_api/mixed）
    - _需求: 6.4, 6.5, 9.6, 34.2, 34.6, 34.7, 34.9, 34.10, 34.11_

  - [ ] 10.4 实现 MultiSourceOrchestrator（`services/crawler/crawlers/orchestrator.py`）
    - 实现 `parallel_fetch()` 多数据源并行采集，竞速策略（asyncio.as_completed）
    - 实现 `update_health_score()` 数据源健康度评分（success_rate * 0.7 + (1 - normalized_latency) * 0.3）
    - 实现 `get_weighted_sources()` 按健康度排序，低于 0.3 阈值自动降权
    - _需求: 15.1, 15.2, 15.3, 15.4_

  - [ ]* 10.5 编写 CrawlStrategyManager 单元测试
    - 测试传统爬虫成功时不触发 Web Search API
    - 测试传统爬虫失败时自动降级到 Web Search API
    - 测试结果不足时 Web Search API 补充采集
    - 测试配额超限时拒绝 Web Search API 调用
    - _需求: 34.2, 34.6, 34.7, 34.11_


- [ ] 11. 具体爬虫实现
  - [ ] 11.1 实现 NewsCrawler（`services/crawler/crawlers/news.py`）
    - 继承 BaseCrawler，使用 RSSSourceConfig
    - 支持 RSS 解析和 NewsAPI 调用两种采集方式
    - 输出标准化 ContentItem
    - _需求: 17.1, 17.4_

  - [ ] 11.2 实现 BlogCrawler（`services/crawler/crawlers/blog.py`）
    - 继承 BaseCrawler，使用 WebPageSourceConfig
    - 支持 BeautifulSoup 和 Playwright 两种页面解析方式
    - 通过 CSS/XPath 选择器配置提取内容
    - _需求: 17.2, 17.4_

  - [ ] 11.3 实现 WechatCrawler（`services/crawler/crawlers/wechat.py`）
    - 继承 BaseCrawler，使用 ThirdPartyAPISourceConfig
    - 支持 NewRank / 搜狗微信等第三方 API
    - _需求: 17.3, 17.4_

  - [ ] 11.4 实现 DouyinCrawler（`services/crawler/crawlers/douyin.py`）
    - 继承 BaseCrawler，使用 VideoSourceConfig
    - 实现三级降级策略：自建爬虫 → 免费 API → 付费 API
    - 采集视频元信息（标题、简介、封面URL、播放链接、时长）
    - _需求: 18.1, 18.3, 18.6_

  - [ ] 11.5 实现 OSSStorage 文件存储服务（`services/crawler/storage/oss.py`）
    - 封装阿里云 OSS SDK，实现 `upload()` 接口
    - 实现上传失败自动重试（次数可配置）
    - 实现带有效期的签名 URL 生成
    - 支持封面图、缩略图和视频文件上传
    - _需求: 18.4, 18.5, 19.1, 19.2, 19.3, 19.4_

- [ ] 12. 任务调度与通知服务实现
  - [ ] 12.1 配置 Celery 应用和任务定义（`services/crawler/workers/`）
    - 创建 `celery_app.py` 配置 Celery + Redis Broker
    - 创建 `tasks.py` 定义异步任务：爬取任务、标签提取任务、embedding 生成任务
    - 创建 `beat_schedule.py` 配置 Celery Beat 定时任务
    - 按内容品类分配不同 Queue
    - _需求: 2.1, 2.2, 10.1_

  - [ ] 12.2 实现 DynamicScheduler（`services/crawler/app/services/scheduler.py`）
    - 实现 `register_task()` 动态注册定时任务
    - 实现 `unregister_task()` 注销定时任务
    - 实现 `pause_task()` 暂停定时任务
    - 实现 `adjust_for_time_period()` 闲时/忙时策略切换（闲时频率 3 倍，60 秒内完成调整）
    - 实现 `shard_task()` 大批量任务分片（≥100 URLs 时拆分，每片 ≤50 URLs）
    - 实现热门频道和关键词优先级提升
    - _需求: 2.3, 2.4, 2.5, 5.1, 5.2, 5.3, 14.1, 14.2, 14.3, 14.4, 14.5, 14.6, 14.10_

  - [ ] 12.3 实现分布式锁与 Worker 状态管理
    - 实现 Redis 分布式锁（默认超时 300s），防止多 Worker 同时爬取同一 URL
    - 锁超时后自动释放，允许其他 Worker 重新获取
    - 通过 Redis 实时同步 Worker 爬取进度（已完成、失败、当前处理 URL）
    - Worker 心跳超时 60s 后，120s 内重新分配未完成任务
    - _需求: 14.7, 14.8, 14.9, 14.11, 14.12_

  - [ ] 12.4 实现 NotificationService（`services/crawler/app/notification/`）
    - 实现 WebSocket 连接管理（注册/注销）
    - 实现 `notify_crawl_complete()` 爬取完成通知（优先 WebSocket，降级 Redis 轮询队列）
    - 实现 `poll_results()` 轮询接口
    - _需求: 8.4_

  - [ ]* 12.5 编写 DynamicScheduler 单元测试
    - 测试闲时/忙时频率切换逻辑
    - 测试任务分片（≥100 URLs 拆分为 ≤50 URLs/片）
    - 测试动态注册/注销/暂停任务
    - _需求: 14.3, 14.4, 14.6, 14.10_

- [ ] 13. 检查点 — 爬虫框架与调度器验证
  - 确保所有测试通过，如有问题请向用户确认。


- [ ] 14. API 网关中间件层实现
  - [ ] 14.1 实现 FastAPI 主入口和中间件（`services/gateway/app/`）
    - 创建 `main.py` FastAPI 应用入口，配置 CORS、OpenAPI 文档（`/docs`）
    - 实现请求追踪中间件：所有响应头包含 `X-Request-ID`
    - 实现统一异常处理：400（JSON 解析错误）、401（未认证）、403（权限不足）、404（资源不存在）、422（参数校验错误）、429（限流）、500（内部错误，不暴露堆栈）
    - 实现统一响应格式 `{"code": int, "message": str, "data": object|array|null}`
    - _需求: 29.1, 29.2, 29.3, 29.4, 29.5, 29.6, 29.7_

  - [ ] 14.2 实现鉴权中间件
    - 实现系统用户 JWT Token 鉴权（从 Authorization Bearer 头提取）
    - 实现外部应用 API Key 鉴权（从 X-API-Key 头提取）
    - 实现外部应用 OAuth2 Access Token 鉴权
    - 集成 PermissionService 进行 RBAC 权限校验和 Scope 校验
    - _需求: 21.4, 23.4, 23.5, 23.8, 23.9, 32.8, 32.9_

  - [ ] 14.3 实现限流中间件
    - 集成 RateLimiter，按 API 类型和用户身份应用不同限流配置
    - 搜索 API：认证 30次/分钟，匿名 10次/分钟
    - 频道/内容/标签 API：认证 60次/分钟，匿名 20次/分钟
    - 订阅 API：认证 30次/分钟
    - 登录 10次/IP/分钟，注册 5次/IP/分钟
    - 外部应用按 Quota 配置独立限流
    - 超限返回 429 + Retry-After
    - _需求: 8.6, 24.7, 25.5, 26.5, 27.7, 28.5, 29.8, 30.7_

- [ ] 15. API 路由层实现
  - [ ] 15.1 实现系统用户认证 API（`services/gateway/app/api/v1/auth.py`）
    - `POST /api/v1/auth/register` 用户注册（201）
    - `POST /api/v1/auth/login` 用户登录（200，返回 Access Token + Refresh Token）
    - `POST /api/v1/auth/refresh` 刷新 Token
    - `POST /api/v1/auth/logout` 登出（Token 加入黑名单）
    - `GET /api/v1/auth/me` 查询当前用户信息
    - `PUT /api/v1/auth/password` 修改密码（验证旧密码）
    - _需求: 30.1, 30.2, 30.3, 30.4, 30.5, 30.6, 30.7_

  - [ ] 15.2 实现频道 API（`services/gateway/app/api/v1/channels.py`）
    - `POST /api/v1/channels` 创建频道（201）
    - `GET /api/v1/channels` 查询频道列表（分页、类型筛选、排序，默认 20 条/页，最大 100）
    - `GET /api/v1/channels/{channel_id}` 查询频道详情（含标签和爬取规则）
    - `PUT /api/v1/channels/{channel_id}` 更新频道（200）
    - `DELETE /api/v1/channels/{channel_id}` 删除频道（204）
    - 频道不存在返回 404
    - 创建/删除频道时联动 DynamicScheduler 注册/注销定时任务
    - _需求: 24.1, 24.2, 24.3, 24.4, 24.5, 24.6, 24.7, 6.1, 6.2, 6.3_

  - [ ] 15.3 实现内容 API（`services/gateway/app/api/v1/contents.py`）
    - `GET /api/v1/channels/{channel_id}/contents` 查询频道内容列表（分页、时间范围、排序）
    - `GET /api/v1/contents/{content_id}` 查询内容详情（含关联标签）
    - `GET /api/v1/contents/{content_id}/tags` 查询内容标签列表
    - 内容不存在返回 404
    - _需求: 28.1, 28.2, 28.3, 28.4, 28.5_

  - [ ] 15.4 实现搜索 API（`services/gateway/app/api/v1/search.py`）
    - `GET /api/v1/search` 关键词搜索（支持 q、source_type、date_from/date_to、page/page_size）
    - `GET /api/v1/search/similar/{content_id}` 向量相似度搜索（top_n 默认 10，最大 50）
    - 搜索响应包含 total、page、page_size、results 字段
    - 参数不合法返回 422
    - 实现搜索触发爬取逻辑：缓存 → 数据库 → 异步触发 Web Search API 爬取
    - 搜索触发爬取频率限制：同一用户 5次/分钟，同一关键词全局 10次/分钟
    - _需求: 25.1, 25.2, 25.3, 25.4, 25.5, 8.1, 8.2, 8.3, 8.4, 8.5_

  - [ ] 15.5 实现订阅 API（`services/gateway/app/api/v1/subscriptions.py`）
    - `POST /api/v1/subscriptions` 创建订阅（201），关键词订阅时自动创建频道并注册定时任务
    - `GET /api/v1/subscriptions` 查询订阅列表（分页、类型筛选）
    - `DELETE /api/v1/subscriptions/{subscription_id}` 取消订阅（204），关键词订阅取消时注销定时任务
    - 重复订阅返回 409
    - _需求: 26.1, 26.2, 26.3, 26.4, 26.5, 9.1, 9.2, 9.3, 9.4, 9.5_

  - [ ] 15.6 实现标签管理 API（`services/gateway/app/api/v1/tags.py`）
    - `GET /api/v1/tags` 查询标签列表（分页、搜索、热度排序）
    - `POST /api/v1/tags` 创建标签（需 admin 权限）
    - `PUT /api/v1/tags/{tag_id}` 更新标签（需 admin 权限）
    - `DELETE /api/v1/tags/{tag_id}` 删除标签（需 super_admin 权限，校验关联内容）
    - `GET /api/v1/tags/hot` 热门标签 Top N（limit 默认 20，最大 100）
    - `POST /api/v1/tags/{tag_id}/synonyms` 管理同义词映射（需 admin 权限）
    - _需求: 27.1, 27.2, 27.3, 27.4, 27.5, 27.6, 27.7_

  - [ ] 15.7 实现外部应用管理 API（`services/gateway/app/api/v1/external_apps.py`）
    - `POST /api/v1/external-apps` 注册外部应用（需 admin 权限，201）
    - `GET /api/v1/external-apps` 查询外部应用列表（需 admin 权限，分页、状态筛选）
    - `GET /api/v1/external-apps/{app_id}` 查询外部应用详情（含 Scope 和 Quota 使用情况）
    - `PUT /api/v1/external-apps/{app_id}` 更新外部应用信息
    - `PUT /api/v1/external-apps/{app_id}/status` 变更应用状态（启用/停用/吊销）
    - `POST /api/v1/external-apps/{app_id}/rotate-secret` 重新生成凭证
    - `POST /api/v1/external-auth/token` 外部应用获取 Access Token（OAuth2 Client Credentials）
    - `GET /api/v1/external-apps/{app_id}/logs` 查询调用日志和授权变更日志
    - _需求: 32.1, 32.2, 32.3, 32.4, 32.5, 32.6, 32.7, 32.8, 32.9, 32.10_

  - [ ] 15.8 实现 WebSocket 端点（`services/gateway/app/api/v1/ws.py`）
    - `ws://host/api/v1/ws/search-notify` WebSocket 搜索通知端点
    - `GET /api/v1/search/async-results` 轮询异步爬取结果
    - _需求: 8.4_

  - [ ]* 15.9 编写 API 路由集成测试
    - 测试认证 API 完整流程（注册 → 登录 → 刷新 → 登出）
    - 测试频道 CRUD 完整流程
    - 测试搜索触发爬取流程
    - 测试外部应用认证流程（Client Credentials + API Key）
    - 测试限流返回 429
    - _需求: 30.1-30.7, 24.1-24.7, 25.1-25.5, 32.1-32.10, 29.8_

- [ ] 16. 检查点 — API 层完整性验证
  - 确保所有测试通过，如有问题请向用户确认。


- [ ] 17. 业务流程串联与集成
  - [ ] 17.1 实现官方频道定时爬取完整流程
    - 串联 DynamicScheduler → BaseCrawler → Deduplicator → IncrementalDetector → 入库 → TagExtractor → RuleEngine → 频道匹配
    - 支持通过数据库配置管理爬取频率、数据源和抓取规则
    - 管理员修改配置后下一个调度周期生效
    - _需求: 5.1, 5.2, 5.3_

  - [ ] 17.2 实现用户自定义频道爬取完整流程
    - 串联频道创建 → DynamicScheduler 注册 → CrawlStrategyManager（传统爬虫 + Web Search API 降级）→ 去重 → 入库 → 标签提取
    - 频道删除时注销任务，停用时暂停任务
    - _需求: 6.1, 6.2, 6.3, 6.4, 6.5_

  - [ ] 17.3 实现关键词搜索触发爬取完整流程
    - 串联搜索请求 → 缓存查询 → 数据库查询 → 异步触发 Web Search API → 入库 → 缓存回填 → WebSocket/轮询通知
    - 搜索触发爬取频率限制
    - _需求: 8.1, 8.2, 8.3, 8.4, 8.5_

  - [ ] 17.4 实现关键词订阅与自动建频道完整流程
    - 串联关键词订阅 → 自动创建频道 → 注册定时任务 → CrawlStrategyManager 增量更新 → 过期内容归档
    - 取消订阅时注销定时任务
    - 结果不足时 Web Search API 补充采集
    - _需求: 9.1, 9.2, 9.3, 9.4, 9.5, 9.6_

  - [ ] 17.5 实现内容入库后处理完整流水线
    - 串联内容入库 → Celery 异步标签提取 → 标签同义词归并 → ContentTag 关联 → RuleEngine 频道匹配 → embedding 生成 → 向量存储
    - _需求: 10.1, 10.7, 11.4, 13.1_

- [ ] 18. 监控与 Docker 部署配置
  - [ ] 18.1 配置 Prometheus 指标暴露端点
    - 在 FastAPI 应用中添加 `/metrics` 端点暴露 Prometheus 指标
    - 配置 Grafana 监控看板（爬取成功率、延迟、队列深度、缓存命中率、Web Search API 调用统计）
    - 配置告警规则：爬取失败率超阈值、队列积压超阈值
    - _需求: 16.1, 16.2, 16.3, 16.4, 34.14_

  - [ ] 18.2 创建 Docker Compose 部署配置
    - 创建各子服务 Dockerfile
    - 创建 `docker-compose.yml` 编排 FastAPI、Celery Worker、Celery Beat、PostgreSQL、Redis、Prometheus、Grafana
    - 配置服务间网络和环境变量
    - _需求: 20.1, 20.3_

- [ ] 19. 最终检查点 — 全系统集成验证
  - 确保所有测试通过，确保各模块间集成正常。如有问题请向用户确认。

## 备注

- 标记 `*` 的任务为可选任务，可跳过以加速 MVP 交付
- 每个任务引用了具体的需求编号，确保需求可追溯
- 检查点任务用于阶段性验证，确保增量构建的正确性
- 属性测试验证核心组件的通用正确性属性
- 单元测试验证具体业务逻辑和边界条件
