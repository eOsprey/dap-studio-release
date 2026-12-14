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
  <a href="#功能一览">功能一览</a> · <a href="#协议支持范围">协议支持范围</a> · <a href="#快速开始">快速开始</a> ·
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

[自定义协议解析](docs/help/protocol.md)支持离线 HEX 及串口、RTT、网络数据流的组帧与字段解码；[Modbus 模拟从机](docs/help/modbus-slave.md)提供四类可编辑数据区、TCP 服务端与 RTU 从机，便于独立主站联调。

通过[工作台工程](docs/help/overview.md)保存常用设备配置，使用[自动测试序列](docs/help/sequence.md)进行构建、收发与断言，并用[联合录制](docs/help/streams.md)保留联调记录。遇到 Cortex-M 异常时，可从 **工具 → [MCU 故障分析中心](docs/help/debug.md)** 读取已暂停的现场或离线解析寄存器日志。

开发辅助工具包括 [ELF / AXF 固件空间分析](docs/help/space.md)（节占用、符号排行、基线差异及 JSON 报告）和 [计算工具箱](docs/help/calculator.md)（进制、字节序、CRC、定时器、波特率、分压和 ADC）。串口及 DAP 界面列表刷新在后台执行。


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

- **Windows 10/11 x64** 使用 `win64.exe` 安装包。**Apple Silicon Mac（macOS 15 及以上）** 请在提供 `macos-arm64.dmg` 的版本中下载测试版，打开后把应用拖入“应用程序”。Mac 包使用临时签名，未经 Apple 公证，系统可能阻止打开。在线更新仅适用于 Windows。
- Mac 版使用 HIDAPI 和 libusb，CMSIS-DAP 烧录、RTT 和 SWO 已接入模拟测试，USB 探针与目标板仍需实测。Keil 桥接、WCH-Link 和摄像头暂不可用。
- Windows 上 CMSIS-DAP v1 使用系统 HID 驱动，v2 Bulk 通常需要为对应的 **Bulk 接口**安装 WinUSB。复合设备的串口、U 盘等接口应保留原驱动。
- 无线 elaphureLink 需要兼容 v1.x 长度封装协议的固件，默认端口为 `3240`。
- CAN 硬件连接需要兼容的自定义 TCP 桥接端；EtherCAT 提供被动分析，实时抓包需 Npcap / WinPcap 兼容运行库。
- MQTT Broker 面向开发联调，采用单账号认证。逻辑分析仪、WCH-Link、SystemView 等工具的设备与验证范围以各自文档为准。

## 协议支持范围

DapStudio 按下表提供通信、解析或分析功能。这里的“支持”限定于列出的版本、角色和功能，不表示完整实现相关标准，也不表示已取得协议组织或设备厂商的符合性认证。连接条件、操作步骤与结果判断见各模块手册。

| 协议 / 数据格式 | 角色与支持能力 | 主要条件与限制 |
| --- | --- | --- |
| [CMSIS-DAP](docs/help/dap.md) | 主机端通过 v1 HID / v2 Bulk 连接探针，使用 SWD / JTAG 调试和烧录 | 需要兼容探针、正确接线及匹配器件的 Pack / FLM；支持探针协议不等于支持所有芯片。 |
| [SEGGER RTT / GDB RSP / SWO](docs/help/debug.md) | RTT Up / Down 通道读写、GDB Remote Server、CoreSight / ITM 分析 | RTT 需要目标固件中的控制块；断点 / 观察点受硬件槽位限制；当前 GDB 服务不提供 vFlash 下载。 |
| [TCP / UDP](docs/help/network.md) | 网络端点之间的原始数据收发 | 应用层报文格式由通信双方约定；连接或发送成功仍需结合对端实际接收结果判断。 |
| [MQTT 3.1.1](docs/help/mqtt.md) | 测试 Broker，支持 QoS 0/1/2、保留消息、遗嘱、持久会话、认证及 TLS | 面向开发联调，采用单账号认证；客户端须使用匹配的协议版本和安全配置。 |
| [Modbus RTU / TCP](docs/help/modbus.md) | 主站 / 客户端读写、轮询和地址扫描；功能码 01/02/03/04/05/06/15/16（十进制） | 地址使用 PDU 的 0 基地址；设备寄存器表、字节序和缩放需单独核对。 |
| [CAN / CAN-FD / CANopen](docs/help/can.md) | CAN 报文收发；EDS / DCF、PDO 与 SDO expedited / segmented 会话分析 | 实际收发需要自定义 TCP 桥接端；CANopen 为被动分析，不提供主站控制、SDO block 重组或 CANopen FD 分析。 |
| [EtherCAT](docs/help/ethercat.md) | 被动抓包、数据报解析、PCAP / PCAPNG 导入及 ESI / ENI XML 编辑 | 不提供主站控制；尚未提供 CoE / SoE / FoE / EoE 会话重组；XML 编辑不等于完整 XSD 校验。 |
| [VOFA+ 数据格式](docs/help/vofa.md) | FireWater / JustFloat 数据解析；RawData 原始字节查看 | 兼容相应数据格式，无需安装 VOFA+；RawData 不产生波形采样数据，普通日志不会自动变成数值波形。 |
| [SEGGER SystemView 事件流](docs/help/systemview.md) | RTT、UART、IP Recorder 采集及录制文件分析 | 目标需要输出兼容事件流；普通 RTT 日志不是 SystemView 数据，统计结果受事件缺失和目标时钟配置影响。 |
| [YMODEM](docs/help/ymodem.md) | 独立串口文件发送 / 接收，使用 CRC16 和 1K 数据块 | 对端须进入匹配的传输模式；文件传输完成不等于 Bootloader 已完成烧录和启动。 |
| [UART / SPI / I²C / SWD 等波形解码](docs/help/logic.md) | 对逻辑分析仪采集的数字波形进行协议分析 | 解码依赖采样率、通道和协议参数；采集能力由所选 WCH / LA2016 后端决定。 |
| [MCP](docs/help/mcp.md) / [数据流](docs/help/streams.md) | Streamable HTTP MCP 工具调用；带令牌认证的数据流订阅 | 工具以实际能力查询结果为准；数据流 TCP 封装为 DapStudio 自定义协议，订阅本身不启动采集。 |

表中的标准协议、第三方数据格式和 DapStudio 自定义接口分别按对应文档实现，不能因使用同一传输方式就视为相互兼容。例如，自定义 CAN TCP 桥接不能直接替代任意 USB-CAN 厂商协议；MCU 定时采样的 DSP1 是 DapStudio 自定义格式，与 SEGGER RTT-Plus 不兼容。

**验证范围：** 演示数据、模拟回环和离线解析测试用于验证相应的软件行为，不能代替实机通信或标准符合性测试。设备兼容性应结合应用版本、设备型号、固件版本、连接参数和实际收发结果判断；未列明的设备与扩展能力不作兼容性承诺。

**名称与许可：** 协议、产品和厂商名称用于标识通信对象、数据格式及兼容范围，不表示官方授权、合作或背书。第三方代码、运行库、目标端 SDK、驱动及器件包的许可需分别核对；协议支持表不授予这些软件的使用或再分发许可。已包含组件及安装包声明见[第三方组件说明](third_party/THIRD_PARTY_NOTICES.md)和[分发许可说明](packaging/THIRD-PARTY.md)。

**规范与格式参考：** [Arm CMSIS-DAP](https://arm-software.github.io/CMSIS-DAP/latest/index.html) · [OASIS MQTT 3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html) · [Modbus 规范与实现指南](https://www.modbus.org/modbus-specifications) · [CiA CANopen SDO](https://www.can-cia.org/can-knowledge/sdo-protocol) · [Beckhoff EtherCAT 数据报](https://infosys.beckhoff.com/content/1033/tc3_io_intro/1257993099.html) · [SEGGER SystemView](https://www.segger.com/products/development-tools/systemview/) · [VOFA+ FireWater](https://www.vofa.plus/docs/learning/dataengines/firewater/) / [JustFloat](https://www.vofa.plus/docs/learning/dataengines/justfloat/)。这些资料说明协议或格式本身，DapStudio 的实现范围以上表和模块手册为准。

## 快速开始

### 运行应用

从 [GitHub 发布仓库](https://github.com/eOsprey/dap-studio-release/releases/latest)下载对应平台的安装包。Mac 测试版文件名以 `-macos-arm64.dmg` 结尾，早期版本仅提供 Windows 下载。该仓库同时提供中英文项目介绍和图文使用手册，下载无需访问私有源码仓库。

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

本仓库提供 DapStudio 的 Windows 和 macOS 下载与使用说明。项目许可尚未单独授予；第三方组件遵循各自许可，安装包中附有完整声明与许可文本。

[Third-party notices](third_party/THIRD_PARTY_NOTICES.md) · [Windows](packaging/THIRD-PARTY.md) · [macOS](packaging/THIRD-PARTY-macOS.md)
