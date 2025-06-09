## **在 Debian 12 上安装和配置 LXD (APT 方式)**

本指南将引导您使用 `apt` 包管理器，在全新的 Debian 12 服务器上完成 LXD 的安装与基础配置，为部署 `zjmf-lxd-server` 服务做好准备。

### **步骤 1: 更新系统**

首先，确保您的系统软件包是最新版本。

```bash
sudo apt update && sudo apt upgrade -y
```

### **步骤 2: 使用 APT 安装 LXD**

直接使用 `apt` 命令安装 LXD 软件包及其依赖。

```bash
sudo apt install lxd -y
```

### **步骤 3: 将用户添加到 `lxd` 用户组**

为了能以普通用户身份直接执行 `lxc` 命令而无需每次都输入 `sudo`，您需要将当前用户添加到 `lxd` 组。

```bash
sudo usermod -a -G lxd $USER
```
**重要提示**: 为了使组员身份变更生效，您需要**退出当前 SSH 会话并重新登录**，或者在新 shell 中执行 `newgrp lxd`。

### **步骤 4: 初始化 LXD**

安装完成后，需要对 LXD 进行初始化配置。此过程将创建您的第一个存储池和网络。

运行以下命令启动交互式配置向导：

```bash
sudo lxd init
```

接下来，向导会提出一系列问题。对于 `zjmf-lxd-server` 项目，您可以参考下表中的推荐配置进行回答（直接按回车键即可选择默认值）。

| 问题 | 推荐回答 | 说明 |
| :--- | :--- | :--- |
| `Would you like to use LXD clustering?` | `no` (默认) | 单机服务，无需集群。 |
| `Do you want to configure a new storage pool?` | `yes` (默认) | 需要存储池来存放容器。 |
| `Name of the new storage pool` | `default` (默认) | 与项目配置保持一致，简化后续步骤。 |
| `Name of the storage backend to use` | `zfs` (默认) 或 `dir` | 推荐使用功能强大的 `zfs`，或选择最简单的 `dir`。 |
| `Create a new ZFS pool?` | `yes` (默认) | (如果选择 zfs) |
| `Would you like to use an existing block device?` | `no` (默认) | 使用基于文件的 loop device，最简单。 |
| `Size in GiB of the new loop device` | `30` (示例) | 根据您的需求输入磁盘空间大小 (单位GB)。 |
| `Would you like to connect to a MAAS server?` | `no` (默认) | 无需连接 MAAS。 |
| `Would you like to create a new network bridge?` | `yes` (默认) | 需要网络为容器提供连接。 |
| `What should the new bridge be called?` | `lxdbr0` (默认) | 与项目配置保持一致，简化后续步骤。 |
| `What IPv4 address should be used?` | `auto` (默认) | 自动配置。 |
| `What IPv6 address should be used?` | `auto` (默认) | 自动配置。 |
| `Would you like the LXD server to be available over the network?` | `no` (默认) | 更安全，后端服务在本地调用 LXD。 |
| `Would you like stale cached images to be updated automatically?` | `yes` (默认) | 保持镜像为最新。 |
| `Would you like a YAML preseed to be printed?` | `no` (默认) | 无需打印配置。 |

完成以上步骤后，LXD 将根据您的选择完成初始化。

### **步骤 5: 验证安装**

您可以使用以下命令来验证 LXD 是否已正确安装和配置。

* **查看 LXD 版本**:
    ```bash
    lxc --version
    ```

* **列出存储池**:
    ```bash
    lxc storage list
    ```
    您应该能看到名为 `default` 的存储池。

* **列出网络**:
    ```bash
    lxc network list
    ```
    您应该能看到名为 `lxdbr0` 的网络桥接器。