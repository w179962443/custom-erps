# ERPNext - 强大、直观的开源 ERP

## 系统简介

ERPNext 是一个 100% 开源的 ERP 系统，旨在帮助您运营业务。它是一个功能强大、直观且开源的企业资源规划系统，涵盖会计、库存、制造、CRM、销售、采购、项目管理、人力资源等功能。

**官方网站**: https://erpnext.com  
**开源协议**: GPL-3.0  
**技术栈**: Python (Frappe Framework) + JavaScript + MariaDB

## 核心功能

### 会计财务
- **总账**: 完整的会计系统
- **应收账款**: 客户发票和付款
- **应付账款**: 供应商账单和付款
- **银行对账**: 银行对账单导入和匹配
- **成本中心**: 成本中心管理
- **预算**: 预算规划和控制
- **资产管理**: 固定资产管理
- **财务报表**: 利润表、资产负债表、现金流量表
- **多币种**: 多币种支持
- **税务**: 税务计算和申报

### 订单管理
- **销售订单**: 销售订单管理
- **采购订单**: 采购订单管理
- **报价单**: 客户报价和供应商报价
- **交货单**: 发货管理
- **采购收货**: 收货管理
- **库存跟踪**: 实时库存监控
- **补货**: 自动补货建议
- **客户管理**: 客户信息和历史
- **供应商管理**: 供应商信息和评估

### 制造管理
- **物料清单 (BOM)**: 多级物料清单
- **生产计划**: 生产计划和排程
- **工单**: 生产工单管理
- **工作站**: 工作站和工序管理
- **物料消耗**: 物料消耗跟踪
- **产能规划**: 产能规划和分析
- **外协加工**: 外协管理
- **质量检验**: 质量控制和检验
- **工艺路线**: 工艺路线定义

### 资产管理
- **资产登记**: 资产购买到报废全生命周期
- **资产维护**: 维护计划和记录
- **资产折旧**: 自动折旧计算
- **资产转移**: 资产转移和调拨
- **IT 资产**: IT 基础设施管理
- **设备管理**: 设备和机器管理

### 项目管理
- **项目**: 内部和外部项目管理
- **任务**: 任务分配和跟踪
- **时间表**: 工时记录
- **问题跟踪**: 问题和缺陷跟踪
- **甘特图**: 项目时间线
- **项目成本**: 项目成本跟踪
- **项目盈利**: 项目盈利分析

### 人力资源
- **员工管理**: 员工信息和档案
- **考勤**: 考勤打卡和记录
- **请假**: 请假申请和审批
- **薪资**: 工资单处理
- **招聘**: 招聘流程管理
- **培训**: 培训计划和记录
- **绩效**: 绩效评估
- **费用报销**: 费用报告和报销

### CRM 客户关系管理
- **线索**: 线索捕获和跟踪
- **商机**: 销售机会管理
- **客户**: 客户信息管理
- **联系人**: 联系人管理
- **活动**: 销售活动跟踪
- **销售漏斗**: 销售管道可视化

### 网站与电商
- **网站构建器**: 内容管理系统
- **博客**: 博客管理
- **网上商店**: 电子商务平台
- **购物车**: 在线购物车
- **支付集成**: 多种支付网关
- **产品目录**: 在线产品展示

### 其他功能
- **库存管理**: 多仓库库存管理
- **批次管理**: 批次和序列号跟踪
- **质量管理**: 质量检验和控制
- **维护管理**: 设备维护
- **教育**: 学校管理模块
- **医疗**: 医疗管理模块
- **农业**: 农业管理模块
- **非营利组织**: 非营利组织管理

## 系统组件

### 核心框架
- **Frappe Framework**: 全栈 Web 应用框架
  - Python 后端
  - JavaScript 前端
  - MariaDB 数据库
  - Redis 缓存

### 前端技术
- **Frappe UI**: 基于 Vue 的 UI 库
- **Chart.js**: 图表可视化
- **FullCalendar**: 日历组件
- **Gantt**: 甘特图

### 后端技术
- **Python 3.10+**: 后端开发语言
- **Gunicorn**: WSGI HTTP 服务器
- **Nginx**: Web 服务器和反向代理
- **Supervisor**: 进程管理
- **Socket.IO**: 实时通信

### 数据库
- **MariaDB**: 主数据库
- **Redis**: 缓存和队列

## 系统要求

### 服务器要求
- **操作系统**: Linux (Ubuntu 20.04+, Debian 10+, CentOS 8+)
- **Python**: 3.10+
- **Node.js**: 18.x+
- **MariaDB**: 10.6+
- **Redis**: 6.0+
- **内存**: 最小 4GB RAM (推荐 8GB+)
- **存储**: 最小 40GB (取决于数据量)

### 推荐配置
- **生产环境**: 8GB+ RAM, 4+ CPU 核心, 100GB+ SSD
- **开发环境**: 4GB+ RAM, 2+ CPU 核心, 40GB+ 存储

## 部署步骤

### 方法一：托管服务（最简单）

#### Frappe Cloud
访问 [Frappe Cloud](https://frappecloud.com) 获取托管服务

**优势**:
- 一键部署
- 自动备份
- 自动更新
- SSL 证书
- 专业支持

### 方法二：Docker 部署

#### 步骤 1: 克隆 Frappe Docker
```bash
git clone https://github.com/frappe/frappe_docker
cd frappe_docker
```

#### 步骤 2: 使用 Docker Compose
```bash
# 快速演示（不适合生产）
docker compose -f pwd.yml up -d
```

等待几分钟创建站点，然后访问 `http://localhost:8080`
- 用户名: Administrator
- 密码: admin

#### 生产环境部署
参考官方文档: https://github.com/frappe/frappe_docker

### 方法三：使用 Bench 手动安装（推荐开发）

#### 步骤 1: 安装依赖
```bash
# Ubuntu 20.04/22.04
sudo apt update
sudo apt install -y \
    git python3-dev python3-pip python3-venv \
    redis-server mariadb-server \
    libmysqlclient-dev \
    curl wget \
    xvfb libfontconfig wkhtmltopdf \
    libssl-dev libffi-dev

# 安装 Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# 安装 Yarn
sudo npm install -g yarn
```

#### 步骤 2: 配置 MariaDB
```bash
sudo mysql_secure_installation

# 配置 MariaDB
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

添加以下配置：
```ini
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```

重启 MariaDB：
```bash
sudo systemctl restart mariadb
```

#### 步骤 3: 安装 Bench
```bash
# 安装 Bench CLI
sudo pip3 install frappe-bench

# 或使用脚本安装
wget https://raw.githubusercontent.com/frappe/bench/develop/install.py
python3 install.py --production
```

#### 步骤 4: 初始化 Bench
```bash
# 创建新的 bench 目录
bench init frappe-bench --frappe-branch version-15

# 进入目录
cd frappe-bench
```

#### 步骤 5: 创建站点
```bash
# 创建新站点
bench new-site erpnext.localhost

# 设置管理员密码（如果需要）
bench set-admin-password Administrator --site erpnext.localhost
```

#### 步骤 6: 获取 ERPNext 应用
```bash
# 获取 ERPNext
bench get-app erpnext --branch version-15

# 或从 GitHub
bench get-app https://github.com/frappe/erpnext --branch version-15
```

#### 步骤 7: 安装 ERPNext
```bash
# 在站点上安装 ERPNext
bench --site erpnext.localhost install-app erpnext
```

#### 步骤 8: 启动开发服务器
```bash
# 启动 bench
bench start
```

访问 `http://erpnext.localhost:8000`

### 生产环境配置

#### 步骤 1: 设置生产环境
```bash
# 设置生产模式
sudo bench setup production $USER

# 启用调度器
bench --site erpnext.localhost enable-scheduler
```

#### 步骤 2: 配置 Nginx 和 Supervisor
```bash
# 生成配置
sudo bench setup nginx
sudo bench setup supervisor

# 重启服务
sudo supervisorctl reload
sudo systemctl reload nginx
```

#### 步骤 3: 配置 SSL（可选）
```bash
# 使用 Let's Encrypt
sudo bench setup lets-encrypt erpnext.example.com
```

## 系统维护

### 备份
```bash
# 备份站点
bench --site erpnext.localhost backup

# 备份所有站点
bench backup-all-sites

# 备份文件位置
# ~/frappe-bench/sites/erpnext.localhost/private/backups/
```

### 恢复
```bash
# 恢复备份
bench --site erpnext.localhost restore /path/to/backup.sql.gz
```

### 更新
```bash
# 更新 bench
bench update

# 仅更新 ERPNext
bench update --app erpnext

# 迁移站点
bench --site erpnext.localhost migrate
```

### 性能优化
```bash
# 清除缓存
bench --site erpnext.localhost clear-cache

# 重建搜索索引
bench --site erpnext.localhost rebuild-global-search

# 优化数据库
bench --site erpnext.localhost mariadb
# 然后运行: OPTIMIZE TABLE `tabDocType`;
```

## 常见问题

### 1. Bench 启动失败
- 检查端口占用
- 查看错误日志
- 确认依赖已安装

### 2. 数据库连接错误
- 验证 MariaDB 服务状态
- 检查数据库凭据
- 确认字符集配置

### 3. 站点无法访问
- 检查 Nginx 配置
- 确认 Supervisor 进程运行
- 查看错误日志

### 4. 性能问题
- 增加 workers 数量
- 启用 Redis 缓存
- 优化数据库查询
- 使用 CDN

## 技术支持

- **官方文档**: https://docs.erpnext.com
- **Frappe School**: https://frappe.school
- **讨论论坛**: https://discuss.frappe.io
- **Telegram**: https://t.me/erpnext_public
- **GitHub**: https://github.com/frappe/erpnext
- **在线演示**: https://erpnext-demo.frappe.cloud

## 开发资源

- **Frappe 框架文档**: https://frappeframework.com/docs
- **API 文档**: https://frappeframework.com/docs/user/en/api
- **开发者指南**: https://frappeframework.com/docs/user/en/guides

## 安全建议

1. 修改默认管理员密码
2. 使用强数据库密码
3. 启用 HTTPS
4. 定期更新系统
5. 配置防火墙
6. 定期备份数据
7. 限制数据库访问
8. 监控系统日志
9. 启用双因素认证

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
