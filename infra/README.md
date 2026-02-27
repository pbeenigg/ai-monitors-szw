# CarYouPe 基础设施部署文档

本目录包含 Gitea、PostgreSQL、Redis 和 Caddy 的 Docker Compose 一键部署配置。

## 架构说明

- **Caddy**: 反向代理服务器，自动 HTTPS
- **PostgreSQL**: Gitea 数据库
- **Redis**: Gitea 缓存和会话存储
- **Gitea**: Git 代码托管服务

## 服务配置

| 服务       | 容器名      | 端口        | 域名                     |
| ---------- | ----------- | ----------- | ------------------------ |
| Caddy      | caddy | 80, 443     | -                        |
| PostgreSQL | postgres    | 5432 (内部) | -                        |
| Redis      | redis       | 6379 (内部) | -                        |
| Gitea      | gitea       | 3000 (内部) | <https://git.shuzhiwan.com.cn> |

## 统一配置

- **Docker Network**: `shuzhiwan`
- **数据库密码**: `Shuzhiwan!123@456`
- **Redis 密码**: `Shuzhiwan!123@456`


### 1. 启动服务

```bash
docker compose up -d
```

### 2. 查看服务状态

```bash
docker compose ps
docker compose logs -f
```

### 3. 初始化 Gitea

访问 <https://git.shuzhiwan.com.cn> 进行初始化配置：

- 数据库类型: PostgreSQL
- 主机: postgres:5432
- 用户名: gitea
- 密码: Shuzhiwan!123@456
- 数据库名: gitea

**注意**: 其他配置已通过环境变量自动设置，无需手动修改。

## 数据持久化

所有数据存储在 当前目录下的 `./data`  中：

- `./data/caddy`: Caddy 数据和配置
- `./data/postgres`: PostgreSQL 数据库
- `./data/redis`: Redis 数据
- `./data/gitea`: Gitea 仓库和配置

## 常用命令

### 停止服务

```bash
docker compose down
```

### 重启服务

```bash
docker compose restart
```

### 查看日志

```bash
# 查看所有服务日志
docker compose logs -f

# 查看特定服务日志
docker compose logs -f gitea
docker compose logs -f postgres
docker compose logs -f redis
docker compose logs -f caddy
```

### 备份数据

```bash
# 备份 PostgreSQL
docker exec postgres pg_dump -U gitea gitea > backup_$(date +%Y%m%d).sql

# 备份 Gitea 数据目录
docker run --rm -v gitea_data:/data -v $(pwd):/backup alpine tar czf /backup/gitea_backup_$(date +%Y%m%d).tar.gz /data
```

### 恢复数据

```bash
# 恢复 PostgreSQL
cat backup.sql | docker exec -i postgres psql -U gitea gitea

# 恢复 Gitea 数据
docker run --rm -v gitea_data:/data -v $(pwd):/backup alpine tar xzf /backup/gitea_backup.tar.gz -C /
```


## 故障排查

### Gitea 无法连接数据库

检查 PostgreSQL 是否健康：

```bash
docker compose ps postgres
docker compose logs postgres
```

### Redis 连接失败

检查 Redis 是否正常运行：

```bash
docker compose ps redis
docker exec redis redis-cli -a Shuzhiwan!123@456 ping
```

### Caddy HTTPS 证书问题

查看 Caddy 日志：

```bash
docker compose logs caddy
```

确保：

- 域名 DNS 解析正确
- 服务器 80/443 端口开放
- 邮箱地址正确（用于 Let's Encrypt 通知）

## 安全建议

1. **修改默认密码**: 部署后立即修改 `.env` 文件中的密码
2. **防火墙配置**: 仅开放 80 和 443 端口，其他端口仅允许内部访问
3. **定期备份**: 设置定时任务定期备份数据库和 Gitea 数据
4. **更新镜像**: 定期更新 Docker 镜像以获取安全补丁

## 监控

建议配置监控服务监控以下指标：

- 容器运行状态
- 磁盘使用率
- 数据库连接数
- Redis 内存使用
- Caddy 访问日志

## 技术支持

如遇问题，请查看：

- Gitea 文档: https://docs.gitea.io
- Caddy 文档: https://caddyserver.com/docs
- PostgreSQL 文档: https://www.postgresql.org/docs
- Redis 文档: https://redis.io/docs
