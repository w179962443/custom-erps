# IDURAR - 开源 ERP/CRM 发票系统

## 系统简介

IDURAR 是一个开源的 ERP/CRM 系统，专注于发票、报价和会计管理。基于先进的 MERN 技术栈（MongoDB、Express.js、React、Node.js）构建，采用 Ant Design 框架，提供简单易用的企业管理解决方案。

**官方网站**: https://www.idurarapp.com  
**云平台**: https://cloud.idurarapp.com  
**开源协议**: GNU AGPL  
**技术栈**: Node.js + React + MongoDB + Ant Design

## 核心功能

### 发票管理
- **发票创建**: 创建专业发票
- **发票模板**: 可定制的发票模板
- **发票跟踪**: 发票状态跟踪
- **发票历史**: 完整的发票历史记录
- **PDF 生成**: 自动生成 PDF 发票
- **发票编号**: 自动发票编号

### 支付管理
- **支付记录**: 记录客户支付
- **支付方式**: 多种支付方式
- **支付跟踪**: 支付状态跟踪
- **支付历史**: 完整的支付历史
- **部分支付**: 支持部分支付
- **支付提醒**: 支付到期提醒

### 报价管理
- **报价单**: 创建和发送报价单
- **报价转换**: 报价转换为发票
- **报价跟踪**: 报价状态跟踪
- **报价历史**: 报价历史记录
- **报价模板**: 可定制的报价模板

### 客户管理
- **客户信息**: 完整的客户档案
- **客户历史**: 客户交易历史
- **客户分类**: 客户分组和标签
- **联系人管理**: 客户联系人信息
- **客户报表**: 客户分析报表

### 产品/服务管理
- **产品目录**: 产品和服务目录
- **产品定价**: 产品价格管理
- **产品分类**: 产品分类和标签
- **库存跟踪**: 基础库存管理

### 报表与分析
- **财务报表**: 收入和支出报表
- **销售报表**: 销售统计和分析
- **客户报表**: 客户分析
- **产品报表**: 产品销售分析
- **仪表板**: 可视化仪表板

## 系统组件

### 技术栈

#### 后端技术
- **Node.js**: JavaScript 运行时
- **Express.js**: Web 框架
- **MongoDB**: NoSQL 数据库
- **Mongoose**: MongoDB ODM
- **JWT**: 身份验证

#### 前端技术
- **React**: UI 框架
- **Ant Design**: UI 组件库
- **Redux**: 状态管理
- **Axios**: HTTP 客户端
- **React Router**: 路由管理

#### 开发工具
- **Webpack**: 模块打包
- **Babel**: JavaScript 编译
- **ESLint**: 代码检查
- **Prettier**: 代码格式化

## 系统要求

### 服务器要求
- **Node.js**: 14.x 或更高版本
- **MongoDB**: 4.4 或更高版本
- **内存**: 最小 1GB RAM (推荐 2GB+)
- **存储**: 最小 5GB

### 开发环境
- **Node.js**: 14.x+
- **npm** 或 **yarn**: 包管理器
- **MongoDB**: 本地或云端
- **Git**: 版本控制

## 部署步骤

### 方法一：云平台（最简单）

访问 [IDURAR Cloud](https://cloud.idurarapp.com) 注册并使用托管服务

### 方法二：本地安装

#### 步骤 1: 克隆仓库
```bash
git clone https://github.com/idurar/idurar-erp-crm.git
cd idurar-erp-crm
```

#### 步骤 2: 创建 MongoDB 数据库

**选项 A: 使用 MongoDB Atlas（云端）**
1. 访问 https://www.mongodb.com/cloud/atlas
2. 创建免费账户
3. 创建数据库集群
4. 获取连接字符串

**选项 B: 本地 MongoDB**
```bash
# Ubuntu/Debian
sudo apt install mongodb

# 启动 MongoDB
sudo systemctl start mongodb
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
# MongoDB 连接
DATABASE_URL=mongodb://localhost:27017/idurar

# JWT 密钥
JWT_SECRET=your-secret-key-here

# 应用配置
PORT=8888
NODE_ENV=development

# 前端 URL
REACT_APP_API_BASE_URL=http://localhost:8888/api
```

#### 步骤 4: 安装后端依赖
```bash
# 进入后端目录
cd backend

# 安装依赖
npm install
```

#### 步骤 5: 运行设置脚本
```bash
# 运行数据库设置
npm run setup
```

#### 步骤 6: 启动后端服务器
```bash
# 开发模式
npm run dev

# 或生产模式
npm start
```

后端将运行在 `http://localhost:8888`

#### 步骤 7: 安装前端依赖
```bash
# 打开新终端，进入前端目录
cd frontend

# 安装依赖
npm install
```

#### 步骤 8: 启动前端服务器
```bash
# 开发模式
npm start
```

前端将运行在 `http://localhost:3000`

#### 步骤 9: 访问系统
访问 `http://localhost:3000`

默认登录凭据（如果设置脚本创建了）:
- 邮箱: admin@example.com
- 密码: admin123

### 方法三：Docker 部署

#### 创建 docker-compose.yml
```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:5
    container_name: idurar-mongodb
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongodb-data:/data/db
    ports:
      - "27017:27017"
    restart: always

  backend:
    build: ./backend
    container_name: idurar-backend
    environment:
      DATABASE_URL: mongodb://admin:password@mongodb:27017/idurar?authSource=admin
      JWT_SECRET: your-secret-key
      PORT: 8888
    ports:
      - "8888:8888"
    depends_on:
      - mongodb
    restart: always

  frontend:
    build: ./frontend
    container_name: idurar-frontend
    environment:
      REACT_APP_API_BASE_URL: http://localhost:8888/api
    ports:
      - "3000:3000"
    depends_on:
      - backend
    restart: always

volumes:
  mongodb-data:
```

#### 启动服务
```bash
docker-compose up -d
```

## 生产环境配置

### Nginx 反向代理
```nginx
# 后端 API
upstream idurar_backend {
    server localhost:8888;
}

# 前端
upstream idurar_frontend {
    server localhost:3000;
}

server {
    listen 80;
    server_name your-domain.com;

    # 前端
    location / {
        proxy_pass http://idurar_frontend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # API
    location /api {
        proxy_pass http://idurar_backend;
        proxy_http_version 1.1;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $host;
    }
}
```

### PM2 进程管理
```bash
# 安装 PM2
npm install -g pm2

# 启动后端
cd backend
pm2 start npm --name "idurar-backend" -- start

# 启动前端（生产构建）
cd frontend
npm run build
pm2 serve build 3000 --name "idurar-frontend" --spa

# 保存 PM2 配置
pm2 save

# 设置开机启动
pm2 startup
```

## 系统维护

### 备份
```bash
# 备份 MongoDB
mongodump --uri="mongodb://localhost:27017/idurar" --out=backup_$(date +%Y%m%d)

# 备份文件
tar -czf idurar-files-$(date +%Y%m%d).tar.gz ./uploads
```

### 恢复
```bash
# 恢复 MongoDB
mongorestore --uri="mongodb://localhost:27017/idurar" backup_20260402/idurar
```

### 更新
```bash
# 拉取最新代码
git pull origin main

# 更新后端
cd backend
npm install
pm2 restart idurar-backend

# 更新前端
cd frontend
npm install
npm run build
pm2 restart idurar-frontend
```

## 常见问题

### 1. MongoDB 连接失败
- 检查 MongoDB 服务状态
- 验证连接字符串
- 确认防火墙设置

### 2. 前端无法连接后端
- 检查 API URL 配置
- 确认后端服务运行
- 查看 CORS 设置

### 3. 登录失败
- 检查用户凭据
- 验证 JWT 配置
- 查看后端日志

### 4. 文件上传失败
- 检查上传目录权限
- 确认文件大小限制
- 查看错误日志

## 技术支持

- **官方网站**: https://www.idurarapp.com
- **GitHub**: https://github.com/idurar/idurar-erp-crm
- **安装指南**: INSTALLATION-INSTRUCTIONS.md
- **贡献指南**: CONTRIBUTING.md

## 商业使用

- 可以免费用于个人或商业用途
- 遵循 GNU AGPL 许可证
- 支持自托管和定制

## 赞助商

- **DigitalOcean**: 云服务器赞助商

## 安全建议

1. 修改默认管理员密码
2. 使用强 JWT 密钥
3. 启用 HTTPS
4. 定期更新依赖
5. 配置防火墙
6. 定期备份数据
7. 限制数据库访问
8. 监控系统日志

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
