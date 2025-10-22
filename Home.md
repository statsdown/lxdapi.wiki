请详细参考本教程以免出现错误。

**注**：
- 所有测试开发环境均在Debian12/13-Ubuntu24/25下LXD5.21/6.5下通过测试
- 本程序基于Ubuntu/Debian最新系统开发，部署请优先使用最新的纯净镜像

[【完整部署流程视频-v1.0.2】 ](https://www.bilibili.com/video/BV1NYs8zzEyx/?share_source=copy_web&vd_source=9192f4d25f42c5ef27ebc3fea5de9588)

[一、安装LXD](https://github.com/xkatld/zjmf-lxd-server/wiki/%E4%B8%80%E3%80%81%E5%AE%89%E8%A3%85LXD)

安装脚本
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxd.sh)
~~~

[二、安装或构建镜像](https://github.com/xkatld/zjmf-lxd-server/wiki/%E4%BA%8C%E3%80%81%E5%AE%89%E8%A3%85%E6%88%96%E6%9E%84%E5%BB%BA%E9%95%9C%E5%83%8F)

安装脚本
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxdimages.sh)
~~~

[三、安装GO后端](https://github.com/xkatld/zjmf-lxd-server/wiki/%E4%B8%89%E3%80%81%E5%AE%89%E8%A3%85GO%E5%90%8E%E7%AB%AF)

安装脚本
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxdapi.sh) -v v1.0.2
~~~

[四、安装节点监控面板](https://github.com/xkatld/zjmf-lxd-server/wiki/%E4%BA%94%E3%80%81%E5%AE%89%E8%A3%85%E8%8A%82%E7%82%B9%E7%9B%91%E6%8E%A7%E9%9D%A2%E6%9D%BF)

安装脚本
~~~
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-lxd-server/refs/heads/main/install/lxdweb.sh) -v v1.0.2
~~~

[五、配置魔方插件](https://github.com/xkatld/zjmf-lxd-server/wiki/%E5%9B%9B%E3%80%81%E9%85%8D%E7%BD%AE%E9%AD%94%E6%96%B9%E6%8F%92%E4%BB%B6)

[六、常见问题](https://github.com/xkatld/zjmf-lxd-server/wiki/%E5%85%AD%E3%80%81%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

由于文本描述始终有限,插件和服务端本身免费使用,暂时本人不提供免费部署服务。有尝部署30-100,有意或者咨询联系微信号：fsynetcom