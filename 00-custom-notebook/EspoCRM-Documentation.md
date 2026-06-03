# EspoCRM - 开源客户关系管理系统

## 系统简介

EspoCRM 是一个免费的开源 CRM 平台，旨在帮助组织建立和维护牢固的客户关系。它提供广泛的工具来存储、组织和管理线索、联系人、销售机会、营销活动、支持案例等业务信息，所有这些都在一个简单直观的界面中。

**官方网站**: https://www.espocrm.com  
**开源协议**: GNU AGPLv3  
**技术栈**: PHP (后端) + JavaScript (前端单页应用)

## 核心功能

### 客户关系管理
- **线索管理**: 线索跟踪和转化
- **联系人管理**: 完整的联系人数据库
- **客户管理**: 客户信息和关系管理
- **商机管理**: 销售机会跟踪

### 销售管理
- **报价管理**: 报价单创建和管理
- **订单管理**: 销售订单处理
- **发票管理**: 发票生成和跟踪
- **产品目录**: 产品和服务管理

### 营销功能
- **营销活动**: 营销活动策划和执行
- **邮件营销**: 批量邮件发送
- **目标列表**: 营销目标受众管理
- **营销自动化**: 自动化营销流程

### 客户支持
- **工单系统**: 支持工单管理
- **知识库**: 知识库文章管理
- **案例管理**: 客户案例跟踪

### 项目管理
- **项目**: 项目创建和管理
- **任务**: 任务分配和跟踪
- **时间跟踪**: 工时记录

### 协作功能
- **日历**: 共享日历和事件
- **会议**: 会议安排和管理
- **通话记录**: 通话日志
- **电子邮件**: 集成邮件客户端
- **文档管理**: 文档存储和共享

### 报表与分析
- **报表**: 自定义报表生成
- **仪表板**: 可视化仪表板
- **图表**: 数据可视化
- **导出功能**: 数据导出

### 高级功能
- **工作流自动化**: 业务流程自动化
- **BPM (业务流程管理)**: 流程设计和执行
- **公式**: 自定义计算字段
- **API**: RESTful API 接口
- **Webhooks**: 事件触发器

## 系统组件

### 架构特点
- **前端**: 单页应用 (SPA)
- **后端**: REST API (PHP)
- **数据库**: MySQL/MariaDB/PostgreSQL
- **代码质量**: PHPStan Level 8

### 技术特性
- **开源透明**: 源代码完全开放
- **高度可定制**: 可创建自定义实体、字段、关系、按钮
- **简洁 UI**: 简约、快速的用户界面
- **REST API**: 易于与其他应用集成
- **扩展性强**: 支持插件和扩展开发

## 系统要求

### 服务器要求
- **PHP**: 8.3 - 8.5
- **数据库**: 
  - MySQL 8.0 或更高版本
  - MariaDB 10.3 或更高版本
  - PostgreSQL 15 或更高版本
- **Web 服务器**: Apache, Nginx, IIS

### PHP 扩展
- PDO
- JSON
- GD
- OpenSSL
- Zip
- IMAP (可选，用于邮件集成)
- mbstring
- iconv
- cURL
- XML

### 推荐配置
- 内存: 512MB+ RAM
- 存储: 500MB+ 可用空间
- 处理器: 1+ CPU 核心

## 部署步骤

### 方法一：手动安装

#### 步骤 1: 下载 EspoCRM
```bash
# 从官网下载最新版本
wget https://www.espocrm.com/downloads/EspoCRM-x.y.z.zip

# 或从 GitHub 下载
wget https://github.com/espocrm/espocrm/releases/download/x.y.z/EspoCRM-x.y.z.zip

# 解压
unzip EspoCRM-x.y.z.zip -d /var/www/espocrm
```

#### 步骤 2: 配置 Web 服务器

**Apache 配置**:
```apache
<VirtualHost *:80>
    ServerName espocrm.local
    DocumentRoot /var/www/espocrm
    
    <Directory /var/www/espocrm>
        AllowOverride All
        Require all granted
        Options FollowSymLinks
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/espocrm-error.log
    CustomLog ${APACHE_LOG_DIR}/espocrm-access.log combined
</VirtualHost>
```

启用必要的 Apache 模块：
```bash
sudo a2enmod rewrite
sudo a2enmod headers
sudo systemctl restart apache2
```

**Nginx 配置**:
```nginx
server {
    listen 80;
    server_name espocrm.local;
    root /var/www/espocrm;
    index index.php;

    client_max_body_size 50M;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }

    location ^~ /data/ {
        deny all;
    }

    location ^~ /application/ {
        deny all;
    }

    location ^~ /custom/ {
        deny all;
    }
}
```

#### 步骤 3: 设置文件权限
```bash
# 设置所有者
sudo chown -R www-data:www-data /var/www/espocrm

# 设置权限
sudo find /var/www/espocrm -type d -exec chmod 755 {} \;
sudo find /var/www/espocrm -type f -exec chmod 644 {} \;

# 设置可写目录
sudo chmod -R 775 /var/www/espocrm/data
sudo chmod -R 775 /var/www/espocrm/custom
sudo chmod 775 /var/www/espocrm/client/custom
```

#### 步骤 4: 创建数据库
```bash
# 登录 MySQL
sudo mysql -u root -p

# 创建数据库和用户
CREATE DATABASE espocrm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'espocrm'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON espocrm.* TO 'espocrm'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 步骤 5: 运行安装向导
1. 访问 `http://espocrm.local`
2. 按照安装向导步骤操作
3. 输入数据库连接信息
4. 创建管理员账户
5. 完成安装

### 方法二：使用安装脚本

```bash
# 下载安装脚本
wget https://github.com/espocrm/documentation/raw/master/administration/installation-by-script.md

# 运行脚本
sudo bash install-espocrm.sh
```

### 方法三：Docker 部署

#### 使用 Docker Compose

创建 `docker-compose.yml`:
```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8
    container_name: espocrm-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: espocrm
      MYSQL_USER: espocrm
      MYSQL_PASSWORD: espocrm_password
    volumes:
      - mysql-data:/var/lib/mysql
    restart: always

  espocrm:
    image: espocrm/espocrm:latest
    container_name: espocrm
    environment:
      ESPOCRM_DATABASE_HOST: mysql
      ESPOCRM_DATABASE_NAME: espocrm
      ESPOCRM_DATABASE_USER: espocrm
      ESPOCRM_DATABASE_PASSWORD: espocrm_password
      ESPOCRM_ADMIN_USERNAME: admin
      ESPOCRM_ADMIN_PASSWORD: admin_password
      ESPOCRM_SITE_URL: "http://localhost:8080"
    volumes:
      - espocrm-data:/var/www/html
    ports:
      - "8080:80"
    restart: always
    depends_on:
      - mysql

  espocrm-daemon:
    image: espocrm/espocrm:latest
    container_name: espocrm-daemon
    volumes:
      - espocrm-data:/var/www/html
    restart: always
    entrypoint: docker-daemon.sh
    depends_on:
      - espocrm

  espocrm-websocket:
    image: espocrm/espocrm:latest
    container_name: espocrm-websocket
    environment:
      ESPOCRM_CONFIG_USE_WEB_SOCKET: "true"
      ESPOCRM_CONFIG_WEB_SOCKET_URL: "ws://localhost:8081"
    volumes:
      - espocrm-data:/var/www/html
    ports:
      - "8081:8080"
    restart: always
    entrypoint: docker-websocket.sh
    depends_on:
      - espocrm

volumes:
  mysql-data:
  espocrm-data:
```

启动服务：
```bash
docker-compose up -d
```

访问 `http://localhost:8080`

### 方法四：使用 Traefik

参考官方文档：https://docs.espocrm.com/administration/docker/traefik/

## 系统配置

### Cron 任务配置
```bash
# 编辑 crontab
sudo crontab -e -u www-data

# 添加以下行
* * * * * cd /var/www/espocrm && /usr/bin/php cron.php > /dev/null 2>&1
```

### WebSocket 配置（可选）
```bash
# 启动 WebSocket 服务器
cd /var/www/espocrm
php command.php websocket
```

### 邮件配置
在管理面板中配置：
- SMTP 设置
- IMAP 设置（用于邮件接收）
- 邮件账户

## 系统维护

### 备份
```bash
# 备份文件
sudo tar -czf espocrm-files-$(date +%Y%m%d).tar.gz /var/www/espocrm

# 备份数据库
sudo mysqldump -u root -p espocrm > espocrm-db-$(date +%Y%m%d).sql
```

### 更新
```bash
# 下载新版本
wget https://www.espocrm.com/downloads/EspoCRM-x.y.z.zip

# 备份当前版本
sudo cp -r /var/www/espocrm /var/www/espocrm.backup

# 解压新版本
unzip EspoCRM-x.y.z.zip -d /tmp/espocrm-new

# 复制文件（保留 data 和 custom 目录）
sudo cp -r /tmp/espocrm-new/* /var/www/espocrm/

# 运行升级
cd /var/www/espocrm
sudo -u www-data php upgrade.php

# 清除缓存
sudo -u www-data php clear_cache.php
```

### 性能优化
1. 启用 PHP OPcache
2. 配置 MySQL 查询缓存
3. 使用 Redis 缓存
4. 启用 Gzip 压缩
5. 配置 CDN

## 常见问题

### 1. 安装后无法访问
- 检查 Web 服务器配置
- 确认文件权限正确
- 查看错误日志

### 2. 邮件发送失败
- 检查 SMTP 配置
- 确认防火墙设置
- 测试邮件服务器连接

### 3. Cron 任务不执行
- 检查 crontab 配置
- 确认 PHP CLI 路径正确
- 查看 cron 日志

### 4. 性能问题
- 启用缓存
- 优化数据库索引
- 增加服务器资源

## 技术支持

- **官方文档**: https://docs.espocrm.com
- **在线演示**: https://www.espocrm.com/demo/
- **社区论坛**: https://forum.espocrm.com
- **GitHub**: https://github.com/espocrm/espocrm
- **Bug 报告**: https://github.com/espocrm/espocrm/issues

## 开发资源

- **开发者文档**: https://docs.espocrm.com/development/
- **API 文档**: https://docs.espocrm.com/development/api/
- **扩展开发**: https://docs.espocrm.com/development/extension-packages/

## 安全建议

1. 使用强密码
2. 定期更新系统
3. 启用 HTTPS
4. 配置防火墙
5. 定期备份数据
6. 限制管理员访问
7. 监控系统日志
8. 使用双因素认证

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
