---
title: "Modules"
weight: 50
description: "The twenty-six modules of go-widgets, what each one is for, and where its source and API reference live."
tags: [modules]
---

The API reference is generated from the source by
[pkg.go.dev](https://pkg.go.dev/), which follows the released tags; these
pages explain, and do not copy it. The tag is the newest one at the time of
writing — the repository's own tag list is the authority.

| Module | Tag | What it is | Reference |
|---|---|---|---|
| [`painter`](https://github.com/go-widgets/painter) | v0.17.0 | [the drawing seam]({{< relref "/rendering/painter.md" >}}): pixel and cell painters | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/painter) |
| [`toolkit`](https://github.com/go-widgets/toolkit) | v0.364.0 | [the widget set]({{< relref "/rendering/toolkit.md" >}}), themes, layouts, text | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/toolkit) |
| [`skin`](https://github.com/go-widgets/skin) | v0.3.0 | [widgets described as data]({{< relref "/rendering/skin.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/skin) |
| [`gpupainter`](https://github.com/go-widgets/gpupainter) | v0.4.0 | a `painter.Painter` that records a frame for the GPU (go-gfx/gpu2d): [Metal or WebGPU]({{< relref "/surfaces/browser.md" >}}), byte-identical to the CPU painter | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/gpupainter) |
| [`shellterm`](https://github.com/go-widgets/shellterm) | v0.1.0 | a line-oriented terminal: the toolkit's `Terminal` and a line editor in front of a shell you supply | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/shellterm) |
| [`tabler-icons`](https://github.com/go-widgets/tabler-icons) | v0.2.0 | [Tabler Icons](https://tabler.io/icons) (MIT) as embedded SVG, for `toolkit.SVGGlyph`; 14 icons so far, from `settings` to `plus` | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tabler-icons) |
| [`isoicons`](https://github.com/go-widgets/isoicons) | v0.4.0 | isometric icon packs (cloud-native, AWS) for the toolkit's isometric diagrams | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/isoicons) |
| [`mvvm`](https://github.com/go-widgets/mvvm) | v0.15.0 | [observables, commands, binders, undo]({{< relref "/state/mvvm.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvm) |
| [`mvvmtk`](https://github.com/go-widgets/mvvmtk) | v0.15.0 | [one-call binders for toolkit widgets]({{< relref "/state/mvvm.md#mvvmtk-one-call-per-widget" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvmtk) |
| [`notch`](https://github.com/go-widgets/notch) | v0.1.0 | [a client of the notchd daemon: ears, notifications and menus on the MacBook notch]({{< relref "/surfaces/application.md#the-notch" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/notch) |
| [`lineedit`](https://github.com/go-widgets/lineedit) | v0.1.1 | a line editor as a pure model: history, reverse search, Tab completion; standard library only | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/lineedit) |
| [`vt`](https://github.com/go-widgets/vt) | v0.1.0 | a terminal emulator as a pure model: ECMA-48 and the xterm subset, bytes in, cells out; answers nothing; standard library only | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/vt) |
| [`vcs`](https://github.com/go-widgets/vcs) | v0.1.0 | what state each file of a working tree is in, and a registry of drivers; standard library only. The git driver is the nested module `vcs/git` (`git/v0.1.0`) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/vcs) |
| [`data`](https://github.com/go-widgets/data) | v0.4.0 | [typed records, queries, a local or remote store]({{< relref "/state/data.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/data) |
| [`window`](https://github.com/go-widgets/window) | v0.91.0 | [a native window]({{< relref "/surfaces/native-window.md" >}}) on eight back-ends | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/window) |
| [`application`](https://github.com/go-widgets/application) | v0.9.0 | [the application lifecycle]({{< relref "/surfaces/application.md" >}}) above a window | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/application) |
| [`tray`](https://github.com/go-widgets/tray) | v0.16.0 | [a tray icon and its menu]({{< relref "/surfaces/application.md#the-tray" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tray) |
| [`webcanvas`](https://github.com/go-widgets/webcanvas) | v0.9.0 | [a scene in a browser `<canvas>`]({{< relref "/surfaces/browser.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/webcanvas) |
| [`tui`](https://github.com/go-widgets/tui) | v0.62.0 | [terminal rendering and cell-native widgets]({{< relref "/surfaces/terminal.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tui) |
| [`android`](https://github.com/go-widgets/android) | v0.16.0 | [an APK painted by a CGO-free process]({{< relref "/surfaces/android.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/android) |
| [`svg`](https://github.com/go-widgets/svg) | v0.7.0 | [a render as SVG or PNG]({{< relref "/surfaces/snapshots.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/svg) |
| [`mvvmlint`](https://github.com/go-widgets/mvvmlint) | v0.4.2 | [the MVVM check]({{< relref "/guard-rails/mvvmlint.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvmlint) |
| [`bricolint`](https://github.com/go-widgets/bricolint) | v0.4.1 | [the no-hand-drawn-UI check]({{< relref "/guard-rails/bricolint.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/bricolint) |
| [`app-template`](https://github.com/go-widgets/app-template) | v0.5.0 | [the starting point for an application]({{< relref "/getting-started.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/app-template) |
| [`gallery`](https://github.com/go-widgets/gallery) | v0.7.0 | the [live demo](https://go-widgets.github.io/gallery/) of every widget family | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/gallery) |
| [`desktop`](https://github.com/go-widgets/desktop) | v0.20.0 | a desktop shell composing go-freedesktop and go-widgets, native and in wasmdesk | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/desktop) |

## What every module is held to

- `CGO_ENABLED=0`: no cgo, and no shelling out to a command-line tool in place
  of a library.
- Cross-compiled for amd64, arm64, riscv64, loong64, ppc64le and s390x — the
  last big-endian, which keeps every wire encoding honest — and, where it
  applies, `js/wasm`. Twenty-two of the twenty-three libraries and tools do, each since it was added or since 2026-10-10, whichever is later;
  `notch` is built for six OS/arch targets only, and the other two are browser applications `js/wasm` ([Status]({{< relref "/status.md#what-ci-does-not-cover-yet" >}})).
- A statement-coverage gate in CI: 100% of the code each gate covers, in all twenty-six (`desktop` gates only its `./shell` package; `notch` leaves its platform-specific files out). Where a
  file cannot run in a test (a browser loop, a native run loop), the module
  says which file is left out and why. See [Status]({{< relref "/status.md" >}})
  for the exceptions.
- BSD-3-Clause.
