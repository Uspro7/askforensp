# askforensp

> eNSP 的开箱即用虚拟机镜像

![Version](https://img.shields.io/badge/Version-0.0.1-blue)
![OS](https://img.shields.io/badge/OS-Windows%2010%20LTSC%202021-lightgrey)

## 〇、虚拟机配置

请在关机状态下，于 VMware 的 **「虚拟机设置 → 硬件 → 处理器 / 内存」** 中核对以下推荐配置：

| 配置项 | 推荐设置 | 备注 |
| :--- | :--- | :--- |
| **内存** | **8 GB** | 最低不低于 4 GB |
| **处理器数量** | **1** | 内核总数 4 |
| **每个处理器的内核数量** | **4** | - |

**虚拟化引擎（必须勾选以下两项）：**

- [x] **虚拟化 Intel VT-x/EPT 或 AMD-V/RVI**（即嵌套虚拟化）
- [x] **虚拟化 CPU 性能计数器**

---

## 一、关于本镜像

### 系统信息

* **操作系统**：US Windows 10 LTSC2021 Enterprise N
* **默认用户**：`Emulation`
* **默认密码**：`ensp777`

### 预配置与优化项

* **安全与防护**：
  * 已关闭 Windows Defender 实时防护及相关策略；
  * 已关闭域 / 专用 / 公用三个配置文件的 Windows 防火墙，并静音安全中心的防火墙关闭提醒；
  * 已关闭 SmartScreen 筛选器及 UAC 弹窗。
* **系统更新**：已彻底禁用 Windows Update 相关服务（`wuauserv`、`UsoSvc`、`WaaSMedicSvc` 等）、组策略自动更新及计划任务，冻结当前实验环境。
* **语言与编码**：已安装微软简体中文基础包与拼音输入法（`Win + 空格` 切换），并将非 Unicode 程序的系统区域设置切换为简体中文（`zh-CN` / 代码页 `936`），避免 GBK 中文工具出现乱码。
* **网络与远程**：
  * 已修复 NCSI 主动探测设置；
  * 已开启当前用户的远程桌面（RDP，默认监听端口 `3389`），可直接通过 `mstsc` 连接。
* **性能与精简**：
  * 已切换为高性能电源计划，关闭休眠、睡眠及快速启动（Fast Startup）；
  * 已禁用 Windows Search 索引、`SysMain` 及遥测服务以降低虚拟机后台磁盘 I/O 与内存占用。

---

## 二、关于 eNSP 以及依赖程序

* 已完成 **eNSP** 主程序及 3 个基础依赖软件（VirtualBox 5.x、Wireshark 等）的安装，所有路径均采用默认/纯英文目录，驱动已重启生效。
* eNSP 及相关依赖目前均已正常运行，可直接新建拓扑并启动设备。
* **USG6000V** 防火墙镜像已预导入完成，可直接拖入拓扑并启动使用。
  * **默认登录凭据**：用户名 `admin` / 密码 `Admin@123`

---

## 三、反馈

如遇问题或有改进建议，欢迎提交 Issue：

* **GitHub Issue**：[https://github.com/Uspro7/askforensp](https://github.com/Uspro7/askforensp)

---

`Ver0.0.1`
