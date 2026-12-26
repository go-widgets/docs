---
title: "An application and its tray"
linkTitle: "Application and tray"
weight: 20
description: "go-widgets/application owns the lifecycle above a window; go-widgets/tray puts an icon and a menu in the menu bar or notification area."
tags: [surfaces, application, tray]
---

## The application

[`go-widgets/application`](https://github.com/go-widgets/application) is the
layer above [`window`]({{< relref "/surfaces/native-window.md" >}}): it opens
the window, drives its loop, attaches a tray icon once the first frame is up,
passes the live system appearance (dark or light, accent colour, system font)
to the application, publishes the accessibility tree, and calls `onReady`
once the first frame is on screen.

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

`handler` implements `Handler` — `Frame`, `Resize`, mouse, scroll and key
events — and may implement any of the optional capabilities: appearance,
shortcuts, modified clicks and keys, secondary click, context menus,
clipboard, accessibility, native controls. The loop never wraps the handler;
it type-asserts each capability and honours the ones it finds. A test walks
the package for those assertions and fails if the package documentation does
not name every one.

A tray that cannot be attached is `Run`'s error, not a silence:
`errors.Is(err, tray.ErrNoBackend)` says why. An application that wants its
window whatever happens to the tray leaves `Spec.Tray` nil and runs one
itself.

`Run` closes its window when the loop returns, so a tray application's
"Open" can call `Run` again for a fresh window. For a host that is not a
window — a desktop shell, a browser tab — `Bind` and `BindScaled` return a
`*toolkit.Surface` wired to the same handler.

## Following the system's light or dark mode {#light-and-dark}

Since application v0.19.0, a handler that implements `ThemeSink` follows the
system's light or dark mode, with nothing else to wire:

```go
func (v *View) UseTheme(t *toolkit.Theme) { v.theme = t } // draw with v.theme in Frame
```

`UseTheme` is called before the first frame and on each change, always on the UI
thread. Widgets are not rebuilt, so selection, scroll, focus and text being
edited survive a switch, and the next frame is presented whole.

To offer System / Light / Dark, give `Run` a `toolkit.ThemeManager` and call
`SetMode` from anywhere; saving the choice is up to the application.

```go
family, _ := toolkit.ThemeFamilyNamed("default")
themes := toolkit.NewThemeManager(family)
themes.SetMode(saved) // toolkit.ThemeSystem, ThemeLight or ThemeDark
cfg := application.Config{Title: "App", Theme: themes}
```

Windows opened with `OpenWindow` share that manager. `AppearanceSink` (the raw
dark flag, accent and system font) is unchanged; the accent colour is not folded
into the theme. A host that uses `Bind` themes its handler itself.

| back-end | system mode at start | follows a switch live |
|---|---|---|
| macOS | yes | yes |
| Windows | yes | yes |
| X11, Wayland, GTK4 | yes, when the XDG desktop portal states one | yes (portal re-read, 500 ms cache) |
| browser tab | yes | yes |
| wasmbox client | yes, when the compositor sends `color_scheme` | yes |
| Android | yes, when the host announces one | yes (the switch repaints the window) |

A system that does not say is never read as light: the application keeps the
last mode the system stated, or its theme's default when there never was one.
`AppearanceSink` sees this as `SystemAppearance.Unknown`. On Linux, GTK4 asks
the XDG desktop portal, an accent colour outside the range 0 to 1 counts as
unset, and a read the portal does not answer keeps the last value.

The table describes application v0.21.0, which requires go-widgets/window
v0.116.0 and go-widgets/android v0.18.1. v0.19.0 followed on macOS, Windows,
X11 and Wayland; v0.20.0 added GTK4, the browser tab and wasmbox; Android
follows since v0.21.0. On Linux, a `NotFound` answer from the portal means the setting is unset, a lost
session bus is dialled again at most once per 10 s, the portal's
`SettingChanged` signal is subscribed to (reads it triggers happen at most once
per 500 ms), and `dbus-launch` is never started.

On Android the APK's Java host announces the mode, so build it from the same
`go-widgets/android` version as `go.mod` requires: a host from before android
v0.17.0 announces none. There is no accent colour and no system font there. The
margins under the system bars and the keyboard are painted with the same theme
`UseTheme` gets, or the `Config.Theme` manager's, forced Light and Dark
included.

Known limit: on Android, an application with neither `ThemeSink` nor
`Config.Theme` keeps dark margins. Implement `ThemeSink` or set `Config.Theme`.

Not verified: a real desktop portal, a real Android device, or a live theme
switch on a running desktop.

## The menu bar {#menu-bar}

`application.Config.Menu` takes the same `tray.Menu` a tray icon uses and
installs it as the application's menu bar; `application.SetMenu` changes it
later, from any goroutine, and reinstalls it only when the menu changed.
`tray.EditMenu()` is the standard Edit menu (Undo, Cut, Copy, Paste, Select
All), so a text field gets its clipboard commands in the menu bar.

- macOS: the menu at the top of the screen, with the application menu first.
- Windows: the window's menu bar; key equivalents are shown as accelerator text.
- GTK 4: a `GtkPopoverMenuBar` above the window's content; key equivalents are
  window-wide shortcuts that take precedence over the content.
- X11, Wayland, wasm and Android: `window.ErrNotSupported`, ignored by `Run`.

## A second window {#second-window}

`application.OpenWindow(cfg, handler)` opens another window of the running
application, with its own handler, and returns a `*Window`. Call it from the
UI thread (a click handler, say); it answers `ErrNoWindow` before `Run` has
opened the first window and `ErrNotSupported` on a back-end that cannot.

```go
w, err := application.OpenWindow(
	application.WindowConfig{Title: "Add server", Width: 420, Height: 320},
	newAddServerForm(),
)
if err == nil {
	w.OnClose(func() { log.Println("form closed") })
}
```

`(*Window).Close` closes it, `Raise` brings it to the front (`ErrNoWindow`
once it is closed) and `OnClose` registers a callback, run at once if the
window is already gone. Closing a secondary window leaves the first one
running; closing the first closes the others. The handler gets the same
appearance, clipboard and repaint services as the main one. The lower layer is
`window.OpenChild(parent, cfg, root, onClose)`, an optional capability of the
Cocoa, GTK 4 and Win32 back-ends; X11, Wayland, wasm and Android answer
`window.ErrNotSupported`. Parent and modal relations are not offered.

## Accessibility of painted widgets {#painted-accessibility}

A handler that paints its own [toolkit]({{< relref "/rendering/toolkit.md#accessibility" >}})
widgets is one opaque rectangle to the platform's accessibility layer, unless
it implements `Accessible`. `application.A11yElementsOf(root)` builds that
description from the widget tree (role, label, value and bounds of each
widget, at most `MaxA11yElements` = 1000):

```go
func (v *View) A11yElements() []application.A11yElement {
	return application.A11yElementsOf(v.root)
}
```

On macOS the painted buttons then appear in the AX tree as `AXButton` with
their label, and `AXPress` on one is a click on it; the native controls the
handler embeds stay in the tree beside them. The Windows (UI Automation) and
Linux (AT-SPI) back-ends consume the same description. A disabled widget is
published as `A11yElement.Disabled`: `AXEnabled` is false on macOS, `IsEnabled`
is false in UI Automation, and the AT-SPI object drops the `ENABLED` and
`SENSITIVE` states (a `StateChanged` signal announces the change). The Windows
bridge still declines element rectangles.

## The tray

A tray icon is OS integration, not a painted widget, so
[`go-widgets/tray`](https://github.com/go-widgets/tray) drives each platform's
own API, still with `CGO_ENABLED=0`:

| Platform | API | Through |
|---|---|---|
| macOS | `NSStatusItem`, `NSMenu` | purego and the Objective-C runtime |
| Windows | `Shell_NotifyIcon`, `TrackPopupMenu` | `golang.org/x/sys/windows` |
| Linux | `StatusNotifierItem`, `com.canonical.dbusmenu` | DBus, in Go |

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

A program already running a window's loop cannot give `Run` its main thread:
`Attach` puts the same icon up and returns, and `Quit` takes it down.

The native back-ends are on by default; there is no build tag to remember.
On a platform with none, `Run` returns `ErrNoBackend` — the difference
between "there is no tray here" and a tray that silently does nothing. A test
or a headless service passes `WithBackend(tray.NewHeadless())`.

### Notifications

`(*Tray).Notify(tray.Notification{Title, Body, OnClick})` raises a native
system notification: UNUserNotificationCenter on macOS,
`org.freedesktop.Notifications` on Linux, a Shell_NotifyIcon balloon on
Windows. The title is at most 63 runes and the body 255
(`MaxNotificationTitle`, `MaxNotificationBody`); an empty title is
`ErrEmptyTitle`. The errors name the cause: `ErrNoNotifier` (no back-end),
`ErrNotRunning`, `ErrNotBundled` (macOS delivers only for an app bundle) and
`ErrNotAuthorized` (the user refused). `tray.NewHeadless()` records what was
sent in `Headless.Notified`, for tests.

## The notch {#the-notch}

On a MacBook with a notch, several applications can share it through the
[notchd](https://github.com/go-macos/notchd) daemon: each shows an *ear* (an
icon and a short text) on either side, raises a notification, or asks the user
to pick from a menu. [`go-widgets/notch`](https://github.com/go-widgets/notch)
is the go-widgets side, a client of that daemon rather than a drawing surface,
as a view-model. It is a module of its own, not part of `tray`, because it
needs connect-go and protobuf, which a per-OS tray back-end should not carry.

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

`Start` returns before the session is attached, so a `Notify` right after it
answers `ErrUnavailable`; send it again when `Status` becomes `Attached`.

`Status`, `Reason`, `Left`, `Right`, `Evicted` and `LastError` are observables
to bind to. What happens off the UI goroutine returns through the `mvvm.Queue`
you pass in, drained each frame, so a handler runs where the widgets live.

Without a notch (any other OS, unless a socket is configured) or without notchd
running, the status is `Unavailable` with a reason: `Notify` and `ShowMenu`
return an error, ears you set are remembered until notchd appears, nothing
hangs and nothing panics. Text and icon sizes are checked against notchd's limits before
anything is sent. Tests use a fake notchd over a temporary Unix socket; a
`-tags live` test talks to the installed daemon.

## notchterm, an application on the notch {#notchterm}

[`go-widgets/notchterm`](https://github.com/go-widgets/notchterm) is a
Quake-style drop-down terminal tied to the MacBook notch: a global hot key
(`ctrl+grave` by default) slides a panel down from under the notch, a login
shell runs in it on a pty, and the same key slides it away. It is an
application, not a library of this organisation's module list: the emulation is
[`vt`](https://github.com/go-widgets/vt) (bytes in, cells out), and the window,
the hot key and the notch ear are AppKit reached from Go alone through purego,
with no cgo.

Install it from the `.dmg` attached to each
[release](https://github.com/go-widgets/notchterm/releases/latest) (one per
architecture, with a SHA-256). The app is **signed ad hoc**, with no Apple
Developer ID and no notarization, so on first launch macOS asks you to confirm
it under System Settings, Privacy & Security, **Open Anyway**; the README has
the steps. There is no `.pkg` installer yet.

Its flags: `--hotkey`, `--width` and `--height` (fractions of the screen),
`--shell`, `--font`, `--font-size`, `--no-ear` and `--no-motion`. The input and
parse path is fuzzed (`FuzzStream`, `FuzzKeys`) with a committed corpus.

## Native dialogs

`application.OpenFile`, `SaveFile`, `Alert` and `Confirm` show the platform's own
dialogs: NSOpenPanel, NSSavePanel and NSAlert on macOS, GtkFileDialog and
GtkAlertDialog (GTK 4.10 or later) on GTK, IFileDialog and TaskDialog on Windows.

```go
err := application.OpenFile(application.OpenOptions{
    Title: "Open", Multiple: true,
    Filters: []application.Filter{{Name: "Images", Extensions: []string{"png", "jpg"}}},
}, func(r application.OpenResult) { /* r.Paths, or r.Err == application.ErrCancelled */ })
```

The call returns at once and is safe from any goroutine; the callback runs
exactly once on its own goroutine, never on the UI thread, and is never called
when the call itself returns an error. `ErrNoWindow` comes back before `Run` has
opened the window, `ErrNotSupported` on a back-end without native dialogs (X11,
Wayland, wasm), and `ErrInvalidDialog` for a bound exceeded, a NUL byte or text
that is not UTF-8. Paths are returned as the platform gives them, never
resolved.

## Opening a link

`application.OpenURL(rawURL)` opens an `http` or `https` URL in the user's
browser: NSWorkspace on macOS, ShellExecuteW on Windows, the OpenURI portal
then `xdg-open` on Linux. The URL needs a host, a port (if any) in 1-65535
and at most 8 KiB; anything else is refused with `ErrURLScheme` or
`ErrURLInvalid`, and a platform without a launcher returns
`ErrOpenURLUnsupported`.
