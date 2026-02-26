# AI Monitors SZW  — AI爬虫系统 开发计划

## 技术栈

| 层级 | 选型 |
|---|---|
| 后端语言 | **Python**（FastAPI） |
| 任务调度 | Celery + Redis Broker |
| 缓存 | Redis（多级 TTL） |
| 数据库 | PostgreSQL + JSONB（灵活标签） |
| 向量检索 | **pgvector**（PostgreSQL 扩展） |
| LLM 标签提取 | **硅基流动 API**（主） + **本地模型**（备） |
| 文件存储 | **阿里云 OSS** + CDN |
| 监控 | Prometheus + Grafana |

---

## Phase 1：基础架构搭建（~3天）

### 1.1 项目初始化
- Python 项目脚手架（FastAPI 推荐），配置 Poetry/pip 依赖管理
- 目录结构规划：`app/`, `workers/`, `crawlers/`, `models/`, `services/`, `config/`
- 环境配置：`.env` 管理数据库、Redis、OSS、硅基流动 API Key 等

### 1.2 任务调度系统
- Celery + Redis 作为消息队列和结果后端
- Celery Beat 实现定时任务调度
- 支持动态增删定时任务（用户订阅场景）

### 1.3 多级缓存层
- Redis 缓存关键词搜索结果，设置分级 TTL 策略
- 热点数据短 TTL，冷数据长 TTL
- 缓存穿透/雪崩防护

### 1.4 数据模型设计（PostgreSQL）
- **Channel** — 频道（类型：官方 / 用户自定义 / 关键词自动生成）
- **Content** — 爬取内容（标题、摘要、正文、来源URL、类型、媒体信息）
- **Tag** — 标签（名称、权重、来源）
- **ContentTag** — 内容-标签关联（多对多）
- **ChannelTag** — 频道-标签映射规则
- **Keyword** — 关键词（搜索词、订阅状态、关联频道ID）
- **Subscription** — 用户订阅关系
- **CrawlTask** — 爬取任务记录（状态、调度规则、执行日志）
- 启用 **pgvector** 扩展，Content 表预留 `embedding vector(1536)` 字段
- ...

### 1.5 爬虫基础框架
- 统一爬虫接口抽象：`BaseCrawler` → `fetch()` → `parse()` → `normalize()`
- 输入：源配置（URL/API/规则）
- 输出：标准化 `ContentItem` 对象
- 支持请求限流、重试、代理池

---

## Phase 2：频道定时爬取（~4天）

### 2.1 官方频道爬取
- 按预设 cron 规则定时触发（Celery Beat）
- 配置化管理：频率、数据源、抓取规则（存 DB，支持后台修改）

### 2.2 用户自定义频道爬取
- 用户创建频道时绑定爬取规则，动态注册 Celery 定时任务
- 频道删除/停用时自动注销任务

### 2.3 去重机制
- 基于 URL 精确去重 + 内容指纹（SimHash）近似去重
- 入库前校验，避免重复存储

---

## Phase 3：关键词触发式异步爬取（~3天）

### 3.1 搜索触发流程
```
用户搜索 → 查 Redis 缓存 → 命中则直接返回
                         → 未命中 → 查 DB → 有则返回并回填缓存
                                          → 无则异步触发 Web Search API 抓取
                                             → 结果入库 + 写缓存
                                             → WebSocket/轮询通知前端
```

### 3.2 关键词订阅 → 自动建频道
- 用户订阅关键词 → 自动创建专属频道 → 注册 Celery Beat 定时爬取任务
- 定时任务按规则周期抓取该关键词相关内容，增量更新到频道

### 3.3 增量更新
- 已有关键词内容定期刷新，基于时间戳合并新旧数据
- 过期内容标记归档，不删除

---

## Phase 4：内容多维度自动分类（~5天）

### 4.1 LLM 语义标签提取
- **主路径：硅基流动 API**
  - 调用硅基流动大模型 API，Prompt 设计：输入内容 → 输出结构化标签列表（JSON）
  - 异步处理：内容入库后投递 Celery 任务进行标签提取
- **备用路径：本地模型**
  - 部署本地 LLM（如 Qwen/DeepSeek），相同接口抽象
  - 硅基流动 API 不可用或超限时自动降级到本地模型
- **统一接口**
  ```python
  class TagExtractor(ABC):
      async def extract_tags(self, content: str) -> list[Tag]: ...

  class SiliconFlowExtractor(TagExtractor): ...  # 硅基流动
  class LocalModelExtractor(TagExtractor): ...   # 本地模型
  ```

### 4.2 标签体系 & 缓存
- 全局标签池（Tag 表），支持增删改
- 热门标签 Redis 缓存，减少重复提取
- 标签同义词/别名映射（如 "人工智能" ↔ "AI"）

### 4.3 规则匹配引擎
- ChannelTag 表定义频道 ↔ 标签映射规则
- 内容标签提取后，自动匹配归属频道（一对多）
- 匹配规则可配置：精确匹配 / 包含匹配 / 权重阈值

### 4.4 向量检索层（pgvector）
- 内容入库时通过硅基流动/本地模型生成 embedding，存入 `Content.embedding` 字段
- 利用 pgvector 的 `<=>` (余弦距离) 进行相似内容检索
- 用于提升分类精度：标签匹配 + 向量相似度双重校验
- SQL 示例：
  ```sql
  SELECT id, title, 1 - (embedding <=> query_embedding) AS similarity
  FROM content
  ORDER BY embedding <=> query_embedding
  LIMIT 20;
  ```

---

## Phase 5：爬取时效性优化（~4天）

### 5.1 分布式爬虫架构
- 多 Celery Worker 并行采集，按品类分 Queue
- 支持水平扩展，新增 Worker 即扩容

### 5.2 动态调度策略
- **闲时**（凌晨）：加大爬取频率，批量更新
- **忙时**（白天）：优先响应用户触发的实时爬取，降低定时任务频率
- 热门频道/关键词优先级提升

### 5.3 多源并行采集
- 同一内容类型配置多数据源，并行抓取，竞速返回
- 数据源健康度评分，自动降权不稳定源

### 5.4 监控 & 告警
- 爬取成功率、平均延迟、队列堆积深度
- Prometheus 指标采集 + Grafana 看板
- 异常告警（失败率 > 阈值、队列积压）

---

## Phase 6：爬取范围拓展（~10天）

### 6.1 文本类扩展

| 数据源 | 采集方式 | 难度 |
|---|---|---|
| 新闻资讯 | RSS / 新闻聚合 API（如 NewsAPI） | ⭐ |
| 博主文章 | 平台 API / 页面解析（BeautifulSoup/Playwright） | ⭐⭐ |
| 微信公众号 | 第三方 API（NewRank / 搜狗微信 / WeChat SEO） | ⭐⭐⭐ |

### 6.2 视频类扩展

| 数据源 | 采集方式 | 难度 |
|---|---|---|
| 抖音 | 自建爬虫（优先）→ 限流时降级付费 API | ⭐⭐⭐⭐ |
| 微信视频号 | 第三方付费 API（基本无法直接爬取） | ⭐⭐⭐⭐ |

- **多层策略**：自建爬虫 → 第三方免费 API → 付费 API，逐级降级
- **存储方案**：
  - 元信息入 PostgreSQL（标题、简介、封面URL、播放链接、时长）
  - 封面图 / 缩略图 → **阿里云 OSS** 存储，生成签名 URL 供前端访问
  - 视频文件（按需）→ **阿里云 OSS** + CDN 加速分发
- **阿里云 OSS 集成**：
  ```python
  import oss2

  class OSSStorage:
      def __init__(self, access_key, secret_key, endpoint, bucket):
          auth = oss2.Auth(access_key, secret_key)
          self.bucket = oss2.Bucket(auth, endpoint, bucket)

      def upload(self, key: str, data: bytes) -> str:
          self.bucket.put_object(key, data)
          return f"https://{self.bucket.bucket_name}.{self.bucket.endpoint}/{key}"
  ```

---

## 里程碑 & 排期

| 阶段 | 内容 | 耗时 | 交付物 |
|---|---|---|---|
| **Week 1** | Phase 1 + Phase 2 | 7天 | 基础架构 + 定时爬取跑通 |
| **Week 2** | Phase 3 + Phase 4 | 8天 | 搜索触发 + 自动分类上线 |
| **Week 3** | Phase 5 + Phase 6 | 14天 | 性能优化 + 多源扩展 |

**总估时：~29 人天，建议 1-2 人 3 周完成 MVP。**

> ⚠️ 视频类（抖音/视频号）如时间紧张可延后至第二期，优先保证文本类全链路跑通。

---

## 目录结构参考

```
crawler-service/
├── app/
│   ├── api/              # FastAPI 路由
│   ├── models/           # SQLAlchemy 数据模型
│   ├── schemas/          # Pydantic 请求/响应模型
│   ├── services/         # 业务逻辑层
│   ├── config/           # 配置管理
│   └── main.py           # 入口
├── crawlers/
│   ├── base.py           # BaseCrawler 抽象
│   ├── news.py           # 新闻爬虫
│   ├── blog.py           # 博客爬虫
│   ├── wechat.py         # 微信公众号爬虫
│   ├── douyin.py         # 抖音爬虫
│   └── websearch.py      # Web Search 通用爬虫
├── workers/
│   ├── celery_app.py     # Celery 实例配置
│   ├── tasks.py          # 任务定义
│   └── beat_schedule.py  # 定时任务调度配置
├── extractors/
│   ├── base.py           # TagExtractor 抽象
│   ├── siliconflow.py    # 硅基流动 API
│   └── local_model.py    # 本地模型
├── storage/
│   └── oss.py            # 阿里云 OSS 封装
├── tests/
├── pyproject.toml        # 依赖管理
├── Dockerfile
├── docker-compose.yml    # PostgreSQL + Redis + Worker
└── .env
```
