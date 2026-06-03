# Twenty - 现代化开源 CRM

## 系统简介

Twenty 是排名第一的开源 CRM 系统。它是一个现代化的客户关系管理平台，提供出色的用户体验和强大的功能。Twenty 采用最新的技术栈构建，提供高度可定制的解决方案。

**官方网站**: https://www.twenty.com  
**开源协议**: AGPL-3.0  
**技术栈**: TypeScript + NestJS + React + PostgreSQL

## 为什么选择 Twenty

### 三大理由

1. **CRM 太贵，用户被锁定**
   - 公司使用锁定的客户数据来提高价格
   - 不应该是这样的

2. **需要全新的开始来构建更好的体验**
   - 可以从过去的错误中学习
   - 打造受 Notion、Airtable 或 Linear 等工具的新 UX 模式启发的统一体验

3. **相信开源和社区**
   - 数百名开发者已经在一起构建 Twenty
   - 一旦有了插件功能，整个生态系统将围绕它发展

## 核心功能

### 个性化布局
- **过滤器**: 强大的数据过滤功能
- **排序**: 灵活的排序选项
- **分组**: 数据分组显示
- **看板视图**: 可视化看板管理
- **表格视图**: 传统表格视图

### 自定义对象和字段
- **自定义对象**: 创建自定义数据对象
- **自定义字段**: 添加自定义字段
- **字段类型**: 多种字段类型支持
- **关系定义**: 定义对象之间的关系

### 权限管理
- **自定义角色**: 创建自定义角色
- **权限控制**: 细粒度权限管理
- **访问控制**: 基于角色的访问控制
- **数据安全**: 数据级别的安全控制

### 工作流自动化
- **触发器**: 事件触发器
- **操作**: 自动化操作
- **条件**: 条件逻辑
- **集成**: 第三方集成

### 邮件、日历、文件等
- **邮件集成**: 邮件收发和管理
- **日历事件**: 日历和事件管理
- **文件管理**: 文件上传和存储
- **更多功能**: 持续添加新功能

## 系统组件

### 技术栈

#### 后端技术
- **NestJS**: Node.js 框架
- **PostgreSQL**: 关系数据库
- **Redis**: 缓存和队列
- **BullMQ**: 队列管理
- **TypeScript**: 类型安全

#### 前端技术
- **React**: UI 框架
- **Jotai**: 状态管理
- **Linaria**: CSS-in-JS
- **Lingui**: 国际化

#### 开发工具
- **Nx**: 单体仓库工具
- **TypeScript**: 类型系统
- **ESLint**: 代码检查
- **Prettier**: 代码格式化

## 系统要求

### 服务器要求
- **Node.js**: 18.x 或更高版本
- **PostgreSQL**: 14.0 或更高版本
- **Redis**: 6.0 或更高版本
- **内存**: 最小 2GB RAM (推荐 4GB+)
- **存储**: 最小 10GB

### 开发环境
- **Node.js**: 18.x+
- **Yarn**: 最新版本
- **Docker**: 用于本地开发（可选）
- **Git**: 版本控制

## 部署步骤

### 方法一：Docker Compose（推荐）

#### 步骤 1: 克隆仓库
```bash
git clone https://github.com/twentyhq/twenty.git
cd twenty
```

#### 步骤 2: 启动服务
```bash
docker-compose up -d
```

#### 步骤 3: 访问系统
访问 `http://localhost:3000`

### 方法二：本地开发环境

#### 步骤 1: 克隆仓库
```bash
git clone https://github.com/twentyhq/twenty.git
cd twenty
```

#### 步骤 2: 安装依赖
```bash
# 安装 Yarn（如果还没有）
npm install -g yarn

# 安装项目依赖
yarn install
```

#### 步骤 3: 配置环境变量
```bash
# 复制环境文件
cp .env.example .env

# 编辑 .env 文件
nano .env
```

配置示例：
```env
# 数据库
DATABASE_URL=postgresql://twenty:twenty@localhost:5432/twenty

# Redis
REDIS_URL=redis://localhost:6379

# 应用
APP_URL=http://localhost:3000
API_URL=http://localhost:3000/api

# JWT
JWT_SECRET=your-secret-key
```

#### 步骤 4: 启动数据库
```bash
# 使用 Docker 启动 PostgreSQL 和 Redis
docker-compose up -d postgres redis
```

#### 步骤 5: 运行迁移
```bash
yarn workspace @twenty/server database:migrate
```

#### 步骤 6: 启动开发服务器
```bash
# 启动后端
yarn workspace @twenty/server start:dev

# 在另一个终端启动前端
yarn workspace @twenty/front start
```

访问 `http://localhost:3000`

### 方法三：生产环境部署

#### 使用 Docker

创建 `docker-compose.prod.yml`:
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: twenty
      POSTGRES_PASSWORD: twenty
      POSTGRES_DB: twenty
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: always

  redis:
    image: redis:7
    restart: always

  server:
    image: twentyhq/twenty:latest
    depends_on:
      - postgres
      - redis
    environment:
      DATABASE_URL: postgresql://twenty:twenty@postgres:5432/twenty
      REDIS_URL: redis://redis:6379
      JWT_SECRET: your-production-secret
      APP_URL: https://your-domain.com
    ports:
      - "3000:3000"
    restart: always

volumes:
  postgres-data:
```

启动：
```bash
docker-compose -f docker-compose.prod.yml up -d
```

#### Nginx 反向代理
```nginx
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /etc/ssl/certs/your-domain.crt;
    ssl_certificate_key /etc/ssl/private/your-domain.key;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 系统配置

### 环境变量

#### 必需配置
```env
# 数据库
DATABASE_URL=postgresql://user:password@host:5432/database

# Redis
REDIS_URL=redis://host:6379

# JWT
JWT_SECRET=your-secret-key

# 应用 URL
APP_URL=https://your-domain.com
API_URL=https://your-domain.com/api
```

#### 可选配置
```env
# 邮件
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-email@example.com
SMTP_PASSWORD=your-password

# 存储
STORAGE_TYPE=local
STORAGE_LOCAL_PATH=./storage

# 日志
LOG_LEVEL=info
```

## 系统维护

### 备份
```bash
# 备份数据库
docker exec -t twenty-postgres pg_dump -U twenty twenty > backup_$(date +%Y%m%d).sql

# 备份文件
tar -czf twenty-files-$(date +%Y%m%d).tar.gz ./storage
```

### 更新
```bash
# 拉取最新代码
git pull origin main

# 更新依赖
yarn install

# 运行迁移
yarn workspace @twenty/server database:migrate

# 重启服务
docker-compose restart
```

### 监控
```bash
# 查看日志
docker-compose logs -f

# 查看特定服务日志
docker-compose logs -f server

# 查看资源使用
docker stats
```

## 开发指南

### 项目结构
```
twenty/
├── packages/
│   ├── twenty-server/      # 后端应用
│   ├── twenty-front/        # 前端应用
│   ├── twenty-ui/           # UI 组件库
│   └── twenty-website/      # 官方网站
├── docker-compose.yml       # Docker 配置
└── package.json             # 根配置
```

### 开发命令
```bash
# 安装依赖
yarn install

# 启动开发服务器
yarn dev

# 运行测试
yarn test

# 代码检查
yarn lint

# 代码格式化
yarn format

# 构建生产版本
yarn build
```

## 常见问题

### 1. 无法启动服务
- 检查 Node.js 版本
- 确认端口未被占用
- 查看错误日志

### 2. 数据库连接失败
- 验证数据库凭据
- 检查数据库服务状态
- 确认网络连接

### 3. 前端无法访问后端
- 检查 API URL 配置
- 确认 CORS 设置
- 查看网络请求

### 4. 性能问题
- 增加服务器资源
- 优化数据库查询
- 启用 Redis 缓存
- 使用 CDN

## 技术支持

- **官方网站**: https://www.twenty.com
- **文档**: https://docs.twenty.com
- **GitHub**: https://github.com/twentyhq/twenty
- **Discord**: https://discord.gg/cx5n4Jzs57
- **Roadmap**: https://github.com/orgs/twentyhq/projects/1
- **Figma**: https://www.figma.com/file/xt8O9mFeLl46C5InWwoMrN/Twenty

## 社区资源

- **Twitter**: https://twitter.com/twentycrm
- **LinkedIn**: https://www.linkedin.com/company/twenty/
- **Crowdin**: https://twenty.crowdin.com/twenty (翻译)

## 贡献指南

1. Fork 仓库
2. 创建功能分支
3. 提交更改
4. 推送到分支
5. 创建 Pull Request

## 安全建议

1. 使用强 JWT 密钥
2. 启用 HTTPS
3. 定期更新依赖
4. 配置防火墙
5. 定期备份数据
6. 监控系统日志
7. 限制数据库访问
8. 使用环境变量存储敏感信息

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
