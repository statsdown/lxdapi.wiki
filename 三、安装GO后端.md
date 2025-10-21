### 1.一键命令
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxdapi.sh) -v v1.0.2
~~~

### 2.参考日志
~~~
root@runnervmrcw8b:~# bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxdapi.sh) -v v1.0.2

========================================
      步骤 1/8: 检测系统环境
========================================

[INFO] 检测操作系统...
  系统: Ubuntu 24.04
[INFO] 检测系统架构...
  架构: arm64
[OK] 系统环境检测完成

========================================
      步骤 2/8: 检查 LXD 环境
========================================

[INFO] 检查 LXD 是否已安装...
[OK] LXD 已安装
[INFO] 检查 LXD 版本...
  当前版本: 6.5
[OK] LXD 版本检查通过 (版本: 6.5)

========================================
      步骤 3/8: 检查版本状态
========================================

[INFO] 未检测到已安装版本
[INFO] 执行全新安装: v1.0.2

========================================
      步骤 4/8: 安装系统依赖
========================================

[INFO] 检测包管理器...
  使用: APT (Debian/Ubuntu)
[INFO] 更新软件包列表...
Hit:1 https://packages.microsoft.com/repos/azure-cli noble InRelease
Hit:2 https://packages.microsoft.com/ubuntu/24.04/prod noble InRelease            
Hit:3 http://ports.ubuntu.com/ubuntu-ports noble InRelease                                   
Hit:4 http://ports.ubuntu.com/ubuntu-ports noble-updates InRelease                           
Hit:5 http://ports.ubuntu.com/ubuntu-ports noble-backports InRelease
Hit:6 http://ports.ubuntu.com/ubuntu-ports noble-security InRelease
Hit:7 https://ppa.launchpadcontent.net/ondrej/php/ubuntu noble InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
77 packages can be upgraded. Run 'apt list --upgradable' to see them.
[INFO] 安装依赖包...
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
curl is already the newest version (8.5.0-2ubuntu10.6).
wget is already the newest version (1.21.4-1ubuntu4.1).
unzip is already the newest version (6.0-28ubuntu4.1).
zip is already the newest version (3.0-13ubuntu0.2).
openssl is already the newest version (3.0.13-0ubuntu3.6).
openssl set to manually installed.
xxd is already the newest version (2:9.1.0016-1ubuntu7.9).
systemd is already the newest version (255.4-1ubuntu8.11).
systemd set to manually installed.
iptables-persistent is already the newest version (1.0.20).
lxcfs is already the newest version (5.0.4-1).
0 upgraded, 0 newly installed, 0 to remove and 77 not upgraded.
[OK] LXCFS 服务已安装并运行
[OK] 系统依赖安装完成

========================================
      步骤 5/8: 准备环境
========================================

[INFO] 服务未运行，跳过停止操作
[INFO] 创建安装目录...
[OK] 环境准备完成

========================================
      步骤 6/8: 下载和安装程序
========================================

[INFO] 下载 lxdapi v1.0.2...
[INFO] 解压安装文件...
[OK] 程序文件安装完成

========================================
      步骤 7/8: 配置向导
========================================

    LXD API 服务配置向导 - v1.0.2

==== 步骤 1/6: 基础信息配置 ====

服务器外网 IP [135.18.236.144]: 
API 访问密钥 [2E264ABCD445BD60]: 
API 服务端口 [8080]: 
[OK] 基础信息配置完成

==== 步骤 2/6: 存储池配置 ====

检测到的存储池：
  - default

存储池配置方式：
1. 自动使用所有检测到的存储池
2. 手动指定存储池列表

请选择 [1-2]: 1
[OK] 已自动配置存储池: default 

==== 步骤 3/6: 数据库与队列后端组合 ====

请选择数据库与任务队列后端组合：
1. SQLite + Database 队列 (轻量级方案)
2. SQLite + Redis 队列 (标准方案)
3. PostgreSQL + Redis 队列 (企业级方案)
4. MySQL/MariaDB + Redis 队列 (传统企业级方案)

请选择组合 [1-4]: 2
[OK] 已选择: SQLite + Redis 队列 (使用本地Redis)
[INFO] 正在安装 Redis...
Hit:1 https://packages.microsoft.com/repos/azure-cli noble InRelease
Hit:2 https://packages.microsoft.com/ubuntu/24.04/prod noble InRelease            
Hit:3 http://ports.ubuntu.com/ubuntu-ports noble InRelease                        
Hit:4 http://ports.ubuntu.com/ubuntu-ports noble-updates InRelease                
Hit:5 http://ports.ubuntu.com/ubuntu-ports noble-backports InRelease              
Hit:6 http://ports.ubuntu.com/ubuntu-ports noble-security InRelease               
Hit:7 https://ppa.launchpadcontent.net/ondrej/php/ubuntu noble InRelease          
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
77 packages can be upgraded. Run 'apt list --upgradable' to see them.
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libjemalloc2 liblzf1 redis-tools
Suggested packages:
  ruby-redis
The following NEW packages will be installed:
  libjemalloc2 liblzf1 redis-server redis-tools
0 upgraded, 4 newly installed, 0 to remove and 77 not upgraded.
Need to get 1430 kB of archives.
After this operation, 7609 kB of additional disk space will be used.
Get:1 http://ports.ubuntu.com/ubuntu-ports noble/universe arm64 libjemalloc2 arm64 5.3.0-2build1 [204 kB]
Get:2 http://ports.ubuntu.com/ubuntu-ports noble/universe arm64 liblzf1 arm64 3.6-4 [7426 B]
Get:3 http://ports.ubuntu.com/ubuntu-ports noble-updates/universe arm64 redis-tools arm64 5:7.0.15-1ubuntu0.24.04.2 [1167 kB]
Get:4 http://ports.ubuntu.com/ubuntu-ports noble-updates/universe arm64 redis-server arm64 5:7.0.15-1ubuntu0.24.04.2 [51.7 kB]
Fetched 1430 kB in 1s (1325 kB/s)       
Selecting previously unselected package libjemalloc2:arm64.
(Reading database ... 187013 files and directories currently installed.)
Preparing to unpack .../libjemalloc2_5.3.0-2build1_arm64.deb ...
Unpacking libjemalloc2:arm64 (5.3.0-2build1) ...
Selecting previously unselected package liblzf1:arm64.
Preparing to unpack .../liblzf1_3.6-4_arm64.deb ...
Unpacking liblzf1:arm64 (3.6-4) ...
Selecting previously unselected package redis-tools.
Preparing to unpack .../redis-tools_5%3a7.0.15-1ubuntu0.24.04.2_arm64.deb ...
Unpacking redis-tools (5:7.0.15-1ubuntu0.24.04.2) ...
Selecting previously unselected package redis-server.
Preparing to unpack .../redis-server_5%3a7.0.15-1ubuntu0.24.04.2_arm64.deb ...
Unpacking redis-server (5:7.0.15-1ubuntu0.24.04.2) ...
Setting up libjemalloc2:arm64 (5.3.0-2build1) ...
Setting up liblzf1:arm64 (3.6-4) ...
Setting up redis-tools (5:7.0.15-1ubuntu0.24.04.2) ...
Setting up redis-server (5:7.0.15-1ubuntu0.24.04.2) ...
Created symlink /etc/systemd/system/redis.service → /usr/lib/systemd/system/redis-server.service.
Created symlink /etc/systemd/system/multi-user.target.wants/redis-server.service → /usr/lib/systemd/system/redis-server.service.
Processing triggers for man-db (2.12.0-4build2) ...
Processing triggers for libc-bin (2.39-0ubuntu8.5) ...
Synchronizing state of redis-server.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable redis-server
[OK] Redis 安装完成
[OK] 本地 Redis 连接测试成功
[OK] 数据库与队列配置完成

==== 步骤 4/5: 流量监控性能配置 ====

请选择流量监控性能方案：
1. 高性能模式 (适用独立服务器 8核+)         - CPU占用 10-15%, 封禁响应 ~10秒
2. 标准模式 (适用独立服务器 4-8核)          - CPU占用 5-10%, 封禁响应 ~15秒
3. 轻量模式 (适用独立服务器 2-4核)          - CPU占用 2-5%, 封禁响应 ~30秒
4. 最小模式 (适用无独享内核或共享VPS)       - CPU占用 0.5-2%, 封禁响应 ~60秒
5. 自定义模式 (手动配置所有参数)

请选择 [1-5, 默认2]: 4
[OK] 已选择: 最小模式
[OK] 流量监控性能配置完成

==== 步骤 5/5: 网络管理方案 ====

请选择网络模式：
1. IPv4 NAT (基础模式)
2. IPv4 NAT + IPv6 NAT (双栈 NAT)
3. IPv4 NAT + IPv6 NAT + IPv6 独立绑定 (全功能模式)
4. IPv4 NAT + IPv6 独立绑定 (混合模式)
5. IPv6 独立绑定 (纯 IPv6 公网 模式)

请选择网络模式 [1-5]: 1
[OK] 已选择: IPv4 NAT (基础模式)

==== 网络接口配置 ====
外网网卡接口 [eth0]: 
外网 IPv4 地址 [10.1.0.121]: 
[OK] 网络配置完成

==== 步骤 6/6: Nginx 反向代理配置 ====

是否启用 Nginx 反向代理功能？
此功能允许为容器配置域名反向代理（需要已安装 Nginx）

是否启用 Nginx 反向代理? (y/N): y
[OK] 检测到 Nginx 已安装
[OK] Nginx 日志轮转配置已创建（保留3天）
[OK] Nginx 反向代理功能已启用

========================================
      步骤 8/8: 生成配置和启动服务
========================================

[INFO] 正在生成配置文件...
[INFO] 检测到 CPU 核心数: 4，设置 Worker 数量为: 4
[OK] 配置文件已生成
[INFO] 创建系统服务...
[INFO] 启动服务...
Created symlink /etc/systemd/system/multi-user.target.wants/lxdapi.service → /etc/systemd/system/lxdapi.service.
[OK] 系统服务已创建并启动

========================================
          安装/升级完成
========================================

服务信息:
  数据目录: /opt/lxdapi
  外网 IP: 135.18.236.144
  API 端口: 8080
  API Hash: 2E264ABCD445BD60

数据库配置:
  数据库: SQLite (lxdapi.db)
  任务队列: redis
  Redis: 127.0.0.1:6379 (本地)

存储池配置: ["default"]

网络模式:
  IPv4 NAT

流量监控性能:
  模式: 最小模式 (统计间隔: 30秒, 检测间隔: 60秒)

反向代理:
  状态: 已启用 (Nginx 已安装并启动)

LXCFS 资源视图:
  状态: 已安装并运行
  挂载: /var/lib/lxcfs
  功能: 容器内将显示真实的资源限制

[INFO] 等待服务稳定...

========================================
服务状态:
========================================
● lxdapi.service - lxdapi-xkatld
     Loaded: loaded (/etc/systemd/system/lxdapi.service; enabled; preset: enabled)
     Active: active (running) since Tue 2025-10-21 23:25:07 UTC; 3s ago
   Main PID: 19661 (lxdapi-arm64)
      Tasks: 6 (limit: 19100)
     Memory: 16.7M (peak: 17.3M)
        CPU: 317ms
     CGroup: /system.slice/lxdapi.service
             └─19661 /opt/lxdapi/lxdapi-arm64

Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 使用Redis队列后端: 127.0.0.1:6379
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: Redis queue cleared
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 Worker Pool启动完成: 4个worker
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 生成自签证书...
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 使用配置的IP列表: [135.18.236.144]
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 自签证书生成成功: server.crt, server.key
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 证书包含的主机: [135.18.236.144]
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 服务启动: 端口8080 (HTTPS/WSS)
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 TLS证书: server.crt
Oct 21 23:25:07 runnervmrcw8b lxdapi-arm64[19661]: 2025/10/21 23:25:07 TLS私钥: server.key
~~~