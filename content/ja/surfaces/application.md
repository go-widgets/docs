---
title: "アプリケーションとそのトレイ"
linkTitle: "アプリケーションとトレイ"
weight: 20
description: "go-widgets/application はウィンドウの上位のライフサイクルを担い、go-widgets/tray はメニューバーまたは通知領域にアイコンとメニューを置きます。"
tags: [surfaces, application, tray]
---

## アプリケーション {#the-application}

[`go-widgets/application`](https://github.com/go-widgets/application) は
[`window`]({{< relref "/surfaces/native-window.md" >}}) の上位のレイヤーです。ウィンドウを開き、そのループを回し、
最初のフレームが表示されたらトレイアイコンを取り付け、システムの現在の外観（ダークかライトか、アクセントカラー、
システムフォント）をアプリケーションに渡し、アクセシビリティツリーを公開し、最初のフレームが画面に表示されたら
`onReady` を呼び出します。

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

`handler` は `Handler`（`Frame`、`Resize`、マウス、スクロール、キーのイベント）を実装し、さらにオプションの
機能（外観、ショートカット、修飾キー付きのクリックとキー、副クリック、コンテキストメニュー、クリップボード、
アクセシビリティ、ネイティブコントロール）のどれでも実装できます。ループはハンドラをラップしません。
各機能を型アサーションで確認し、見つかったものに対応します。テストがパッケージ内のそれらのアサーションを
洗い出し、パッケージのドキュメントがそのすべてに言及していなければ失敗します。

取り付けられないトレイは、沈黙ではなく `Run` のエラーになります。`errors.Is(err, tray.ErrNoBackend)` で理由が
分かります。トレイがどうなってもウィンドウは必要というアプリケーションは、`Spec.Tray` を nil のままにして、
自前でトレイを実行します。

`Run` はループが戻るときにウィンドウを閉じるので、トレイアプリケーションの「開く」から `Run` をもう一度呼び出して
新しいウィンドウを開けます。ウィンドウではないホスト（デスクトップシェルやブラウザのタブ）向けには、`Bind` と
`BindScaled` が、同じハンドラに接続された `*toolkit.Surface` を返します。

## システムのライト/ダークモードに追従する {#light-and-dark}

application v0.19.0 以降、`ThemeSink` を実装したハンドラーは、追加の配線なしで
システムのライト/ダークモードに追従します。

```go
func (v *View) UseTheme(t *toolkit.Theme) { v.theme = t } // Frame では v.theme で描画する
```

`UseTheme` は最初のフレームの前と変更のたびに、常に UI スレッドで呼び出されます。
ウィジェットは作り直されないため、選択、スクロール位置、フォーカス、編集中の
テキストは切り替え後も保たれ、次のフレームは全体が描画されます。

「システム / ライト / ダーク」を提供するには、`Run` に `toolkit.ThemeManager` を
渡し、任意の場所から `SetMode` を呼びます。選択の保存はアプリケーションの役目です。

```go
family, _ := toolkit.ThemeFamilyNamed("default")
themes := toolkit.NewThemeManager(family)
themes.SetMode(saved) // toolkit.ThemeSystem、ThemeLight、ThemeDark
cfg := application.Config{Title: "App", Theme: themes}
```

`OpenWindow` で開いたウィンドウはこのマネージャーを共有します。`AppearanceSink`
(生のダークフラグ、アクセントカラー、システムフォント)は変わりません。
アクセントカラーはテーマに取り込まれません。`Bind` を使うホストは、ハンドラーの
テーマを自分で設定します。

| バックエンド | 起動時のシステムモード | 実行中の切り替えに追従 |
|---|---|---|
| macOS | はい | はい |
| Windows | はい | はい |
| X11、Wayland、GTK4 | はい(XDG デスクトップポータルが指定する場合) | はい(ポータルを再読み込み、キャッシュ 500 ms) |
| ブラウザータブ | はい | はい |
| wasmbox クライアント | はい(コンポジターが `color_scheme` を送る場合) | はい |
| Android | はい(ホストが通知する場合) | はい(切り替えでウィンドウを再描画) |

何も指定しないシステムがライトと解釈されることはありません。アプリケーションは
システムが最後に指定したモードを保ち、一度も指定がなければテーマの既定値を使います。
`AppearanceSink` にはこれが `SystemAppearance.Unknown` として渡ります。Linux では、
GTK4 は XDG デスクトップポータルに問い合わせ、0 から 1 の範囲外のアクセントカラーは
未設定とみなし、ポータルが応答しない読み取りでは直前の値を保ちます。

この表は application v0.21.0 のものです。go-widgets/window v0.116.0 と
go-widgets/android v0.18.1 が必要です。v0.19.0 は macOS、Windows、X11、Wayland で追従し、
v0.20.0 で GTK4、ブラウザータブ、wasmbox が加わりました。Android は v0.21.0 から追従します。
Linux では、ポータルが `NotFound` を返した場合は設定なしとみなし、失われたセッション
バスへの再接続は 10 秒に 1 回まで、ポータルの `SettingChanged` シグナルを購読し
(これをきっかけにした読み取りは 500 ms に 1 回まで)、`dbus-launch` は起動しません。

Android では APK の Java ホストがモードを通知するので、`go.mod` が要求するのと同じ
バージョンの `go-widgets/android` でビルドしてください。android v0.17.0 より前の
ホストは何も通知しません。アクセントカラーとシステムフォントはありません。システム
バーとキーボードの下の余白は、`UseTheme` が受け取るのと同じテーマ、または
`Config.Theme` のマネージャーのテーマで描かれます。ライトやダークを強制した場合も
同じです。

既知の制限: Android では、`ThemeSink` も `Config.Theme` もないアプリケーションの
余白は暗いままです。`ThemeSink` を実装するか、`Config.Theme` を設定してください。

未検証: 実際のデスクトップポータル、実際の Android 端末、動作中のデスクトップでの
テーマ切り替え。

## メニューバー {#menu-bar}

`application.Config.Menu` はトレイアイコンと同じ `tray.Menu` を受け取り、
アプリケーションのメニューバーとして設定します。`application.SetMenu` は
任意の goroutine から後で変更でき、メニューが変わったときだけ再設定します。
`tray.EditMenu()` は標準の編集メニュー (取り消す、カット、コピー、ペースト、
すべてを選択) です。

- macOS: 画面上部のメニュー。アプリケーションメニューが先頭に来ます。
- Windows: ウィンドウのメニューバー。キーの割り当てはテキストで表示されます。
- GTK 4: ウィンドウの内容の上に `GtkPopoverMenuBar` を置きます。キーの割り当てはウィンドウ全体のショートカットで、内容より優先されます。
- X11、Wayland、wasm、Android: `window.ErrNotSupported` を返し、`Run` は無視します。

## 2 つ目のウィンドウ {#second-window}

`application.OpenWindow(cfg, handler)` は、実行中のアプリケーションに独自の
ハンドラを持つ別のウィンドウを開き、`*Window` を返します。UI スレッド
(クリックハンドラなど)から呼んでください。`Run` が最初のウィンドウを開く前は
`ErrNoWindow`、対応しないバックエンドでは `ErrNotSupported` を返します。

```go
w, err := application.OpenWindow(
	application.WindowConfig{Title: "サーバーを追加", Width: 420, Height: 320},
	newAddServerForm(),
)
if err == nil {
	w.OnClose(func() { log.Println("フォームを閉じました") })
}
```

`(*Window).Close` で閉じ、`Raise` で前面に出し(閉じた後は `ErrNoWindow`)、
`OnClose` でコールバックを登録します(ウィンドウが既に閉じていれば直ちに実行)。
2 つ目のウィンドウを閉じても最初のウィンドウは動き続け、最初のウィンドウを閉じると
他も閉じます。ハンドラにはメインと同じ外観・クリップボード・再描画のサービスが渡されます。
下位層は `window.OpenChild(parent, cfg, root, onClose)` で、Cocoa、GTK 4、Win32 の
オプション機能です。X11、Wayland、wasm、Android は `window.ErrNotSupported` を返します。
親子関係とモーダルは提供しません。

## 描画されたウィジェットのアクセシビリティ {#painted-accessibility}

独自の[ツールキット]({{< relref "/rendering/toolkit.md#accessibility" >}})ウィジェットを描画するハンドラーは、`Accessible` を実装しない限り、プラットフォームのアクセシビリティ層からは不透明な長方形 1 枚にしか見えません。`application.A11yElementsOf(root)` は、ウィジェットツリーからその記述（各ウィジェットのロール、ラベル、値、境界。最大 `MaxA11yElements` = 1000）を作ります。

```go
func (v *View) A11yElements() []application.A11yElement {
	return application.A11yElementsOf(v.root)
}
```

macOS では、描画されたボタンが AX ツリーに `AXButton` としてラベル付きで現れ、それに対する `AXPress` はクリックになります。ハンドラーが埋め込むネイティブコントロールも、その隣のツリーに残ります。Windows（UI Automation）と Linux（AT-SPI）のバックエンドも同じ記述を使います。無効なウィジェットは `A11yElement.Disabled` として公開されます。macOS では `AXEnabled` が false、UI Automation では `IsEnabled` が false、AT-SPI オブジェクトでは `ENABLED` と `SENSITIVE` の状態が外れ、`StateChanged` シグナルで変更が通知されます。Windows のブリッジは引き続き要素の矩形を拒否します。

## トレイ {#the-tray}

トレイアイコンは OS との統合であり、描画されるウィジェットではありません。そのため
[`go-widgets/tray`](https://github.com/go-widgets/tray) は各プラットフォーム固有の API を、やはり
`CGO_ENABLED=0` のまま操作します。

| プラットフォーム | API | 経由するもの |
|---|---|---|
| macOS | `NSStatusItem`, `NSMenu` | purego と Objective-C ランタイム |
| Windows | `Shell_NotifyIcon`, `TrackPopupMenu` | `golang.org/x/sys/windows` |
| Linux | `StatusNotifierItem`, `com.canonical.dbusmenu` | DBus（Go で実装） |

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

ウィンドウのループをすでに実行しているプログラムは、`Run` にメインスレッドを渡せません。`Attach` は同じアイコンを
表示して戻り、`Quit` がそれを取り除きます。

ネイティブのバックエンドはデフォルトで有効で、覚えておくべきビルドタグはありません。バックエンドがない
プラットフォームでは、`Run` は `ErrNoBackend` を返します。これは「ここにはトレイがない」ことと、何もせずに
黙っているトレイとを区別するためです。テストやヘッドレスのサービスは `WithBackend(tray.NewHeadless())` を
渡します。

### 通知

`(*Tray).Notify(tray.Notification{Title, Body, OnClick})` はネイティブのシステム通知を出します。macOS では UNUserNotificationCenter、Linux では `org.freedesktop.Notifications`、Windows では Shell_NotifyIcon のバルーンです。タイトルは最大 63 ルーン、本文は最大 255 ルーンです（`MaxNotificationTitle`、`MaxNotificationBody`）。タイトルが空だと `ErrEmptyTitle` になります。エラーは原因を示します。`ErrNoNotifier`（バックエンドなし）、`ErrNotRunning`、`ErrNotBundled`（macOS はアプリバンドルにだけ配信します）、`ErrNotAuthorized`（ユーザーが拒否）。`tray.NewHeadless()` は送られた内容をテスト用に `Headless.Notified` に記録します。

## ノッチ {#the-notch}

ノッチのある MacBook では、複数のアプリケーションが [notchd](https://github.com/go-macos/notchd) デーモンを介してノッチを共有できます。各アプリケーションは両側に*イヤー*（アイコンと短いテキスト）を表示したり、通知を出したり、メニューからの選択をユーザーに求めたりします。[`go-widgets/notch`](https://github.com/go-widgets/notch) は go-widgets 側で、描画サーフェスではなくこのデーモンのクライアントであり、ビューモデルとして提供されます。`tray` には含めず独立したモジュールにしているのは、connect-go と protobuf を必要とするためで、OS ごとのトレイバックエンドにそれらを持たせるべきではないからです。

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

`Start` はセッションが接続される前に戻るため、直後の `Notify` は `ErrUnavailable` を返します。`Status` が `Attached` になったら再度送ってください。

`Status`、`Reason`、`Left`、`Right`、`Evicted`、`LastError` はバインドできるオブザーバブルです。UI ゴルーチン以外で起きたことは、渡した `mvvm.Queue` を通って戻り、フレームごとに処理されるので、ハンドラはウィジェットのある場所で実行されます。

ノッチがない場合（ソケットを設定していない限り、ほかのすべての OS）や notchd が動いていない場合、ステータスは理由付きの `Unavailable` になります。`Notify` と `ShowMenu` はエラーを返し、設定したイヤーは notchd が現れるまで保持され、ハングもパニックも起きません。テキストとアイコンのサイズは、送信前に notchd の上限に照らして検査されます。テストは一時的な Unix ソケット上の偽の notchd を使い、`-tags live` のテストはインストール済みのデーモンと通信します。

## ネイティブダイアログ

`application.OpenFile`、`SaveFile`、`Alert`、`Confirm` は、プラットフォーム固有のダイアログを表示します。macOS では NSOpenPanel、NSSavePanel、NSAlert、GTK では GtkFileDialog と GtkAlertDialog（GTK 4.10 以降）、Windows では IFileDialog と TaskDialog を使います。

```go
err := application.OpenFile(application.OpenOptions{
    Title: "開く", Multiple: true,
    Filters: []application.Filter{{Name: "画像", Extensions: []string{"png", "jpg"}}},
}, func(r application.OpenResult) { /* r.Paths、または r.Err == application.ErrCancelled */ })
```

呼び出しはすぐに戻り、どの goroutine からでも安全に使えます。コールバックは専用の goroutine で正確に 1 回だけ実行され、UI スレッドでは実行されません。呼び出し自体がエラーを返した場合、コールバックは呼ばれません。`Run` がウィンドウを開く前は `ErrNoWindow`、ネイティブダイアログのないバックエンド（X11、Wayland、wasm）では `ErrNotSupported`、上限超過、NUL バイト、UTF-8 でない文字列は `ErrInvalidDialog` が返ります。パスはプラットフォームが返した形のまま返され、解決されることはありません。

## リンクを開く

`application.OpenURL(rawURL)` は `http` または `https` の URL をユーザーのブラウザで開きます。macOS では NSWorkspace、Windows では ShellExecuteW、Linux では OpenURI ポータルに続いて `xdg-open` を使います。URL にはホストが必要で、ポートがある場合は 1〜65535、全体は 8 KiB 以下でなければなりません。それ以外は `ErrURLScheme` または `ErrURLInvalid` で拒否され、ランチャーのないプラットフォームでは `ErrOpenURLUnsupported` が返ります。
