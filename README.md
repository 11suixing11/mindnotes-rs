# MindNotes RS

> **想在 Windows 上用白板？** [下载 MindNotes Pro](https://github.com/11suixing11/mindnotes-pro/releases/latest)（安装版或免安装 ZIP），或查看[主仓库源码](https://github.com/11suixing11/mindnotes-pro)。这里保留的是 Rust 迁移早期的 v0.1.0，适合对照重构过程。

MindNotes Pro 的原生 Rust 桌面重构。界面、绘图、文档编辑、保存、图片与 PDF 导出、托盘和桌面批注均由 Rust 实现，使用 eframe / egui 0.38 与 WGPU。

当前可用范围和剩余差异见 [MIGRATION.md](MIGRATION.md)。原版参考为 [MindNotes Pro v5.3.0](https://github.com/11suixing11/mindnotes-pro/tree/90e7f50)，本仓库包含原生 Rust 工程，运行程序不需要原版源码。

[下载 v0.1.0 原型](https://github.com/11suixing11/mindnotes-rs/releases/tag/v0.1.0) · [迁移与已知差异](MIGRATION.md) · [更新记录](CHANGELOG.md)

ZIP 解压后，双击 mindnotes-rs.exe 打开白板，或双击 mindnotes-pen.exe 直接启动悬浮笔。当前为早期原生版本，功能迁移与设备验收仍按迁移清单推进。

![Rust 原生白板：Mermaid 分支图、中英文常规及粗体文字](docs/images/whiteboard.png)

![悬浮笔：颜色、粗细与九种笔刷选择](docs/images/floating-pen.png)

## 启动与使用

双击 target/release/mindnotes-rs.exe。免安装打包目录为 dist/，可把 ZIP 解压到任意目录运行。

**悬浮笔入口：双击 target/release/mindnotes-pen.exe**（或运行 mindnotes-rs.exe --pen），启动时只显示可拖动的小按钮。点击展开后，选择画笔或荧光笔，可在网页、课件、播放器等普通桌面窗口上方标记。点鼠标图标或 Ctrl+Alt+P 可保留笔迹并操作下层应用；再点画笔恢复标记。Esc 从绘图切回鼠标。减号或 Ctrl+Alt+W 收起时先保存，再隐藏批注；再次展开会恢复笔迹和撤销历史。

悬浮笔提供颜色、粗细、橡皮、撤销重做、可撤销清屏；更多中保留文字、形状、图层、模板、屏幕选择和文件导出。工具栏和小按钮可拖动，位置与笔色独立保存在本机。普通白板也可从右上显示器菜单或托盘打开悬浮笔。批注属于屏幕坐标，网页滚动后不会跟随文档内容移动。

点悬浮笔的调色图标，在颜色面板的“笔刷”中可选择全部九种笔刷。点上方画笔开始使用所选笔刷，荧光笔也有独立快捷按钮。新版会把白板和每屏批注的撤销 / 重做历史一同保存，正常退出重启后可以接着撤销。

- 白板：上方悬浮工具组切换绘图工具，下方属性栏调整颜色、粗细与笔刷；右上角提供插入、图层、桌面批注、导出和更多菜单。
- 文件与设置：点击左上角白板标题导入、备份或重命名；右上角省略号菜单提供画纸、整理、文字样式、设置和帮助。
- 桌面批注：点击右上角显示器图标，勾选显示器 → 开启所选屏幕批注；每屏各有一份独立内容。
- 穿透翻页：Ctrl+Alt+P 切换点击穿透，再按一次恢复绘图。独立悬浮工具栏始终可操作，也可从托盘恢复。
- 多屏切换：修改显示器菜单中的勾选后点应用屏幕选择。移除屏幕会先保存其内容；断开的显示器保留会话，重新连接后恢复。
- 旧版迁移：在 MindNotes Pro 导出 JSON，再点本程序左上角白板标题导入，也可直接拖入 JSON 或把路径作为启动参数。
- 背景题图：省略号菜单 → 画纸 → 选择背景图片，可设为单张背景或平铺，移除与修改均可撤销。

本版界面参考 Apple Human Interface Guidelines 的内容优先、工具分组与克制用色：单色矢量图标、悬浮工具组、按工具变化的属性栏、深浅色界面和可点击的模板预览均由 Rust 原生绘制。自动适应内容会给悬浮控件留出空间，小窗口使用更紧凑的布局。

~~~powershell
& ./target/release/mindnotes-rs.exe ./examples/sample-board.json
~~~

## 已有能力

- 无限画布，光标中心缩放，中键 / 空格拖动平移，适应内容，网格吸附。
- 钢笔、荧光笔、铅笔、书法笔、马克笔、水彩笔、蜡笔、虚线笔、发光笔；记录设备压感，支持压力响应、平滑与单指绘图开关。
- 整笔 / 局部擦除；局部擦除切分笔迹并插值压力，一次手势只算一次撤销。右键 / 驱动映射的笔侧键可选按住平移、按住擦除或忽略。
- 矩形、椭圆、直线、箭头；Shift 约束正方形、正圆和角度；箭头端点绑定随目标移动。
- 文字与中文字体回退、双击编辑、中文 / 英文粗体、斜体 / 下划线、对齐、字号和文字背景；导出保留文字对齐与背景。
- PNG / JPEG / WebP 插入、拖放，系统剪贴板文字 / 元素 / 图片粘贴。
- 框选、多选、移动、缩放旋转手柄、组合、锁定、对齐、等距分布和前后层级。
- 图层添加、隐藏、锁定、排序和移除；锁定、隐藏内容受到编辑与擦除保护。
- 九个可编辑内置模板、常用模板收藏 / 删除、JSON 模板交换；思维导图子主题 / 同级主题与自动布局；Mermaid mindmap / flowchart / graph 子集转为可编辑元素，保留节点矩形 / 圆形 / 菱形、分支标签和布局方向，支持链式与循环连接。
- JSON v4/v5 导入 / v5 导出，SVG、PNG、JPEG、PDF 全内容导出，不受当前视口限制。
- 自动保存、有效备份恢复、文件锁、保存失败时阻止关闭；每屏独立文件和历史。
- 深色界面、设置导入 / 导出、30 项可改绑的窗口内快捷键；设置与模板保存在本机。
- 原生托盘、置顶窗口、独立透明批注窗口、独立悬浮栏、全局快捷键。

SVG 与 PNG 可以排除画纸获得透明背景。桌面批注导出始终只含绘制内容，JPEG / PDF 将透明部分合成到白底。PDF 当前嵌入栅格图，SVG 保留矢量几何与文字。

## 本地数据与恢复

默认数据目录：%LOCALAPPDATA%/MindNotes-RS/。

| 文件 | 内容 |
| --- | --- |
| board.json | 主白板 |
| annotation-<显示器标识>.json | 每块显示器的独立批注 |
| *.json.bak | 上一份有效版本 |
| preferences.json | 本地设置、快捷键和常用模板 |
| *.lock | 运行中的画板独占锁 |

写入先落临时文件、同步，再替换目标。主文件损坏但备份有效时保留损坏原件后恢复；两份都损坏则停用自动保存，使用导出 JSON 另存。第二个进程无法取得同一画板锁时不能覆盖第一个进程。设置文件无法读取时也会保留原件，成功导入设置后可恢复写入。

MINDNOTES_DATA_DIR 环境变量可指定独立数据目录。原版浏览器 IndexedDB 不会被自动修改；JSON 导入替换当前画板，可用撤销恢复，不改写源文件。原版 undoStack / redoStack 不导入，原生版独立维护历史。

本地会话文件增加 nativeHistory 字段，与文档一次原子写入，备份恢复时也一起恢复。内存最多保留 64 个状态 / 64 MiB，磁盘历史最多约 16 MiB，画板与历史合计仍不超过 25 MB；达到限制时保留靠近当前位置的连续记录。JSON 导出只含文档，历史仅在当前电脑的会话中保存。升级前已丢失的历史不会自动重建。

输入上限：JSON 25 MB，10,000 个元素，单笔 100,000 点，总计 1,000,000 点。图片限 8 MB、8192 边长和 1600 万像素；纹理缓存限 128 MB。导出画布限 8192 边长和 3200 万像素，超大内容按比例缩小。

## 常用快捷键

| 操作 | 默认按键 |
| --- | --- |
| 选择 / 画笔 / 橡皮 / 平移 / 文字 | V / B / E / H / T |
| 矩形 / 椭圆 / 直线 / 箭头 | R / O / L / A |
| 撤销 / 重做 | Ctrl+Z / Ctrl+Y 或 Ctrl+Shift+Z |
| 复制 / 粘贴 / 复制一份 | Ctrl+C / Ctrl+V / Ctrl+D |
| 组合 / 取消组合 | Ctrl+G / Ctrl+Shift+G |
| 锁定所选 / 解锁全部 | Ctrl+L / Ctrl+Shift+L |
| 保存 / 导入 / 导出 JSON | Ctrl+S / Ctrl+O / Ctrl+Shift+S |
| 子主题 / 同级主题 | Tab / Enter |
| 适应内容 / 恢复视图 | F / 0 |
| 网格吸附 / 吸取样式 | Shift+G / Q |
| 移动选中元素 | 方向键，Shift 为 10 单位 |
| 显示 / 收起白板 | 全局 Ctrl+Alt+M |
| 展开 / 收起悬浮笔 | 全局 Ctrl+Alt+W |
| 开关桌面批注 / 切换穿透 | 全局 Ctrl+Alt+D / Ctrl+Alt+P |

窗口内快捷键可在设置中改绑，帮助页显示当前绑定。全局快捷键冲突时可使用桌面菜单及托盘。

## 开发与验证

~~~powershell
./scripts/cargo.ps1 run
./scripts/cargo.ps1 fmt --check
./scripts/cargo.ps1 -CargoArguments @('clippy', '--all-targets', '--', '-D', 'warnings')
./scripts/cargo.ps1 test --all-targets
./scripts/cargo.ps1 build --release --bins --examples
./scripts/smoke-windows.ps1
./scripts/smoke-desktop-windows.ps1
./scripts/smoke-pen-windows.ps1
./scripts/package-windows.ps1
~~~

Windows GNU Rust 链接工具由脚本在 .tools/ 内准备，不修改系统 PATH。本机验证环境为 Windows、rustc 1.100.1、x86_64-pc-windows-gnu。首次构建需要联网下载依赖。MSVC 工具链需要 Visual Studio C++ Build Tools。

普通白板原生冒烟注入绘图 / 撤销 / 重做，检查退出前自动保存和重启恢复，并输出 GPU 截图。桌面冒烟检查真实窗口全屏范围、透明像素、Windows 点击命中、穿透 / 恢复、悬浮栏可操作和跨进程批注恢复。桌面冒烟会短暂移动鼠标，完成后恢复位置。两者均使用 artifacts/ 下的独立数据目录。

悬浮笔冒烟使用真正的 Win32 点击：启动小按钮、展开、点笔在下层应用上画线、切鼠标并点击下层按钮、收起与恢复、撤销重做、荧光笔、橡皮和颜色 / 更多面板。测试保持白板内容隔离，并恢复鼠标位置。

## 代码结构

~~~text
src/
  model / geometry / transforms   文档模型、验证与几何
  brushes / eraser                笔刷采样、局部擦除
  workspace / workspace/advanced  文档事务、历史、选区与编排
  storage / preferences           原子保存、恢复、文件锁与设置
  templates / mindmap             可编辑模板、导图和 Mermaid
  render / svg / export           原生渲染、矢量与图片 / PDF 导出
  desktop                         托盘与全局快捷键
  app                             生命周期和窗口编排
  app/canvas / chrome             指针交互与工具栏
  app/overlays                    多屏批注、悬浮栏与逐屏保存
  app/settings / keyboard         设置和命令分发
~~~

原版契约来源为 [MindNotes Pro](https://github.com/11suixing11/mindnotes-pro)，原作者 11suixing11，MIT 许可证见 LICENSE。
