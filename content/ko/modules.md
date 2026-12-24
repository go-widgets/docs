---
title: "모듈"
weight: 50
description: "go-widgets의 스물여섯 개 모듈, 각 모듈의 용도, 그리고 소스와 API 참조 문서의 위치."
tags: [modules]
---

API 참조 문서는 릴리스된 태그를 따라가는 [pkg.go.dev](https://pkg.go.dev/)가
소스에서 생성합니다. 이 페이지들은 설명을 제공할 뿐 그 내용을 복사하지 않습니다.
태그는 작성 시점의 최신 태그이며, 기준은 각 저장소 자체의 태그 목록입니다.

| 모듈 | 태그 | 설명 | 참조 문서 |
|---|---|---|---|
| [`painter`](https://github.com/go-widgets/painter) | v0.24.0 | [그리기 경계]({{< relref "/rendering/painter.md" >}}): 픽셀 및 셀 페인터 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/painter) |
| [`toolkit`](https://github.com/go-widgets/toolkit) | v0.364.0 | [위젯 세트]({{< relref "/rendering/toolkit.md" >}}), 테마, 레이아웃, 텍스트 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/toolkit) |
| [`skin`](https://github.com/go-widgets/skin) | v0.3.0 | [데이터로 기술한 위젯]({{< relref "/rendering/skin.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/skin) |
| [`gpupainter`](https://github.com/go-widgets/gpupainter) | v0.4.0 | GPU용으로 프레임을 기록하는 `painter.Painter`(go-gfx/gpu2d): [Metal 또는 WebGPU]({{< relref "/surfaces/browser.md" >}}), CPU 페인터와 바이트 단위로 동일 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/gpupainter) |
| [`shellterm`](https://github.com/go-widgets/shellterm) | v0.1.0 | 줄 단위 터미널: 툴킷의 `Terminal`과 줄 편집기를 사용자가 제공하는 셸 앞에 둡니다 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/shellterm) |
| [`tabler-icons`](https://github.com/go-widgets/tabler-icons) | v0.2.0 | `toolkit.SVGGlyph`용으로 내장된 SVG 형태의 [Tabler Icons](https://tabler.io/icons)(MIT). 현재 아이콘 14개, `settings`부터 `plus`까지 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tabler-icons) |
| [`isoicons`](https://github.com/go-widgets/isoicons) | v0.4.0 | 툴킷의 아이소메트릭 다이어그램용 아이소메트릭 아이콘 팩(클라우드 네이티브, AWS) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/isoicons) |
| [`mvvm`](https://github.com/go-widgets/mvvm) | v0.15.0 | [옵저버블, 커맨드, 바인더, 실행 취소]({{< relref "/state/mvvm.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvm) |
| [`mvvmtk`](https://github.com/go-widgets/mvvmtk) | v0.15.0 | [툴킷 위젯을 위한 단일 호출 바인더]({{< relref "/state/mvvm.md#mvvmtk-one-call-per-widget" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvmtk) |
| [`notch`](https://github.com/go-widgets/notch) | v0.1.0 | [notchd 데몬의 클라이언트: MacBook 노치의 이어, 알림, 메뉴]({{< relref "/surfaces/application.md#the-notch" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/notch) |
| [`lineedit`](https://github.com/go-widgets/lineedit) | v0.1.1 | 순수 모델로서의 줄 편집기: 기록, 역방향 검색, Tab 자동 완성; 표준 라이브러리만 사용 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/lineedit) |
| [`vt`](https://github.com/go-widgets/vt) | v0.1.0 | 순수 모델로서의 터미널 에뮬레이터: ECMA-48 과 xterm 하위 집합, 바이트를 입력받아 셀을 출력; 아무것도 응답하지 않음; 표준 라이브러리만 사용 | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/vt) |
| [`vcs`](https://github.com/go-widgets/vcs) | v0.1.0 | 작업 트리의 각 파일이 어떤 상태인지와 드라이버 레지스트리; 표준 라이브러리만 사용. git 드라이버는 중첩 모듈 `vcs/git`(`git/v0.1.0`) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/vcs) |
| [`data`](https://github.com/go-widgets/data) | v0.4.0 | [타입이 있는 레코드, 쿼리, 로컬 또는 원격 저장소]({{< relref "/state/data.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/data) |
| [`window`](https://github.com/go-widgets/window) | v0.91.0 | 여덟 가지 백엔드를 지원하는 [네이티브 창]({{< relref "/surfaces/native-window.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/window) |
| [`application`](https://github.com/go-widgets/application) | v0.9.0 | 창 위에 놓이는 [애플리케이션 수명 주기]({{< relref "/surfaces/application.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/application) |
| [`tray`](https://github.com/go-widgets/tray) | v0.16.0 | [트레이 아이콘과 그 메뉴]({{< relref "/surfaces/application.md#the-tray" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tray) |
| [`webcanvas`](https://github.com/go-widgets/webcanvas) | v0.9.0 | [브라우저 `<canvas>`에 그리는 장면]({{< relref "/surfaces/browser.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/webcanvas) |
| [`tui`](https://github.com/go-widgets/tui) | v0.62.0 | [터미널 렌더링과 셀 기반 네이티브 위젯]({{< relref "/surfaces/terminal.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/tui) |
| [`android`](https://github.com/go-widgets/android) | v0.16.0 | [CGO 없는 프로세스가 그리는 APK]({{< relref "/surfaces/android.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/android) |
| [`svg`](https://github.com/go-widgets/svg) | v0.7.0 | [SVG 또는 PNG로 렌더링]({{< relref "/surfaces/snapshots.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/svg) |
| [`mvvmlint`](https://github.com/go-widgets/mvvmlint) | v0.4.2 | [MVVM 검사]({{< relref "/guard-rails/mvvmlint.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/mvvmlint) |
| [`bricolint`](https://github.com/go-widgets/bricolint) | v0.4.1 | [직접 그린 UI 금지 검사]({{< relref "/guard-rails/bricolint.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/bricolint) |
| [`app-template`](https://github.com/go-widgets/app-template) | v0.5.0 | [애플리케이션의 출발점]({{< relref "/getting-started.md" >}}) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/app-template) |
| [`gallery`](https://github.com/go-widgets/gallery) | v0.7.0 | 모든 위젯 계열의 [라이브 데모](https://go-widgets.github.io/gallery/) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/gallery) |
| [`desktop`](https://github.com/go-widgets/desktop) | v0.20.0 | go-freedesktop과 go-widgets를 조합한 데스크톱 셸(네이티브 및 wasmdesk) | [pkg.go.dev](https://pkg.go.dev/github.com/go-widgets/desktop) |

## 모든 모듈이 지키는 기준 {#what-every-module-is-held-to}

- `CGO_ENABLED=0`: cgo를 쓰지 않으며, 라이브러리 대신 명령줄 도구를 호출하지도
  않습니다.
- amd64, arm64, riscv64, loong64, ppc64le, s390x용으로 크로스 컴파일합니다.
  s390x는 마지막 빅엔디언 대상으로, 모든 와이어 인코딩을 엄밀하게 유지해 줍니다.
  해당되는 경우 `js/wasm`용으로도 컴파일합니다. 스물세 개의 라이브러리와 도구 중 스물두 개는
  추가된 때부터, 또는 2026-10-10부터 중 더 늦은 시점부터 그렇게 하고 있으며, `notch`는 여섯 개의 OS/아키텍처 대상으로만 빌드되고 나머지 둘은 `js/wasm`용 브라우저
  애플리케이션입니다([상태]({{< relref "/status.md#what-ci-does-not-cover-yet" >}})).
- CI의 구문 커버리지 게이트: 스물여섯 개 모두에서 각 게이트가 다루는 코드는 100%입니다(`desktop`은 `./shell` 패키지만, `notch`는 플랫폼별 파일을 제외합니다). 테스트에서 실행할 수 없는
  파일(브라우저 루프, 네이티브 실행 루프)이 있으면 모듈이 어느 파일이 제외되었는지와
  그 이유를 밝힙니다. 예외는 [상태]({{< relref "/status.md" >}})를 참조하십시오.
- BSD-3-Clause.
