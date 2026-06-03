# Odoo - 开源商业应用套件

## 系统简介

Odoo 是一套基于 Web 的开源商业应用程序套件。主要的 Odoo 应用包括开源 CRM、网站构建器、电子商务、仓库管理、项目管理、账务会计、销售点、人力资源、营销、制造等。这些应用可以作为独立应用使用，也可以无缝集成，当安装多个应用时，您将获得一个功能齐全的开源 ERP。

**官方网站**: https://www.odoo.com  
**开源协议**: LGPL-3.0  
**技术栈**: Python + JavaScript + PostgreSQL

## 核心功能

### CRM 客户关系管理
- **线索管理**: 线索捕获和跟踪
- **商机管理**: 销售机会管道
- **客户管理**: 客户信息和历史记录
- **活动跟踪**: 通话、会议、邮件记录

### 网站构建器
- **拖放编辑器**: 可视化网站设计
- **响应式设计**: 自动适配移动设备
- **SEO 优化**: 内置 SEO 工具
- **多语言支持**: 多语言网站

### 电子商务
- **在线商店**: 完整的电商平台
- **产品目录**: 产品展示和管理
- **购物车**: 购物车和结账流程
- **支付集成**: 多种支付方式
- **订单管理**: 订单处理和跟踪

### 仓库管理
- **库存跟踪**: 实时库存监控
- **多仓库**: 多仓库管理
- **条码扫描**: 条码支持
- **批次追踪**: 批次和序列号管理
- **库存调整**: 盘点和调整

### 项目管理
- **任务管理**: 任务创建和分配
- **甘特图**: 项目时间线
- **时间跟踪**: 工时记录
- **里程碑**: 项目里程碑
- **协作**: 团队协作工具

### 账务会计
- **总账**: 完整的会计系统
- **应收应付**: 应收账款和应付账款
- **银行对账**: 银行对账单导入
- **多币种**: 多币种支持
- **财务报表**: 利润表、资产负债表等
- **税务管理**: 税务计算和申报

### 销售点 (POS)
- **零售 POS**: 零售销售点系统
- **离线模式**: 离线工作能力
- **多种支付**: 现金、卡、移动支付
- **收据打印**: 收据和发票打印
- **库存同步**: 实时库存更新

### 人力资源
- **员工管理**: 员工信息和档案
- **考勤管理**: 出勤跟踪
- **请假管理**: 休假申请和审批
- **招聘**: 招聘流程管理
- **费用报销**: 费用报告
- **工资单**: 工资计算（需要额外模块）

### 营销
- **邮件营销**: 批量邮件发送
- **营销自动化**: 自动化营销活动
- **社交媒体**: 社交媒体集成
- **活动管理**: 活动组织和跟踪
- **调查**: 在线调查

### 制造
- **物料清单 (BOM)**: 物料清单管理
- **生产订单**: 制造订单
- **工作中心**: 工作中心管理
- **质量控制**: 质量检查
- **维护**: 设备维护

### 其他功能
- **合同管理**: 合同和订阅
- **服务台**: 客户支持工单
- **直播**: 直播功能
- **电子签名**: 在线签名
- **文档管理**: 文档存储和共享
- **IoT**: 物联网集成

## 系统组件

### 核心技术
- **Python**: 后端开发语言
- **JavaScript**: 前端开发语言
- **PostgreSQL**: 数据库
- **XML**: 视图定义
- **QWeb**: 模板引擎

### 框架特性
- **ORM**: 对象关系映射
- **MVC**: 模型-视图-控制器架构
- **模块化**: 高度模块化设计
- **多租户**: 支持多公司
- **API**: XML-RPC 和 JSON-RPC API

### 前端技术
- **Owl**: Odoo Web Library (JavaScript 框架)
- **Bootstrap**: UI 框架
- **jQuery**: JavaScript 库

## 系统要求

### 服务器要求
- **操作系统**: Linux (Ubuntu, Debian, CentOS 等) 或 Windows
- **Python**: 3.10+
- **PostgreSQL**: 12.0+
- **内存**: 最小 2GB RAM (推荐 4GB+)
- **存储**: 最小 10GB (取决于数据量)

### Python 依赖
- Werkzeug
- Jinja2
- lxml
- Pillow
- psycopg2
- reportlab
- 其他（通过 requirements.txt 安装）

## 部署步骤

### 方法一：Docker 部署（推荐）

#### 步骤 1: 安装 Docker
```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

#### 步骤 2: 拉取 Odoo 镜像
```bash
docker pull odoo:17.0
docker pull postgres:15
```

#### 步骤 3: 启动 PostgreSQL
```bash
docker run -d \
  --name db \
  -e POSTGRES_USER=odoo \
  -e POSTGRES_PASSWORD=odoo \
  -e POSTGRES_DB=postgres \
  -v odoo-db-data:/var/lib/postgresql/data \
  postgres:15
```

#### 步骤 4: 启动 Odoo
```bash
docker run -d \
  --name odoo \
  -p 8069:8069 \
  --link db:db \
  -v odoo-web-data:/var/lib/odoo \
  -e HOST=db \
  -e USER=odoo \
  -e PASSWORD=odoo \
  odoo:17.0
```

#### 步骤 5: 访问系统
访问 `http://localhost:8069`

#### 使用 Docker Compose
创建 `docker-compose.yml`:
```yaml
version: '3.1'

services:
  web:
    image: odoo:17.0
    depends_on:
      - db
    ports:
      - "8069:8069"
    environment:
      - HOST=db
      - USER=odoo
      - PASSWORD=odoo
    volumes:
      - odoo-web-data:/var/lib/odoo
      - ./config:/etc/odoo
      - ./addons:/mnt/extra-addons

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_PASSWORD=odoo
      - POSTGRES_USER=odoo
    volumes:
      - odoo-db-data:/var/lib/postgresql/data

volumes:
  odoo-web-data:
  odoo-db-data:
```

启动：
```bash
docker-compose up -d
```

### 方法二：源码安装

#### 步骤 1: 安装依赖
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y python3-pip python3-dev libxml2-dev libxslt1-dev \
  zlib1g-dev libsasl2-dev libldap2-dev build-essential libssl-dev \
  libffi-dev libmysqlclient-dev libjpeg-dev libpq-dev libjpeg8-dev \
  liblcms2-dev libblas-dev libatlas-base-dev npm nodejs git

# 安装 wkhtmltopdf (用于 PDF 报表)
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-2/wkhtmltox_0.12.6.1-2.jammy_amd64.deb
sudo dpkg -i wkhtmltox_0.12.6.1-2.jammy_amd64.deb
sudo apt-get install -f
```

#### 步骤 2: 安装 PostgreSQL
```bash
sudo apt install postgresql postgresql-client
sudo -u postgres createuser -s $USER
createdb $USER
```

#### 步骤 3: 下载 Odoo
```bash
# 克隆源代码
git clone https://github.com/odoo/odoo.git --depth 1 --branch 17.0 --single-branch
cd odoo
```

#### 步骤 4: 安装 Python 依赖
```bash
pip3 install -r requirements.txt
```

#### 步骤 5: 创建配置文件
```bash
# 创建配置目录
mkdir -p ~/.odoorc

# 生成配置文件
./odoo-bin --save --stop-after-init
```

编辑配置文件 `~/.odoorc`:
```ini
[options]
admin_passwd = admin
db_host = localhost
db_port = 5432
db_user = odoo
db_password = odoo
addons_path = /path/to/odoo/addons
data_dir = /path/to/odoo/data
```

#### 步骤 6: 启动 Odoo
```bash
./odoo-bin -c ~/.odoorc
```

访问 `http://localhost:8069`

### 方法三：包管理器安装

#### Ubuntu/Debian
```bash
# 添加 Odoo 仓库
wget -O - https://nightly.odoo.com/odoo.key | sudo gpg --dearmor -o /usr/share/keyrings/odoo-archive-keyring.gpg
echo 'deb [signed-by=/usr/share/keyrings/odoo-archive-keyring.gpg] https://nightly.odoo.com/17.0/nightly/deb/ ./' | sudo tee /etc/apt/sources.list.d/odoo.list

# 更新并安装
sudo apt update
sudo apt install odoo

# 启动服务
sudo systemctl start odoo
sudo systemctl enable odoo
```

## 生产环境配置

### Nginx 反向代理
```nginx
upstream odoo {
    server 127.0.0.1:8069;
}

upstream odoochat {
    server 127.0.0.1:8072;
}

server {
    listen 80;
    server_name odoo.example.com;

    proxy_read_timeout 720s;
    proxy_connect_timeout 720s;
    proxy_send_timeout 720s;

    # 日志
    access_log /var/log/nginx/odoo.access.log;
    error_log /var/log/nginx/odoo.error.log;

    # 重定向到 HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name odoo.example.com;

    # SSL 配置
    ssl_certificate /etc/ssl/certs/odoo.crt;
    ssl_certificate_key /etc/ssl/private/odoo.key;

    # 代理设置
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;

    # 增加缓冲区大小
    proxy_buffers 16 64k;
    proxy_buffer_size 128k;

    # 静态文件缓存
    location ~* /web/static/ {
        proxy_cache_valid 200 90m;
        proxy_buffering on;
        expires 864000;
        proxy_pass http://odoo;
    }

    # Longpolling
    location /longpolling {
        proxy_pass http://odoochat;
    }

    # 主应用
    location / {
        proxy_redirect off;
        proxy_pass http://odoo;
    }

    # 文件上传大小限制
    client_max_body_size 100M;
}
```

### Systemd 服务配置
创建 `/etc/systemd/system/odoo.service`:
```ini
[Unit]
Description=Odoo
Documentation=http://www.odoo.com
After=network.target postgresql.service

[Service]
Type=simple
User=odoo
Group=odoo
ExecStart=/usr/bin/odoo -c /etc/odoo/odoo.conf
WorkingDirectory=/usr/lib/python3/dist-packages/odoo
StandardOutput=journal+console

[Install]
WantedBy=multi-user.target
```

启动服务：
```bash
sudo systemctl daemon-reload
sudo systemctl start odoo
sudo systemctl enable odoo
```

## 系统维护

### 备份
```bash
# 备份数据库
pg_dump -U odoo -h localhost odoo_db > odoo_backup_$(date +%Y%m%d).sql

# 备份文件存储
tar -czf odoo_filestore_$(date +%Y%m%d).tar.gz /path/to/odoo/data/filestore
```

### 更新
```bash
# 停止服务
sudo systemctl stop odoo

# 备份
# ... 执行备份操作

# 更新代码
cd /path/to/odoo
git pull origin 17.0

# 更新依赖
pip3 install -r requirements.txt

# 更新数据库
./odoo-bin -c /etc/odoo/odoo.conf -u all -d odoo_db --stop-after-init

# 启动服务
sudo systemctl start odoo
```

### 性能优化
```ini
# odoo.conf 优化配置
[options]
workers = 4
max_cron_threads = 2
limit_memory_hard = 2684354560
limit_memory_soft = 2147483648
limit_request = 8192
limit_time_cpu = 600
limit_time_real = 1200
```

## 常见问题

### 1. 无法访问系统
- 检查防火墙设置
- 确认 Odoo 服务正在运行
- 查看日志文件

### 2. 数据库连接失败
- 验证 PostgreSQL 服务状态
- 检查数据库凭据
- 确认 pg_hba.conf 配置

### 3. 模块安装失败
- 检查依赖是否满足
- 查看错误日志
- 确认文件权限

### 4. 性能问题
- 增加 workers 数量
- 优化数据库索引
- 启用缓存
- 使用 CDN

## 技术支持

- **官方文档**: https://www.odoo.com/documentation/
- **社区论坛**: https://www.odoo.com/forum/help-1
- **GitHub**: https://github.com/odoo/odoo
- **在线演示**: https://www.odoo.com/trial
- **eLearning**: https://www.odoo.com/slides

## 开发资源

- **开发者文档**: https://www.odoo.com/documentation/17.0/developer.html
- **API 文档**: https://www.odoo.com/documentation/17.0/developer/reference.html
- **模块开发**: https://www.odoo.com/documentation/17.0/developer/howtos.html

## 安全建议

1. 修改默认管理员密码
2. 使用强数据库密码
3. 启用 HTTPS
4. 定期更新系统
5. 限制数据库访问
6. 配置防火墙规则
7. 定期备份数据
8. 监控系统日志

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
