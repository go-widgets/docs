---
title: "应用程序及其托盘"
linkTitle: "应用程序与托盘"
weight: 20
description: "go-widgets/application 负责窗口之上的生命周期；go-widgets/tray 在菜单栏或通知区域放置一个图标和一个菜单。"
tags: [surfaces, application, tray]
---

## 应用程序 {#the-application}

[`go-widgets/application`](https://github.com/go-widgets/application) 是位于
[`window`]({{< relref "/surfaces/native-window.md" >}}) 之上的一层：它打开窗口、驱动窗口的循环、
在第一帧出现之后挂上托盘图标、把实时的系统外观（深色或浅色、强调色、系统字体）传给应用、
发布无障碍树，并在第一帧显示到屏幕上之后调用 `onReady`。

```go
spec := application.Spec{
	Name:       "News Reader",
	Identifier: "com.example.reader",
	Version:    "1.0.0",
	Tray: func() *tray.Menu {
		return tray.NewMenu().Add(
			tray.Item("Refresh", refresh),
			tray.Item("Quit", quit),
		)
	},
}
cfg := application.Config{Title: "News Reader", Width: 1200, Height: 800}
err := application.Run(spec, cfg, handler, func() { log.Println("on screen") })
```

`handler` 实现 `Handler`——`Frame`、`Resize`、鼠标、滚动和按键事件——并且可以实现任何可选能力：
外观、快捷键、带修饰键的点击和按键、次要点击、上下文菜单、剪贴板、无障碍、原生控件。
循环从不包装 handler；它对每项能力做类型断言，并遵从它找到的那些。有一个测试会遍历该包中的这些断言，
如果包文档没有点出每一项，就会失败。

无法挂上的托盘是 `Run` 的错误，而不是静默：`errors.Is(err, tray.ErrNoBackend)` 会说明原因。
无论托盘如何都想要窗口的应用，把 `Spec.Tray` 留空，自己运行一个托盘。

`Run` 在循环返回时关闭它的窗口，因此托盘应用的“打开”可以再次调用 `Run` 来得到一个新窗口。
对于不是窗口的宿主——桌面外壳、浏览器标签页——`Bind` 和 `BindScaled` 返回一个与同一 handler 相连的
`*toolkit.Surface`。

## 跟随系统的浅色/深色模式 {#light-and-dark}

从 application v0.19.0 起，实现了 `ThemeSink` 的处理器会跟随系统的浅色/深色模式，
无需其他接线：

```go
func (v *View) UseTheme(t *toolkit.Theme) { v.theme = t } // 在 Frame 中用 v.theme 绘制
```

`UseTheme` 在第一帧之前以及每次变化时调用，始终在 UI 线程上。控件不会重建，
因此选中项、滚动位置、焦点和正在编辑的文本在切换后保持不变，下一帧会完整呈现。

若要提供“系统 / 浅色 / 深色”，把一个 `toolkit.ThemeManager` 交给 `Run`，之后可在
任何地方调用 `SetMode`；保存用户的选择由应用负责。

```go
family, _ := toolkit.ThemeFamilyNamed("default")
themes := toolkit.NewThemeManager(family)
themes.SetMode(saved) // toolkit.ThemeSystem、ThemeLight 或 ThemeDark
cfg := application.Config{Title: "App", Theme: themes}
```

用 `OpenWindow` 打开的窗口共享这个管理器。`AppearanceSink`（原始的深色标志、
强调色和系统字体）保持不变；强调色不会并入主题。使用 `Bind` 的宿主需自行为处理器
设置主题。

| 后端 | 启动时的系统模式 | 实时跟随切换 |
|---|---|---|
| macOS | 是 | 是 |
| Windows | 是 | 是 |
| X11、Wayland、GTK4 | 是（当 XDG 桌面门户给出时） | 是（重新读取门户，缓存 500 ms） |
| 浏览器标签页 | 是 | 是 |
| wasmbox 客户端 | 是（当合成器发送 `color_scheme` 时） | 是 |
| Android | 是（宿主给出时） | 是（切换时重绘窗口） |

系统未给出设置时，绝不会当作浅色处理：应用保留系统最后一次给出的模式；如果从未
给出过，则使用主题的默认值。`AppearanceSink` 看到的是
`SystemAppearance.Unknown`。在 Linux 上，GTK4 向 XDG 桌面门户查询；超出 0 到 1
范围的强调色视为未设置；门户未应答的读取保留上一次的值。

上表对应 application v0.21.0，它要求 go-widgets/window v0.116.0 和
go-widgets/android v0.18.1。v0.19.0 在 macOS、Windows、X11 和 Wayland 上跟随；
v0.20.0 增加了 GTK4、浏览器标签页和 wasmbox；Android 自 v0.21.0 起跟随。在 Linux 上，门户回复
`NotFound` 表示该设置未设定，丢失的会话总线最多每 10 秒重拨一次，订阅门户的
`SettingChanged` 信号（由它触发的读取最多每 500 ms 一次），并且从不启动
`dbus-launch`。

在 Android 上，模式由 APK 的 Java 宿主给出，因此请用 `go.mod` 所要求的同一版本的
`go-widgets/android` 构建它：android v0.17.0 之前的宿主不会给出任何模式。那里没有
强调色，也没有系统字体。系统栏和键盘下方的边距使用 `UseTheme` 收到的同一主题，或
`Config.Theme` 管理器的主题绘制，强制浅色或深色时也一样。

已知限制：在 Android 上，既没有 `ThemeSink` 也没有 `Config.Theme` 的应用，其边距保持
深色。请实现 `ThemeSink` 或设置 `Config.Theme`。

未验证：真实的桌面门户、真实的 Android 设备，以及在运行中的桌面上实时切换主题。

## 菜单栏 {#menu-bar}

`application.Config.Menu` 接受与托盘图标相同的 `tray.Menu`，并将其安装为应用的
菜单栏；`application.SetMenu` 之后可在任意 goroutine 中修改，只有菜单变化时才会
重新安装。`tray.EditMenu()` 是标准的编辑菜单（撤销、剪切、复制、粘贴、全选）。

- macOS：屏幕顶部的菜单，应用菜单排在最前。
- Windows：窗口的菜单栏；快捷键以文本显示。
- GTK 4：在窗口内容上方放置 `GtkPopoverMenuBar`；快捷键是整个窗口的快捷键，优先于窗口内容。
- X11、Wayland、wasm 和 Android：返回 `window.ErrNotSupported`，`Run` 会忽略。

## 第二个窗口 {#second-window}

`application.OpenWindow(cfg, handler)` 在运行中的应用里再打开一个带自己处理器的
窗口，并返回 `*Window`。请在 UI 线程（例如点击处理函数）中调用；`Run` 打开第一个窗口之前
返回 `ErrNoWindow`，不支持的后端返回 `ErrNotSupported`。

```go
w, err := application.OpenWindow(
	application.WindowConfig{Title: "添加服务器", Width: 420, Height: 320},
	newAddServerForm(),
)
if err == nil {
	w.OnClose(func() { log.Println("表单已关闭") })
}
```

`(*Window).Close` 关闭窗口，`Raise` 将其置于最前（关闭后返回 `ErrNoWindow`），
`OnClose` 注册回调（窗口已关闭则立即执行）。关闭第二个窗口不影响第一个；关闭第一个会关闭其余窗口。
处理器获得与主窗口相同的外观、剪贴板和重绘服务。底层是 `window.OpenChild(parent, cfg, root, onClose)`，
Cocoa、GTK 4 和 Win32 后端的可选能力；X11、Wayland、wasm 和 Android 返回
`window.ErrNotSupported`。不提供父子和模态关系。

## 绘制控件的无障碍 {#painted-accessibility}

自行绘制[工具包]({{< relref "/rendering/toolkit.md#accessibility" >}})控件的处理器，除非实现 `Accessible`，否则在平台的无障碍层看来只是一个不透明的矩形。`application.A11yElementsOf(root)` 根据控件树生成这份描述（每个控件的角色、标签、值和边界，最多 `MaxA11yElements` = 1000 个）：

```go
func (v *View) A11yElements() []application.A11yElement {
	return application.A11yElementsOf(v.root)
}
```

在 macOS 上，绘制出的按钮随后会以带标签的 `AXButton` 出现在 AX 树中，对其执行 `AXPress` 即相当于点击；处理器嵌入的原生控件仍留在树中它们旁边。Windows（UI Automation）和 Linux（AT-SPI）后端使用同一份描述。被禁用的控件以 `A11yElement.Disabled` 发布：macOS 上 `AXEnabled` 为 false，UI Automation 中 `IsEnabled` 为 false，AT-SPI 对象则去掉 `ENABLED` 和 `SENSITIVE` 状态，并由 `StateChanged` 信号通知变化。Windows 桥接仍然拒绝元素矩形。

## 托盘 {#the-tray}

托盘图标是操作系统集成，而不是绘制出来的控件，因此
[`go-widgets/tray`](https://github.com/go-widgets/tray) 驱动每个平台自己的 API，同样是 `CGO_ENABLED=0`：

| 平台 | API | 通过 |
|---|---|---|
| macOS | `NSStatusItem`、`NSMenu` | purego 和 Objective-C 运行时 |
| Windows | `Shell_NotifyIcon`、`TrackPopupMenu` | `golang.org/x/sys/windows` |
| Linux | `StatusNotifierItem`、`com.canonical.dbusmenu` | DBus，用 Go 实现 |

```go
menu := tray.NewMenu().Add(
	tray.Item("Open", open),
	tray.Checkbox("Notifications", true, setNotify),
	tray.SubMenu("Recent", tray.NewMenu().Add(tray.Item("file.txt", nil))),
	tray.Separator(),
	tray.Item("Quit", func() { t.Quit() }),
)
t := tray.New(iconPNG).SetTooltip("My App").SetMenu(menu)
t.Run() // blocks on the platform's loop until Quit
```

已经在运行窗口循环的程序无法把主线程交给 `Run`：`Attach` 会显示同一个图标并立即返回，`Quit` 则把它撤下。

原生后端默认开启；没有需要记住的构建标签。在没有任何后端的平台上，`Run` 返回 `ErrNoBackend`——
这就是“这里没有托盘”和“托盘悄悄什么也不做”之间的区别。测试或无界面服务传入
`WithBackend(tray.NewHeadless())`。

### 通知

`(*Tray).Notify(tray.Notification{Title, Body, OnClick})` 发出一条原生系统通知：macOS 上是 UNUserNotificationCenter，Linux 上是 `org.freedesktop.Notifications`，Windows 上是 Shell_NotifyIcon 气泡。标题最多 63 个 rune，正文最多 255 个（`MaxNotificationTitle`、`MaxNotificationBody`）；标题为空则返回 `ErrEmptyTitle`。这些错误会指明原因：`ErrNoNotifier`（没有后端）、`ErrNotRunning`、`ErrNotBundled`（macOS 只为应用包投递）以及 `ErrNotAuthorized`（用户拒绝）。`tray.NewHeadless()` 会把发出的内容记录在 `Headless.Notified` 中，供测试使用。

## 刘海 {#the-notch}

在带刘海的 MacBook 上，多个应用程序可以通过 [notchd](https://github.com/go-macos/notchd) 守护进程共享它：每个应用在两侧各显示一只*耳朵*（一个图标和一小段文字），发出通知，或请用户从菜单中选择。[`go-widgets/notch`](https://github.com/go-widgets/notch) 是 go-widgets 这一侧，它是该守护进程的客户端而不是绘制表面，以视图模型的形式提供。它是独立的模块，不属于 `tray`，因为它需要 connect-go 和 protobuf，而各操作系统的托盘后端不应带上它们。

```go
q := mvvm.NewQueue(wake) // wake: ask the UI loop for a frame
m, _ := notch.New(notch.Config{App: "My App", Queue: q})
m.OnMenu(func(path []string) { /* the user's choice, on the UI goroutine */ })
_ = m.SetEar(notch.Left, notch.Ear{Icon: notch.Symbol("bolt.fill"), Text: "42%"})
_ = m.Start() // never blocks: dials, registers, reconnects when notchd restarts
defer m.Close()

if err := m.Notify(notch.Notification{Text: "Build finished", Duration: 3 * time.Second}, nil); errors.Is(err, notch.ErrUnavailable) {
	// not attached yet: retry when Status becomes Attached
}

// each frame, on the UI goroutine:
q.Drain()
```

`Start` 在会话连上之前就返回，因此紧接着调用的 `Notify` 会返回 `ErrUnavailable`；等 `Status` 变为 `Attached` 后再发送一次。

`Status`、`Reason`、`Left`、`Right`、`Evicted` 和 `LastError` 是可以绑定的 observable。发生在 UI goroutine 之外的事情会通过你传入的 `mvvm.Queue` 返回，并在每一帧清空，因此处理函数在控件所在的地方运行。

没有刘海（任何其他操作系统，除非配置了套接字）或 notchd 没有运行时，状态为带原因的 `Unavailable`：`Notify` 和 `ShowMenu` 返回错误，你设置的耳朵会被记住，直到 notchd 出现，不会卡住，也不会 panic。文字和图标的大小在发送任何内容之前，会先对照 notchd 的限制检查。测试使用临时 Unix 套接字上的假 notchd；`-tags live` 测试则与已安装的守护进程通信。

## 原生对话框

`application.OpenFile`、`SaveFile`、`Alert` 和 `Confirm` 显示平台自带的对话框：macOS 上是 NSOpenPanel、NSSavePanel 和 NSAlert，GTK 上是 GtkFileDialog 和 GtkAlertDialog（GTK 4.10 或更高），Windows 上是 IFileDialog 和 TaskDialog。

```go
err := application.OpenFile(application.OpenOptions{
    Title: "打开", Multiple: true,
    Filters: []application.Filter{{Name: "图片", Extensions: []string{"png", "jpg"}}},
}, func(r application.OpenResult) { /* r.Paths，或 r.Err == application.ErrCancelled */ })
```

调用立即返回，可在任何 goroutine 中安全使用；回调在它自己的 goroutine 上恰好执行一次，绝不在界面线程上执行，如果调用本身返回错误，则不会调用回调。`Run` 打开窗口之前返回 `ErrNoWindow`，没有原生对话框的后端（X11、Wayland、wasm）返回 `ErrNotSupported`，超出限制、含 NUL 字节或不是 UTF-8 的文本返回 `ErrInvalidDialog`。路径按平台给出的原样返回，绝不做解析。

## 打开链接

`application.OpenURL(rawURL)` 在用户的浏览器中打开一个 `http` 或 `https` URL：macOS 上用 NSWorkspace，Windows 上用 ShellExecuteW，Linux 上先用 OpenURI 门户，再用 `xdg-open`。URL 需要有主机，端口（如果有）在 1-65535 之间，且不超过 8 KiB；其他情况一律以 `ErrURLScheme` 或 `ErrURLInvalid` 拒绝，没有启动器的平台返回 `ErrOpenURLUnsupported`。
