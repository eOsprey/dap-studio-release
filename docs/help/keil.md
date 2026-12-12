# Keil 虚拟调试器

入口：**DAP → Keil 虚拟调试器**。将 Keil 的 DapStudio Debugger 插件桥接到 USB CMSIS-DAP 或无线 elaphureLink 探针。

[![Keil 插件安装和桥接入口](images/keil.png)](images/keil.png)

## 准备条件

已安装 Keil，与 DapStudio 运行在同一 Windows 用户会话和权限级别。准备正确连接的探针及目标。桥接独占探针，先结束其他 DAP 操作并断开原调试连接。

## 按图操作

1. **Keil 目录。** 选择包含 TOOLS.INI、UV4、ARM/BIN 的安装目录。
2. **安装 / 修复。** 核对路径后安装插件；已经运行的 Keil 需重启以刷新调试器列表。
3. **启动桥接。** DAP“设备接入”选择 USB 或无线方式、选择实际探针，然后点击“启动桥接”。
4. Keil 工程 Options for Target → Debug → Use 选择 **DapStudio Debugger**；ARMv8-M 使用对应的 **DapStudio ARMv8-M Debugger**。Settings 中配置接口、时钟和复位方式，并设置正确的 Flash 算法。
5. 在 Keil 正常下载、断点或单步。结束 Keil 调试后停止桥接，再恢复 DapStudio 的 DAP 操作。

## 结果判断

页面状态依次可显示等待 Keil、Keil 已连接、数据传输中。桥接启动只表示就绪，需由 Keil 实际连接和调试确认链路。

## 常见问题

**找不到调试器：** 核对安装路径、插件状态并重启 Keil。

**无法加载 DapStudioLink.dll：** 先打开 DapStudio 的“Keil 虚拟调试器”页面并保持程序运行，再在 Keil 重新选择调试器。插件加载需要本页准备的通信通道；真正下载或调试前仍需点击“启动桥接”。若仍失败，检查插件文件是否完整，以及两程序是否处于同一用户会话和权限级别。

**探针占用：** 断开 DapStudio 直连、GDB 或其他 elaphureLink 代理；桥接不能合并两个独立调试会话。

**无线连接失败：** 使用数字 IPv4，默认端口 3240；无线固件需支持 v1.x 长度封装。地址设置成功不等于连接成功。

**Keil 调试期间想看变量：** 可使用示波器的 Keil UVSOCK 后端，参见 [示波器](vofa.md)；本桥接不直接共享调试上下文。
