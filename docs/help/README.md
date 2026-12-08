# 图文帮助手册

程序入口：帮助 → 使用帮助（图文手册），快捷键 F1。也可用 `DapStudio.exe --help-page` 启动到帮助页面。

共 23 章、22 张界面图。`chapters.json` 定义顺序和分组，每章一个 Markdown 文件；`images/` 包含界面截图与红圈图解，`help.qrc` 将正文与图片直接编入程序，安装后不依赖源码目录或联网。原有 docs 下的技术资料仍保留。

编辑现有章节时同时核对源码中的控件名称、前置条件、成功状态和限制。章节之间使用相对 `.md` 链接，图片用可点击的 Markdown 图片链接；新增章节或图片时更新目录及 qrc。帮助页会按可用宽度显示图片，点击后查看原始尺寸。

截图来自 Qt 离屏界面；空状态和演示状态不代表设备已经连通。更新页使用新版实际窗口截图，其余标注图由内置 image_gen 添加红圈、箭头与编号，提示词存于 `image-prompts.json`。更新插图前先检查新的原始截图，生成后逐张核对位置与文字。

## 构建与验证

使用本机 qt-mingw-debug / debug 预设构建 DapStudio、HelpPanelTest、WorkspaceNavigationTest，然后通过 CTest 启动 HelpPanelTest 与 WorkspaceNavigationTest。HelpPanelTest 检查全部正文、内部链接、图片资源、搜索、章节切换、窄窗口和点击原图。工作区测试检查菜单、F1、重复打开和关闭后重开。

需要重新采集原始插图时通过 CTest 运行 HelpScreenshotCapture。输出位于 `build/debug/help-capture/`，同时保存控件坐标 JSON。该测试仅创建离屏窗口，不连接设备、执行烧录、启动摄像头或占用系统鼠标；Pack 页面可能发起只读目录更新。工作区测试的默认执行会跳过此专项截图槽，专项 CTest 会实际执行。

视觉验证截图：`build/debug/help-center.png`、`help-center-narrow.png`、`help-workspace.png`。检查后保留最新 Debug 程序的帮助页面运行，方便查看。
