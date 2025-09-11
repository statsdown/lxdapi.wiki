### 1.一键命令
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/goinstall.sh) -v v1.0.0-beta.5
~~~
**注**：

安装过程中只需要提供公网IP和一串随机哈希即可,

自行更改版本号`-v v1.0.0-beta.5`,

使用`-v v1.0.0-beta.5 -f`可强制覆盖并更新，

使用`-d`可强制删除服务记得自行备份。

### 2.日志参考
~~~
# 执行脚本
root@ubuntu:~# bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/goinstall.sh) -v v1.0.0-beta.1
Hit:1 http://ports.ubuntu.com/ubuntu-ports plucky InRelease
Hit:2 http://ports.ubuntu.com/ubuntu-ports plucky-updates InRelease
Hit:3 http://ports.ubuntu.com/ubuntu-ports plucky-backports InRelease
Hit:4 http://ports.ubuntu.com/ubuntu-ports plucky-security InRelease
2 packages can be upgraded. Run 'apt list --upgradable' to see them.
curl is already the newest version (8.12.1-3ubuntu1).
wget is already the newest version (1.24.5-2ubuntu1).
unzip is already the newest version (6.0-28ubuntu6).
openssl is already the newest version (3.4.1-1ubuntu3).
xxd is already the newest version (2:9.1.0967-1ubuntu4).
systemd is already the newest version (257.4-1ubuntu3.1).
Summary:                    
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 2

# 自定义配置/回车默认
外网IP [137.131.244.135]: 
API Hash [B69FE4589D2FC089]: 
Created symlink '/etc/systemd/system/multi-user.target.wants/lxdapi.service' → '/etc/systemd/system/lxdapi.service'.

[OK] 安装/升级完成
数据目录: /opt/lxdapi
外网IP: 137.131.244.135
API Hash: B69FE4589D2FC089

# 判断是否启动
服务状态信息:
● lxdapi.service - lxdapi-xkatld
     Loaded: loaded (/etc/systemd/system/lxdapi.service; enabled; preset: enabled)
     Active: active (running) since Sat 2025-08-23 06:30:54 CST; 27ms ago
 Invocation: ec58edda4a8a4a3ea36a7911756a55ef
   Main PID: 36659 (lxdapi-arm64)
      Tasks: 5 (limit: 21445)
     Memory: 1.2M (peak: 1.5M)
        CPU: 14ms
     CGroup: /system.slice/lxdapi.service
             └─36659 /opt/lxdapi/lxdapi-arm64

Aug 23 06:30:54 ubuntu systemd[1]: Started lxdapi.service - lxdapi-xkatld.

~~~

### 3.再次判断是否启动成功
浏览器输入IP+8080端口
~~~
{
  "description": "魔方财务系统专用LXD容器管理后端",
  "docs": "/swagger/index.html",
  "github": "https://github.com/xkatld/zjmf-lxd-server",
  "lxd_version": "5.21.3",
  "system": {
    "arch": "arm64",
    "distribution": "Ubuntu 25.04",
    "kernel": "6.14.0-1011-oracle",
    "os": "linux",
    "summary": "Ubuntu 25.04 (arm64) 6.14.0-1011-oracle"
  },
  "version": "1.0.0"
}
~~~