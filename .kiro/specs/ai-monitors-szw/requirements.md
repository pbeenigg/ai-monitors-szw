# 需求文档

## 简介

AI Monitors SZW 是一个智能爬虫系统，旨在从多种数据源（新闻、博客、微信公众号、抖音、视频号等）自动采集内容，通过 LLM 进行语义标签提取和多维度分类，并支持频道定时爬取、关键词触发式异步爬取、向量相似度检索等功能。系统基于 FastAPI + Celery + Redis + PostgreSQL + pgvector 技术栈构建，具备分布式扩展能力和多级缓存策略。

## 术语表

- **System（系统）**: AI Monitors SZW 爬虫系统整体
- **Crawler（爬虫）**: 负责从数据源抓取内容的模块，遵循统一的 BaseCrawler 接口
- **Channel（频道）**: 内容聚合单元，分为官方频道、用户自定义频道、关键词自动生成频道三种类型
- **Content（内容）**: 爬取到的标准化内容对象，包含标题、摘要、正文、来源URL、类型、媒体信息等
- **Tag（标签）**: 内容的语义分类标记，包含名称、权重、来源属性
- **Tag_Extractor（标签提取器）**: 负责从内容中提取语义标签的模块，支持硅基流动 API 和本地模型两种实现
- **Scheduler（调度器）**: 基于 Celery Beat 的任务调度模块，管理定时和动态任务
- **Cache（缓存层）**: 基于 Redis 的多级缓存模块，提供分级 TTL 策略
- **Deduplicator（去重器）**: 负责内容去重的模块，支持 URL 精确去重和 SimHash 近似去重
- **Vector_Store（向量存储）**: 基于 pgvector 的向量检索模块，用于内容相似度计算
- **OSS_Storage（对象存储）**: 基于阿里云 OSS 的文件存储模块，用于媒体文件存储
- **Rule_Engine（规则引擎）**: 负责内容与频道匹配的规则匹配模块
- **Monitor（监控模块）**: 基于 Prometheus + Grafana 的系统监控和告警模块
- **Keyword（关键词）**: 用户订阅的搜索词，可触发异步爬取和自动建频道
- **Subscription（订阅）**: 用户与频道或关键词之间的订阅关系
- **CrawlTask（爬取任务）**: 爬取任务记录，包含状态、调度规则、执行日志
- **API_Gateway（API 网关）**: 基于 FastAPI 的 REST API 路由层，提供频道、内容、标签、订阅、搜索等接口
- **Auth_Service（认证服务）**: 统一鉴权服务，负责用户认证、Token 签发与校验
- **SSO_Provider（单点登录提供者）**: 基于 JWT 的单点登录服务，实现跨子服务统一鉴权
- **User_Service（用户服务）**: 用户体系子服务，管理用户注册、登录、个人信息
- **Permission_Service（权限服务）**: 独立的用户权限服务系统，管理角色、权限和资源访问控制
- **Rate_Limiter（限流器）**: API 请求频率限制模块，基于 Redis 滑动窗口算法实现
- **External_App（外部应用）**: 经过注册和授权的第三方外部系统，通过 API Key 或 OAuth2 Client Credentials 方式调用本系统接口
- **External_Auth_Service（外部授权服务）**: 负责外部应用注册、授权凭证管理、接口范围控制和调用配额管理的服务模块
- **Client_Credentials（客户端凭证）**: OAuth2 Client Credentials 授权模式下分配给外部应用的 client_id 和 client_secret 凭证对
- **API_Key（API 密钥）**: 分配给外部应用的唯一密钥，用于简化模式下的接口调用认证
- **Scope（授权范围）**: 外部应用被授权可访问的接口集合，以资源和操作粒度定义（如 `content:read`、`search:query`）
- **Quota（调用配额）**: 外部应用在指定时间窗口内允许的最大 API 调用次数
- **Bloom_Filter（布隆过滤器）**: 基于 Redis 的概率型数据结构，用于分布式场景下高效判断 URL 是否已被爬取，所有 Worker 节点共享同一实例
- **Content_Hash（内容哈希）**: 对已爬取内容正文计算的哈希值（SHA256），用于检测内容是否发生变化
- **ETag**: HTTP 响应头中的实体标签，用于标识资源版本，配合 If-None-Match 请求头实现条件请求
- **Last_Modified**: HTTP 响应头中的资源最后修改时间，配合 If-Modified-Since 请求头实现条件请求
- **Distributed_Lock（分布式锁）**: 基于 Redis 的分布式互斥锁，防止多个 Worker 同时爬取同一 URL
- **Task_Shard（任务分片）**: 将大批量爬取任务拆分为多个子任务，分配给不同 Worker 节点并行执行
- **闲时时段**: 每日凌晨 01:00 至 07:00（UTC+8），系统负载较低的时段
- **忙时时段**: 每日 07:00 至次日凌晨 01:00（UTC+8），用户活跃的时段
- **Web_Search_API（Web 搜索 API）**: 第三方付费搜索 API 服务（如 Brave Search、Tavily、SerpApi、Firecrawl），作为传统爬虫的增强降级层，支持多源聚合和配置化切换
- **CrawlStrategyManager（采集策略管理器）**: 负责协调传统爬虫和 Web Search API 的双层采集策略，管理降级触发条件和配额控制
- **AIProviderManager（AI 提供商管理器）**: 负责管理多个 AI API 提供商（硅基流动、DeepSeek、Qwen 等）的优先级、降级链和 Key 轮换，提供统一的标签提取和 embedding 生成接口
- **WebSearchProviderManager（Web Search 提供商管理器）**: 负责管理多个 Web Search API 提供商（Brave Search、Tavily、SerpApi、Firecrawl）的优先级、降级链和 Key 轮换

## 需求

### 需求 1：爬虫基础框架

**用户故事：** 作为开发者，我希望系统提供统一的爬虫接口抽象，以便能够快速接入不同数据源并保持一致的数据输出格式。

#### 验收标准

1. THE Crawler SHALL 实现统一的 `BaseCrawler` 接口，包含 `fetch()`、`parse()`、`normalize()` 三个阶段
2. WHEN Crawler 完成内容抓取后，THE Crawler SHALL 输出标准化的 ContentItem 对象，包含标题、摘要、正文、来源URL、类型和媒体信息字段
3. THE Crawler SHALL 支持请求限流配置，默认限制为每个数据源每秒 2 次请求，单个 Worker 全局并发上限为 10 个请求
4. WHEN 请求失败时，THE Crawler SHALL 按照指数退避策略进行自动重试，默认最大重试 3 次，初始间隔 2 秒，退避因子 2（即 2s、4s、8s）
5. WHERE 代理池已配置，THE Crawler SHALL 自动轮换代理 IP 发送请求
6. IF Crawler 在所有重试耗尽后仍然失败，THEN THE Crawler SHALL 记录错误日志并将任务标记为失败状态

### 需求 2：任务调度系统

**用户故事：** 作为系统管理员，我希望系统具备灵活的任务调度能力，以便管理定时爬取任务和动态任务的生命周期。

#### 验收标准

1. THE Scheduler SHALL 基于 Celery + Redis 实现消息队列和结果后端
2. THE Scheduler SHALL 通过 Celery Beat 支持 cron 表达式定义定时任务
3. WHEN 用户创建新的订阅或频道时，THE Scheduler SHALL 动态注册对应的定时爬取任务
4. WHEN 用户删除或停用频道时，THE Scheduler SHALL 自动注销对应的定时任务
5. THE Scheduler SHALL 记录每个 CrawlTask 的状态（待执行、执行中、成功、失败）和执行日志

### 需求 3：多级缓存层

**用户故事：** 作为用户，我希望搜索结果能够快速返回，以便获得流畅的使用体验。

#### 验收标准

1. THE Cache SHALL 使用 Redis 缓存关键词搜索结果
2. THE Cache SHALL 实现分级 TTL 策略：热点数据（访问频率 ≥ 10次/小时）TTL 设置为 300 秒（5 分钟），温数据（访问频率 1-9次/小时）TTL 设置为 1800 秒（30 分钟），冷数据（访问频率 < 1次/小时）TTL 设置为 7200 秒（2 小时）
3. THE Cache SHALL 实现缓存穿透防护，对不存在的 key 设置空值缓存，空值缓存 TTL 为 60 秒
4. THE Cache SHALL 实现缓存雪崩防护，对同类 key 的 TTL 添加 ±10% 的随机偏移量
5. WHEN 缓存命中时，THE System SHALL 直接返回缓存数据，跳过数据库查询
6. THE Cache SHALL 对频道列表缓存设置 TTL 为 600 秒（10 分钟），对频道详情缓存设置 TTL 为 300 秒（5 分钟）
7. THE Cache SHALL 对标签热门排行缓存设置 TTL 为 3600 秒（1 小时）

### 需求 4：数据模型与存储

**用户故事：** 作为开发者，我希望系统具备完善的数据模型设计，以便支撑频道管理、内容存储、标签分类和向量检索等核心功能。

#### 验收标准

1. THE System SHALL 在 PostgreSQL 中创建 Channel 表，支持官方、用户自定义、关键词自动生成三种频道类型
2. THE System SHALL 在 PostgreSQL 中创建 Content 表，使用 JSONB 存储灵活的内容元数据
3. THE System SHALL 在 Content 表中预留 `embedding vector(1536)` 字段，启用 pgvector 扩展
4. THE System SHALL 创建 Tag、ContentTag、ChannelTag 表，支持内容与标签的多对多关联以及频道与标签的映射规则
5. THE System SHALL 创建 Keyword、Subscription、CrawlTask 表，支持关键词管理、用户订阅和爬取任务记录

### 需求 5：官方频道定时爬取

**用户故事：** 作为系统管理员，我希望官方频道能够按照预设规则自动定时爬取内容，以便保持内容的持续更新。

#### 验收标准

1. THE Scheduler SHALL 按照预设的 cron 规则定时触发官方频道的爬取任务
2. THE System SHALL 支持通过数据库配置管理爬取频率、数据源和抓取规则，无需修改代码
3. WHEN 管理员修改官方频道的爬取配置时，THE Scheduler SHALL 在下一个调度周期生效新配置

### 需求 6：用户自定义频道爬取

**用户故事：** 作为用户，我希望能够创建自定义频道并绑定爬取规则，以便系统自动为我采集感兴趣的内容。

#### 验收标准

1. WHEN 用户创建自定义频道并绑定爬取规则时，THE Scheduler SHALL 动态注册对应的 Celery 定时任务
2. WHEN 用户删除自定义频道时，THE Scheduler SHALL 自动注销对应的定时任务并停止爬取
3. WHEN 用户停用自定义频道时，THE Scheduler SHALL 暂停对应的定时任务，保留配置以便恢复
4. WHEN 传统爬虫（页面解析/RSS/第三方 API）对自定义频道爬取失败或返回结果为空时，THE System SHALL 自动降级到 Web Search API 进行补充采集，将搜索结果合并入该频道
5. THE System SHALL 支持在频道爬取配置中设置 `enable_web_search_fallback` 开关（默认开启），允许用户控制是否启用 Web Search API 降级策略

### 需求 7：内容去重

**用户故事：** 作为用户，我希望系统能够自动去除重复内容，以便浏览到的都是不重复的有效信息。

#### 验收标准

1. THE Deduplicator SHALL 基于 URL 进行精确去重，相同 URL 的内容只入库一次
2. THE Deduplicator SHALL 基于 SimHash 算法进行内容指纹近似去重，SimHash 海明距离 ≤ 3（对应相似度约 95.3%）的内容视为重复
3. WHEN 新内容准备入库时，THE Deduplicator SHALL 在入库前完成去重校验
4. IF 内容被判定为重复，THEN THE Deduplicator SHALL 跳过入库并记录去重日志
5. THE Deduplicator SHALL 将 URL 指纹缓存在 Redis 中，TTL 设置为 604800 秒（7 天），SimHash 指纹缓存 TTL 设置为 259200 秒（3 天）
6. THE Deduplicator SHALL 在 Redis 中维护全局共享的 Bloom_Filter 实例，所有 Worker 节点通过该实例进行 URL 去重判断
7. WHEN 新 URL 准备爬取时，THE Deduplicator SHALL 优先查询 Bloom_Filter 进行快速判重，若 Bloom_Filter 判定为"可能存在"，再通过 Redis 精确 URL 集合进行二次确认
8. WHEN 新 URL 确认未爬取并完成入库后，THE Deduplicator SHALL 将该 URL 同时写入 Bloom_Filter 和 Redis 精确 URL 集合
9. THE Bloom_Filter SHALL 配置误判率不超过 0.1%，预期容量为 1000 万条 URL
10. IF Bloom_Filter 容量接近预期上限（已使用容量 ≥ 80%），THEN THE Deduplicator SHALL 触发告警通知，提示管理员扩容或重建 Bloom_Filter

### 需求 8：关键词搜索触发爬取

**用户故事：** 作为用户，我希望搜索关键词时系统能够自动触发爬取，以便获取到最新的相关内容。

#### 验收标准

1. WHEN 用户发起关键词搜索时，THE Cache SHALL 优先查询 Redis 缓存
2. WHEN 缓存未命中时，THE System SHALL 查询数据库，若有结果则返回并回填缓存
3. WHEN 缓存和数据库均无结果时，THE System SHALL 异步触发 Web Search API 爬取任务
4. WHEN 异步爬取完成时，THE System SHALL 将结果入库、写入缓存，并通过 WebSocket 或轮询机制通知前端
5. THE System SHALL 对搜索触发的爬取任务进行频率限制：同一用户每分钟最多触发 5 次搜索爬取，同一关键词全局每分钟最多触发 10 次爬取
6. THE Rate_Limiter SHALL 对搜索 API 实施限流：匿名用户每分钟 10 次请求，认证用户每分钟 30 次请求

### 需求 9：关键词订阅与自动建频道

**用户故事：** 作为用户，我希望订阅关键词后系统能自动创建专属频道并持续更新内容，以便我能持续跟踪感兴趣的话题。

#### 验收标准

1. WHEN 用户订阅关键词时，THE System SHALL 自动创建一个关键词类型的专属频道
2. WHEN 专属频道创建后，THE Scheduler SHALL 注册 Celery Beat 定时爬取任务，按配置的周期抓取该关键词相关内容
3. THE System SHALL 对关键词频道执行增量更新，基于时间戳合并新旧数据
4. THE System SHALL 将过期内容标记为归档状态，保留数据不做物理删除
5. WHEN 用户取消关键词订阅时，THE Scheduler SHALL 注销对应的定时任务并停止爬取
6. WHEN 关键词频道的定时爬取通过传统爬虫获取的结果数量不足（低于配置的最小结果阈值，默认 3 条）时，THE System SHALL 自动通过 Web Search API 补充采集，将结果合并入该关键词频道

### 需求 10：LLM 语义标签提取

**用户故事：** 作为用户，我希望系统能够自动为内容提取语义标签，以便内容能够被准确分类和检索。

#### 验收标准

1. WHEN 新内容入库后，THE System SHALL 投递 Celery 异步任务进行标签提取
2. THE Tag_Extractor SHALL 支持多个 AI API 提供商：硅基流动（SiliconFlow）、DeepSeek、通义千问（Qwen）等，所有提供商均遵循统一的 `TagExtractor` 抽象接口
3. THE System SHALL 通过配置文件定义 AI API 提供商的优先级列表和降级链，按优先级依次尝试调用，当前提供商不可用或超限时自动切换到下一个
4. THE Tag_Extractor SHALL 实现统一的 `TagExtractor` 抽象接口，各提供商实现（SiliconFlowExtractor、DeepSeekExtractor、QwenExtractor 等）均遵循相同接口规范
5. THE System SHALL 支持通过配置动态切换主提供商，无需修改代码或重启服务（通过 Redis 配置热更新或环境变量重载）
6. THE System SHALL 为每个 AI API 提供商独立管理 API Key，支持同一提供商配置多个 Key 进行轮换（当单个 Key 达到调用限额时自动切换到下一个 Key）
7. WHEN Tag_Extractor 返回标签列表时，THE System SHALL 将标签写入 Tag 表并建立 ContentTag 关联关系
8. THE System SHALL 记录每次标签提取使用的提供商和 Key 标识，用于调用量统计和费用分摊
9. FOR ALL 有效的 Content 对象，标签提取后序列化再反序列化 SHALL 产生等价的标签列表（往返一致性）

### 需求 11：标签体系管理

**用户故事：** 作为系统管理员，我希望系统维护一个全局标签池并支持标签同义词映射，以便标签体系保持一致性和可管理性。

#### 验收标准

1. THE System SHALL 维护全局标签池（Tag 表），支持标签的增加、修改和删除操作
2. THE Cache SHALL 缓存热门标签数据到 Redis，减少重复的标签提取请求
3. THE System SHALL 支持标签同义词和别名映射（如 "人工智能" 与 "AI" 互相映射）
4. WHEN 标签提取结果包含已有同义词时，THE System SHALL 自动归并到标准标签

### 需求 12：规则匹配引擎

**用户故事：** 作为系统管理员，我希望能够配置频道与标签的映射规则，以便内容能够自动归属到正确的频道。

#### 验收标准

1. THE Rule_Engine SHALL 基于 ChannelTag 表定义的映射规则，将内容自动匹配到对应频道
2. THE Rule_Engine SHALL 支持精确匹配、包含匹配和权重阈值三种匹配模式
3. WHEN 内容标签提取完成后，THE Rule_Engine SHALL 执行规则匹配，一条内容可匹配到多个频道（一对多）
4. THE System SHALL 支持通过配置界面管理匹配规则，无需修改代码

### 需求 13：向量检索

**用户故事：** 作为用户，我希望系统能够基于内容语义进行相似度检索，以便发现与当前内容相关的其他内容。

#### 验收标准

1. WHEN 新内容入库时，THE System SHALL 通过硅基流动 API 或本地模型生成 embedding 向量，存入 Content 表的 embedding 字段
2. THE Vector_Store SHALL 使用 pgvector 的余弦距离算子（`<=>`）进行相似内容检索
3. WHEN 用户请求相似内容时，THE Vector_Store SHALL 返回相似度排名前 N 的内容列表，N 值可配置
4. THE System SHALL 结合标签匹配和向量相似度进行双重校验，提升分类精度
5. IF embedding 生成失败，THEN THE System SHALL 记录错误日志并标记该内容为待重试状态

### 需求 14：分布式爬虫与动态调度

**用户故事：** 作为系统管理员，我希望系统支持分布式爬取和动态调度策略，以便在不同时段优化资源利用率和爬取时效性。

#### 验收标准

1. THE System SHALL 支持多 Celery Worker 并行采集，按内容品类分配不同的 Queue
2. THE System SHALL 支持水平扩展，新增 Worker 节点即可扩容爬取能力
3. WHILE 处于闲时时段（每日 01:00-07:00 UTC+8），THE Scheduler SHALL 将定时爬取频率提升至忙时的 3 倍，执行批量更新和全量数据同步
4. WHILE 处于忙时时段（每日 07:00-次日 01:00 UTC+8），THE Scheduler SHALL 优先响应用户触发的实时爬取，定时任务频率降低至基准频率
5. THE Scheduler SHALL 对热门频道和关键词提升爬取优先级
6. WHEN 时段切换时（01:00 进入闲时、07:00 进入忙时），THE Scheduler SHALL 在 60 秒内完成任务优先级和频率的动态调整
7. THE System SHALL 通过 Redis 共享所有 Worker 节点的爬取状态，包括已爬取 URL 集合、任务锁和爬取进度信息
8. WHEN 多个 Worker 节点同时请求爬取同一 URL 时，THE System SHALL 通过 Redis 分布式锁（Distributed_Lock）确保同一时刻仅有一个 Worker 执行该 URL 的爬取任务，锁的默认超时时间为 300 秒（5 分钟）
9. IF Worker 在持有分布式锁期间发生故障或超时，THEN THE System SHALL 在锁超时后自动释放该锁，允许其他 Worker 重新获取并执行该任务
10. WHEN 大批量爬取任务（URL 数量 ≥ 100）提交时，THE Scheduler SHALL 自动将任务拆分为多个 Task_Shard，每个分片包含不超过 50 个 URL，分配给不同的 Worker 节点并行执行
11. THE System SHALL 通过 Redis 实时同步每个 Worker 节点的爬取进度，包括已完成数量、失败数量和当前处理的 URL
12. WHEN Worker 节点发生故障（心跳超时超过 60 秒）时，THE Scheduler SHALL 在 120 秒内将该 Worker 未完成的任务重新分配给其他可用的 Worker 节点

### 需求 15：多源并行采集

**用户故事：** 作为系统管理员，我希望同一内容类型能够配置多个数据源并行抓取，以便提高数据采集的可靠性和速度。

#### 验收标准

1. THE System SHALL 支持为同一内容类型配置多个数据源，并行发起抓取请求
2. WHEN 多个数据源同时返回结果时，THE System SHALL 采用竞速策略，优先使用最先返回的有效结果
3. THE System SHALL 维护数据源健康度评分，基于成功率和响应时间动态计算
4. WHEN 数据源健康度低于阈值时，THE System SHALL 自动降低该数据源的权重

### 需求 16：监控与告警

**用户故事：** 作为系统管理员，我希望系统具备完善的监控和告警能力，以便及时发现和处理异常情况。

#### 验收标准

1. THE Monitor SHALL 采集爬取成功率、平均延迟、队列堆积深度等核心指标
2. THE Monitor SHALL 通过 Prometheus 暴露指标数据，并在 Grafana 中展示监控看板
3. WHEN 爬取失败率超过配置的阈值时，THE Monitor SHALL 触发告警通知
4. WHEN 任务队列积压深度超过配置的阈值时，THE Monitor SHALL 触发告警通知

### 需求 17：文本类数据源扩展

**用户故事：** 作为用户，我希望系统能够从新闻资讯、博客文章、微信公众号等多种文本数据源采集内容，以便获取更全面的信息。

#### 验收标准

1. THE Crawler SHALL 支持通过 RSS 或新闻聚合 API（如 NewsAPI）采集新闻资讯
2. THE Crawler SHALL 支持通过平台 API 或页面解析（BeautifulSoup/Playwright）采集博客文章
3. THE Crawler SHALL 支持通过第三方 API（NewRank/搜狗微信等）采集微信公众号内容
4. WHEN 接入新的文本数据源时，THE Crawler SHALL 遵循 BaseCrawler 接口规范，输出标准化 ContentItem

### 需求 18：视频类数据源扩展

**用户故事：** 作为用户，我希望系统能够从抖音、微信视频号等视频平台采集内容元信息，以便跟踪视频领域的动态。

#### 验收标准

1. THE Crawler SHALL 支持采集抖音视频元信息，优先使用自建爬虫，限流时降级到付费 API
2. THE Crawler SHALL 支持通过第三方付费 API 采集微信视频号内容元信息
3. THE System SHALL 将视频元信息（标题、简介、封面URL、播放链接、时长）存入 PostgreSQL
4. THE OSS_Storage SHALL 将封面图和缩略图上传到阿里云 OSS，并生成签名 URL 供前端访问
5. WHERE 需要存储视频文件时，THE OSS_Storage SHALL 将视频文件上传到阿里云 OSS 并通过 CDN 加速分发
6. THE System SHALL 实现多层降级策略：自建爬虫 → 第三方免费 API → 付费 API，逐级降级

### 需求 19：文件存储服务

**用户故事：** 作为开发者，我希望系统提供统一的文件存储服务，以便媒体文件能够可靠存储和高效访问。

#### 验收标准

1. THE OSS_Storage SHALL 封装阿里云 OSS SDK，提供统一的 `upload()` 接口
2. WHEN 文件上传成功时，THE OSS_Storage SHALL 返回可访问的文件 URL
3. IF 文件上传失败，THEN THE OSS_Storage SHALL 进行自动重试，重试次数可配置
4. THE OSS_Storage SHALL 支持生成带有效期的签名 URL，用于私有文件的临时访问

### 需求 20：环境配置与安全

**用户故事：** 作为开发者，我希望系统通过环境变量管理敏感配置，以便保障 API Key、数据库密码等敏感信息的安全。

#### 验收标准

1. THE System SHALL 通过 `.env` 文件管理数据库连接、Redis 地址、OSS 凭证、硅基流动 API Key 等配置
2. THE System SHALL 确保敏感配置不被提交到版本控制系统
3. THE System SHALL 支持多环境配置（开发、测试、生产），通过环境变量切换

### 需求 21：系统用户统一认证与单点登录

**用户故事：** 作为系统内部用户（管理员或运营人员），我希望通过用户名密码登录管理后台后即可访问所有子服务，以便获得无缝的跨服务管理体验。

#### 验收标准

1. THE Auth_Service SHALL 基于 JWT（JSON Web Token）实现系统内部用户的统一认证，Token 包含用户 ID、角色列表、权限范围和过期时间
2. THE SSO_Provider SHALL 为系统内部用户签发 Access Token（有效期 1800 秒 / 30 分钟）和 Refresh Token（有效期 604800 秒 / 7 天）
3. WHEN 系统内部用户通过任一子服务登录成功时，THE SSO_Provider SHALL 签发统一的 JWT Token，该 Token 在用户体系、AI 爬虫体系、系统认证授权体系、权限体系等所有子服务中均有效
4. WHEN 子服务收到系统内部用户请求时，THE Auth_Service SHALL 通过验证 JWT 签名和有效期完成鉴权，无需再次调用认证中心
5. WHEN Access Token 过期时，THE Auth_Service SHALL 支持通过 Refresh Token 无感刷新 Access Token
6. IF Refresh Token 已过期或被吊销，THEN THE Auth_Service SHALL 返回 401 状态码，要求用户重新登录
7. THE Auth_Service SHALL 维护 Token 黑名单（存储在 Redis 中，TTL 与 Token 剩余有效期一致），支持主动吊销已签发的 Token
8. WHEN 系统内部用户在任一子服务执行登出操作时，THE Auth_Service SHALL 将当前 Token 加入黑名单，实现全局登出

### 需求 22：用户服务

**用户故事：** 作为平台用户，我希望系统提供完善的用户管理功能，以便注册、登录和管理个人信息。

#### 验收标准

1. THE User_Service SHALL 支持用户名+密码、手机号+验证码两种注册方式
2. THE User_Service SHALL 使用 bcrypt 算法（cost factor = 12）对用户密码进行哈希存储
3. WHEN 用户注册成功时，THE User_Service SHALL 自动分配默认角色（普通用户）并调用 SSO_Provider 签发 Token
4. WHEN 用户登录成功时，THE User_Service SHALL 调用 SSO_Provider 签发 Token 并返回用户基本信息
5. IF 用户连续登录失败超过 5 次，THEN THE User_Service SHALL 锁定该账户 900 秒（15 分钟）
6. THE User_Service SHALL 提供用户信息查询和修改接口，修改操作需验证当前用户身份

### 需求 23：权限管理服务

**用户故事：** 作为系统管理员，我希望系统具备独立的权限管理服务，以便精细化控制不同角色和外部应用对资源的访问权限。

#### 验收标准

1. THE Permission_Service SHALL 实现基于 RBAC（基于角色的访问控制）模型的权限管理，支持用户、角色、权限三级结构
2. THE Permission_Service SHALL 预置以下角色：超级管理员（super_admin）、系统管理员（admin）、普通用户（user）、访客（guest）
3. THE Permission_Service SHALL 支持为角色分配细粒度权限，权限粒度覆盖到 API 路由级别（如 `channel:create`、`channel:delete`、`content:read`）
4. WHEN API 请求到达时，THE Permission_Service SHALL 基于 JWT 中的角色信息校验当前用户是否具有访问该资源的权限
5. IF 用户不具备所请求资源的访问权限，THEN THE Permission_Service SHALL 返回 403 状态码和权限不足的错误信息
6. THE Permission_Service SHALL 支持角色的创建、修改、删除和角色-权限关联的管理
7. THE Permission_Service SHALL 缓存用户权限数据到 Redis，TTL 设置为 300 秒（5 分钟），权限变更时主动清除缓存
8. WHEN 外部应用发起 API 请求时，THE Permission_Service SHALL 基于该外部应用的 Scope 配置校验其是否具有访问目标接口的权限
9. IF 外部应用请求的接口不在其授权 Scope 范围内，THEN THE Permission_Service SHALL 返回 403 状态码和授权范围不足的错误信息
10. THE Permission_Service SHALL 缓存外部应用的 Scope 数据到 Redis，TTL 设置为 300 秒（5 分钟），Scope 变更时主动清除缓存

### 需求 24：频道 API

**用户故事：** 作为前端开发者，我希望系统提供完整的频道 CRUD REST API，以便前端能够管理和展示频道数据。

#### 验收标准

1. THE API_Gateway SHALL 提供 `POST /api/v1/channels` 接口创建频道，请求体包含名称、类型、描述、爬取规则等字段，返回 201 状态码和创建的频道对象
2. THE API_Gateway SHALL 提供 `GET /api/v1/channels` 接口查询频道列表，支持分页（page/page_size）、类型筛选和排序参数，默认每页 20 条，最大 100 条
3. THE API_Gateway SHALL 提供 `GET /api/v1/channels/{channel_id}` 接口查询频道详情，返回频道信息及关联的标签和爬取规则
4. THE API_Gateway SHALL 提供 `PUT /api/v1/channels/{channel_id}` 接口更新频道信息，返回 200 状态码和更新后的频道对象
5. THE API_Gateway SHALL 提供 `DELETE /api/v1/channels/{channel_id}` 接口删除频道，返回 204 状态码
6. WHEN 频道不存在时，THE API_Gateway SHALL 返回 404 状态码和资源不存在的错误信息
7. THE API_Gateway SHALL 对频道 API 实施限流：认证用户每分钟 60 次请求，匿名用户每分钟 20 次请求

### 需求 25：搜索 API

**用户故事：** 作为前端开发者，我希望系统提供统一的搜索接口，以便前端实现关键词搜索和向量相似度搜索功能。

#### 验收标准

1. THE API_Gateway SHALL 提供 `GET /api/v1/search` 接口进行关键词搜索，支持 `q`（关键词）、`source_type`（数据源类型）、`date_from`/`date_to`（时间范围）、`page`/`page_size`（分页）参数
2. THE API_Gateway SHALL 提供 `GET /api/v1/search/similar/{content_id}` 接口进行向量相似度搜索，支持 `top_n`（返回数量，默认 10，最大 50）参数
3. WHEN 搜索请求参数不合法时，THE API_Gateway SHALL 返回 422 状态码和参数校验错误详情
4. THE API_Gateway SHALL 在搜索响应中包含 `total`（总数）、`page`（当前页）、`page_size`（每页条数）、`results`（结果列表）字段
5. THE API_Gateway SHALL 对搜索 API 实施限流：认证用户每分钟 30 次请求，匿名用户每分钟 10 次请求

### 需求 26：订阅 API

**用户故事：** 作为前端开发者，我希望系统提供订阅管理接口，以便用户能够订阅和取消订阅频道或关键词。

#### 验收标准

1. THE API_Gateway SHALL 提供 `POST /api/v1/subscriptions` 接口创建订阅，请求体包含订阅类型（频道/关键词）和目标 ID，返回 201 状态码
2. THE API_Gateway SHALL 提供 `GET /api/v1/subscriptions` 接口查询当前用户的订阅列表，支持分页和类型筛选
3. THE API_Gateway SHALL 提供 `DELETE /api/v1/subscriptions/{subscription_id}` 接口取消订阅，返回 204 状态码
4. IF 用户重复订阅同一目标，THEN THE API_Gateway SHALL 返回 409 状态码和重复订阅的错误信息
5. THE API_Gateway SHALL 对订阅 API 实施限流：认证用户每分钟 30 次请求

### 需求 27：标签管理 API

**用户故事：** 作为前端开发者，我希望系统提供标签管理接口，以便管理员维护全局标签池和标签同义词映射。

#### 验收标准

1. THE API_Gateway SHALL 提供 `GET /api/v1/tags` 接口查询标签列表，支持分页、关键词搜索和热度排序
2. THE API_Gateway SHALL 提供 `POST /api/v1/tags` 接口创建标签（需 admin 权限），请求体包含名称、别名列表和分类
3. THE API_Gateway SHALL 提供 `PUT /api/v1/tags/{tag_id}` 接口更新标签信息（需 admin 权限）
4. THE API_Gateway SHALL 提供 `DELETE /api/v1/tags/{tag_id}` 接口删除标签（需 super_admin 权限），删除前校验是否有关联内容
5. THE API_Gateway SHALL 提供 `GET /api/v1/tags/hot` 接口查询热门标签 Top N，N 值通过 `limit` 参数指定，默认 20，最大 100
6. THE API_Gateway SHALL 提供 `POST /api/v1/tags/{tag_id}/synonyms` 接口管理标签同义词映射（需 admin 权限）
7. THE API_Gateway SHALL 对标签 API 实施限流：认证用户每分钟 60 次请求，匿名用户每分钟 20 次请求

### 需求 28：内容 API

**用户故事：** 作为前端开发者，我希望系统提供内容查询和管理接口，以便前端展示频道内容和内容详情。

#### 验收标准

1. THE API_Gateway SHALL 提供 `GET /api/v1/channels/{channel_id}/contents` 接口查询频道下的内容列表，支持分页（默认每页 20 条，最大 100 条）、时间范围筛选和排序
2. THE API_Gateway SHALL 提供 `GET /api/v1/contents/{content_id}` 接口查询内容详情，返回内容全部字段及关联标签
3. THE API_Gateway SHALL 提供 `GET /api/v1/contents/{content_id}/tags` 接口查询内容关联的标签列表
4. WHEN 内容不存在时，THE API_Gateway SHALL 返回 404 状态码和资源不存在的错误信息
5. THE API_Gateway SHALL 对内容 API 实施限流：认证用户每分钟 60 次请求，匿名用户每分钟 20 次请求

### 需求 29：API 通用规范

**用户故事：** 作为前端开发者，我希望所有 API 遵循统一的规范和错误处理标准，以便前端能够一致地处理请求和响应。

#### 验收标准

1. THE API_Gateway SHALL 对所有 API 响应使用统一的 JSON 格式：`{"code": <int>, "message": <string>, "data": <object|array|null>}`
2. THE API_Gateway SHALL 对所有 API 路由添加 `/api/v1` 版本前缀
3. THE API_Gateway SHALL 通过 FastAPI 自动生成 OpenAPI 3.0 文档，并在 `/docs` 路径提供 Swagger UI 交互界面
4. WHEN 请求体 JSON 格式错误时，THE API_Gateway SHALL 返回 400 状态码和解析错误信息
5. WHEN 请求未携带有效 Token 且访问受保护资源时，THE API_Gateway SHALL 返回 401 状态码
6. WHEN 服务器内部错误发生时，THE API_Gateway SHALL 返回 500 状态码，错误响应中不包含内部堆栈信息
7. THE API_Gateway SHALL 在所有 API 响应头中包含 `X-Request-ID` 字段，用于请求链路追踪
8. THE Rate_Limiter SHALL 基于 Redis 滑动窗口算法实现 API 限流，WHEN 请求超过限流阈值时，THE Rate_Limiter SHALL 返回 429 状态码和 `Retry-After` 响应头

### 需求 30：系统用户认证 API

**用户故事：** 作为前端开发者，我希望系统提供完整的系统内部用户认证授权接口，以便实现管理后台的用户登录、注册、Token 管理等功能。

#### 验收标准

1. THE API_Gateway SHALL 提供 `POST /api/v1/auth/register` 接口进行系统用户注册，返回 201 状态码和用户信息及 Token
2. THE API_Gateway SHALL 提供 `POST /api/v1/auth/login` 接口进行系统用户登录（用户名+密码），返回 200 状态码和 Access Token、Refresh Token
3. THE API_Gateway SHALL 提供 `POST /api/v1/auth/refresh` 接口刷新 Access Token，请求体包含 Refresh Token
4. THE API_Gateway SHALL 提供 `POST /api/v1/auth/logout` 接口执行登出，将当前 Token 加入黑名单
5. THE API_Gateway SHALL 提供 `GET /api/v1/auth/me` 接口查询当前登录用户信息
6. THE API_Gateway SHALL 提供 `PUT /api/v1/auth/password` 接口修改密码，需验证旧密码
7. THE API_Gateway SHALL 对系统用户认证 API 实施限流：登录接口每 IP 每分钟 10 次，注册接口每 IP 每分钟 5 次

### 需求 31：外部系统授权管理

**用户故事：** 作为系统管理员，我希望能够注册和管理外部系统（第三方应用），为其分配授权凭证并配置可访问的接口范围，以便安全地向外部系统开放特定的数据接口。

#### 验收标准

1. THE External_Auth_Service SHALL 支持外部应用的注册，注册时需提供应用名称、描述、回调地址和联系人信息
2. WHEN 外部应用注册成功时，THE External_Auth_Service SHALL 为其生成唯一的 client_id 和 client_secret 凭证对（OAuth2 Client Credentials 模式）
3. WHERE 外部应用选择 API Key 模式，THE External_Auth_Service SHALL 为其生成唯一的 API Key（至少 32 位随机字符串）
4. THE External_Auth_Service SHALL 支持为每个外部应用配置授权 Scope，Scope 定义该应用可访问的接口集合（如 `content:read`、`search:query`、`channel:list`）
5. THE External_Auth_Service SHALL 支持为每个外部应用配置调用配额（Quota），包括每分钟请求上限、每小时请求上限和每日请求上限
6. THE External_Auth_Service SHALL 支持外部应用授权状态的管理：启用（active）、停用（suspended）、吊销（revoked）三种状态
7. WHEN 外部应用状态变更为停用或吊销时，THE External_Auth_Service SHALL 立即拒绝该应用的所有后续 API 请求
8. THE External_Auth_Service SHALL 支持 client_secret 和 API Key 的重新生成（轮换），旧凭证在轮换后立即失效
9. THE External_Auth_Service SHALL 记录外部应用的所有授权变更操作日志，包含操作人、操作时间、变更内容
10. THE Rate_Limiter SHALL 基于外部应用的 Quota 配置实施独立的调用频率限制，WHEN 请求超过配额时，THE Rate_Limiter SHALL 返回 429 状态码和 `Retry-After` 响应头

### 需求 32：外部系统授权 API

**用户故事：** 作为前端开发者和外部系统集成方，我希望系统提供完整的外部系统授权管理接口和外部系统认证接口，以便管理员管理外部应用授权，外部系统通过凭证调用开放接口。

#### 验收标准

1. THE API_Gateway SHALL 提供 `POST /api/v1/external-apps` 接口注册外部应用（需 admin 权限），请求体包含应用名称、描述、授权模式（client_credentials/api_key）、回调地址，返回 201 状态码和 client_id/client_secret 或 API Key
2. THE API_Gateway SHALL 提供 `GET /api/v1/external-apps` 接口查询外部应用列表（需 admin 权限），支持分页、状态筛选和关键词搜索
3. THE API_Gateway SHALL 提供 `GET /api/v1/external-apps/{app_id}` 接口查询外部应用详情（需 admin 权限），返回应用信息、Scope 配置和 Quota 使用情况
4. THE API_Gateway SHALL 提供 `PUT /api/v1/external-apps/{app_id}` 接口更新外部应用信息（需 admin 权限），支持修改名称、描述、Scope 和 Quota 配置
5. THE API_Gateway SHALL 提供 `PUT /api/v1/external-apps/{app_id}/status` 接口变更外部应用状态（需 admin 权限），支持启用、停用和吊销操作
6. THE API_Gateway SHALL 提供 `POST /api/v1/external-apps/{app_id}/rotate-secret` 接口重新生成外部应用的 client_secret 或 API Key（需 admin 权限）
7. THE API_Gateway SHALL 提供 `POST /api/v1/external-auth/token` 接口供外部应用通过 client_id + client_secret 获取 Access Token（OAuth2 Client Credentials 流程），Token 有效期可配置，默认 3600 秒（1 小时）
8. WHEN 外部应用使用 API Key 模式时，THE API_Gateway SHALL 支持通过 `X-API-Key` 请求头传递 API Key 进行认证
9. WHEN 外部应用的 Access Token 或 API Key 验证失败时，THE API_Gateway SHALL 返回 401 状态码和认证失败的错误信息
10. THE API_Gateway SHALL 提供 `GET /api/v1/external-apps/{app_id}/logs` 接口查询外部应用的调用日志和授权变更日志（需 admin 权限），支持时间范围筛选和分页

### 需求 33：内容更新检测（增量爬取）

**用户故事：** 作为系统管理员，我希望系统在定期重新爬取已有内容时能够智能检测内容是否发生变化，以便仅更新有变化的内容，减少不必要的存储写入和计算开销。

#### 验收标准

1. THE Crawler SHALL 对每次爬取的内容正文计算 SHA256 哈希值（Content_Hash），并将该哈希值与内容记录一同存储在数据库中
2. WHEN 定期重新爬取已有 URL 的内容时，THE Crawler SHALL 将新爬取内容的 Content_Hash 与数据库中存储的上次 Content_Hash 进行对比
3. IF 新旧 Content_Hash 一致，THEN THE Crawler SHALL 跳过内容更新操作，仅更新该 URL 的最后检查时间戳
4. IF 新旧 Content_Hash 不一致，THEN THE Crawler SHALL 更新数据库中的内容记录、Content_Hash 和更新时间戳，并触发标签重新提取流程
5. WHEN 发起 HTTP 请求时，THE Crawler SHALL 检查数据库中该 URL 是否存储有 ETag 和 Last_Modified 值，若存在则在请求头中携带 `If-None-Match`（对应 ETag）和 `If-Modified-Since`（对应 Last_Modified）
6. WHEN 服务器返回 HTTP 304 Not Modified 响应时，THE Crawler SHALL 跳过内容下载和解析，仅更新该 URL 的最后检查时间戳
7. WHEN 服务器返回 HTTP 200 响应时，THE Crawler SHALL 从响应头中提取 ETag 和 Last-Modified 值，并将其存储到数据库中对应 URL 的记录，供下次爬取时复用
8. THE System SHALL 在 Content 表中维护每个 URL 的 `etag`、`last_modified`、`content_hash` 和 `last_checked_at` 字段
9. FOR ALL 已爬取的 URL，重新爬取后若内容未变化，数据库中的内容记录 SHALL 保持不变（幂等性）

### 需求 34：Web Search API 增强策略

**用户故事：** 作为用户，我希望系统在传统爬虫无法获取内容时能够自动通过 Web Search API 进行补充采集，以便确保频道和关键词订阅始终能获取到相关内容。

#### 验收标准

1. THE System SHALL 集成多个第三方 Web Search API 提供商：Brave Search、Tavily、SerpApi、Firecrawl 等，作为传统爬虫的增强降级层
2. THE System SHALL 实现"传统爬虫优先 + Web Search API 降级"的双层采集策略：优先使用传统爬虫（RSS/页面解析/第三方 API），传统爬虫失败或结果不足时自动触发 Web Search API 补充
3. THE System SHALL 通过配置文件定义 Web Search API 提供商的优先级列表和降级链，按优先级依次尝试调用，当前提供商不可用或超限时自动切换到下一个
4. THE System SHALL 支持通过配置动态切换主 Web Search 提供商，无需修改代码或重启服务
5. THE System SHALL 为每个 Web Search API 提供商独立管理 API Key，支持同一提供商配置多个 Key 进行轮换（当单个 Key 达到调用限额时自动切换到下一个 Key）
6. WHEN 传统爬虫返回错误（HTTP 错误、解析失败、超时等）时，THE System SHALL 自动将该采集任务降级到 Web Search API 执行
7. WHEN 传统爬虫返回结果数量低于最小结果阈值（可配置，默认 3 条）时，THE System SHALL 通过 Web Search API 补充采集，直到结果总数达到阈值或 Web Search API 无更多结果
8. THE System SHALL 对 Web Search API 返回的结果执行与传统爬虫相同的标准化流程（parse → normalize → 去重 → 标签提取 → 入库）
9. THE System SHALL 在 CrawlTask 记录中标注采集来源（traditional / web_search_api / mixed），以便追踪各策略的使用情况
10. THE System SHALL 支持在频道级别和全局级别配置 Web Search API 的启用/禁用开关、每日调用配额上限和单次搜索最大结果数
11. THE System SHALL 对 Web Search API 的调用实施独立的频率限制：全局每分钟最多 30 次调用，单个频道每小时最多 10 次调用
12. THE System SHALL 通过 `.env` 管理各 Web Search API 提供商的密钥配置
13. THE System SHALL 记录每次 Web Search API 调用使用的提供商和 Key 标识，用于调用量统计和费用分摊
14. THE Monitor SHALL 采集各 Web Search API 提供商的调用次数、成功率、平均延迟和每日费用估算等指标，纳入 Prometheus 监控（按提供商分标签）
