# SuiteCRM - 企业级开源 CRM

## 系统简介

SuiteCRM 是一个屡获殊荣的开源、企业级客户关系管理（CRM）软件应用程序。它是一个成熟稳定的 CRM 系统，拥有庞大的社区和定期发布的新功能、安全补丁和错误修复。

**官方网站**: https://suitecrm.com  
**当前版本**: SuiteCRM 7.15.1  
**开源协议**: AGPLv3  
**技术栈**: PHP + MySQL/MariaDB + JavaScript

## 核心功能

### 销售管理
- **线索管理**: 线索捕获、分配和转化
- **商机管理**: 销售机会跟踪和管道管理
- **报价单**: 报价创建和管理
- **合同管理**: 合同生命周期管理
- **销售预测**: 销售预测和分析

### 客户管理
- **客户信息**: 完整的客户档案
- **联系人管理**: 联系人信息和关系
- **客户互动**: 通话、会议、邮件记录
- **客户细分**: 客户分组和标签
- **客户历史**: 完整的交互历史

### 营销自动化
- **营销活动**: 营销活动策划和执行
- **目标列表**: 营销目标受众管理
- **邮件营销**: 批量邮件发送
- **营销 ROI**: 营销投资回报分析
- **潜客培育**: 潜在客户培育流程

### 客户服务
- **工单系统**: 客户支持工单管理
- **案例管理**: 客户案例跟踪
- **知识库**: 知识库文章管理
- **SLA 管理**: 服务级别协议管理
- **客户门户**: 客户自助服务门户

### 项目管理
- **项目**: 项目创建和管理
- **任务**: 任务分配和跟踪
- **项目模板**: 项目模板
- **资源管理**: 资源分配

### 报表与分析
- **标准报表**: 内置报表
- **自定义报表**: 自定义报表生成器
- **仪表板**: 可视化仪表板
- **图表**: 多种图表类型
- **导出功能**: 数据导出

### 协作功能
- **日历**: 共享日历
- **会议**: 会议安排
- **通话记录**: 通话日志
- **任务**: 任务管理
- **笔记**: 笔记和备忘录
- **文档**: 文档管理

### 工作流自动化
- **工作流**: 业务流程自动化
- **流程定义**: 流程设计器
- **自动化操作**: 自动化任务
- **通知**: 自动通知和提醒

### 集成功能
- **邮件集成**: IMAP/SMTP 邮件集成
- **日历同步**: Google Calendar, Outlook 同步
- **API**: REST API 和 SOAP API
- **Webhooks**: 事件触发器
- **第三方集成**: 多种第三方应用集成

## 系统组件

### 核心技术
- **PHP**: 8.1 - 8.4
- **数据库**: MySQL 或 MariaDB
- **Web 服务器**: Apache 或 IIS
- **JavaScript**: jQuery, Bootstrap

### 框架特性
- **MVC 架构**: 模型-视图-控制器
- **模块化**: 高度模块化设计
- **主题系统**: 可定制主题
- **多语言**: 支持多种语言
- **移动响应**: 响应式设计

## 系统要求

### 服务器要求
- **PHP**: 8.1 - 8.4
- **数据库**: 
  - MySQL 5.7+
  - MariaDB 10.3+ (推荐)
- **Web 服务器**: 
  - Apache 2.4+
  - IIS 10+
- **内存**: 最小 512MB RAM (推荐 2GB+)
- **存储**: 最小 500MB

### PHP 扩展
- curl
- gd
- imap
- json
- mbstring
- mysqli
- openssl
- zip
- zlib

### 推荐配置
- **生产环境**: 4GB+ RAM, 2+ CPU 核心
- **开发环境**: 2GB+ RAM, 1+ CPU 核心

## 部署步骤

### 方法一：托管服务

#### SuiteCRM 官方托管
访问 https://suitecrm.com/suitecrmhosted/ 获取托管服务

**优势**:
- 完全托管
- 自动备份
- 自动更新
- 专业支持

### 方法二：手动安装

#### 步骤 1: 准备环境
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y apache2 mariadb-server php8.1 \
    php8.1-mysql php8.1-curl php8.1-gd php8.1-imap \
    php8.1-json php8.1-mbstring php8.1-xml php8.1-zip \
    unzip wget
```

#### 步骤 2: 配置数据库
```bash
# 登录 MySQL
sudo mysql -u root -p

# 创建数据库和用户
CREATE DATABASE suitecrm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'suitecrm'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON suitecrm.* TO 'suitecrm'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 步骤 3: 下载 SuiteCRM
```bash
# 下载最新版本
cd /tmp
wget https://suitecrm.com/files/162/SuiteCRM-7.15/SuiteCRM-7.15.1.zip

# 解压到 Web 目录
sudo unzip SuiteCRM-7.15.1.zip -d /var/www/
sudo mv /var/www/SuiteCRM-7.15.1 /var/www/suitecrm
```

#### 步骤 4: 设置权限
```bash
# 设置所有者
sudo chown -R www-data:www-data /var/www/suitecrm

# 设置权限
sudo chmod -R 755 /var/www/suitecrm
sudo chmod -R 775 /var/www/suitecrm/cache
sudo chmod -R 775 /var/www/suitecrm/custom
sudo chmod -R 775 /var/www/suitecrm/modules
sudo chmod -R 775 /var/www/suitecrm/themes
sudo chmod -R 775 /var/www/suitecrm/data
sudo chmod -R 775 /var/www/suitecrm/upload
```

#### 步骤 5: 配置 Apache
```bash
# 创建虚拟主机配置
sudo nano /etc/apache2/sites-available/suitecrm.conf
```

添加以下内容：
```apache
<VirtualHost *:80>
    ServerName suitecrm.local
    ServerAdmin admin@example.com
    DocumentRoot /var/www/suitecrm

    <Directory /var/www/suitecrm>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/suitecrm-error.log
    CustomLog ${APACHE_LOG_DIR}/suitecrm-access.log combined
</VirtualHost>
```

启用站点和模块：
```bash
sudo a2ensite suitecrm.conf
sudo a2enmod rewrite
sudo systemctl restart apache2
```

#### 步骤 6: 运行安装向导
1. 访问 `http://suitecrm.local`
2. 接受许可协议
3. 检查系统要求
4. 配置数据库连接
5. 设置管理员账户
6. 完成安装

### 方法三：使用 Docker

```bash
# 拉取镜像
docker pull bitnami/suitecrm:latest

# 运行容器
docker run -d \
  --name suitecrm \
  -p 80:8080 \
  -p 443:8443 \
  -e SUITECRM_DATABASE_HOST=mariadb \
  -e SUITECRM_DATABASE_PORT_NUMBER=3306 \
  -e SUITECRM_DATABASE_NAME=suitecrm \
  -e SUITECRM_DATABASE_USER=suitecrm \
  -e SUITECRM_DATABASE_PASSWORD=password \
  -v suitecrm_data:/bitnami/suitecrm \
  bitnami/suitecrm:latest
```

## 生产环境配置

### Cron 任务配置
```bash
# 编辑 crontab
sudo crontab -e -u www-data

# 添加以下行
* * * * * cd /var/www/suitecrm && php -f cron.php > /dev/null 2>&1
```

### PHP 配置优化
编辑 `php.ini`:
```ini
memory_limit = 256M
upload_max_filesize = 20M
post_max_size = 20M
max_execution_time = 300
max_input_time = 300
```

### Apache 优化
```apache
# 启用压缩
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript
</IfModule>

# 启用缓存
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
    ExpiresByType image/gif "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType text/css "access plus 1 month"
    ExpiresByType application/javascript "access plus 1 month"
</IfModule>
```

## 系统维护

### 备份
```bash
# 备份文件
sudo tar -czf suitecrm-files-$(date +%Y%m%d).tar.gz /var/www/suitecrm

# 备份数据库
sudo mysqldump -u root -p suitecrm > suitecrm-db-$(date +%Y%m%d).sql
```

### 更新
```bash
# 下载新版本
wget https://suitecrm.com/files/xxx/SuiteCRM-x.y.z.zip

# 备份当前版本
sudo cp -r /var/www/suitecrm /var/www/suitecrm.backup

# 解压新版本
unzip SuiteCRM-x.y.z.zip -d /tmp

# 复制文件（保留 config.php 和 custom 目录）
sudo cp -r /tmp/SuiteCRM-x.y.z/* /var/www/suitecrm/

# 运行升级
# 访问 http://suitecrm.local/install.php

# 清除缓存
sudo rm -rf /var/www/suitecrm/cache/*
```

### 性能优化
1. 启用 OPcache
2. 使用 Redis 缓存
3. 优化数据库索引
4. 启用 CDN
5. 压缩静态资源

## 常见问题

### 1. 安装后无法访问
- 检查 Apache 配置
- 确认文件权限
- 查看错误日志

### 2. 邮件发送失败
- 检查 SMTP 配置
- 确认防火墙设置
- 测试邮件服务器连接

### 3. Cron 任务不执行
- 检查 crontab 配置
- 确认 PHP CLI 路径
- 查看 cron 日志

### 4. 性能问题
- 启用缓存
- 优化数据库
- 增加服务器资源
- 清理日志文件

## 技术支持

- **官方网站**: https://suitecrm.com
- **文档**: https://docs.suitecrm.com
- **社区论坛**: https://community.suitecrm.com
- **GitHub**: https://github.com/salesagility/SuiteCRM
- **在线演示**: https://suitecrm.com/demo/

## 扩展资源

- **扩展商店**: https://store.suitecrm.com
- **合作伙伴**: https://suitecrm.com/about/about-us/partners/
- **翻译**: https://sourceforge.net/projects/suitecrmtranslations/

## 安全建议

1. 修改默认管理员密码
2. 使用强数据库密码
3. 启用 HTTPS
4. 定期更新系统
5. 限制文件上传类型
6. 配置防火墙
7. 定期备份数据
8. 监控系统日志
9. 限制管理员访问 IP

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
