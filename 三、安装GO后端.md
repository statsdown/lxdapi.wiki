### 1.一键命令
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxdapi.sh) -v v1.0.0-beta.10
~~~
**注**：

安装过程中只需要提供公网IP和一串随机哈希即可,

自行更改版本号`-v v1.0.0-beta.10`,

使用`-v v1.0.0-beta.10 -f`可强制覆盖并更新，

使用`-d`可强制删除服务记得自行备份。

### 2.参考

视频教程：https://www.bilibili.com/video/BV1cGpczCEwJ/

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