---
title: "애플리케이션과 트레이"
linkTitle: "애플리케이션과 트레이"
weight: 20
description: "go-widgets/application은 창 위의 수명 주기를 소유하고, go-widgets/tray는 메뉴 막대나 알림 영역에 아이콘과 메뉴를 둡니다."
tags: [surfaces, application, tray]
---

## 애플리케이션 {#the-application}

[`go-widgets/application`](https://github.com/go-widgets/application)은
[`window`]({{< relref "/surfaces/native-window.md" >}}) 위의 계층입니다. 창을 열고,
루프를 구동하고, 첫 프레임이 나타난 뒤 트레이 아이콘을 붙이고, 실시간 시스템
모양(어두운 모드 또는 밝은 모드, 강조색, 시스템 글꼴)을 애플리케이션에 전달하고,
접근성 트리를 게시하며, 첫 프레임이 화면에 나타나면 `onReady`를 호출합니다.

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

`handler`는 `Frame`, `Resize`, 마우스, 스크롤, 키 이벤트로 이루어진 `Handler`를
구현하며, 선택적 기능(capability)을 얼마든지 구현할 수 있습니다. 모양, 단축키,
수정자가 있는 클릭과 키, 보조 클릭, 컨텍스트 메뉴, 클립보드, 접근성, 네이티브
컨트롤입니다. 루프는 핸들러를 감싸지 않고, 각 기능을 타입 단언으로 확인하여 찾은
것을 지원합니다. 테스트가 패키지에서 이 단언을 찾아내며, 패키지 문서가 그 모두를
명시하지 않으면 실패합니다.

붙일 수 없는 트레이는 침묵이 아니라 `Run`의 오류입니다. `errors.Is(err,
tray.ErrNoBackend)`로 이유를 알 수 있습니다. 트레이에 무슨 일이 생기든 창이 필요한
애플리케이션은 `Spec.Tray`를 nil로 두고 트레이를 따로 실행합니다.

`Run`은 루프가 반환될 때 창을 닫으므로, 트레이 애플리케이션의 "Open"은 `Run`을 다시
호출하여 새 창을 얻을 수 있습니다. 창이 아닌 호스트(데스크톱 셸, 브라우저 탭)를
위해서는 `Bind`와 `BindScaled`가 같은 핸들러에 연결된 `*toolkit.Surface`를
반환합니다.

## 시스템의 라이트/다크 모드 따르기 {#light-and-dark}

application v0.19.0부터 `ThemeSink`를 구현한 핸들러는 추가 연결 없이 시스템의
라이트/다크 모드를 따릅니다.

```go
func (v *View) UseTheme(t *toolkit.Theme) { v.theme = t } // Frame에서 v.theme으로 그립니다
```

`UseTheme`은 첫 프레임 전과 변경이 있을 때마다 항상 UI 스레드에서 호출됩니다.
위젯은 다시 만들어지지 않으므로 선택, 스크롤 위치, 포커스, 편집 중인 텍스트가
전환 후에도 유지되며, 다음 프레임은 전체가 표시됩니다.

시스템 / 라이트 / 다크를 제공하려면 `Run`에 `toolkit.ThemeManager`를 넘기고
어디서든 `SetMode`를 호출하십시오. 선택을 저장하는 일은 애플리케이션의 몫입니다.

```go
family, _ := toolkit.ThemeFamilyNamed("default")
themes := toolkit.NewThemeManager(family)
themes.SetMode(saved) // toolkit.ThemeSystem, ThemeLight 또는 ThemeDark
cfg := application.Config{Title: "App", Theme: themes}
```

`OpenWindow`로 연 창은 이 관리자를 공유합니다. `AppearanceSink`(원시 다크 플래그,
강조 색, 시스템 글꼴)는 그대로이며, 강조 색은 테마에 반영되지 않습니다. `Bind`를
쓰는 호스트는 핸들러의 테마를 직접 설정합니다.

| 백엔드 | 시작 시 시스템 모드 | 실행 중 전환 따라가기 |
|---|---|---|
| macOS | 예 | 예 |
| Windows | 예 | 예 |
| X11, Wayland, GTK4 | 예(XDG 데스크톱 포털이 알려 줄 때) | 예(포털 다시 읽기, 500 ms 캐시) |
| 브라우저 탭 | 예 | 예 |
| wasmbox 클라이언트 | 예(컴포지터가 `color_scheme`을 보낼 때) | 예 |
| Android | 예(호스트가 알려 주는 경우) | 예(전환 시 창을 다시 그림) |

아무것도 알려 주지 않는 시스템은 라이트로 해석되지 않습니다. 애플리케이션은
시스템이 마지막으로 알려 준 모드를 유지하고, 한 번도 없었다면 테마의 기본값을
씁니다. `AppearanceSink`에는 `SystemAppearance.Unknown`으로 전달됩니다. Linux에서
GTK4는 XDG 데스크톱 포털에 묻고, 0에서 1 범위를 벗어난 강조 색은 설정되지 않은
것으로 보며, 포털이 응답하지 않는 읽기는 마지막 값을 유지합니다.

이 표는 application v0.21.0 기준입니다. go-widgets/window v0.116.0과
go-widgets/android v0.18.1이 필요합니다. v0.19.0은 macOS, Windows, X11, Wayland에서
따라갔고, v0.20.0에서 GTK4, 브라우저 탭, wasmbox가 추가되었으며, Android는 v0.21.0부터
따라갑니다. Linux에서는 포털이 `NotFound`로 답하면 설정되지 않은 것으로 보고, 끊어진 세션
버스는 10초에 한 번까지만 다시 연결하며, 포털의 `SettingChanged` 시그널을
구독하고(이 시그널로 시작되는 읽기는 500 ms에 한 번까지), `dbus-launch`는 실행하지
않습니다.

Android에서는 APK의 Java 호스트가 모드를 알려 주므로, `go.mod`가 요구하는 것과 같은
`go-widgets/android` 버전으로 빌드하십시오. android v0.17.0 이전의 호스트는 아무것도
알려 주지 않습니다. 강조 색과 시스템 글꼴은 없습니다. 시스템 표시줄과 키보드 아래의
여백은 `UseTheme`이 받는 것과 같은 테마, 또는 `Config.Theme` 관리자의 테마로
그려지며, 라이트나 다크를 강제한 경우도 마찬가지입니다.

알려진 제한: Android에서 `ThemeSink`도 `Config.Theme`도 없는 애플리케이션은 여백이
어두운 상태로 남습니다. `ThemeSink`를 구현하거나 `Config.Theme`를 설정하십시오.

확인하지 않은 것: 실제 데스크톱 포털, 실제 Android 기기, 실행 중인 데스크톱에서의
테마 전환.

## 메뉴 막대 {#menu-bar}

`application.Config.Menu`는 트레이 아이콘이 쓰는 것과 같은 `tray.Menu`를 받아
애플리케이션의 메뉴 막대로 설치합니다. `application.SetMenu`는 나중에 어느
goroutine에서든 바꿀 수 있고, 메뉴가 바뀐 경우에만 다시 설치합니다.
`tray.EditMenu()`는 표준 편집 메뉴(실행 취소, 잘라내기, 복사, 붙여넣기,
모두 선택)입니다.

- macOS: 화면 위쪽의 메뉴이며 애플리케이션 메뉴가 맨 앞에 옵니다.
- Windows: 창의 메뉴 막대이며 단축키는 텍스트로 표시됩니다.
- GTK 4: 창 내용 위에 `GtkPopoverMenuBar`를 둡니다. 단축키는 창 전체의 단축키이며 내용보다 우선합니다.
- X11, Wayland, wasm, Android: `window.ErrNotSupported`를 반환하며 `Run`은 이를 무시합니다.

## 두 번째 창 {#second-window}

`application.OpenWindow(cfg, handler)`는 실행 중인 애플리케이션에 자체
핸들러를 가진 다른 창을 열고 `*Window`를 반환합니다. UI 스레드(예: 클릭
핸들러)에서 호출하세요. `Run`이 첫 창을 열기 전에는 `ErrNoWindow`, 지원하지
않는 백엔드에서는 `ErrNotSupported`를 반환합니다.

```go
w, err := application.OpenWindow(
	application.WindowConfig{Title: "서버 추가", Width: 420, Height: 320},
	newAddServerForm(),
)
if err == nil {
	w.OnClose(func() { log.Println("폼이 닫혔습니다") })
}
```

`(*Window).Close`는 창을 닫고, `Raise`는 맨 앞으로 가져오며(닫힌 뒤에는
`ErrNoWindow`), `OnClose`는 콜백을 등록합니다(창이 이미 닫혔다면 즉시 실행).
두 번째 창을 닫아도 첫 창은 계속 실행되고, 첫 창을 닫으면 나머지도 닫힙니다.
핸들러는 메인과 같은 외관, 클립보드, 다시 그리기 서비스를 받습니다. 하위
계층은 `window.OpenChild(parent, cfg, root, onClose)`로, Cocoa, GTK 4, Win32
백엔드의 선택적 기능입니다. X11, Wayland, wasm, Android는
`window.ErrNotSupported`를 반환합니다. 부모 관계와 모달은 제공하지 않습니다.

## 그려진 위젯의 접근성 {#painted-accessibility}

자체 [툴킷]({{< relref "/rendering/toolkit.md#accessibility" >}}) 위젯을 그리는 핸들러는 `Accessible`을 구현하지 않으면 플랫폼의 접근성 계층에는 불투명한 사각형 하나로만 보입니다. `application.A11yElementsOf(root)`는 위젯 트리에서 그 설명(각 위젯의 역할, 레이블, 값, 경계. 최대 `MaxA11yElements` = 1000)을 만듭니다.

```go
func (v *View) A11yElements() []application.A11yElement {
	return application.A11yElementsOf(v.root)
}
```

macOS에서는 그려진 버튼이 AX 트리에 레이블과 함께 `AXButton`으로 나타나고, 그 버튼에 대한 `AXPress`는 클릭이 됩니다. 핸들러가 내장하는 네이티브 컨트롤도 그 옆에 트리에 남습니다. Windows(UI Automation)와 Linux(AT-SPI) 백엔드도 같은 설명을 사용합니다. 비활성 위젯은 `A11yElement.Disabled`로 공개됩니다. macOS에서는 `AXEnabled`가 false, UI Automation에서는 `IsEnabled`가 false이며, AT-SPI 객체는 `ENABLED`와 `SENSITIVE` 상태를 잃고 `StateChanged` 신호로 변경을 알립니다. Windows 브리지는 여전히 요소 사각형을 거부합니다.

## 트레이 {#the-tray}

트레이 아이콘은 그려지는 위젯이 아니라 OS 통합이므로,
[`go-widgets/tray`](https://github.com/go-widgets/tray)는 각 플랫폼 고유의 API를
구동하며, 여기서도 `CGO_ENABLED=0`입니다.

| 플랫폼 | API | 경유 |
|---|---|---|
| macOS | `NSStatusItem`, `NSMenu` | purego와 Objective-C 런타임 |
| Windows | `Shell_NotifyIcon`, `TrackPopupMenu` | `golang.org/x/sys/windows` |
| Linux | `StatusNotifierItem`, `com.canonical.dbusmenu` | Go로 구현한 DBus |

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

이미 창의 루프를 실행 중인 프로그램은 `Run`에 메인 스레드를 줄 수 없습니다.
`Attach`는 같은 아이콘을 띄우고 바로 반환하며, `Quit`이 이를 내립니다.

네이티브 백엔드는 기본으로 켜져 있으며 기억해야 할 빌드 태그는 없습니다. 네이티브
백엔드가 없는 플랫폼에서 `Run`은 `ErrNoBackend`를 반환합니다. "여기에는 트레이가
없다"와 조용히 아무것도 하지 않는 트레이를 구분해 주는 것입니다. 테스트나 헤드리스
서비스는 `WithBackend(tray.NewHeadless())`를 전달합니다.

### 알림

`(*Tray).Notify(tray.Notification{Title, Body, OnClick})`는 네이티브 시스템 알림을 띄웁니다. macOS에서는 UNUserNotificationCenter, Linux에서는 `org.freedesktop.Notifications`, Windows에서는 Shell_NotifyIcon 풍선입니다. 제목은 최대 63룬, 본문은 최대 255룬입니다(`MaxNotificationTitle`, `MaxNotificationBody`). 제목이 비어 있으면 `ErrEmptyTitle`입니다. 오류는 원인을 알려 줍니다. `ErrNoNotifier`(백엔드 없음), `ErrNotRunning`, `ErrNotBundled`(macOS는 앱 번들에만 전달함), `ErrNotAuthorized`(사용자가 거부함). `tray.NewHeadless()`는 보낸 내용을 테스트용으로 `Headless.Notified`에 기록합니다.

## 노치 {#the-notch}

노치가 있는 MacBook에서는 여러 애플리케이션이 [notchd](https://github.com/go-macos/notchd) 데몬을 통해 노치를 공유할 수 있습니다. 각 애플리케이션은 양쪽에 *이어*(아이콘과 짧은 텍스트)를 표시하거나, 알림을 띄우거나, 사용자에게 메뉴에서 고르도록 요청합니다. [`go-widgets/notch`](https://github.com/go-widgets/notch)는 go-widgets 쪽 구성 요소로, 그리기 표면이 아니라 이 데몬의 클라이언트이며 뷰모델로 제공됩니다. `tray`에 넣지 않고 별도 모듈로 둔 이유는 connect-go와 protobuf가 필요한데, OS별 트레이 백엔드가 이를 끌어안아서는 안 되기 때문입니다.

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

`Start`는 세션이 연결되기 전에 반환하므로, 곧바로 호출한 `Notify`는 `ErrUnavailable`을 돌려줍니다. `Status`가 `Attached`가 되면 다시 보내세요.

`Status`, `Reason`, `Left`, `Right`, `Evicted`, `LastError`는 바인딩할 수 있는 옵저버블입니다. UI 고루틴 밖에서 일어난 일은 전달한 `mvvm.Queue`를 통해 돌아오며 프레임마다 비워지므로, 핸들러는 위젯이 있는 곳에서 실행됩니다.

노치가 없거나(소켓을 설정하지 않은 다른 모든 OS) notchd가 실행 중이지 않으면 상태는 이유와 함께 `Unavailable`이 됩니다. `Notify`와 `ShowMenu`는 오류를 반환하고, 설정한 이어는 notchd가 나타날 때까지 기억되며, 멈추거나 패닉하는 일은 없습니다. 텍스트와 아이콘 크기는 무엇이든 보내기 전에 notchd의 한도에 맞춰 검사됩니다. 테스트는 임시 Unix 소켓 위의 가짜 notchd를 사용하며, `-tags live` 테스트는 설치된 데몬과 통신합니다.

## 네이티브 대화상자

`application.OpenFile`, `SaveFile`, `Alert`, `Confirm`은 플랫폼 고유의 대화상자를 표시합니다. macOS에서는 NSOpenPanel, NSSavePanel, NSAlert, GTK에서는 GtkFileDialog와 GtkAlertDialog(GTK 4.10 이상), Windows에서는 IFileDialog와 TaskDialog를 사용합니다.

```go
err := application.OpenFile(application.OpenOptions{
    Title: "열기", Multiple: true,
    Filters: []application.Filter{{Name: "이미지", Extensions: []string{"png", "jpg"}}},
}, func(r application.OpenResult) { /* r.Paths 또는 r.Err == application.ErrCancelled */ })
```

호출은 즉시 반환되며 어떤 goroutine에서든 안전합니다. 콜백은 자체 goroutine에서 정확히 한 번 실행되고 UI 스레드에서는 실행되지 않으며, 호출 자체가 오류를 반환하면 호출되지 않습니다. `Run`이 창을 열기 전에는 `ErrNoWindow`, 네이티브 대화상자가 없는 백엔드(X11, Wayland, wasm)에서는 `ErrNotSupported`, 한도 초과, NUL 바이트, UTF-8이 아닌 텍스트에는 `ErrInvalidDialog`가 반환됩니다. 경로는 플랫폼이 준 그대로 반환되며 해석되지 않습니다.

## 링크 열기

`application.OpenURL(rawURL)`은 `http` 또는 `https` URL을 사용자의 브라우저에서 엽니다. macOS에서는 NSWorkspace, Windows에서는 ShellExecuteW, Linux에서는 OpenURI 포털 다음 `xdg-open`을 사용합니다. URL에는 호스트가 있어야 하고, 포트가 있다면 1~65535, 전체는 8 KiB 이하여야 합니다. 그 외에는 `ErrURLScheme` 또는 `ErrURLInvalid`로 거부되며, 런처가 없는 플랫폼은 `ErrOpenURLUnsupported`를 반환합니다.
