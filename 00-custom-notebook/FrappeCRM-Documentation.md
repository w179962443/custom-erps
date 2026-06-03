# Frappe CRM - 简化销售，增强关系

## 系统简介

Frappe CRM 是一个简单、经济实惠的开源 CRM 工具，专为现代销售团队设计，支持无限用户。它提供出色的用户体验，包含核心 CRM 活动所需的功能，帮助您建立牢固的客户关系，同时保持系统简洁有序。

**官方网站**: https://frappe.io/crm  
**开源协议**: GPL-3.0  
**技术栈**: Frappe Framework + Vue.js (Frappe UI)

## 核心功能

### 线索与交易管理
- **全功能线索/交易页面**: 在单一页面整合所有关键操作和详情（活动、评论、笔记、任务等）
- **看板视图**: 通过拖放式看板可视化管理线索和交易，清晰跟踪各阶段进展
- **自定义视图**: 使用自定义过滤器、排序和列设计个性化视图，快速访问最相关信息

### 用户体验
- **用户友好且灵活**: 简单直观的界面，易于导航且高度可定制
- **适应特定流程**: 团队可轻松调整系统以适应特定工作流程

### 集成功能
- **Twilio 集成**: 从 CRM 拨打和接听电话，支持通话录音（内置集成）
- **Exotel 集成**: 通过代理手机从 CRM 拨打和接听电话，支持通话录音（内置集成）
- **WhatsApp 集成**: 从 CRM 发送和接收 WhatsApp 消息（使用 Frappe WhatsApp）
- **ERPNext 集成**: 与 ERPNext 集成，扩展 CRM 功能至发票、会计等

## 系统组件

### 核心框架
- **Frappe Framework**: 全栈 Web 应用框架（Python + JavaScript）
- **Frappe UI**: 基于 Vue 的 UI 库，提供现代化用户界面
- **MariaDB/PostgreSQL**: 数据库支持

### 前端技术
- **Vue.js**: 前端框架
- **Vite**: 构建工具
- **现代化 UI**: 响应式设计，适配桌面和移动设备

### 后端技术
- **Python**: 后端开发语言
- **Frappe Framework**: 提供 ORM、路由、认证等功能
- **RESTful API**: 完整的 API 支持

## 版本兼容性

| CRM 分支 | 稳定性 | Frappe 分支 | ERPNext 分支 |
|---------|--------|------------|-------------|
| main - v1.x | 稳定 | v15.x & v16.x | v15.x & v16.x |
| develop - v2.x | 开发中 | develop - v17 | develop - v17 |

## 系统要求

### 服务器要求
- **操作系统**: Linux (Ubuntu 20.04+, Debian 10+, CentOS 8+)
- **Python**: 3.10+
- **Node.js**: 18.x+
- **数据库**: MariaDB 10.6+ 或 PostgreSQL 15+
- **Redis**: 6.0+
- **Nginx**: 1.18+

### 硬件建议
- **最小配置**: 2GB RAM, 2 CPU 核心, 20GB 存储
- **推荐配置**: 4GB+ RAM, 4+ CPU 核心, 40GB+ 存储

## 部署步骤

### 方法一：生产环境部署（推荐）

#### 使用 Easy Install 脚本

**步骤 1**: 下载安装脚本
```bash
wget https://frappe.io/easy-install.py
```

**步骤 2**: 运行部署命令
```bash
python3 ./easy-install.py deploy \
    --project=crm_prod_setup \
    --email=your-email@example.com \
    --image=ghcr.io/frappe/crm \
    --version=stable \
    --app=crm \
    --sitename your-domain.com
```

**参数说明**:
- `--email`: 您的邮箱地址（用于 SSL 证书）
- `--sitename`: CRM 将托管的域名

脚本将在约 5 分钟内设置好生产就绪的 Frappe CRM 实例。

### 方法二：本地开发环境

#### 步骤 1: 安装 Bench
```bash
# 安装 Frappe Bench
pip3 install frappe-bench

# 或使用官方脚本
wget https://raw.githubusercontent.com/frappe/bench/develop/install.py
python3 install.py --production
```

#### 步骤 2: 初始化 Bench
```bash
# 创建新的 bench 目录
bench init frappe-bench --frappe-branch version-16

# 进入 bench 目录
cd frappe-bench
```

#### 步骤 3: 获取 CRM 应用
```bash
# 获取 CRM 应用
bench get-app crm

# 或从 GitHub 获取
bench get-app https://github.com/frappe/crm
```

#### 步骤 4: 创建站点并安装 CRM
```bash
# 创建新站点
bench new-site sitename.localhost --install-app crm

# 设置管理员密码（如果需要）
bench set-admin-password Administrator --site sitename.localhost
```

#### 步骤 5: 启动开发服务器
```bash
# 在一个终端启动 bench
bench start

# 在另一个终端访问站点
bench browse sitename.localhost --user Administrator
```

#### 步骤 6: 访问 CRM
在浏览器中访问: `http://sitename.localhost:8000/crm`

### 方法三：前端开发环境

如果需要进行前端开发：

**步骤 1**: 进入 CRM 应用目录
```bash
cd frappe-bench/apps/crm
```

**步骤 2**: 安装前端依赖
```bash
yarn install
```

**步骤 3**: 启动 Vite 开发服务器
```bash
yarn dev
```

**步骤 4**: 访问开发服务器
在浏览器中访问: `http://sitename.localhost:8080`

**注意**: 所有前端代码位于 `frappe-bench/apps/crm/frontend` 目录

### 方法四：Docker 部署

#### 步骤 1: 准备环境
```bash
# 创建项目目录
mkdir frappe-crm
cd frappe-crm

# 下载 docker-compose 文件
wget -O docker-compose.yml https://raw.githubusercontent.com/frappe/crm/develop/docker/docker-compose.yml

# 下载初始化脚本
wget -O init.sh https://raw.githubusercontent.com/frappe/crm/develop/docker/init.sh
```

#### 步骤 2: 启动容器
```bash
# 启动并后台运行
docker compose up -d
```

#### 步骤 3: 访问系统
访问 `http://crm.localhost:8000/crm`

**默认凭据**:
- 用户名: Administrator
- 密码: admin

### 托管服务部署

#### Frappe Cloud（推荐）
访问 [Frappe Cloud](https://frappecloud.com/crm/signup) 获取托管服务，几分钟内即可启动。

**优势**:
- ✅ 自动备份
- ✅ 自动更新
- ✅ SSL 证书
- ✅ 专业支持
- ✅ 高可用性

## 生产环境配置

### Nginx 配置
```nginx
upstream frappe-bench-frappe {
    server 127.0.0.1:8000 fail_timeout=0;
}

upstream frappe-bench-socketio {
    server 127.0.0.1:9000 fail_timeout=0;
}

server {
    listen 80;
    server_name your-domain.com;
    
    root /home/frappe/frappe-bench/sites;
    
    location /assets {
        try_files $uri =404;
    }
    
    location ~ ^/protected/(.*) {
        internal;
        try_files /your-site/$1 =404;
    }
    
    location /socket.io {
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-Frappe-Site-Name your-site;
        proxy_set_header Origin $scheme://$http_host;
        proxy_set_header Host $host;
        
        proxy_pass http://frappe-bench-socketio;
    }
    
    location / {
        try_files /your-site/public/$uri @webserver;
    }
    
    location @webserver {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Frappe-Site-Name your-site;
        proxy_set_header Host $host;
        proxy_set_header X-Use-X-Accel-Redirect True;
        proxy_read_timeout 120;
        proxy_redirect off;
        
        proxy_pass http://frappe-bench-frappe;
    }
}
```

### Supervisor 配置
```ini
[program:frappe-bench-web]
command=/home/frappe/frappe-bench/env/bin/gunicorn -b 127.0.0.1:8000 -w 4 --timeout 120 frappe.app:application --preload
priority=4
autostart=true
autorestart=true
stdout_logfile=/home/frappe/frappe-bench/logs/web.log
stderr_logfile=/home/frappe/frappe-bench/logs/web.error.log
user=frappe
directory=/home/frappe/frappe-bench/sites

[program:frappe-bench-socketio]
command=/usr/bin/node /home/frappe/frappe-bench/apps/frappe/socketio.js
priority=4
autostart=true
autorestart=true
stdout_logfile=/home/frappe/frappe-bench/logs/socketio.log
stderr_logfile=/home/frappe/frappe-bench/logs/socketio.error.log
user=frappe
directory=/home/frappe/frappe-bench

[program:frappe-bench-worker]
command=/home/frappe/frappe-bench/env/bin/bench worker --queue default,long,short
priority=4
autostart=true
autorestart=true
stdout_logfile=/home/frappe/frappe-bench/logs/worker.log
stderr_logfile=/home/frappe/frappe-bench/logs/worker.error.log
user=frappe
directory=/home/frappe/frappe-bench/sites

[program:frappe-bench-schedule]
command=/home/frappe/frappe-bench/env/bin/bench schedule
priority=3
autostart=true
autorestart=true
stdout_logfile=/home/frappe/frappe-bench/logs/schedule.log
stderr_logfile=/home/frappe/frappe-bench/logs/schedule.error.log
user=frappe
directory=/home/frappe/frappe-bench
```

## 系统维护

### 更新 CRM
```bash
# 进入 bench 目录
cd frappe-bench

# 更新所有应用
bench update

# 仅更新 CRM
bench update --app crm

# 迁移站点
bench --site sitename.localhost migrate
```

### 备份与恢复
```bash
# 备份站点
bench --site sitename.localhost backup

# 恢复备份
bench --site sitename.localhost restore /path/to/backup.sql.gz
```

### 查看日志
```bash
# 查看 bench 日志
bench --site sitename.localhost console

# 查看错误日志
tail -f logs/bench-start.log
```

## 常见问题

### 1. 安装失败
- 检查 Python 和 Node.js 版本
- 确认数据库服务正在运行
- 查看 bench 日志文件

### 2. 无法访问站点
- 检查 bench 是否正在运行
- 验证站点配置
- 检查防火墙设置

### 3. 前端开发问题
- 确保 yarn 依赖已安装
- 检查 Vite 开发服务器是否运行
- 清除浏览器缓存

## 技术支持

- **文档**: https://docs.frappe.io/crm
- **社区论坛**: https://discuss.frappe.io/c/frappe-crm
- **Telegram 群组**: https://t.me/frappecrm
- **GitHub**: https://github.com/frappe/crm
- **YouTube**: https://www.youtube.com/@frappetech
- **Twitter/X**: https://x.com/frappetech

## 安全建议

1. 使用强密码
2. 启用 HTTPS
3. 定期更新系统
4. 配置防火墙
5. 定期备份数据
6. 限制管理员访问
7. 监控系统日志

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
