# CRMEB - 高品质开源商城系统（PHP版）

## 系统简介

CRMEB 是一个功能强大的开源电商系统，基于 ThinkPHP 6 + ElementUI + UniApp 技术栈开发。系统采用前后端分离设计，支持公众号、小程序、H5、APP、PC 等多端统一管理，内置 20+ 核心营销模块，真正实现零成本部署与二次开发自由。

**官方网站**: https://www.crmeb.com  
**开源协议**: Apache-2.0  
**技术栈**: ThinkPHP 6 + ElementUI + UniApp

## 核心功能

### 多端支持
- **微信公众号**: 完整的公众号商城功能
- **微信小程序**: 原生小程序体验
- **H5 商城**: 移动端网页商城
- **APP 应用**: iOS 和 Android 原生应用
- **PC 端**: 电脑端商城界面
- **数据互通**: 所有端口数据实时同步

### 商品管理
- **商品管理**: 商品添加、编辑、分类管理
- **规格管理**: 多规格商品支持
- **库存管理**: 实时库存跟踪
- **商品采集**: 支持第三方商品采集

### 订单管理
- **订单处理**: 订单查询、发货、退款
- **物流跟踪**: 实时物流查询
- **电子面单**: 支持电子面单打印
- **商家寄件**: 一号通寄件功能

### 营销功能（20+ 模块）
- **拼团活动**: 多人拼团优惠
- **砍价活动**: 好友助力砍价
- **秒杀活动**: 限时秒杀抢购
- **优惠券**: 多种优惠券类型
- **积分体系**: 积分获取和兑换
- **直播带货**: 直播销售功能
- **付费会员**: 会员等级体系
- **等级会员**: 用户等级管理
- **用户充值**: 余额充值功能
- **分销裂变**: 多级分销系统
- **渠道码**: 推广渠道追踪
- **新人礼**: 新用户优惠

### 用户管理
- **用户管理**: 用户信息管理
- **用户标签**: 用户分组标签
- **用户等级**: 等级权益设置
- **用户充值**: 充值记录管理

### 财务管理
- **订单统计**: 销售数据统计
- **财务报表**: 收支明细报表
- **佣金管理**: 分销佣金结算
- **提现管理**: 用户提现审核

### 内容管理
- **文章管理**: 图文内容发布
- **页面装修**: 首页 DIY 设计
- **广告管理**: 广告位管理
- **客服系统**: 在线客服功能

### 系统设置
- **基础设置**: 系统基本配置
- **支付配置**: 多种支付方式
- **短信配置**: 短信通知设置
- **物流配置**: 物流公司管理
- **云存储**: 多种云存储支持

## 系统组件

### 后端技术栈
| 技术 | 说明 | 官网 |
|------|------|------|
| ThinkPHP 6 | PHP 框架 | https://www.thinkphp.cn/ |
| PHP 扩展库 | JSON、高精度数学计算等 | https://www.php.net/ |
| EasyWeChat | 微信开发 SDK | https://github.com/w7corp/easywechat |
| PHP-JWT | JWT 令牌验证 | https://github.com/firebase/php-jwt |
| PhpSpreadsheet | Excel 处理 | https://github.com/PHPOffice/PhpSpreadsheet |
| Guzzle | HTTP 客户端 | https://guzzle-cn.readthedocs.io/ |
| Form Builder | 表单构建工具 | https://form-create.com |
| Workerman | Socket 服务器 | https://www.workerman.net |

### 移动端技术栈
| 技术 | 说明 | 官网 |
|------|------|------|
| UniApp | 跨端框架 | https://uniapp.dcloud.net.cn/ |
| Vuex | 状态管理 | https://vuex.vuejs.org/ |
| Socket.io | WebSocket 通信 | https://socket.io/ |
| Day.js | 时间处理 | https://day.js.org/ |
| Animate.css | CSS 动画库 | https://animate.style/ |

### Admin 端技术栈
| 技术 | 说明 | 官网 |
|------|------|------|
| Vue 2 | 前端框架 | https://v2.vuejs.org/ |
| Element UI | UI 框架 | https://element.eleme.io/ |
| Axios | HTTP 客户端 | https://axios-http.com/ |
| VXE Table | 高级表格 | https://vxetable.cn/ |
| WangEditor | 富文本编辑器 | https://www.wangeditor.com/ |
| XLSX | Excel 处理 | https://sheetjs.com/ |

### PC 端技术栈
| 技术 | 说明 | 官网 |
|------|------|------|
| Nuxt.js | Vue SSR 框架 | https://nuxtjs.org/ |
| Element UI | UI 框架 | https://element.eleme.io/ |
| Sass | CSS 预处理器 | https://sass-lang.com/ |

## 系统要求

### 运行环境
| 项目 | 要求 |
|------|------|
| 操作系统 | Linux / Windows |
| Web 服务器 | Nginx / Apache / IIS |
| PHP 版本 | 7.1 ~ 7.4 |
| 数据库 | MySQL 5.7 ~ 8.0 (InnoDB 引擎) |
| 缓存 | Redis (可选，不安装则使用文件缓存) |
| 管理器 | Supervisor (管理消息队列) |

### PHP 扩展
- fileinfo (可选)
- redis (可选)

### 需要解除的禁用函数
- proc_open
- pcntl_signal
- pcntl_signal_dispatch
- pcntl_fork
- pcntl_wait
- pcntl_alarm

### 开放端口
- 80, 21, 8888, 888, 443, 3306, 6379

### 推荐工具
- 宝塔面板（简化部署和管理）
- 京东云服务器

## 部署步骤

### 方法一：Docker 一键部署（最快）

#### 步骤 1: 拉取并运行镜像
```bash
docker run -d --name crmeb \
  -p 8080:80 \
  -p 3306:3306 \
  -p 6379:6379 \
  ccr.ccs.tencentyun.com/crmebky_php/crmebky:latest
```

#### 步骤 2: 访问服务
- **网站**: http://localhost:8080
- **后台**: http://localhost:8080/admin
  - 账号: admin
  - 密码: crmeb.com
- **MySQL**: localhost:3306
  - 账号: root
  - 密码: 123456
- **Redis**: localhost:6379

#### 数据持久化（推荐生产环境）
```bash
# 创建数据目录
mkdir -p ~/crmeb-data/{mysql,uploads,runtime,redis}

# 运行容器并挂载数据卷
docker run -d --name crmeb \
  -p 80:80 \
  -p 3306:3306 \
  -p 6379:6379 \
  -v ~/crmeb-data/mysql:/var/lib/mysql \
  -v ~/crmeb-data/uploads:/var/www/crmeb/public/uploads \
  -v ~/crmeb-data/runtime:/var/www/crmeb/runtime \
  -v ~/crmeb-data/redis:/var/lib/redis \
  --restart unless-stopped \
  ccr.ccs.tencentyun.com/crmebky_php/crmebky:latest
```

### 方法二：宝塔面板一键安装

#### 步骤 1: 安装宝塔面板
```bash
# CentOS
yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh

# Ubuntu/Debian
wget -O install.sh http://download.bt.cn/install/install-ubuntu_6.0.sh && sudo bash install.sh
```

#### 步骤 2: 配置运行环境
在宝塔面板中安装：
- Nginx 1.22
- PHP 7.4
- MySQL 5.7
- Redis 7.0

#### 步骤 3: 配置 PHP
在宝塔面板 PHP 设置中：
1. 安装 fileinfo 和 redis 扩展
2. 删除禁用函数：proc_open, pcntl_signal, pcntl_signal_dispatch, pcntl_fork, pcntl_wait, pcntl_alarm

#### 步骤 4: 创建站点
1. 在宝塔面板创建网站
2. 设置网站根目录为 `/www/wwwroot/crmeb/public`
3. 配置 PHP 版本为 7.4

#### 步骤 5: 上传代码
```bash
# 克隆代码到网站目录
cd /www/wwwroot
git clone https://github.com/crmeb/CRMEB.git crmeb
cd crmeb
```

#### 步骤 6: 安装依赖
```bash
# 安装 Composer 依赖
composer install

# 设置权限
chmod -R 777 runtime
chmod -R 777 public/uploads
```

#### 步骤 7: 配置数据库
1. 在宝塔面板创建数据库
2. 复制 `.env.example` 为 `.env`
3. 编辑 `.env` 配置数据库信息

#### 步骤 8: 访问安装向导
访问 `http://your-domain.com/install` 完成安装

### 方法三：手动配置安装

#### 步骤 1: 准备服务器环境
```bash
# 安装 Nginx
sudo apt install nginx

# 安装 PHP 7.4 及扩展
sudo apt install php7.4-fpm php7.4-mysql php7.4-redis php7.4-gd php7.4-mbstring php7.4-xml php7.4-curl

# 安装 MySQL
sudo apt install mysql-server

# 安装 Redis
sudo apt install redis-server

# 安装 Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

#### 步骤 2: 克隆代码
```bash
cd /var/www
git clone https://github.com/crmeb/CRMEB.git crmeb
cd crmeb
```

#### 步骤 3: 安装依赖
```bash
composer install
```

#### 步骤 4: 配置 Nginx
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/crmeb/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

#### 步骤 5: 配置环境
```bash
# 复制环境配置
cp .env.example .env

# 编辑配置文件
nano .env
```

配置示例：
```env
APP_DEBUG = false

[DATABASE]
TYPE = mysql
HOSTNAME = 127.0.0.1
DATABASE = crmeb
USERNAME = root
PASSWORD = your_password
HOSTPORT = 3306
CHARSET = utf8mb4
PREFIX = eb_

[REDIS]
REDIS_HOSTNAME = 127.0.0.1
PORT = 6379
```

#### 步骤 6: 设置权限
```bash
sudo chown -R www-data:www-data /var/www/crmeb
sudo chmod -R 755 /var/www/crmeb
sudo chmod -R 777 /var/www/crmeb/runtime
sudo chmod -R 777 /var/www/crmeb/public/uploads
```

#### 步骤 7: 配置队列和定时任务

**启动消息队列**:
```bash
# 使用 Supervisor 管理
sudo nano /etc/supervisor/conf.d/crmeb-queue.conf
```

```ini
[program:crmeb-queue]
command=php /var/www/crmeb/think queue:listen --queue
directory=/var/www/crmeb
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/crmeb/runtime/queue.log
```

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start crmeb-queue
```

**启动长连接**:
```bash
sudo -u www-data php /var/www/crmeb/think workerman start --d
```

**配置定时任务**:
```bash
sudo crontab -e
```

添加：
```
* * * * * cd /var/www/crmeb && php think timer start --d
```

#### 步骤 8: 访问安装向导
访问 `http://your-domain.com/install` 完成安装

## 系统维护

### 更新系统
```bash
# 备份数据库和文件
# 拉取最新代码
git pull origin master

# 更新依赖
composer update

# 清除缓存
php think clear
```

### 查看日志
```bash
# 应用日志
tail -f runtime/log/*.log

# 队列日志
tail -f runtime/queue.log

# Nginx 日志
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

### 重启服务
```bash
# 重启队列
sudo supervisorctl restart crmeb-queue

# 重启长连接
sudo -u www-data php think workerman restart

# 重启 Nginx
sudo systemctl restart nginx

# 重启 PHP-FPM
sudo systemctl restart php7.4-fpm
```

## 常见问题

### 1. 安装后无法访问
- 检查 Nginx 配置
- 确认 PHP-FPM 运行正常
- 查看错误日志

### 2. 图片上传失败
- 检查 public/uploads 目录权限
- 确认 PHP fileinfo 扩展已安装

### 3. 队列不执行
- 检查 Supervisor 状态
- 查看队列日志
- 确认 Redis 连接正常

### 4. 微信支付/登录失败
- 检查微信配置是否正确
- 确认域名已在微信后台配置
- 查看接口日志

## 技术支持

- **使用文档**: https://doc.crmeb.com/single_open/open_v54/19849
- **接口文档**: https://doc.crmeb.com/single_open/open_v54/21040
- **数据字典**: https://doc.crmeb.com/single_open/open_v54/20136
- **二开文档**: https://doc.crmeb.com/single_open/open_v54/19851
- **视频教程**: https://www.bilibili.com/video/BV1kh4y1872K/
- **技术社区**: https://www.crmeb.com/ask/thread/list/147
- **GitHub**: https://gitee.com/ZhongBangKeJi/CRMEB

## 安全建议

1. 修改默认管理员密码
2. 定期更新系统版本
3. 启用 HTTPS
4. 配置防火墙规则
5. 定期备份数据库
6. 限制后台访问 IP
7. 监控系统日志

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
