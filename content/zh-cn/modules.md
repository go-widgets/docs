---
title: "模块"
weight: 50
description: "go-widgets 的二十六个模块，各自的用途，以及源码和 API 参考文档所在的位置。"
tags: [modules]
---

API 参考文档由 [pkg.go.dev](https://pkg.go.dev/) 根据源码生成，并跟随已发布的标签；这些页面负责讲解，不复制参考文档。标签为撰写时的最新标签——以仓库自己的标签列表为准。

| 模块 | 标签 | 简介 | 参考文档 |
|---|---|---|---|
| [`painter`](https://github.com/go-widgets/painter) | v0.17.0 | [绘图接缝]({{< relref "/rendering/painter.md" >}})：像素绘制器与字符单元绘制器 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/painter) |
| [`toolkit`](https://github.com/go-widgets/toolkit) | v0.364.0 | [控件集]({{< relref "/rendering/toolkit.md" >}})、主题、布局、文本 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/toolkit) |
| [`skin`](https://github.com/go-widgets/skin) | v0.3.0 | [以数据描述的控件]({{< relref "/rendering/skin.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/skin) |
| [`gpupainter`](https://github.com/go-widgets/gpupainter) | v0.4.0 | 为 GPU 录制帧的 `painter.Painter`（go-gfx/gpu2d）：[Metal 或 WebGPU]({{< relref "/surfaces/browser.md" >}})，与 CPU 绘制器逐字节一致 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/gpupainter) |
| [`shellterm`](https://github.com/go-widgets/shellterm) | v0.1.0 | 面向行的终端：把工具包的 `Terminal` 和行编辑器放在你提供的 shell 前面 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/shellterm) |
| [`tabler-icons`](https://github.com/go-widgets/tabler-icons) | v0.2.0 | 以内嵌 SVG 形式提供的 [Tabler Icons](https://tabler.io/icons)（MIT），供 `toolkit.SVGGlyph` 使用；目前有 14 个图标，从 `settings` 到 `plus` | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tabler-icons) |
| [`isoicons`](https://github.com/go-widgets/isoicons) | v0.4.0 | 等距图标包（云原生、AWS），供工具包的等距图使用 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/isoicons) |
| [`mvvm`](https://github.com/go-widgets/mvvm) | v0.15.0 | [可观察对象、命令、绑定器、撤销]({{< relref "/state/mvvm.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvm) |
| [`mvvmtk`](https://github.com/go-widgets/mvvmtk) | v0.15.0 | [面向工具包控件的一行式绑定器]({{< relref "/state/mvvm.md#mvvmtk-one-call-per-widget" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvmtk) |
| [`notch`](https://github.com/go-widgets/notch) | v0.1.0 | [notchd 守护进程的客户端：MacBook 刘海上的耳朵、通知和菜单]({{< relref "/surfaces/application.md#the-notch" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/notch) |
| [`lineedit`](https://github.com/go-widgets/lineedit) | v0.1.1 | 纯模型的行编辑器：历史记录、反向搜索、Tab 补全；只用标准库 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/lineedit) |
| [`vt`](https://github.com/go-widgets/vt) | v0.1.0 | 纯模型的终端模拟器：ECMA-48 与 xterm 子集，输入字节、输出单元格；不回应任何内容；只用标准库 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/vt) |
| [`vcs`](https://github.com/go-widgets/vcs) | v0.1.0 | 工作树中每个文件处于什么状态，以及驱动注册表；只用标准库。git 驱动是嵌套模块 `vcs/git`（`git/v0.1.0`） | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/vcs) |
| [`data`](https://github.com/go-widgets/data) | v0.4.0 | [带类型的记录、查询、本地或远程存储]({{< relref "/state/data.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/data) |
| [`window`](https://github.com/go-widgets/window) | v0.91.0 | 基于八种后端的[原生窗口]({{< relref "/surfaces/native-window.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/window) |
| [`application`](https://github.com/go-widgets/application) | v0.9.0 | 位于窗口之上的[应用生命周期]({{< relref "/surfaces/application.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/application) |
| [`tray`](https://github.com/go-widgets/tray) | v0.16.0 | [托盘图标及其菜单]({{< relref "/surfaces/application.md#the-tray" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tray) |
| [`webcanvas`](https://github.com/go-widgets/webcanvas) | v0.9.0 | [浏览器 `<canvas>` 中的场景]({{< relref "/surfaces/browser.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/webcanvas) |
| [`tui`](https://github.com/go-widgets/tui) | v0.62.0 | [终端渲染与原生字符单元控件]({{< relref "/surfaces/terminal.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tui) |
| [`android`](https://github.com/go-widgets/android) | v0.16.0 | [由无 CGO 进程绘制的 APK]({{< relref "/surfaces/android.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/android) |
| [`svg`](https://github.com/go-widgets/svg) | v0.7.0 | [输出为 SVG 或 PNG 的渲染]({{< relref "/surfaces/snapshots.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/svg) |
| [`mvvmlint`](https://github.com/go-widgets/mvvmlint) | v0.4.2 | [MVVM 检查]({{< relref "/guard-rails/mvvmlint.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvmlint) |
| [`bricolint`](https://github.com/go-widgets/bricolint) | v0.4.1 | [禁止手绘界面的检查]({{< relref "/guard-rails/bricolint.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/bricolint) |
| [`app-template`](https://github.com/go-widgets/app-template) | v0.5.0 | [应用的起点]({{< relref "/getting-started.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/app-template) |
| [`gallery`](https://github.com/go-widgets/gallery) | v0.7.0 | 每个控件系列的[在线演示](https://go-widgets.github.io/gallery/) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/gallery) |
| [`desktop`](https://github.com/go-widgets/desktop) | v0.20.0 | 由 go-freedesktop 与 go-widgets 组成的桌面 shell，可原生运行，也可在 wasmdesk 中运行 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/desktop) |

## 每个模块都必须遵守的约束 {#what-every-module-is-held-to}

- `CGO_ENABLED=0`：不使用 cgo，也不通过调用命令行工具来代替库。
- 交叉编译到 amd64、arm64、riscv64、loong64、ppc64le 和 s390x——最后一个是大端架构，可确保所有线上编码都经得起检验——并在适用时编译到 `js/wasm`。二十三个库和工具中有二十二个做到了，各自自加入之日或自 2026-10-10 起，以较晚者为准；`notch` 只构建到六个操作系统/架构目标，另外两个是面向 `js/wasm` 的浏览器应用（[状态]({{< relref "/status.md#what-ci-does-not-cover-yet" >}})）。
- CI 中的语句覆盖率门禁：二十六个模块中，各门禁所覆盖的代码全部为 100%（`desktop` 的门禁只覆盖 `./shell` 包，`notch` 排除了平台专用文件）。若某个文件无法在测试中运行（浏览器循环、原生运行循环），该模块会说明排除了哪个文件以及原因。例外情况见[状态]({{< relref "/status.md" >}})。
- BSD-3-Clause。
