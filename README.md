<p align="center"><img src="docs/assets/dapstudio.svg" alt="DapStudio" width="112"></p>

<h1 align="center">DapStudio</h1>

<p align="center">面向嵌入式开发的调试、烧录与协议分析工作台</p>

<p align="center">
  <img src="docs/assets/badge-windows.svg" alt="Windows 10 / 11 x64">
  <img src="docs/assets/badge-qt.svg" alt="Qt 6.8">
  <img src="docs/assets/badge-cpp.svg" alt="C++20">
  <img src="docs/assets/badge-cmake.svg" alt="CMake / Ninja">
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="#功能一览">功能一览</a> · <a href="#快速开始">快速开始</a> ·
  <a href="#使用手册">文档</a>
</p>

DapStudio 将 CMSIS-DAP 烧录与调试、串口和网络通信、实时波形、逻辑分析及自动化接口整合到一个 Qt 桌面应用中。各工具按需打开为独立页签，适用于固件开发、设备联调和实验台数据分析。

## 界面预览

[![DAP 连接与烧录工作台操作图解](docs/help/images/dap.png)](docs/help/images/dap.png)

<details>
<summary>查看 SystemView 实时分析界面</summary>

[![SystemView 实时分析操作图解](docs/help/images/systemview.png)](docs/help/images/systemview.png)

</details>

以上为随程序提供的操作图解。空列表和未连接状态用于说明布局，不代表已连接硬件或完成采集。

## 功能一览

| 工具 | 主要能力 |
| --- | --- |
| <img src="src/assets/toolbar/burn.svg" width="24" alt=""> **DAP 烧录** | CMSIS-DAP v1 HID / v2 Bulk、SWD / JTAG、USB / elaphureLink 接入；BIN、Intel HEX、ELF32 固件；擦除、编程与回读校验。 |
| <img src="src/assets/toolbar/pack.svg" width="24" alt=""> **Pack / FLM** | 在线器件搜索、CMSIS-Pack 导入、独立 FLM、多 Flash 算法路由、多镜像烧录与选项字节配置。 |
| <img src="src/assets/toolbar/debug.svg" width="24" alt=""> **RTT / GDB / SWO** | RTT 多通道终端、GDB Remote Server、寄存器与内存访问、硬件断点、观察点及 CoreSight / ITM 分析。 |
| <img src="src/assets/toolbar/chip-id.svg" width="24" alt=""> **WCH-Link / Keil** | 独立 WCH-Link 页提供 CH32H417 烧录与调试；Keil 虚拟调试器可共享 DapStudio 管理的探针。 |
| <img src="src/assets/toolbar/serial.svg" width="24" alt=""> **串口 / YMODEM** | 文本与 HEX 收发、时间戳、虚拟串口代理抓包与 YMODEM 文件传输。 |
| <img src="src/assets/toolbar/network.svg" width="24" alt=""> **TCP / UDP / MQTT** | TCP / UDP 客户端与服务器；MQTT 3.1.1 测试 Broker，支持 QoS 0/1/2、保留消息、遗嘱、持久会话、认证与 TLS。 |
| <img src="src/assets/toolbar/modbus.svg" width="24" alt=""> **Modbus** | RTU / TCP 点位管理、寄存器与线圈读写、轮询、地址扫描和 CSV 配置导入导出。 |
| <img src="src/assets/toolbar/can.svg" width="24" alt=""> **CAN / CANopen** | CAN / CAN-FD 报文、过滤与记录，EDS / DCF 字典及 PDO / SDO 分析；模拟回环与自定义 TCP 桥接接口。 |
| <img src="src/assets/toolbar/ethercat.svg" width="24" alt=""> **EtherCAT** | 被动抓包、PCAP / PCAPNG 离线分析及 ESI / ENI XML 编辑。 |
| <img src="src/assets/toolbar/vofa.svg" width="24" alt=""> **示波器** | 串口 / TCP / UDP / RTT 波形，FireWater / JustFloat / RawData、ELF / AXF 变量采样、Watch 读写与 CSV 导出。 |
| <img src="src/assets/toolbar/logic-analyzer.svg" width="24" alt=""> **逻辑分析仪** | 兼容设备的数字信号采集、波形查看与协议解码。 |
| <img src="src/assets/toolbar/systemview.svg" width="24" alt=""> **SystemView** | 多核任务与中断时间轴、运行统计、日志、Data Sample、Marker、Heap 分析与录制文件解析。 |
| <img src="src/assets/toolbar/camera.svg" width="24" alt=""> **摄像头** | 预览、PNG 拍照、无音频 MP4 录像，以及连续、动态或本地目标识别触发的循环存储。 |
| <img src="src/assets/toolbar/firmware-merge.svg" width="24" alt=""> **固件工具** | 固件合并、比较与多镜像布局配置。 |
| <img src="src/assets/toolbar/mcp.svg" width="24" alt=""> **MCP / 数据流** | 标准 Streamable HTTP MCP、工具发现、工程构建与设备操作，以及带令牌认证的 TCP 数据流订阅。 |

### 设备与使用范围

- 当前开发与验证环境为 **Windows 10/11 x64**，仓库包含 Windows 专用依赖与构建脚本。
- CMSIS-DAP v1 使用系统 HID 驱动；v2 Bulk 通常需要为对应的 **Bulk 接口**安装 WinUSB。复合设备的串口、U 盘等接口应保留原驱动。
- 无线 elaphureLink 需要兼容 v1.x 长度封装协议的固件，默认端口为 `3240`。
- CAN 硬件连接需要兼容的自定义 TCP 桥接端；EtherCAT 提供被动分析，实时抓包需 Npcap / WinPcap 兼容运行库。
- MQTT Broker 面向开发联调，采用单账号认证。逻辑分析仪、WCH-Link、SystemView 等工具的设备与验证范围以各自文档为准。

## 快速开始

### 运行应用

从 [GitHub 发布仓库](https://github.com/eOsprey/dap-studio-release/releases/latest)下载 Windows x64 安装包。该仓库同时提供中英文项目介绍和图文使用手册，下载无需访问私有源码仓库。

如已取得 Windows 安装包，安装后从开始菜单打开 DapStudio。便携目录和本机 Debug 目录中可直接运行 `DapStudio.exe`，请保留同目录的 DLL、模型及 Qt 插件目录。

从工具栏或“工具”菜单打开所需页面；按 **F1** 打开内置图文手册。可先浏览页面和离线文件，再按对应工具说明连接硬件。

### 第一次烧录

1. 连接目标板供电、GND 与调试线，在 **DAP** 页面刷新并连接探针。
2. 在 **Pack** 页面搜索并安装支持包，或导入本地 `.pack` / `.FLM`，选择与实际芯片完整料号一致的器件。
3. 打开或拖入 BIN / HEX / ELF 固件，核对地址、Flash 算法与擦除、校验选项。
4. 点击烧录，按确认提示执行，并检查最终日志与回读校验结果。

器件 ID 通常只能识别架构或芯片家族，不能代替完整料号核对。接线和算法初步检查可使用 MCP `pack_test`（仅调用 `Init/UnInit`，不擦除或编程）；详见 [DAP 图文指南](docs/help/dap.md)和 [Flash 联调说明](docs/help/dap.md)。

### 接入 MCP

打开 **MCP** 页面启动服务并生成客户端配置。默认端点为 `http://127.0.0.1:9527/mcp`，通过 `studio_capabilities` 查询当前工具目录。设备写入、擦除和工程构建等受本机授权策略控制；配置方法与示例见 [MCP 服务](docs/help/mcp.md)。

## 使用手册

[图文操作手册（中文）](docs/help/overview.md) · [软件下载](https://github.com/eOsprey/dap-studio-release/releases/latest)

## 许可与第三方组件

本仓库提供 DapStudio 的 Windows 安装包与使用说明。项目许可尚未单独授予；第三方组件遵循各自许可，安装包中附有完整声明与许可文本。

[Third-party notices](third_party/THIRD_PARTY_NOTICES.md) · [Distribution notices](packaging/THIRD-PARTY.md)
