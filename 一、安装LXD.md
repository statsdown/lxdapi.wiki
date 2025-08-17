#### 1.一键命令：
~~~
wget https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/lxdinstall.sh
bash lxdinstall.sh
~~~
**这边注意了，储存必须zfs，然后硬盘大小自行设置，或者使用lxd init --auto自动配置。**


#### 2.日志参考：
~~~
root@ubuntu:~# wget https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/lxdinstall.sh
--2025-08-17 18:53:07--  https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/lxdinstall.sh
Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 185.199.110.133, 185.199.111.133, 185.199.108.133, ...
Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|185.199.110.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 4947 (4.8K) [text/plain]
Saving to: ‘lxdinstall.sh’

lxdinstall.sh                 100%[================================================>]   4.83K  --.-KB/s    in 0s      

2025-08-17 18:53:07 (80.5 MB/s) - ‘lxdinstall.sh’ saved [4947/4947]

root@ubuntu:~# bash lxdinstall.sh 
================================================
           LXD 自动安装脚本
        支持 Debian 和 Ubuntu 系统
================================================

[INFO] 检查操作系统...
[SUCCESS] 检测到Ubuntu系统 - 版本: 25.04
[INFO] 检查系统架构...
[SUCCESS] 检测到ARM64架构
[INFO] 更新软件包源...
Hit:1 http://ports.ubuntu.com/ubuntu-ports plucky InRelease
Hit:2 http://ports.ubuntu.com/ubuntu-ports plucky-updates InRelease
Hit:3 http://ports.ubuntu.com/ubuntu-ports plucky-backports InRelease
Hit:4 http://ports.ubuntu.com/ubuntu-ports plucky-security InRelease
4 packages can be upgraded. Run 'apt list --upgradable' to see them.
[SUCCESS] 软件包源更新完成
[INFO] 检查snapd安装状态...
[SUCCESS] snapd已安装
snap    2.68.5+ubuntu25.04.2
snapd   2.68.5+ubuntu25.04.2
series  16
ubuntu  25.04
kernel  6.14.0-1011-oracle
[INFO] 检查LXD安装状态...
[INFO] 通过snap安装LXD...
2025-08-17T18:53:25+08:00 INFO Waiting for automatic snapd restart...
lxd (5.21/stable) 5.21.3-c5ae129 from Canonical✓ installed
[SUCCESS] LXD安装完成
[INFO] 配置LXD用户组...
[WARNING] 无法确定当前用户，请手动将用户添加到lxd组: usermod -aG lxd [username]
[INFO] LXD版本信息：
5.21.3 LTS

[INFO] LXD详细信息：
    - lxcfs.pidfd: Start per-container process tracking [default=false]
    - lxcfs.loadavg: Start tracking per-container load average
tracking:     5.21/stable
refresh-date: today at 18:53 CST
installed:          5.21.3-c5ae129            (33105) 108MB -

[SUCCESS] === LXD安装完成! ===

[INFO] 下一步操作：

1. 初始化LXD:
   lxd init

2. 或使用自动配置初始化:
   lxd init --auto

[WARNING] 注意: 如果您不是root用户，请确保已退出并重新登录以使lxd组权限生效

[SUCCESS] 脚本执行完成!
root@ubuntu:~# lxd init
Would you like to use LXD clustering? (yes/no) [default=no]: 
Do you want to configure a new storage pool? (yes/no) [default=yes]: 
Name of the new storage pool [default=default]: 
Name of the storage backend to use (lvm, powerflex, zfs, btrfs, ceph, dir) [default=zfs]: 
Create a new ZFS pool? (yes/no) [default=yes]: 
Would you like to use an existing empty block device (e.g. a disk or partition)? (yes/no) [default=no]: 
Size in GiB of the new loop device (1GiB minimum) [default=29GiB]: 120
Would you like to connect to a MAAS server? (yes/no) [default=no]: 
Would you like to create a new local network bridge? (yes/no) [default=yes]: 
What should the new bridge be called? [default=lxdbr0]: 
What IPv4 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
What IPv6 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
Would you like the LXD server to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes]: 
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]: 
~~~