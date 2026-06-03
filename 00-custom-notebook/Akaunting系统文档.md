商店**: https://akaunting.com/apps

## 安全建议

1. 定期更新到最新版本
2. 使用强密码
3. 启用 HTTPS
4. 定期备份数据库
5. 限制管理员访问 IP
6. 启用防火墙保护
7. 监控系统日志

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
laravel.log

# 清理缓存
php artisan cache:clear

# 优化数据库
php artisan optimize
```

## 常见问题

### 1. 安装后无法访问
- 检查 Web 服务器配置
- 确认文件权限设置正确
- 查看 storage/logs 目录下的错误日志

### 2. 数据库连接失败
- 验证 .env 文件中的数据库配置
- 确认数据库服务正在运行
- 检查数据库用户权限

### 3. 前端资源加载失败
- 运行 `npm run dev` 或 `npm run production`
- 检查 public 目录权限
- 清除浏览器缓存

## 技术支持

- **官方文档**: https://akaunting.com/hc/docs
- **社区论坛**: https://akaunting.com/forum
- **开发者门户**: https://developer.akaunting.com
- **GitHub Issues**: https://github.com/akaunting/akaunting/issues
- **应用mysql \
  -e DB_DATABASE=akaunting \
  -e DB_USERNAME=root \
  -e DB_PASSWORD=password \
  -v akaunting-data:/var/www/html \
  akaunting/akaunting:latest
```

### 可选：生成示例数据
```bash
# 用于测试和演示
php artisan sample-data:seed
```

## 升级维护

### 升级到新版本
```bash
# 备份数据库和文件
# 拉取最新代码
git pull origin master

# 更新依赖
composer install
npm install && npm run production

# 运行迁移
php artisan migrate

# 清除缓存
php artisan cache:clear
php artisan config:clear
php artisan view:clear
```

### 日常维护
```bash
# 查看日志
tail -f storage/logs/www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/path/to/akaunting/storage/logs/worker.log

# 重启 Supervisor
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start akaunting-worker:*
```

```bash
# 配置 Cron 计划任务
# 编辑 crontab
crontab -e

# 添加以下行
* * * * * cd /path/to/akaunting && php artisan schedule:run >> /dev/null 2>&1
```

### 方法三：使用 Docker 部署

```bash
# 拉取官方 Docker 镜像
docker pull akaunting/akaunting:latest

# 运行容器
docker run -d \
  --name akaunting \
  -p 8080:80 \
  -e DB_HOST=同标准安装

#### 步骤 6: 优化生产环境
```bash
# 编译生产环境前端资源
npm run production

# 优化 Composer 自动加载
composer install --optimize-autoloader --no-dev

# 缓存配置
php artisan config:cache

# 缓存路由
php artisan route:cache

# 缓存视图
php artisan view:cache
```

#### 步骤 7: 配置队列和计划任务
```bash
# 配置 Supervisor 管理队列（推荐）
# 创建 /etc/supervisor/conf.d/akaunting-worker.conf

[program:akaunting-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /path/to/akaunting/artisan queue:work --sleep=3 --tries=3
autostart=true
autorestart=true
user=    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

#### 步骤 8: 设置文件权限
```bash
# Linux/Mac
chmod -R 755 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache

# 或使用当前用户
sudo chown -R $USER:www-data storage bootstrap/cache
```

#### 步骤 9: 访问系统
打开浏览器访问: `http://akaunting.local` 或您配置的域名

### 方法二：生产环境部署

#### 步骤 1-5: 

#### 步骤 7: 配置 Web 服务器
**Apache 配置示例**:
```apache
<VirtualHost *:80>
    ServerName akaunting.local
    DocumentRoot /path/to/akaunting/public
    
    <Directory /path/to/akaunting/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

**Nginx 配置示例**:
```nginx
server {
    listen 80;
    server_name akaunting.local;
    root /path/to/akaunting/public;
    
    index index.php;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    

# 安装前端依赖
npm install

# 编译前端资源
npm run dev
```

#### 步骤 4: 配置环境
```bash
# 复制环境配置文件
cp .env.example .env

# 生成应用密钥
php artisan key:generate
```

#### 步骤 5: 配置数据库
编辑 `.env` 文件，设置数据库连接信息：
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=akaunting
DB_USERNAME=root
DB_PASSWORD=your_password
```

#### 步骤 6: 运行安装命令
```bash
php artisan install \
  --db-name="akaunting" \
  --db-username="root" \
  --db-password="your_password" \
  --admin-email="admin@company.com" \
  --admin-password="123456"
```eSQL, 或 SQLite

### PHP 扩展要求
- bcmath
- ctype
- curl
- dom
- fileinfo
- gd
- intl
- json
- mbstring
- openssl
- tokenizer
- xml
- zip

### 开发工具
- **Composer**: PHP 依赖管理
- **Node.js & NPM**: 前端资源编译

## 部署步骤

### 方法一：标准安装（推荐）

#### 步骤 1: 安装依赖工具
```bash
# 安装 Composer
# 访问 https://getcomposer.org/download 下载安装

# 安装 Node.js 和 NPM
# 访问 https://nodejs.org 下载安装
```

#### 步骤 2: 克隆代码仓库
```bash
git clone https://github.com/akaunting/akaunting.git
cd akaunting
```

#### 步骤 3: 安装依赖
```bash
# 安装 PHP 依赖
composer install
ge**: 多语言支持
- **Bugsnag**: 错误追踪
- **Sentry**: 性能监控

### 前端组件
- **VueJS**: 前端交互框架
- **Livewire 3**: 动态组件
- **Tailwind CSS**: UI 样式框架
- **ApexCharts**: 图表可视化
- **Laravel Debugbar**: 开发调试工具

### 数据库与存储
- **支持数据库**: MySQL, MariaDB, PostgreSQL, SQLite
- **文件存储**: 本地存储 + AWS S3 云存储
- **缓存系统**: Redis/Memcached 支持

### 文档处理
- **DomPDF**: PDF 生成
- **Maatwebsite Excel**: Excel 导入导出
- **Intervention Image**: 图片处理

## 系统要求

### 服务器要求
- **PHP**: 8.1 或更高版本
- **Web 服务器**: Apache, Nginx, 或 IIS
- **数据库**: MariaDB, MySQL, Postgr定价策略

### 多币种与税务
- **多币种支持**: 支持全球多种货币
- **税率管理**: 灵活的税率配置
- **自动计税**: 发票和账单自动计算税额

### 报表与分析
- **财务报表**: 多种标准财务报表
- **图表分析**: 可视化数据展示（ApexCharts）
- **自定义报表**: 根据需求生成定制报表

### 扩展功能
- **应用商店**: 丰富的第三方应用和模块
- **支付网关**: 支持 PayPal、Stripe 等在线支付
- **API 接口**: 完整的 RESTful API
- **多语言**: 支持 50+ 种语言

## 系统组件

### 后端组件
- **Laravel Framework 10**: PHP 框架核心
- **Laravel Module**: 模块化架构支持
- **Laravel Money**: 货币处理
- **Laravel Firewall**: 安全防护
- **Laravel LanguaLaravel、VueJS、Tailwind 和 RESTful API 等。得益于其模块化架构，Akaunting 提供了强大的应用商店，为用户和开发者提供丰富的扩展功能。

**官方网站**: https://akaunting.com  
**开源协议**: BSL (Business Source License)  
**技术栈**: Laravel 10 + VueJS + Tailwind CSS + RESTful API

## 核心功能

### 财务管理
- **发票管理**: 创建、发送和跟踪客户发票
- **账单管理**: 管理供应商账单和付款
- **收入与支出**: 完整的收支记录和分类
- **银行账户**: 多账户管理和对账功能
- **报表生成**: 利润表、资产负债表、现金流量表等

### 客户与供应商
- **客户管理**: 完整的客户信息和交易历史
- **供应商管理**: 供应商信息和采购记录
- **联系人管理**: 统一的联系人数据库

### 产品与服务
- **产品目录**: 管理产品和服务信息
- **库存跟踪**: 基础库存管理功能
- **定价管理**: 灵活的# Akaunting - 在线会计软件系统

## 系统简介

Akaunting 是一款专为小型企业和自由职业者设计的在线会计软件。它采用现代技术栈构建，包括 