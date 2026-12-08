# RTT、GDB 与 SWO

入口：工具栏 **RTT/GDB**。页面分为 RTT 终端、GDB Server、CoreSight / SWO 三个标签。

[![调试服务页签和 RTT 关键操作](images/debug.png)](images/debug.png)

## 准备条件

先在 [DAP](dap.md) 连接目标。RTT 需要固件集成 SEGGER RTT，控制块位于可访问的 RAM；SWO 需要目标和探针支持、正确接线以及一致的核心时钟和输出波特率。

## RTT 操作

1. 按图①选择“RTT 终端”。图②填写真实 RAM 扫描起始与大小，或直接填写已知控制块地址。
2. 点击图③“扫描并启动 RTT”。成功后选择读取 Up 通道，查看“目标 → 主机”的文本或 HEX。
3. 选择写入 Down 通道，在发送区输入文本或勾选 HEX 输入字节，点击图④发送。
4. 结束时停止 RTT；更换控制块或固件后重新扫描。普通日志无需 UART，但仍依赖目标 RAM 与 SWD 通信。

## GDB Server 操作

切换 GDB Server 标签，设置端口并启动服务。默认仅本机访问；在匹配架构的 GDB 中：

```gdb
file firmware.elf
target extended-remote 127.0.0.1:3333
monitor reset halt
break main
continue
```

端口以页面实际设置为准。断点与观察点受硬件槽位数量限制。Flash 下载使用 DAP 烧录；当前 GDB 服务不提供 vFlash 下载，不能把 GDB 的 load 当成已完成 FLM 烧录。

## CoreSight / SWO 操作

切换 CoreSight / SWO，核对目标核心时钟、SWO 波特率、Stimulus 掩码和显示模式，启动接收后检查输出。没有匹配硬件或目标没有输出时不会自动出现 trace 数据。

## 结果判断与排错

- **RTT 找不到控制块：** 检查固件是否初始化 RTT、RAM 范围是否正确，CPU 是否在运行。
- **无输出：** 确认 Up 通道和固件实际写入通道一致；发送使用 Down 通道。
- **GDB 连接失败：** 检查目标状态、监听端口和其他调试客户端是否占用。
- **资源忙碌：** 先停止独占 DAP 的 MCU 采样、烧录或 Keil 桥接。
- **SWO 乱码：** 核对目标时钟、输出速率、接线和显示模式。
