# 管伊佳ERP（JshERP）- 国产开源进销存系统

## 系统简介

管伊佳ERP（原名：华夏ERP，英文名：jshERP）是目前人气领先的国产ERP系统。虽然目前只有进销存+财务+生产的功能，但后面将会推出ERP的全部功能。系统100%开源，基于Apache-2.0协议免费商用。

**官方网站**: http://www.gyjerp.com  
**云平台**: http://cloud.gyjerp.com  
**开源协议**: Apache-2.0  
**技术栈**: Spring Boot + Vue + Ant Design + MyBatis

## 核心功能

### 零售管理
- **零售出库**: 零售销售管理
- **零售退货**: 零售退货处理
- **会员管理**: 会员信息和积分
- **收银管理**: POS 收银功能

### 采购管理
- **采购订单**: 采购订单管理
- **采购入库**: 采购入库单
- **采购退货**: 采购退货单
- **供应商管理**: 供应商信息管理

### 销售管理
- **销售订单**: 销售订单管理
- **销售出库**: 销售出库单
- **销售退货**: 销售退货单
- **客户管理**: 客户信息管理

### 仓库管理
- **仓库管理**: 多仓库管理
- **库存查询**: 实时库存查询
- **库存盘点**: 库存盘点功能
- **库存调拨**: 仓库间调拨
- **库存报警**: 库存预警功能
- **批次管理**: 批次号管理

### 财务管理
- **收入单据**: 收入记录
- **支出单据**: 支出记录
- **收款单**: 客户收款
- **付款单**: 供应商付款
- **转账单**: 账户转账
- **账户管理**: 账户信息管理
- **财务报表**: 财务统计报表

### 报表查询
- **采购报表**: 采购统计分析
- **销售报表**: 销售统计分析
- **零售报表**: 零售统计分析
- **仓库报表**: 库存统计分析
- **财务报表**: 财务统计分析
- **客户对账**: 客户对账单
- **供应商对账**: 供应商对账单

### 商品管理
- **商品信息**: 商品基本信息
- **商品类别**: 商品分类管理
- **商品单位**: 计量单位管理
- **序列号**: 序列号管理
- **商品属性**: 商品属性管理

### 基本资料
- **供应商**: 供应商档案
- **客户**: 客户档案
- **会员**: 会员档案
- **仓库**: 仓库档案
- **账户**: 账户档案
- **经手人**: 经手人管理
- **收支项目**: 收支项目设置

### 系统管理
- **用户管理**: 用户账号管理
- **角色管理**: 角色权限管理
- **机构管理**: 组织机构管理
- **功能管理**: 功能模块管理
- **日志管理**: 系统日志查询
- **租户管理**: 多租户管理
- **系统配置**: 系统参数配置

## 系统特点

### 多语言支持
- 支持全球 73 种语言
- 在登录后右上角"界面设置"页面进行切换

### 100% 开源
- 代码完全开源
- 遵守 Apache-2.0 协议
- 企业可以商用

### 网络版
- 推荐使用网络版（198元/年）
- 平台地址: http://cloud.gyjerp.com
- 支持手机端（Android、iOS、微信）

## 系统组件

### 技术框架

#### 后端技术
- **核心框架**: Spring Boot 2.0.0
- **持久层**: MyBatis 1.3.2
- **日志管理**: SLF4J 1.7
- **项目管理**: Maven 3.3.9

#### 前端技术
- **前端框架**: Vue 2.7.16
- **UI 框架**: Ant Design Vue 1.5.2
- **模板框架**: Jeecg-Boot 2.2.0

## 系统要求

### 开发环境
- **IDE**: IntelliJ IDEA 2025.1.4.1
- **数据库**: MySQL 8.0.24
- **JDK**: JDK 1.8
- **Node**: Node 20.17.0
- **Maven**: Maven 3.3.9
- **Redis**: 6.2.1
- **Nginx**: 1.12.2

### 服务器环境
- **数据库**: MySQL 8.0.24
- **JAVA 平台**: JRE 1.8
- **Redis**: Redis 6.2.1
- **Nginx**: Nginx 1.12.2
- **操作系统**: Windows、Linux 等

## 部署步骤

### 方法一：使用打包文件（最简单）

#### 步骤 1: 下载打包文件
- 下载地址: https://share.weiyun.com/NDJNLhry
- 密码: vd3aig

#### 步骤 2: 解压并导入数据库
1. 解压下载的文件
2. 导入数据库文件到 MySQL
3. 修改配置文件中的数据库连接信息

#### 步骤 3: 启动服务
```bash
# 启动后端
java -jar jshERP-boot.jar

# 启动前端（如果需要）
# 前端已打包在 static 目录
```

#### 步骤 4: 访问系统
访问 `http://localhost:8080`

默认登录:
- 租户账号: jsh
- 超管账户: admin
- 默认密码: 123456

### 方法二：源码部署

#### 步骤 1: 准备环境
```bash
# 安装 JDK 1.8
# 安装 MySQL 8.0.24
# 安装 Redis 6.2.1
# 安装 Maven 3.3.9
# 安装 Node.js 20.17.0
```

#### 步骤 2: 克隆代码
```bash
git clone https://gitee.com/jishenghua/jshERP-boot.git
cd jshERP-boot
```

#### 步骤 3: 导入数据库
```bash
# 创建数据库
mysql -u root -p

CREATE DATABASE jsh_erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;

# 导入数据库文件
mysql -u root -p jsh_erp < database/jsh_erp.sql
```

#### 步骤 4: 配置后端
编辑 `src/main/resources/application.yml`:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/jsh_erp?useUnicode=true&characterEncoding=utf8&serverTimezone=GMT%2B8
    username: root
    password: your_password
    
  redis:
    host: localhost
    port: 6379
    password: 
```

#### 步骤 5: 编译后端
```bash
# 使用 Maven 编译
mvn clean package -DskipTests

# 或使用 IDE 编译
```

#### 步骤 6: 配置前端
```bash
# 进入前端目录
cd jshERP-web

# 安装依赖
npm install

# 修改 API 地址（如果需要）
# 编辑 .env.development 或 .env.production
```

#### 步骤 7: 启动服务
```bash
# 启动后端
java -jar target/jshERP-boot.jar

# 启动前端（开发模式）
cd jshERP-web
npm run serve

# 或构建生产版本
npm run build
```

#### 步骤 8: 访问系统
- 开发模式: `http://localhost:8080`
- 生产模式: 配置 Nginx 反向代理

### 方法三：Docker 部署

```bash
# 拉取镜像（如果有官方镜像）
docker pull jsh-erp:latest

# 或使用 docker-compose
docker-compose up -d
```

## 生产环境配置

### Nginx 配置
```nginx
server {
    listen 80;
    server_name erp.example.com;

    location / {
        root /var/www/jshERP-web/dist;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### Systemd 服务
创建 `/etc/systemd/system/jsherp.service`:
```ini
[Unit]
Description=JshERP Service
After=network.target

[Service]
Type=simple
User=jsherp
WorkingDirectory=/opt/jshERP
ExecStart=/usr/bin/java -jar /opt/jshERP/jshERP-boot.jar
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

启动服务：
```bash
sudo systemctl daemon-reload
sudo systemctl start jsherp
sudo systemctl enable jsherp
```

## 系统维护

### 备份
```bash
# 备份数据库
mysqldump -u root -p jsh_erp > jsh_erp_backup_$(date +%Y%m%d).sql

# 备份文件
tar -czf jsherp-files-$(date +%Y%m%d).tar.gz /opt/jshERP
```

### 更新
```bash
# 拉取最新代码
git pull origin master

# 重新编译
mvn clean package -DskipTests

# 重启服务
sudo systemctl restart jsherp
```

## 配套资料

### 文档资源
- **用户手册**: https://www.gyjerp.com/doc/archive/user-manual.html
- **接口文档**: https://www.gyjerp.com/doc/archive/apidoc.html
- **部署教程**: https://www.gyjerp.com/doc/archive/deploy.html

### 视频教程
- **B站视频**: https://space.bilibili.com/540003552/channel/series

### 下载资源
- **环境搭建**: https://pan.baidu.com/s/1jlild9uyGdQ7H2yaMx76zw (提取码: 814g)
- **打包文件**: https://share.weiyun.com/NDJNLhry (密码: vd3aig)

## 常见问题

### 1. 数据库连接失败
- 检查数据库服务状态
- 验证连接信息
- 确认防火墙设置

### 2. Redis 连接失败
- 检查 Redis 服务状态
- 验证 Redis 配置
- 确认端口未被占用

### 3. 前端无法访问后端
- 检查后端服务状态
- 验证 API 地址配置
- 查看 CORS 设置

### 4. 登录失败
- 检查用户凭据
- 验证租户信息
- 查看后端日志

## 技术支持

- **官方网站**: http://www.gyjerp.com
- **Gitee**: https://gitee.com/jishenghua/jshERP-boot
- **QQ**: 752718920
- **微信**: shenhua861584
- **技术社区**: https://www.gyjerp.com/ask

## 定制服务

- 如有 ERP 私人定制需求，请将需求整理成文档
- 发送至邮箱: 752718920@qq.com
- 插件购买: https://shop104070207.taobao.com/

## 网络版

- **价格**: 198元/年
- **淘宝链接**: https://item.taobao.com/item.htm?id=674169489573
- **平台地址**: http://cloud.gyjerp.com
- **支持**: Android、iOS、微信小程序

## 物联网系统

对物联网感兴趣的朋友欢迎关注新开源系统：
- **管伊佳物联**: https://gitee.com/jishenghua/gyj-iot

## 安全建议

1. 修改默认管理员密码
2. 修改默认租户密码
3. 使用强数据库密码
4. 启用 HTTPS
5. 定期更新系统
6. 配置防火墙
7. 定期备份数据
8. 限制管理员访问 IP

---

**最后更新**: 2026年4月  
**文档版本**: 1.0
