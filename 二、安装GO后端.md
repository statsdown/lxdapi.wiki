### 1.一键命令
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/goinstall.sh) -v v1.0.0-beta.1
~~~
**注**：安装过程中只需要提供公网IP和一串随机哈希即可,自行更改版本号`-v v1.0.0-beta.1`,使用`-v v1.0.0-beta.1 -f`可强制覆盖并更新。

### 2.日志参考
~~~
root@ubuntu:~# wget https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/goinstall.sh
--2025-08-18 01:38:00--  https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/shell/goinstall.sh
Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 185.199.108.133, 185.199.110.133, 185.199.109.133, ...
Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|185.199.108.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 4205 (4.1K) [text/plain]
Saving to: ‘goinstall.sh’

goinstall.sh                  100%[================================================>]   4.11K  --.-KB/s    in 0s      

2025-08-18 01:38:00 (65.3 MB/s) - ‘goinstall.sh’ saved [4205/4205]

root@ubuntu:~# bash goinstall.sh
[INFO] 安装依赖...
Hit:1 http://ports.ubuntu.com/ubuntu-ports plucky InRelease
Hit:2 http://ports.ubuntu.com/ubuntu-ports plucky-updates InRelease
Hit:3 http://ports.ubuntu.com/ubuntu-ports plucky-backports InRelease
Hit:4 http://ports.ubuntu.com/ubuntu-ports plucky-security InRelease
4 packages can be upgraded. Run 'apt list --upgradable' to see them.
[OK] 依赖安装完成
[INFO] 下载程序...
[OK] 程序安装完成
外网IP [173.208.194.82]: 137.131.244.135
API Hash [384fde3636e6e01e0194d2976d8f26410af3e846e573379cb1a09e2f0752d8cc]: 384fde3636e6e01e0194d2976d8f26410af3e846e573379cb1a09e2f0752d8cc
[OK] 使用外网IP: 137.131.244.135
[OK] 使用API Hash: 384fde3636e6e01e0194d2976d8f26410af3e846e573379cb1a09e2f0752d8cc
[OK] 配置文件更新完成
Created symlink '/etc/systemd/system/multi-user.target.wants/zjmf-lxd-server.service' → '/etc/systemd/system/zjmf-lxd-server.service'.
[OK] 服务已启动

[OK] 安装/升级完成！
[INFO] 进程: lxdapi-arm64
[INFO] 目录: /opt/zjmf-lxd-server
[INFO] 配置: /opt/zjmf-lxd-server/config.yaml
[INFO] 访问: https://137.131.244.135:8080
~~~