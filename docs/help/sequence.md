# 自动测试序列

入口：**工具 → 自动测试序列…**。用于将已有工具调用按顺序执行，并检查通信或变量结果。不需要启动 MCP HTTP 服务，也不需要访问令牌。

[![TCP 循环、条件分支与跨步骤变量实测](images/sequence.png)](images/sequence.png)

## 使用顺序

1. 点击“新建示例”“流程示例”或“打开序列”，在“可视化流程”树中编辑；“JSON”页可继续编辑原始文件，两页保持同步。
2. 点击“校验”检查所有步骤及参数。校验不会连接设备或发送命令；设备状态等运行条件仍在执行时检查。
3. 点击“运行”，在表格查看结果，点击某行查看参数、实际结果和错误。任一步失败或超时后不再执行后续步骤，并弹出错误原因。
4. 完成后点击“导出报告”保存 JSON。运行中也可导出当前进度。

危险操作逐步沿用本机确认及已有自动授权设置。等待确认也计入步骤超时；停止或超时会拒绝尚未批准的确认。不会自动开启授权，不会绕过资源占用检查。

## 可视化编排与变量

选择步骤类型后点击“添加步骤”，通过表单填写工具、参数、超时、断言或结果提取。文本参数不需要 JSON 引号，数字和布尔值可直接选择类型；对象、数组参数仍可填写对应 JSON 值。双击步骤或点击“编辑”修改；“复制”“删除”“上移”“下移”作用于选中步骤。删除循环或分支会一起删除其中的子步骤，并先要求确认。

选中“循环体”“满足条件”或“不满足条件”分组后添加子步骤；选中普通步骤时在其后插入。上移和下移只调整同一分组内的顺序。每个序列至少保留一个步骤，循环体也须非空；分支可以为空。

“初始变量”定义每次运行重新初始化的变量；“设置变量”步骤可更新值。工具步骤的“提取结果变量”表格将结果字段保存到变量，例如 `reply ← text`、`status ← build.status`；`$` 表示完整结果。等待步骤只在最终检查通过后提取，构建/Flash 步骤从最终作业查询结果提取。字段缺失或变量超出容量时，该步骤失败并停止后续操作。

变量名使用 1～64 个英文字母、数字和下划线，首位须为字母或下划线。参数中完整的 `${port}` 保留变量的数字、布尔、对象等 JSON 类型；`PING-${round}` 在文本中插入字符串、数字或布尔值，不能插入对象、数组或空值。`${reply.blocks.0.value}` 可访问变量内的点分路径。初始变量按字面量保存，不展开其中的引用；结果替换也不会递归执行变量内容。

循环次数填写 1～1000 的整数或引用数字变量；可指定从 1 开始的轮次变量。嵌套循环支持独立轮次变量，同名变量在循环退出、失败或停止时恢复原值。条件分支检查当前变量，满足条件执行 `then`，否则执行 `else`；使用 `exists` 检查未定义变量，其他检查引用不存在的条件字段会报错。分支只执行选中的路径，但两条路径的结构和静态工具参数都会预先校验。

图形编辑后保存为 v2，继续兼容导入和运行 v1。含变量的工具参数在步骤执行前替换并重新校验，错误时不会发起该次调用。校验不保证运行时变量一定存在，也不保证设备已连接。当前不支持脚本、并行或无界循环。

### v2 示例

```json
{
  "format": "dapstudio-test-sequence", "version": 2, "name": "循环状态检查",
  "variables": {"rounds": 3},
  "steps": [
    {"type": "repeat", "count": "${rounds}", "index": "round", "steps": [
      {"type": "call", "tool": "system_health", "arguments": {}, "capture": {"healthy": "ok"}},
      {"type": "if", "condition": {"path": "healthy", "op": "equals", "value": true},
       "then": [{"type": "set", "variable": "lastPassedRound", "value": "${round}"}],
       "else": [{"type": "delay", "durationMs": 100}]}
    ]}
  ]
}
```

## 文件格式

```json
{
  "format": "dapstudio-test-sequence",
  "version": 1,
  "name": "网络状态检查",
  "steps": [
    {"name": "等待连接", "type": "wait", "tool": "network_status", "arguments": {},
     "check": {"path": "connected", "op": "equals", "value": true}, "timeoutMs": 5000, "pollMs": 100},
    {"name": "发送命令", "type": "call", "tool": "network_send", "arguments": {"text": "PING\n"}},
    {"name": "等待响应", "type": "wait", "tool": "network_read", "arguments": {},
     "check": {"path": "text", "op": "contains", "value": "PONG"}, "timeoutMs": 5000}
  ]
}
```

此例需要先连接网络。需要每次连接时，可先加入 network_configure、network_start，再等待 connected。同一轮序列中，network_send 和 serial_write 会分别记录发送前的接收游标。后续 wait / assert 中未指定 cursor 的 network_read 和 serial_read 从相应游标开始读取，同一等待的多次轮询使用同一起点。清空相应缓存后重新计算，显式指定 cursor 可以检查历史数据。普通 call 读取保持原语义。报告中的 automaticCursor 表示该步骤自动使用了游标。

这只能排除发送前已缓存的数据。主动上报或延迟到达的旧响应仍需用协议序号等字段区分。默认读取 4096 字节，较长响应请设置 maxBytes（最多 65536）。

| 类型 | 行为 |
| --- | --- |
| call | 调用工具一次；构建和 Flash 作业还会按返回 ID 等待最终结果 |
| wait | 按 pollMs 重复查询，直到 check 成立或超时 |
| assert | 查询一次，check 不成立立即失败 |
| delay | 等待 durationMs，不调用工具 |
| repeat（v2） | 重复执行 steps；count 指定次数，可选 index 保存当前轮次 |
| if（v2） | condition 检查变量，选择 then / else 子步骤数组 |
| set（v2） | 将 value 保存到 variable，支持引用已有变量 |

check.path 使用点分路径，例如 build.status、blocks.0.fields.0.value。op 支持 equals（严格比较类型和值）、contains（文本包含）、range（含边界的 min/max，兼容有限数值字符串）、exists（字段存在）。wait/assert 只允许查询工具，不能清空缓存或重试写入操作。

每个工具步骤必须提供 arguments 对象，无参数时写 `{}`。工具名和参数沿用 MCP 目录中的下划线形式，可在 MCP 页查看说明；支持下表所列范围，其他工具校验时拒绝。

| 范围 | 工具 |
| --- | --- |
| 系统与构建 | system_health；build_project、build_status、build_artifacts |
| 探针与目标 | probe_list、probe_connect、target_status、target_reset、memory_read |
| Flash | flash_program、flash_verify、flash_erase、flash_status |
| 串口 | serial_list、serial_configure、serial_open、serial_close、serial_status、serial_read、serial_write、serial_clear |
| TCP / UDP | network_configure、network_start、network_stop、network_status、network_read、network_send、network_clear |
| RTT | rtt_start、rtt_stop、rtt_status、rtt_read、rtt_write、rtt_clear |
| Modbus | modbus_configure、modbus_start、modbus_stop、modbus_status、modbus_read、modbus_request_read、modbus_request_write |

build_project 使用已有 CMake 构建目录或 Keil 工程；固件、构建目录等路径须为本机绝对路径。Flash 依赖已配置的 Pack/FLM 与可用探针。可先载入工作台工程，再运行序列。network_start 的连接与 Modbus 单次请求是异步发起动作，需要后续 wait 检查 connected 或 pending/响应/错误字段；发送入队不代表设备已经执行成功。

## 停止、报告与限制

“停止”会阻止后续步骤，拒绝未批准的确认，并按 ID 请求取消本序列的构建或 Flash 作业。取消后仍等待当前作业安全结束，不能假定 Flash 写入会立刻中断。无法确认当前作业结束时保持“正在停止”，不能启动另一序列或退出程序。停止不回滚已经完成的烧录、写入或连接配置，也不自动断开通信。

关闭页面不会停止序列；重新打开可查看运行计划和报告。运行中不能修改计划，关闭程序时会提示先停止。编辑后尚未运行的草稿请先保存文件。

报告包含步骤参数、状态、开始/结束时间、耗时、调用次数和最后一次实际结果。v1 后续未执行步骤标记 not_run；超时步骤标记 timed_out，整轮为 failed。长结果只保留约 8 KiB 预览并标记 resultTruncated，轮询不累计全部响应。分享前检查参数中的命令及路径。

最多 100 个步骤定义（含全部分支和循环体）、嵌套 8 层、整轮执行 1000 步（含循环、分支和赋值节点），超过执行预算会失败停止；序列文件和草稿最多 1 MiB，参数替换后的内容也受 1 MiB 上限约束，参数值嵌套最多 64 层。运行变量最多 128 项、256 KiB，计算循环结束后恢复的变量时也遵守上限。timeoutMs 为 1～3600000，工具步骤默认 30000；pollMs 为 25～60000，默认 100；durationMs 为 1～3600000。

v2 报告按实际执行顺序记录节点，包含 sourcePath、循环轮次、分支选择及最终变量；未进入的分支和后续未执行节点不额外展开。单步长参数、赋值和检查内容也会截断预览并标记对应 Truncated 字段，原始定义仍在计划中。v1 保留原有 not_run 报告方式。工作台工程可嵌入同步草稿、上次运行计划和已结束的 v1/v2 报告；恢复不重新执行任何步骤。正在运行时需先停止并等待报告完成，仍可单独保存序列和导出报告。
