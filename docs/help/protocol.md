# 自定义协议解析

入口：**工具 → 自定义协议解析…**。也可通过 `studio_open {"page":"protocol"}` 或 `DapStudio.exe --protocol` 打开。`--protocol-demo` 会解析内置示例字节，不连接设备。

[![离线字节和数据流分段重组的解析实测](images/protocol.png)](images/protocol.png)

## 开始使用

1. 使用内置示例，或打开自己的协议 JSON，在编辑器中修改定义。点击“应用协议”校验并启用；更换已应用定义前会确认清空已有结果。错误定义不会替换原解析器。
2. 离线使用“追加 HEX 数据”，允许分多次追加同一帧。内置示例 `AA 55 FA 00 E4 0C 6F C0` 应得到温度 25 °C、电压 3.3 V。
3. 实时使用先在来源页启动通信，然后填写单一主题，例如 `serial/rx`、`rtt/up/0` 或 `network/rx`，点击“开始实时解析”。订阅只接收新数据，不补读历史，不主动打开设备。
4. 选中帧查看原始 HEX、每个字段的原始值和结果；点击“导出结果”保存当前保留帧、实际应用的定义、错误与丢失统计。协议定义与结果分别保存为 JSON。

实时解析期间，先停止才能应用定义或追加离线数据；停止保留结果并丢弃未完成帧。关闭页签后实时订阅继续运行，重新打开可停止。来源断开、重连或切换设备时，请先停止解析再开始，避免把两次连接的半帧拼接。UDP 多个发送端共用网络主题时也应保证只有一个协议来源。

## 定义格式

```json
{
  "format": "dapstudio-protocol",
  "version": 1,
  "name": "温度与电压",
  "framing": {"type": "fixed", "syncHex": "AA 55", "size": 8, "maxFrameBytes": 4096},
  "checksum": {"type": "crc16_modbus", "from": 0, "endian": "little"},
  "fields": [
    {"name": "temperature", "offset": 2, "type": "int16", "endian": "little", "scale": 0.1, "unit": "°C"},
    {"name": "voltage", "offset": 4, "type": "uint16", "endian": "little", "scale": 0.001, "unit": "V"}
  ]
}
```

所有偏移从帧首字节起算，包括同步头。整数和浮点的 `endian` 为 `little` 或 `big`；默认小端。字段名称须唯一。数值换算为 `raw × scale + bias`，默认 scale=1、bias=0。

| 配置 | 含义 |
| --- | --- |
| `fixed` | `size` 为完整帧长度，包含同步头和校验尾部 |
| `length` | 配置 `lengthOffset`、`lengthBytes`（1/2/4）、`endian` 和 `lengthAdjustment`；完整帧长 = 无符号长度字段 + lengthAdjustment |
| `delimiter` | 配置 1～8 字节 `delimiterHex`；分隔符从帧结果中移除；不提供转义、COBS 或字节填充 |
| `syncHex` | 可选的同步头，最多 32 字节；噪声或校验失败时用于寻找后续帧 |
| `maxFrameBytes` | 默认 4096，最大 65536；限制长度字段和分隔符等待 |
| `checksum.type` | `none`、`crc16_modbus`、`sum8` 或 `xor8`；校验值放在帧末尾，分隔符之前 |
| `checksum.from` | 校验数据起点，默认 0；终点在校验字节之前。CRC16/MODBUS 初值 FFFF，多项式 A001，默认低字节在前 |
| `fields.type` | uint8/int8/uint16/int16/uint32/int32/uint64/int64、float32/float64、bytes、utf8、ascii |
| `fields.length` | 仅用于 bytes 或文本；0 或省略表示从 offset 到数据尾部，不包含校验尾部 |

未缩放的 64 位整数以十进制字符串导出，避免 JSON 数值精度丢失；缩放时使用浮点计算，`rawValue` 保留原始整数文本。浮点 NaN/Inf、无效编码或变长帧字段越界会标记字段错误并保留原始帧，不输出伪造数值。

## 容量与时间语义

定义文件上限 1 MiB、最多 64 个字段。解码器最多缓冲 256 KiB，订阅最多缓冲 1 MiB / 1024 个数据块，界面保留最近 1000 帧及约 8 MiB 结果；超大单帧仍会保留。淘汰、校验错误、长度错误和订阅丢失均显示计数。订阅发生缺口时丢弃未完成帧，避免跨缺口拼接。导出只包含当前保留记录，不能还原已淘汰数据。

数据块边界不是协议帧边界。结果时间为主机解析完成时间，数据流序号和时间对应完成该帧时读取的最后一个输入块，不能当作设备时间或硬件同步时间。无同步头时，任意字节流无法保证重新对齐，建议为有校验的二进制协议配置同步头。


工作台工程会保存编辑草稿、实际应用的定义、数据主题、离线输入和当前保留结果。载入前需停止实时订阅，载入后保持停止；不恢复未完成帧，新会话计数从零开始。
