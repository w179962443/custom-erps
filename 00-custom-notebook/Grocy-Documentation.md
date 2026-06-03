# Grocy - 超越冰箱的 ERP

## 系统简介

Grocy 是一个基于 Web 的自托管杂货和家庭管理解决方案。它是一个为您的家庭设计的 ERP 系统，帮助您管理食品库存、购物清单、食谱、家务等。

**官方网站**: https://grocy.info  
**开源协议**: MIT  
**技术栈**: PHP + SQLite + JavaScript

## 核心功能

### 库存管理
- **食品库存**: 跟踪食品库存和保质期
- **产品管理**: 管理产品信息和条码
- **库存跟踪**: 实时库存监控
- **最小库存**: 设置最小库存量
- **库存历史**: 查看库存变化历史
- **批次跟踪**: 批次和保质期管理

### 购物清单
- **购物清单**: 创建和管理购物清单
- **自动添加**: 根据最小库存自动添加
- **分类**: 按商店或类别分类
- **共享**: 与家人共享购物清单

### 食谱管理
- **食谱**: 创建和管理食谱
- **配料**: 食谱配料和用量
- **营养信息**: 营养成分计算
- **烹饪时间**: 准备和烹饪时间
- **食谱图片**: 上传食谱图片

### 膳食计划
- **膳食计划**: 每周膳食计划
- **食谱关联**: 关联食谱到膳食计划
- **购物清单生成**: 根据膳食计划生成购物清单

### 家务管理
- **家务任务**: 创建家务任务
- **任务调度**: 定期任务调度
- **任务跟踪**: 跟踪任务完成情况
- **任务提醒**: 任务到期提醒

### 电池管理
- **电池跟踪**: 跟踪可充电电池
- **充电周期**: 记录充电周期
- **电池寿命**: 电池寿命统计

### 设备管理
- **设备信息**: 管理家用设备
- **维护记录**: 设备维护历史
- **说明书**: 存储设备说明书

### 任务管理
- **任务列表**: 创建待办任务
- **任务分类**: 任务分类和标签
- **任务提醒**: 任务提醒功能

## 系统特点

### 条码支持
- **条码扫描**: 使用条码扫描器或摄像头
- **条码查找**: 通过条码查找产品
- **外部查找**: Open Food Facts 集成
- **自定义条码**: 为产品添加自定义条码

### 日期输入快捷方式
- `MMDD`: 扩展为当年或明年的日期
- `YYYYMMDD`: 扩展为 ISO-8601 格式
- `YYYYMMe` 或 `YYYYMM+`: 扩展为月末
- `[+/-]n[d/m/y]`: 相对日期（天/月/年）
- `x`: 扩展为 `2999-12-31`（永不过期）
- 方向键: 增加/减少日期

### 键盘快捷键
- 按钮中的粗体字母是快捷键
- 例如: "**P** Add as new product" 可以用 `P` 键触发

### PWA 支持
- 可安装的 Web 应用
- 类似原生应用的体验
- 响应式设计
- 离线功能（有限）

### 多语言支持
- 支持 70+ 种语言
- 通过 Transifex 翻译
- 自动语言检测

## 系统组件

### 核心技术
- **PHP**: 8.5
- **SQLite**: 3.40+
- **JavaScript**: 原生 JS
- **Bootstrap**: UI 框架

### PHP 扩展要求
- fileinfo
- pdo_sqlite
- gd
- ctype
- intl
- zlib
- mbstring

### 浏览器支持
- Firefox (最新版)
- Chrome (最新版)
- Edge (最新版)

## 部署步骤

### 方法一：Grocy Desktop（最简单）

#### Windows 用户
1. 下载 [Grocy Desktop](https://github.com/grocy/grocy-desktop/releases/latest)
2. 或从 [Microsoft Store](https://apps.microsoft.com/detail/9NWB1TRNNKSF) 安装
3. 运行安装程序
4. 启动 Grocy Desktop

### 方法二：Docker 部署（推荐）

#### 使用 LinuxServer.io 镜像
```bash
docker run -d \
  --name=grocy \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Asia/Shanghai \
  -p 9283:80 \
  -v /path/to/data:/config \
  --restart unless-stopped \
  lscr.io/linuxserver/grocy:latest
```

访问 `http://localhost:9283`

默认登录:
- 用户名: admin
- 密码: admin

#### 使用 Docker Compose
```yaml
version: '3'

services:
  grocy:
    image: lscr.io/linuxserver/grocy:latest
    container_name: grocy
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
    volumes:
      - ./data:/config
    ports:
      - 9283:80
    restart: unless-stopped
```

启动：
```bash
docker-compose up -d
```

### 方法三：手动安装

#### 步骤 1: 下载 Grocy
```bash
# 下载最新版本
wget https://releases.grocy.info/latest

# 解压
unzip grocy_x.y.z.zip -d /var/www/grocy
```

#### 步骤 2: 配置
```bash
# 复制配置文件
cd /var/www/grocy
cp config-dist.php data/config.php

# 编辑配置
nano data/config.php
```

配置示例：
```php
<?php
// 设置语言
Setting('CULTURE', 'zh_CN');

// 设置货币
Setting('CURRENCY', 'CNY');

// 其他设置...
?>
```

#### 步骤 3: 设置权限
```bash
# 确保 data 目录可写
chmod -R 775 /var/www/grocy/data
chown -R www-data:www-data /var/www/grocy/data
```

#### 步骤 4: 配置 Web 服务器

**Nginx 配置**:
```nginx
server {
    listen 80;
    server_name grocy.local;
    root /var/www/grocy/public;
    index index.php;

    location / {
        try_files $uri /index.php$is_args$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.5-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

**Apache 配置**:
```apache
<VirtualHost *:80>
    ServerName grocy.local
    DocumentRoot /var/www/grocy/public

    <Directory /var/www/grocy/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

#### 步骤 5: 访问系统
访问 `http://grocy.local`

默认登录:
- 用户名: admin
- 密码: admin

### 禁用 URL 重写（可选）
如果无法配置 URL 重写，可以在 `data/config.php` 中禁用：
```php
Setting('DISABLE_URL_REWRITING', true);
```

## 系统配置

### 基本配置
编辑 `data/config.php`:
```php
<?php
// 语言设置
Setting('CULTURE', 'zh_CN');

// 货币
Setting('CURRENCY', 'CNY');

// 功能开关
Setting('FEATURE_FLAG_STOCK', true);
Setting('FEATURE_FLAG_SHOPPINGLIST', true);
Setting('FEATURE_FLAG_RECIPES', true);
Setting('FEATURE_FLAG_CHORES', true);
Setting('FEATURE_FLAG_TASKS', true);
Setting('FEATURE_FLAG_BATTERIES', true);
Setting('FEATURE_FLAG_EQUIPMENT', true);
Setting('FEATURE_FLAG_CALENDAR', true);

// 默认页面
Setting('DEFAULT_PAGE', '/stockoverview');
?>
```

### 条码扫描配置
- 配置条码扫描器前缀和后缀
- 推荐使用 USB 激光扫描器
- 或使用摄像头扫描（需要 HTTPS）

### 外部条码查找
- 默认使用 Open Food Facts
- 可以创建自定义插件
- 参考 `plugins/DemoBarcodeLookupPlugin.php`

## 系统维护

### 备份
```bash
# 备份 data 目录
tar -czf grocy-backup-$(date +%Y%m%d).tar.gz /var/www/grocy/data
```

### 更新
```bash
# 使用更新脚本（Linux）
cd /var/www/grocy
chmod +x update.sh
./update.sh
```

或手动更新：
```bash
# 备份
tar -czf grocy-backup-$(date +%Y%m%d).tar.gz /var/www/grocy

# 下载新版本
wget https://releases.grocy.info/latest -O grocy-latest.zip

# 解压（保留 data 目录）
unzip -o grocy-latest.zip -x "data/*"

# 检查新配置选项
diff config-dist.php data/config.php
```

### 数据库迁移
- 访问根路径 (`/`) 触发自动迁移
- 或点击左上角 logo

## 常见问题

### 1. 无法访问系统
- 检查 Web 服务器配置
- 确认 PHP 版本和扩展
- 查看错误日志

### 2. 条码扫描不工作
- 检查扫描器配置
- 确认 HTTPS（摄像头扫描）
- 测试扫描器输出

### 3. 数据库错误
- 检查 data 目录权限
- 确认 SQLite 扩展已安装
- 查看错误日志

### 4. 语言显示问题
- 检查 CULTURE 设置
- 确认 intl 扩展已安装
- 清除浏览器缓存

## 技术支持

- **官方网站**: https://grocy.info
- **GitHub**: https://github.com/grocy/grocy
- **Reddit**: https://www.reddit.com/r/grocy
- **演示站点**: https://demo.grocy.info
- **扩展插件**: https://grocy.info/addons

## 社区贡献

- **翻译**: https://explore.transifex.com/grocy/grocy/
- **插件开发**: 参考官方文档
- **Bug 报告**: GitHub Issues

## 安全建议

1. 修改默认管理员密码
2. 使用 HTTPS
3. 定期备份数据
4. 限制访问 IP（如果需要）
5. 定期更新系统
6. 监控系统日志

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
