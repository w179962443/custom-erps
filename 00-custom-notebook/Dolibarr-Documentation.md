# Dolibarr ERP & CRM - 开源企业管理系统

## 系统简介

Dolibarr 是一个现代化的开源 ERP & CRM 软件包，帮助组织管理各种业务活动（联系人、报价、发票、订单、库存、日程、人力资源、ECM、制造等）。它是一个为中小企业、基金会和自由职业者设计的开源软件套件（使用 PHP 和 JavaScript 增强编写）。

**官方网站**: https://www.dolibarr.org  
**开源协议**: GPL-3.0+  
**技术栈**: PHP + JavaScript + MySQL/MariaDB/PostgreSQL

## 核心功能

### 第三方管理
- **客户管理**: 客户、潜在客户（线索）管理
- **供应商管理**: 供应商/厂商管理
- **联系人管理**: 完整的联系人数据库
- **会员管理**: 会员/会员资格/基金会管理

### 产品管理
- **产品目录**: 产品和/或服务目录
- **库存管理**: 仓库管理 + 盘点
- **条码系统**: 条码生成和扫描
- **批次管理**: 批次/批号/序列号
- **产品变体**: 多规格产品支持
- **物料清单 (BOM)**: 物料清单管理
- **制造订单 (MO)**: 生产订单管理
- **工作站**: 工作站/工作场所管理

### 客户/销售管理
- **客户关系**: 客户/潜在客户 + 联系人管理
- **商机管理**: 机会或线索管理
- **商业提案**: 商业提案管理（在线签名）
- **客户订单**: 客户订单管理
- **合同管理**: 合同/订阅管理
- **干预管理**: 干预管理
- **工单系统**: 工单系统（+ 知识管理）
- **合作伙伴**: 合作伙伴关系管理
- **发货管理**: 发货管理
- **发票管理**: 客户发票/贷项通知单和付款管理
- **POS 系统**: 销售点 (POS)

### 供应商/采购管理
- **供应商管理**: 供应商/厂商 + 联系人
- **询价管理**: 供应商（定价）请求
- **采购订单**: 采购订单管理
- **收货管理**: 交付/接收
- **供应商发票**: 供应商发票/贷项通知单和付款管理
- **INCOTERMS**: 国际贸易术语

### 财务/会计
- **发票付款**: 发票/付款管理
- **银行账户**: 银行账户管理
- **直接扣款**: 直接扣款和信用转账管理（欧洲 SEPA）
- **会计管理**: 会计管理
- **捐赠管理**: 捐赠管理
- **贷款管理**: 贷款管理
- **利润率**: 利润率分析
- **报表**: 财务报表

### 协作功能
- **共享日历**: 共享日历/议程（支持 ical 和 vcal 导入/导出）
- **项目管理**: 项目和任务管理
- **活动组织**: 活动组织
- **工单系统**: 工单系统
- **调查**: 调查问卷

### 人力资源管理
- **请假管理**: 员工请假管理
- **费用报告**: 费用报告
- **招聘管理**: 招聘管理
- **员工管理**: 员工/职员管理
- **工时表**: 工时表

### 其他功能
- **文档管理 (EDM)**: 电子文档管理
- **书签**: 书签管理
- **报表**: 报表生成
- **数据导入导出**: 数据导入/导出
- **条码**: 条码支持
- **LDAP 连接**: LDAP 集成
- **点击拨号**: 点击拨号集成
- **群发邮件**: 群发邮件
- **RSS 集成**: RSS 集成
- **社交平台**: 社交平台链接
- **支付平台**: 支付平台集成（PayPal、Stripe、Paybox 等）
- **邮件收集器**: 邮件收集器
- **AI 支持**: 通过 API 的 AI 支持

## 系统组件

### 核心技术
- **PHP**: 7.2+ (推荐 8.0+)
- **数据库**: MariaDB 10.3+, MySQL 8.0+, PostgreSQL 15+
- **Web 服务器**: Apache, Nginx, IIS
- **JavaScript**: 前端增强

### 扩展模块
- 默认提供约 100 个模块
- 官方市场 (Dolistore.com) 提供 1000+ 扩展

### 特性
- **多语言**: 支持大多数主要语言的本地化
- **多用户**: 多用户和组，具有细粒度权限
- **多币种**: 多币种支持
- **多公司**: 通过外部模块支持多公司
- **用户友好**: 非常用户友好且易于使用
- **可定制仪表板**: 可定制的仪表板
- **高度可定制**: 仅启用所需模块，添加用户个性化字段，选择皮肤
- **API**: REST 和 SOAP API
- **易于开发**: 代码易于理解、维护和开发

## 系统要求

### 服务器要求
- **PHP**: 7.2 或更高版本（推荐 8.0+）
- **数据库**: 
  - MariaDB 10.3 或更高版本
  - MySQL 8.0 或更高版本
  - PostgreSQL 15 或更高版本
- **Web 服务器**: Apache, Nginx, IIS

### PHP 扩展
- GD (图像处理)
- cURL
- JSON
- XML
- Zip
- mbstring
- OpenSSL

### 推荐配置
- 内存: 512MB+ RAM
- 存储: 1GB+ 可用空间
- 处理器: 1+ CPU 核心

## 部署步骤

### 方法一：使用安装包（推荐新手）

#### Windows 用户
1. 下载 DoliWamp: https://wiki.dolibarr.org/index.php/Dolibarr_for_Windows_(DoliWamp)
2. 运行安装程序
3. 按照向导完成安装

#### Linux 用户 (Debian/Ubuntu)
```bash
# 添加 Dolibarr 仓库
sudo add-apt-repository ppa:dolibarr/ppa
sudo apt update

# 安装 Dolibarr
sudo apt install dolibarr
```

#### Linux 用户 (Red Hat/Fedora/CentOS)
```bash
# 下载 RPM 包
wget https://www.dolibarr.org/downloads/rpm/dolibarr-x.y.z.rpm

# 安装
sudo rpm -ivh dolibarr-x.y.z.rpm
```

### 方法二：标准安装（推荐 IT 用户）

#### 步骤 1: 准备环境
```bash
# 安装 Apache
sudo apt install apache2

# 安装 PHP 及扩展
sudo apt install php php-mysql php-gd php-curl php-json php-xml php-zip php-mbstring php-intl

# 安装 MariaDB
sudo apt install mariadb-server
```

#### 步骤 2: 下载 Dolibarr
```bash
# 使用 Git（推荐）
cd /var/www
sudo git clone https://github.com/dolibarr/dolibarr -b 19.0

# 或下载压缩包
wget https://www.dolibarr.org/downloads/dolibarr-x.y.z.zip
unzip dolibarr-x.y.z.zip
```

#### 步骤 3: 配置 Web 服务器

**Apache 配置**:
```apache
<VirtualHost *:80>
    ServerName dolibarr.local
    DocumentRoot /var/www/dolibarr/htdocs
    
    <Directory /var/www/dolibarr/htdocs>
        AllowOverride All
        Require all granted
        Options FollowSymLinks
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/dolibarr-error.log
    CustomLog ${APACHE_LOG_DIR}/dolibarr-access.log combined
</VirtualHost>
```

**Nginx 配置**:
```nginx
server {
    listen 80;
    server_name dolibarr.local;
    root /var/www/dolibarr/htdocs;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

#### 步骤 4: 设置权限
```bash
# 创建配置文件
sudo touch /var/www/dolibarr/htdocs/conf/conf.php

# 设置权限
sudo chown -R www-data:www-data /var/www/dolibarr
sudo chmod 666 /var/www/dolibarr/htdocs/conf/conf.php
```

#### 步骤 5: 创建数据库
```bash
# 登录 MySQL
sudo mysql -u root -p

# 创建数据库和用户
CREATE DATABASE dolibarr CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dolibarr'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON dolibarr.* TO 'dolibarr'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 步骤 6: 运行安装向导
1. 访问 `http://dolibarr.local/install/`
2. 选择语言
3. 检查系统要求
4. 配置数据库连接
5. 创建管理员账户
6. 完成安装

#### 步骤 7: 安全设置
```bash
# 安装完成后，移除写权限
sudo chmod 444 /var/www/dolibarr/htdocs/conf/conf.php
```

### 方法三：Docker 部署

#### 步骤 1: 拉取镜像
```bash
docker pull dolibarr/dolibarr:latest
```

#### 步骤 2: 运行容器
```bash
docker run -d \
  --name dolibarr \
  -p 80:80 \
  -e DOLI_DB_HOST=mysql \
  -e DOLI_DB_NAME=dolibarr \
  -e DOLI_DB_USER=dolibarr \
  -e DOLI_DB_PASSWORD=password \
  -e DOLI_ADMIN_LOGIN=admin \
  -e DOLI_ADMIN_PASSWORD=admin \
  -v dolibarr-documents:/var/www/documents \
  -v dolibarr-html:/var/www/html \
  dolibarr/dolibarr:latest
```

#### 使用 Docker Compose
```yaml
version: '3'

services:
  mariadb:
    image: mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: dolibarr
      MYSQL_USER: dolibarr
      MYSQL_PASSWORD: password
    volumes:
      - mariadb-data:/var/lib/mysql

  dolibarr:
    image: dolibarr/dolibarr:latest
    ports:
      - "80:80"
    environment:
      DOLI_DB_HOST: mariadb
      DOLI_DB_NAME: dolibarr
      DOLI_DB_USER: dolibarr
      DOLI_DB_PASSWORD: password
      DOLI_ADMIN_LOGIN: admin
      DOLI_ADMIN_PASSWORD: admin
    volumes:
      - dolibarr-documents:/var/www/documents
      - dolibarr-html:/var/www/html
    depends_on:
      - mariadb

volumes:
  mariadb-data:
  dolibarr-documents:
  dolibarr-html:
```

```bash
# 启动服务
docker-compose up -d
```

### 方法四：SaaS/云服务

访问 https://saas.dolibarr.org 获取托管服务（付费）

## 系统升级

### 升级步骤
1. **备份**: 备份所有文件和数据库
2. **检查 PHP 版本**: 确认 PHP 版本兼容
3. **覆盖文件**: 用新版本文件覆盖旧文件
4. **访问系统**: 系统会自动重定向到升级页面
5. **删除锁文件**: 如果存在 `install.lock`，手动删除
6. **完成升级**: 按照升级向导完成

```bash
# 备份
sudo cp -r /var/www/dolibarr /var/www/dolibarr.backup
sudo mysqldump -u root -p dolibarr > dolibarr_backup.sql

# 下载新版本
cd /tmp
wget https://www.dolibarr.org/downloads/dolibarr-x.y.z.zip
unzip dolibarr-x.y.z.zip

# 覆盖文件
sudo cp -r dolibarr/* /var/www/dolibarr/

# 访问升级页面
# http://your-domain.com/install/
```

## 系统维护

### 备份
```bash
# 备份文件
sudo tar -czf dolibarr-files-$(date +%Y%m%d).tar.gz /var/www/dolibarr

# 备份数据库
sudo mysqldump -u root -p dolibarr > dolibarr-db-$(date +%Y%m%d).sql
```

### 日志查看
```bash
# Apache 日志
sudo tail -f /var/log/apache2/dolibarr-error.log

# Dolibarr 日志
sudo tail -f /var/www/dolibarr/documents/dolibarr.log
```

### 性能优化
1. 启用 PHP OPcache
2. 配置 MySQL 查询缓存
3. 使用 CDN 加速静态资源
4. 启用 Gzip 压缩

## 常见问题

### 1. 安装后无法访问
- 检查 Web 服务器配置
- 确认 PHP 版本兼容
- 查看错误日志

### 2. 数据库连接失败
- 验证数据库凭据
- 检查数据库服务状态
- 确认防火墙设置

### 3. 权限错误
- 检查文件所有者和权限
- 确保 conf.php 可写（安装时）
- 安装后设置为只读

## 技术支持

- **官方网站**: https://www.dolibarr.org
- **Wiki 文档**: https://wiki.dolibarr.org
- **社区论坛**: https://www.dolibarr.org/forum
- **GitHub**: https://github.com/Dolibarr/dolibarr
- **合作伙伴**: https://partners.dolibarr.org

## 社交媒体

- LinkedIn: https://www.linkedin.com/company/association-dolibarr
- Mastodon: https://pouet.chapril.org/@dolibarr
- X/Twitter: https://x.com/dolibarr
- Facebook: https://www.facebook.com/dolibarr
- YouTube: https://www.youtube.com/user/DolibarrERPCRM

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
