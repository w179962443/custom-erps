# Monica - 个人关系管理系统

## 系统简介

Monica 是一个开源的个人关系管理系统（PRM），让您记录生活、组织和记录与家人和朋友的互动。我们称之为 PRM（个人关系管理）。想象一下企业界销售团队常用的 CRM 工具，但用于您的朋友和家人。

**官方网站**: https://www.monicahq.com  
**开源协议**: AGPL-3.0  
**技术栈**: Laravel + Vue.js + MySQL/PostgreSQL

## 核心功能

### 联系人管理
- **添加和管理联系人**: 完整的联系人信息
- **定义关系**: 联系人之间的关系定义
- **联系人标签**: 组织联系人的标签系统
- **收藏联系人**: 标记重要联系人
- **自定义性别**: 定义自定义性别选项

### 提醒功能
- **提醒设置**: 为重要事件设置提醒
- **生日自动提醒**: 自动生日提醒
- **自定义提醒**: 自定义提醒事件

### 互动记录
- **笔记**: 为联系人添加笔记
- **活动管理**: 记录与联系人的活动
- **相遇记录**: 记录如何认识某人
- **通话记录**: 记录通话内容
- **对话记录**: 记录重要对话

### 任务管理
- **任务**: 创建和管理任务
- **任务分配**: 将任务关联到联系人
- **任务提醒**: 任务到期提醒

### 联系方式
- **地址管理**: 管理多个地址
- **联系方式**: 电话、邮箱等多种联系方式
- **自定义字段**: 自定义联系人字段类型

### 宠物管理
- **宠物信息**: 管理联系人的宠物信息
- **宠物生日**: 宠物生日提醒

### 日记功能
- **顶级日记**: 记录生活中发生的事情
- **每日记录**: 记录每天的感受
- **情绪跟踪**: 记录每天的心情

### 文档管理
- **文档上传**: 上传文档和照片
- **照片管理**: 照片存储和管理
- **文件组织**: 文件分类和组织

### 多用户功能
- **多保险库**: 支持多个保险库（数据隔离）
- **多用户**: 支持多个用户
- **权限管理**: 用户权限控制

### 其他功能
- **自定义活动类型**: 定义自定义活动类型
- **联系人页面定制**: 定义联系人页面显示的部分
- **多币种**: 支持多种货币
- **多语言**: 翻译成 27 种语言

## 系统特点

### Monica 不是什么
- **不是社交网络**: 永远不会是社交网络，不是为了社交而设计
- **不是智能助手**: 不会猜测您想做什么，只会发送您要求提醒的事情
- **没有内置 AI**: 没有像 ChatGPT 这样的 AI 集成
- **不会扫描数据**: 您的数据，您的服务器，您完全控制

### 适用人群
- 想要记录生活的人
- 难以记住朋友和家人生活细节的人
- Asperger 综合症患者
- 阿尔茨海默病患者
- 内向者

## 系统组件

### 核心技术
- **Laravel**: PHP 框架
- **Vue.js**: 前端框架
- **MySQL/PostgreSQL**: 数据库
- **Redis**: 缓存（可选）

### 前端技术
- **Vue.js 2/3**: 前端框架
- **Tailwind CSS**: UI 样式
- **Axios**: HTTP 客户端

### 后端技术
- **PHP 8.1+**: 后端语言
- **Laravel 10+**: Web 框架
- **Queue**: 队列系统
- **Scheduler**: 任务调度

## 系统要求

### 服务器要求
- **PHP**: 8.1 或更高版本
- **数据库**: 
  - MySQL 5.7+
  - MariaDB 10.3+
  - PostgreSQL 10+
  - SQLite 3.8.3+
- **Web 服务器**: Apache, Nginx, 或 IIS
- **内存**: 最小 512MB RAM (推荐 1GB+)

### PHP 扩展
- BCMath
- Ctype
- Fileinfo
- JSON
- Mbstring
- OpenSSL
- PDO
- Tokenizer
- XML
- GD
- cURL
- Zip

## 部署步骤

### 方法一：Docker 部署（推荐）

#### 步骤 1: 使用 Docker Compose
创建 `docker-compose.yml`:
```yaml
version: '3.8'

services:
  app:
    image: monica:latest
    depends_on:
      - db
    ports:
      - "80:80"
    environment:
      - APP_KEY=base64:your-app-key-here
      - DB_HOST=db
      - DB_DATABASE=monica
      - DB_USERNAME=monica
      - DB_PASSWORD=secret
    volumes:
      - monica-data:/var/www/html/storage

  db:
    image: mysql:8
    environment:
      - MYSQL_ROOT_PASSWORD=root
      - MYSQL_DATABASE=monica
      - MYSQL_USER=monica
      - MYSQL_PASSWORD=secret
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  monica-data:
  mysql-data:
```

#### 步骤 2: 启动服务
```bash
docker-compose up -d
```

访问 `http://localhost`

### 方法二：手动安装

#### 步骤 1: 安装依赖
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y php8.1 php8.1-cli php8.1-common php8.1-mysql \
    php8.1-zip php8.1-gd php8.1-mbstring php8.1-curl php8.1-xml \
    php8.1-bcmath composer git
```

#### 步骤 2: 克隆代码
```bash
cd /var/www
sudo git clone https://github.com/monicahq/monica.git
cd monica
```

#### 步骤 3: 安装 Composer 依赖
```bash
composer install --no-interaction --no-dev
```

#### 步骤 4: 配置环境
```bash
# 复制环境文件
cp .env.example .env

# 生成应用密钥
php artisan key:generate
```

编辑 `.env` 文件：
```env
APP_ENV=production
APP_DEBUG=false
APP_URL=http://your-domain.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=monica
DB_USERNAME=monica
DB_PASSWORD=your_password
```

#### 步骤 5: 创建数据库
```bash
sudo mysql -u root -p

CREATE DATABASE monica CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'monica'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON monica.* TO 'monica'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 步骤 6: 运行迁移
```bash
php artisan monica:setup --force
```

#### 步骤 7: 设置权限
```bash
sudo chown -R www-data:www-data /var/www/monica
sudo chmod -R 755 /var/www/monica
sudo chmod -R 775 /var/www/monica/storage
```

#### 步骤 8: 配置 Web 服务器

**Nginx 配置**:
```nginx
server {
    listen 80;
    server_name monica.local;
    root /var/www/monica/public;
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

#### 步骤 9: 配置 Cron
```bash
sudo crontab -e -u www-data

# 添加以下行
* * * * * php /var/www/monica/artisan schedule:run >> /dev/null 2>&1
```

#### 步骤 10: 配置队列（可选）
```bash
# 使用 Supervisor
sudo nano /etc/supervisor/conf.d/monica-worker.conf
```

```ini
[program:monica-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/monica/artisan queue:work --sleep=3 --tries=3
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/monica/storage/logs/worker.log
```

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start monica-worker:*
```

### 方法三：托管服务

访问 https://www.monicahq.com/pricing 获取托管服务

## 系统维护

### 备份
```bash
# 备份数据库
php artisan monica:backup

# 备份文件
tar -czf monica-files-$(date +%Y%m%d).tar.gz /var/www/monica
```

### 更新
```bash
# 进入目录
cd /var/www/monica

# 备份
php artisan monica:backup

# 拉取最新代码
git pull origin main

# 更新依赖
composer install --no-interaction --no-dev

# 运行迁移
php artisan migrate --force

# 清除缓存
php artisan cache:clear
php artisan config:clear
php artisan view:clear
```

### 性能优化
```bash
# 缓存配置
php artisan config:cache

# 缓存路由
php artisan route:cache

# 缓存视图
php artisan view:cache

# 优化自动加载
composer dump-autoload --optimize
```

## 常见问题

### 1. 安装后无法访问
- 检查 Web 服务器配置
- 确认文件权限
- 查看错误日志

### 2. 数据库连接失败
- 验证数据库凭据
- 检查数据库服务状态
- 确认防火墙设置

### 3. 邮件发送失败
- 检查 SMTP 配置
- 确认邮件服务器连接
- 查看日志文件

### 4. 队列任务不执行
- 检查 Supervisor 配置
- 确认队列进程运行
- 查看队列日志

## 技术支持

- **官方文档**: https://docs.monicahq.com
- **GitHub**: https://github.com/monicahq/monica
- **社区**: https://github.com/monicahq/monica/discussions
- **Bug 报告**: https://github.com/monicahq/monica/issues

## 贡献支持

- **Patreon**: https://www.patreon.com/monicahq
- **付费账户**: https://monicahq.com/pricing
- **GitHub Sponsors**: https://github.com/sponsors/monicahq

## 安全建议

1. 使用强密码
2. 启用 HTTPS
3. 定期更新系统
4. 定期备份数据
5. 限制管理员访问
6. 监控系统日志
7. 使用防火墙
8. 定期审查用户权限

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
