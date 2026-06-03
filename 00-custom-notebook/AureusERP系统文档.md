# AureusERP - 开源企业资源规划系统

## 系统简介

AureusERP 是一个全面的开源企业资源规划（ERP）解决方案，专为中小企业（SME）和大型组织设计。基于 Laravel 11 和 FilamentPHP 5 构建，提供可扩展且对开发者友好的平台，用于管理企业运营的各个方面。

**官方网站**: https://aureuserp.com  
**开源协议**: MIT License  
**技术栈**: Laravel 11 + FilamentPHP 5 + Livewire 4 + TailwindCSS 4

## 核心功能

### 财务管理模块
- **会计核算**: 完整的财务会计和报表系统
- **账户管理**: 核心会计操作和科目管理
- **发票管理**: 发票生成、发送和跟踪
- **支付处理**: 支付处理和跟踪系统

### 运营管理模块
- **库存管理**: 仓库和库存管理系统
- **产品管理**: 产品目录和信息管理
- **采购管理**: 采购订单和供应商管理
- **销售管理**: 销售渠道和商机管理

### 人力资源模块
- **员工管理**: 员工信息和档案管理
- **招聘管理**: 应聘者跟踪和招聘流程
- **请假管理**: 休假申请和审批系统
- **考勤管理**: 员工工时记录和统计

### 客户关系管理
- **联系人管理**: 客户和供应商联系人管理
- **合作伙伴管理**: 合作伙伴关系维护

### 项目与内容管理
- **博客系统**: 内容管理和博客发布
- **项目管理**: 项目规划和任务管理
- **网站模块**: 面向客户的网站功能

### 系统核心功能
- **分析报表**: 商业智能和报表工具
- **内部通讯**: Chatter 协作平台
- **自定义字段**: 可定制的数据结构
- **安全管理**: 基于角色的访问控制
- **支持系统**: 帮助台和文档管理
- **表格视图**: 可定制的数据展示框架

## 系统组件

### 核心框架
- **Laravel 11**: PHP 应用框架
- **FilamentPHP 5**: 现代化管理面板框架
- **Livewire 4**: 动态界面组件
- **TailwindCSS 4**: 响应式 UI 框架

### 功能组件
- **Filament Shield**: 角色权限管理
- **Filament Language Switch**: 多语言切换
- **Filament Settings Plugin**: 系统设置管理
- **Filament Icon Picker**: 图标选择器
- **Filament Daterange Filter**: 日期范围过滤

### 数据处理
- **Maatwebsite Excel**: Excel 导入导出
- **Laravel Trend**: 数据趋势分析
- **Eloquent Sortable**: 数据排序
- **Query Builder**: 高级查询构建器

### 文档与条码
- **DomPDF**: PDF 文档生成
- **Milon Barcode**: 条码生成系统

### 开发工具
- **Laravel Debugbar**: 调试工具
- **Laravel Pint**: 代码格式化
- **Scribe**: API 文档生成
- **PHPUnit/Pest**: 测试框架

## 插件系统架构

### 核心插件（默认安装）
| 插件名称 | 功能描述 |
|---------|---------|
| Analytics | 商业智能和报表工具 |
| Chatter | 内部通讯和协作平台 |
| Fields | 自定义字段管理 |
| Security | 角色权限和认证 |
| Support | 帮助台和文档 |
| Table View | 数据展示框架 |

### 可选插件
**财务类**: Accounting, Accounts, Invoices, Payments  
**运营类**: Inventories, Products, Purchases, Sales  
**人力资源**: Employees, Recruitments, Timeoffs, Timesheet  
**客户管理**: Contacts, Partners  
**项目内容**: Blogs, Projects, Website

## 系统要求

### 服务器要求
- **PHP**: 8.3 或更高版本
- **数据库**: MySQL 8.0+ 或 SQLite 3.8.3+
- **Web 服务器**: Apache 2.4+ 或 Nginx 1.18+

### 开发工具
- **Composer**: 2.0+ 最新版本
- **Node.js**: 18.x 或更高版本
- **NPM/Yarn**: 最新稳定版本

### PHP 扩展
- PDO
- mbstring
- OpenSSL
- Tokenizer
- XML
- Ctype
- JSON
- BCMath
- Fileinfo
- GD

## 部署步骤

### 快速安装（4步完成）

#### 步骤 1: 克隆仓库
```bash
git clone https://github.com/aureuserp/aureuserp.git
cd aureuserp
```

#### 步骤 2: 安装依赖
```bash
composer install
```

#### 步骤 3: 运行安装程序
```bash
php artisan erp:install
```

**安装程序自动完成**:
- ✅ 执行数据库迁移
- ✅ 填充初始数据
- ✅ 生成角色和权限（通过 Filament Shield）
- ✅ 创建管理员账户
- ✅ 配置环境设置

#### 步骤 4: 启动开发服务器
```bash
php artisan serve
```

访问 `http://localhost:8000` 并使用管理员凭据登录！

### 插件安装与管理

#### 安装插件
```bash
# 安装指定插件
php artisan <plugin-name>:install

# 示例：安装库存管理插件
php artisan inventories:install
```

**依赖处理**:
系统会自动检测依赖关系，如果发现依赖，会提示：
```
This package products is already installed. What would you like to do? [Skip]:
  [0] Reseed      - 重新安装插件数据
  [1] Skip        - 跳过已安装的依赖
  [2] Show Seeders - 显示可用的数据填充器
```

#### 卸载插件
```bash
# 卸载指定插件
php artisan <plugin-name>:uninstall

# 示例：卸载库存管理插件
php artisan inventories:uninstall
```

⚠️ **警告**: 卸载插件将删除其数据库表和数据，请先备份！

### 生产环境部署

#### 步骤 1-3: 同快速安装

#### 步骤 4: 环境配置
```bash
# 复制环境文件
cp .env.example .env

# 编辑 .env 文件配置数据库
nano .env
```

配置示例：
```env
APP_NAME=AureusERP
APP_ENV=production
APP_DEBUG=false
APP_URL=https://your-domain.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=aureuserp
DB_USERNAME=root
DB_PASSWORD=your_secure_password
```

#### 步骤 5: 生产优化
```bash
# 生成应用密钥
php artisan key:generate

# 优化配置
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 优化 Composer 自动加载
composer install --optimize-autoloader --no-dev
```

#### 步骤 6: 配置 Web 服务器

**Nginx 配置**:
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/aureuserp/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

**Apache 配置**:
```apache
<VirtualHost *:80>
    ServerName your-domain.com
    DocumentRoot /var/www/aureuserp/public

    <Directory /var/www/aureuserp/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/aureuserp-error.log
    CustomLog ${APACHE_LOG_DIR}/aureuserp-access.log combined
</VirtualHost>
```

#### 步骤 7: 设置文件权限
```bash
# 设置所有者
sudo chown -R www-data:www-data /var/www/aureuserp

# 设置目录权限
sudo find /var/www/aureuserp -type d -exec chmod 755 {} \;

# 设置文件权限
sudo find /var/www/aureuserp -type f -exec chmod 644 {} \;

# 设置存储目录权限
sudo chmod -R 775 /var/www/aureuserp/storage
sudo chmod -R 775 /var/www/aureuserp/bootstrap/cache
```

#### 步骤 8: 配置队列和计划任务

**Supervisor 配置** (`/etc/supervisor/conf.d/aureuserp.conf`):
```ini
[program:aureuserp-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/aureuserp/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/aureuserp/storage/logs/worker.log
stopwaitsecs=3600
```

```bash
# 重启 Supervisor
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start aureuserp-worker:*
```

**Cron 计划任务**:
```bash
# 编辑 crontab
sudo crontab -e

# 添加以下行
* * * * * cd /var/www/aureuserp && php artisan schedule:run >> /dev/null 2>&1
```

### 开发环境设置

#### 使用开发脚本
```bash
# 运行开发环境（并发启动所有服务）
composer dev
```

这将同时启动：
- 🔹 PHP 开发服务器 (server)
- 🔹 队列监听器 (queue)
- 🔹 日志查看器 (logs)
- 🔹 Vite 开发服务器 (vite)

#### 手动启动各服务
```bash
# 终端 1: 启动 PHP 服务器
php artisan serve

# 终端 2: 启动队列
php artisan queue:listen --tries=1

# 终端 3: 查看日志
php artisan pail --timeout=0

# 终端 4: 启动前端开发服务器
npm run dev
```

## 系统维护

### 更新系统
```bash
# 拉取最新代码
git pull origin main

# 更新依赖
composer install
npm install && npm run build

# 运行迁移
php artisan migrate

# 清除缓存
php artisan cache:clear
php artisan config:clear
php artisan view:clear
php artisan filament:upgrade
```

### 代码质量
```bash
# 格式化代码
vendor/bin/pint

# 运行测试
php artisan test
```

### 备份与恢复
```bash
# 备份数据库
php artisan backup:run

# 查看备份
php artisan backup:list

# 清理旧备份
php artisan backup:clean
```

## 定制开发

### 创建自定义插件
1. 在 `plugins/` 目录创建插件文件夹
2. 添加 `composer.json` 配置
3. 实现插件功能
4. 注册插件服务提供者

### 扩展 Filament 资源
```php
// 创建自定义资源
php artisan make:filament-resource CustomModel

// 创建自定义页面
php artisan make:filament-page CustomPage

// 创建自定义小部件
php artisan make:filament-widget CustomWidget
```

## 常见问题

### 1. 安装失败
- 检查 PHP 版本是否 >= 8.3
- 确认所有 PHP 扩展已安装
- 查看 `storage/logs/laravel.log`

### 2. 插件依赖冲突
- 按提示选择合适的依赖处理方式
- 查看插件文档了解依赖关系

### 3. 权限问题
- 确保 storage 和 bootstrap/cache 可写
- 检查文件所有者是否正确

## 技术支持

- **开发者文档**: https://devdocs.aureuserp.com
- **用户指南**: https://docs.aureuserp.com
- **GitHub Issues**: https://github.com/aureuserp/aureuserp/issues
- **社区论坛**: https://forums.aureuserp.com
- **邮件支持**: support@webkul.com

## 安全建议

1. 使用强密码策略
2. 定期更新系统和依赖
3. 启用 HTTPS
4. 配置防火墙规则
5. 定期备份数据
6. 监控系统日志
7. 限制管理员访问

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
