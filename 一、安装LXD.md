### 1.一键命令
~~~
bash <(curl -sSL https://github.com/xkatld/zjmf-lxd-server/raw/refs/heads/main/install/lxd.sh)
~~~

### 2.参考日志
~~~
root@runnervmrcw8b:~# bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxd.sh)

========================================
      步骤 1/5: 检测系统环境
========================================

[INFO] 检测操作系统...
[INFO] 系统: ubuntu 24.04
[INFO] 检测系统架构...
[INFO] 架构: arm64
[INFO] 检查 LXD 是否已安装...
[OK] 环境检测通过

========================================
       步骤 2/5: 安装 Snap
========================================

[INFO] 检测 snapd 是否已安装...
[INFO] 检测到 snapd 已安装
[INFO] 检测包管理器...
[INFO] 包管理器: APT (Debian/Ubuntu)
[INFO] 卸载旧的 snapd...
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages will be REMOVED:
  snapd*
0 upgraded, 0 newly installed, 1 to remove and 2 not upgraded.
After this operation, 119 MB disk space will be freed.
(Reading database ... 187061 files and directories currently installed.)
Removing snapd (2.68.5+ubuntu24.04.1) ...
Stopping 'snapd.service', but its triggering units are still active:
snapd.socket
Processing triggers for dbus (1.14.10-4ubuntu4.1) ...
Processing triggers for man-db (2.12.0-4build2) ...
(Reading database ... 186966 files and directories currently installed.)
Purging configuration files for snapd (2.68.5+ubuntu24.04.1) ...
rmdir: failed to remove '/etc/systemd/system/snapd.mounts.target.wants': No such file or directory
Discarding preserved snap namespaces
Final directory cleanup
Removing extra snap-confine apparmor rules
Removing snapd cache
Removing snapd state
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages will be REMOVED:
  squashfs-tools
0 upgraded, 0 newly installed, 1 to remove and 2 not upgraded.
After this operation, 574 kB disk space will be freed.
(Reading database ... 186960 files and directories currently installed.)
Removing squashfs-tools (1:4.6.1-1build1) ...
Processing triggers for man-db (2.12.0-4build2) ...
[INFO] 更新软件包列表...
Get:1 https://packages.microsoft.com/repos/azure-cli noble InRelease [3564 B]
Get:2 https://packages.microsoft.com/ubuntu/24.04/prod noble InRelease [3600 B]                                               
Get:3 https://packages.microsoft.com/repos/azure-cli noble/main arm64 Packages [1631 B]                      
Get:4 https://packages.microsoft.com/ubuntu/24.04/prod noble/main amd64 Packages [63.4 kB]                                                   
Get:5 https://packages.microsoft.com/ubuntu/24.04/prod noble/main arm64 Packages [45.5 kB]                        
Get:6 https://packages.microsoft.com/ubuntu/24.04/prod noble/main armhf Packages [10.9 kB] 
Hit:7 http://ports.ubuntu.com/ubuntu-ports noble InRelease                      
Get:8 http://ports.ubuntu.com/ubuntu-ports noble-updates InRelease [126 kB]
Get:9 https://ppa.launchpadcontent.net/ondrej/php/ubuntu noble InRelease [24.3 kB]
Get:10 http://ports.ubuntu.com/ubuntu-ports noble-backports InRelease [126 kB]
Get:11 https://ppa.launchpadcontent.net/ondrej/php/ubuntu noble/main arm64 Packages [133 kB]
Get:12 http://ports.ubuntu.com/ubuntu-ports noble-security InRelease [126 kB]
Get:13 http://ports.ubuntu.com/ubuntu-ports noble-updates/main arm64 Packages [1617 kB]
Get:14 https://ppa.launchpadcontent.net/ondrej/php/ubuntu noble/main Translation-en [41.7 kB]
Get:15 http://ports.ubuntu.com/ubuntu-ports noble-updates/main Translation-en [291 kB]
Get:16 http://ports.ubuntu.com/ubuntu-ports noble-updates/main arm64 Components [172 kB]
Get:17 http://ports.ubuntu.com/ubuntu-ports noble-updates/main arm64 c-n-f Metadata [15.1 kB]
Get:18 http://ports.ubuntu.com/ubuntu-ports noble-updates/universe arm64 Packages [1437 kB]
Get:19 http://ports.ubuntu.com/ubuntu-ports noble-updates/universe Translation-en [301 kB]
Get:20 http://ports.ubuntu.com/ubuntu-ports noble-updates/universe arm64 Components [376 kB]
Get:21 http://ports.ubuntu.com/ubuntu-ports noble-updates/universe arm64 c-n-f Metadata [30.1 kB]
Get:22 http://ports.ubuntu.com/ubuntu-ports noble-updates/restricted arm64 Packages [2988 kB]
Get:23 http://ports.ubuntu.com/ubuntu-ports noble-updates/restricted Translation-en [486 kB]
Get:24 http://ports.ubuntu.com/ubuntu-ports noble-updates/restricted arm64 Components [212 B]
Get:25 http://ports.ubuntu.com/ubuntu-ports noble-updates/restricted arm64 c-n-f Metadata [464 B]
Get:26 http://ports.ubuntu.com/ubuntu-ports noble-updates/multiverse arm64 Packages [28.7 kB]
Get:27 http://ports.ubuntu.com/ubuntu-ports noble-updates/multiverse Translation-en [5564 B]
Get:28 http://ports.ubuntu.com/ubuntu-ports noble-updates/multiverse arm64 Components [212 B]
Get:29 http://ports.ubuntu.com/ubuntu-ports noble-updates/multiverse arm64 c-n-f Metadata [304 B]
Get:30 http://ports.ubuntu.com/ubuntu-ports noble-backports/main arm64 Packages [40.3 kB]
Get:31 http://ports.ubuntu.com/ubuntu-ports noble-backports/main Translation-en [9208 B]
Get:32 http://ports.ubuntu.com/ubuntu-ports noble-backports/main arm64 Components [3576 B]
Get:33 http://ports.ubuntu.com/ubuntu-ports noble-backports/main arm64 c-n-f Metadata [368 B]
Get:34 http://ports.ubuntu.com/ubuntu-ports noble-backports/universe arm64 Packages [28.9 kB]
Get:35 http://ports.ubuntu.com/ubuntu-ports noble-backports/universe Translation-en [17.5 kB]
Get:36 http://ports.ubuntu.com/ubuntu-ports noble-backports/universe arm64 Components [11.0 kB]
Get:37 http://ports.ubuntu.com/ubuntu-ports noble-backports/universe arm64 c-n-f Metadata [1444 B]
Get:38 http://ports.ubuntu.com/ubuntu-ports noble-backports/restricted arm64 Components [212 B]
Get:39 http://ports.ubuntu.com/ubuntu-ports noble-backports/multiverse arm64 Components [212 B]
Get:40 http://ports.ubuntu.com/ubuntu-ports noble-security/main arm64 Packages [1339 kB]
Get:41 http://ports.ubuntu.com/ubuntu-ports noble-security/main Translation-en [207 kB]
Get:42 http://ports.ubuntu.com/ubuntu-ports noble-security/main arm64 Components [18.4 kB]
Get:43 http://ports.ubuntu.com/ubuntu-ports noble-security/main arm64 c-n-f Metadata [8704 B]                                                                                                          
Get:44 http://ports.ubuntu.com/ubuntu-ports noble-security/universe arm64 Packages [891 kB]                                                                                                            
Get:45 http://ports.ubuntu.com/ubuntu-ports noble-security/universe Translation-en [202 kB]                                                                                                            
Get:46 http://ports.ubuntu.com/ubuntu-ports noble-security/universe arm64 Components [52.3 kB]                                                                                                         
Get:47 http://ports.ubuntu.com/ubuntu-ports noble-security/universe arm64 c-n-f Metadata [18.9 kB]                                                                                                     
Get:48 http://ports.ubuntu.com/ubuntu-ports noble-security/restricted arm64 Packages [2855 kB]                                                                                                         
Get:49 http://ports.ubuntu.com/ubuntu-ports noble-security/restricted Translation-en [462 kB]                                                                                                          
Get:50 http://ports.ubuntu.com/ubuntu-ports noble-security/restricted arm64 Components [212 B]                                                                                                         
Get:51 http://ports.ubuntu.com/ubuntu-ports noble-security/restricted arm64 c-n-f Metadata [448 B]                                                                                                     
Get:52 http://ports.ubuntu.com/ubuntu-ports noble-security/multiverse arm64 Packages [28.5 kB]                                                                                                         
Get:53 http://ports.ubuntu.com/ubuntu-ports noble-security/multiverse Translation-en [5708 B]                                                                                                          
Get:54 http://ports.ubuntu.com/ubuntu-ports noble-security/multiverse arm64 Components [212 B]                                                                                                         
Get:55 http://ports.ubuntu.com/ubuntu-ports noble-security/multiverse arm64 c-n-f Metadata [384 B]                                                                                                     
Fetched 14.7 MB in 8s (1751 kB/s)                                                                                                                                                                      
Reading package lists... Done
[INFO] 安装 snapd...
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  squashfs-tools
Suggested packages:
  zenity | kdialog
The following NEW packages will be installed:
  snapd squashfs-tools
0 upgraded, 2 newly installed, 0 to remove and 91 not upgraded.
Need to get 30.8 MB of archives.
After this operation, 122 MB of additional disk space will be used.
Get:1 http://ports.ubuntu.com/ubuntu-ports noble/main arm64 squashfs-tools arm64 1:4.6.1-1build1 [187 kB]
Get:2 http://ports.ubuntu.com/ubuntu-ports noble-updates/main arm64 snapd arm64 2.71+ubuntu24.04 [30.6 MB]
Fetched 30.8 MB in 0s (71.0 MB/s)
Selecting previously unselected package squashfs-tools.
(Reading database ... 186949 files and directories currently installed.)
Preparing to unpack .../squashfs-tools_1%3a4.6.1-1build1_arm64.deb ...
Unpacking squashfs-tools (1:4.6.1-1build1) ...
Selecting previously unselected package snapd.
Preparing to unpack .../snapd_2.71+ubuntu24.04_arm64.deb ...
Unpacking snapd (2.71+ubuntu24.04) ...
Setting up squashfs-tools (1:4.6.1-1build1) ...
Setting up snapd (2.71+ubuntu24.04) ...
Created symlink /etc/systemd/system/multi-user.target.wants/snapd.apparmor.service → /usr/lib/systemd/system/snapd.apparmor.service.
Created symlink /etc/systemd/system/multi-user.target.wants/snapd.autoimport.service → /usr/lib/systemd/system/snapd.autoimport.service.
Created symlink /etc/systemd/system/multi-user.target.wants/snapd.core-fixup.service → /usr/lib/systemd/system/snapd.core-fixup.service.
Created symlink /etc/systemd/system/multi-user.target.wants/snapd.recovery-chooser-trigger.service → /usr/lib/systemd/system/snapd.recovery-chooser-trigger.service.
Created symlink /etc/systemd/system/multi-user.target.wants/snapd.seeded.service → /usr/lib/systemd/system/snapd.seeded.service.
Created symlink /etc/systemd/system/cloud-final.service.wants/snapd.seeded.service → /usr/lib/systemd/system/snapd.seeded.service.
Created symlink /etc/systemd/system/multi-user.target.wants/snapd.service → /usr/lib/systemd/system/snapd.service.
Created symlink /etc/systemd/system/timers.target.wants/snapd.snap-repair.timer → /usr/lib/systemd/system/snapd.snap-repair.timer.
Created symlink /etc/systemd/system/sockets.target.wants/snapd.socket → /usr/lib/systemd/system/snapd.socket.
Created symlink /etc/systemd/system/final.target.wants/snapd.system-shutdown.service → /usr/lib/systemd/system/snapd.system-shutdown.service.
snapd.failure.service is a disabled or a static unit, not starting it.
snapd.gpio-chardev-setup.target is a disabled or a static unit, not starting it.
snapd.mounts.target is a disabled or a static unit, not starting it.
snapd.snap-repair.service is a disabled or a static unit, not starting it.
Processing triggers for dbus (1.14.10-4ubuntu4.1) ...
Processing triggers for man-db (2.12.0-4build2) ...
[INFO] 启用 snapd 服务...
[INFO] 更新环境变量...
[INFO] 等待 snapd 服务就绪...
[INFO] 查询 snap 版本...
[OK] Snap 版本: snap    2.71+ubuntu24.04

========================================
       步骤 3/5: 安装 LXD
========================================

[INFO] 创建必要的系统目录...
[INFO] 安装 LXD (Snap)...
2025-10-21T22:26:59Z INFO Waiting for automatic snapd restart...
lxd 6.5-ccdfb39 from Canonical✓ installed
[INFO] 更新环境变量...
[INFO] 验证 LXD 安装...

========================================
       步骤 4/5: 优化配置
========================================

[INFO] 配置性能优化...
[INFO] 重启 LXD 服务...
Restarted.
[INFO] 等待 LXD 服务就绪...

[OK] LXD 安装完成！
  LXD 版本: 6.5
  LXC 版本: 6.5
  性能优化: 已关闭调试日志

========================================
      步骤 5/5: 初始化 LXD
========================================

[WARN] 请按照提示配置 LXD：
  - 存储后端推荐: lvm / btrfs / zfs (因系统或喜好而异)
  - 网络配置可使用默认值

Would you like to use LXD clustering? (yes/no) [default=no]: 
Do you want to configure a new storage pool? (yes/no) [default=yes]: 
Name of the new storage pool [default=default]: 
Name of the storage backend to use (zfs, btrfs, ceph, dir, lvm, powerflex, pure) [default=zfs]: lvm 
Create a new LVM pool? (yes/no) [default=yes]: 
Would you like to use an existing empty block device (e.g. a disk or partition)? (yes/no) [default=no]: 
Size in GiB of the new loop device (1GiB minimum) [default=14GiB]: 60
Would you like to connect to a MAAS server? (yes/no) [default=no]: 
Would you like to create a new local network bridge? (yes/no) [default=yes]: 
What should the new bridge be called? [default=lxdbr0]: 
What IPv4 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
What IPv6 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
Would you like the LXD server to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes]: 
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]: 

[OK] LXD 初始化完成！

[INFO] 验证 LXD 配置...
+------------+----------+---------+-----------------+--------------------------+-------------+---------+---------+
|    NAME    |   TYPE   | MANAGED |      IPV4       |           IPV6           | DESCRIPTION | USED BY |  STATE  |
+------------+----------+---------+-----------------+--------------------------+-------------+---------+---------+
| docker0    | bridge   | NO      |                 |                          |             | 0       |         |
+------------+----------+---------+-----------------+--------------------------+-------------+---------+---------+
| enP21560s1 | physical | NO      |                 |                          |             | 0       |         |
+------------+----------+---------+-----------------+--------------------------+-------------+---------+---------+
| eth0       | physical | NO      |                 |                          |             | 0       |         |
+------------+----------+---------+-----------------+--------------------------+-------------+---------+---------+
| lxdbr0     | bridge   | YES     | 10.201.139.1/24 | fd42:44c7:f6c8:884::1/64 |             | 1       | CREATED |
+------------+----------+---------+-----------------+--------------------------+-------------+---------+---------+
[OK] 网络配置正常
+---------+--------+--------------------------------------------+-------------+---------+---------+
|  NAME   | DRIVER |                   SOURCE                   | DESCRIPTION | USED BY |  STATE  |
+---------+--------+--------------------------------------------+-------------+---------+---------+
| default | lvm    | /var/snap/lxd/common/lxd/disks/default.img |             | 1       | CREATED |
+---------+--------+--------------------------------------------+-------------+---------+---------+
[OK] 存储池配置正常

[OK] LXD 安装并初始化完成！

[OK] 详细教程: https://github.com/xkatld/zjmf-lxd-server/wiki
~~~