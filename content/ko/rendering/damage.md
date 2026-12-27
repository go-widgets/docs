---
title: "자체 보고 손상"
linkTitle: "자체 보고 손상"
weight: 46
description: "툴킷 위젯은 Damager.MarkDirty로 무엇이 바뀌었는지 씬에 알리고, Scene.Render는 호출자의 Invalidate 없이 다시 그립니다. SelfReportOracle로 테스트하며, 이 페이지는 어떤 위젯이 지원하고 무엇이 남았는지 정리합니다."
tags: [rendering, toolkit, scene, testing]
---

위젯은 변경할 때마다 애플리케이션이 `Scene.Invalidate`를 호출하는 대신, 무엇이
바뀌었는지 스스로 씬에 알릴 수 있습니다. 이 기능은 toolkit v0.424.0부터
v0.453.0까지 제공되었습니다(설계: go-widgets/toolkit#662). 다음
`Scene.Render`는 보고된 영역만 다시 그리며, 한 프레임 안의 여러 보고는
병합됩니다.

## 위젯이 해야 할 일 {#what-a-widget-must-do}

`toolkit.Damager`를 정확히 한 번 임베드하고, 그리는 내용이 바뀔 때마다
`MarkDirty()`(위젯 전체) 또는 `MarkDirtyRect(r)`를 호출합니다. `r`은 위젯의
로컬 좌표입니다. `(0, 0)`은 위젯 `Bounds()`의 왼쪽 위 모서리이며 부모의
모서리가 아닙니다. `Bounds()`가 `{0, 54, 210, 256}`인 위젯은 첫 행을
`MarkDirtyRect(Rect{0, 0, 210, 20})`로 보고하며, `Rect{0, 54, 210, 20}`으로는
절대 보고하지 않습니다. 위젯의 위치는 씬이 직접 더하므로, 부모 좌표의 사각형은
화면에 낡은 영역을 남깁니다.

```go
type Meter struct {
	toolkit.Damager
	// ... 위젯 자신의 상태와 Widget 메서드: Bounds, Draw, HitTest, OnEvent, ...
	value int
}

func (m *Meter) Set(v int) {
	if v == m.value {
		return
	}
	m.value = v
	m.MarkDirty() // 호출자의 Scene.Invalidate 불필요
}
```

- 씬은 위젯이 트리에 들어올 때 자신의 노드를 그 위젯의 `DamageSink`로 연결하고,
  트리를 떠날 때는 자신의 싱크만 분리합니다. 따라서 다른 씬으로 옮긴 위젯은
  새 씬의 싱크를 유지합니다. 호스트는 `toolkit.DamageSink`를 구현하고, 위젯은
  `toolkit.DamageReporter`(`SetDamageSink`, `DamageSink`)로 이를 노출합니다.
- 호스트가 없으면 `MarkDirty`와 `MarkDirtyRect`는 nil 검사 한 번일 뿐 메모리를
  할당하지 않으므로 부담 없이 호출할 수 있습니다.
- 모든 호출은 그리기를 수행하는 UI 스레드에서 이루어집니다.
- 위젯당 `Damager`는 하나만, 가장 얕은 깊이에 임베드합니다. 스스로 보고하는
  다른 위젯을 감싸는 래퍼는 `SetDamageSink`와 `DamageSink`를 전달합니다.
- 스스로 보고하는 하위 위젯을 그리면서 `Children()`으로 노출하지 않는 복합
  위젯은 각각에 자체 싱크를 주어야 합니다(`Children()`으로 노출된 위젯은 대신
  씬의 싱크를 받습니다).
  `sub.SetDamageSink(toolkit.OffsetSink{Parent: c, Child: sub})`를 사용합니다. 이 싱크는 보고를 복합 위젯의 좌표로 옮기고, 영(0) `Rect`("하위
  위젯 전체")를 하위 위젯의 전체 사각형으로 바꿉니다. 각 하위 위젯에 씬의
  싱크를 주면 사각형이 잘못된 좌표 공간에서 보고됩니다.
- `SetDamageSink`가 "싱크 없음"으로 정규화하는 것은 인터페이스에 담긴 타입이
  있는 nil 포인터 `(*T)(nil)`뿐입니다. 싱크 타입 안의 nil map, slice, func,
  channel은 감지되지 않습니다.

`Scene.Invalidate(w)`는 계속 동작하며, 위젯이 스스로 보고하지 않는 변경을
애플리케이션이 알리는 방법으로 남아 있습니다. `w`를 반영하는 노드를 더럽힘
상태로 표시하고, `w`가 마지막으로 그려진 곳과 지금 있는 곳을 모두 덮는 손상을
기록하므로 이동이나 크기 조정 시 비워진 영역도 다시 그려집니다. 트리에 없는
위젯을 무효화해도 아무 일도 일어나지 않습니다.

## 씬이 대신 해 주는 일 {#what-the-scene-does-for-you}

위젯의 보고가 전혀 없어도 `Scene`은 다음을 다시 그립니다.

- 트리에 추가된 위젯.
- 제거된 위젯이 비운 사각형(그 인덱스 항목은 해제됩니다).
- 레이아웃 패스나 컨테이너 간 이동으로 옮겨진 위젯의 이전 위치와 새 위치.
- 스크롤된 `ScrollView`.

스크롤된 `ScrollView` 안 위젯의 보고는 그려지는 위치에 반영되고, 해당 위젯에
대한 `Scene.Invalidate`도 그려진 위치를 덮습니다. 형제 사이의 Z 순서 변경은
아직 자동으로 보고되지 않습니다.

## 테스트: 증분 대 전체 오라클 {#testing-it-the-incremental-versus-full-oracle}

`github.com/go-widgets/toolkit/scene/scenetest`의 `scenetest.SelfReportOracle`은
`Invalidate`를 한 번도 호출하지 않고 모델 변경 스크립트를 재생합니다.
위젯이 보고한 손상으로 증분 방식으로 다시 그리는 프레임버퍼를 유지하며, 첫
프레임 이후와 각 단계 이후에 그 버퍼가 같은 트리를 비워 둔 버퍼에 전체
`Draw`한 결과와 다르면 실패합니다. 실패 메시지에 단계가 표시되며, 오라클은 처음 실패한 단계에서 멈춥니다.

```go
func TestMeterReportsItsOwnDamage(t *testing.T) {
	m := NewMeter()
	root := hostThatHolds(m) // 위젯이 들어갈 수 있는 아무 컨테이너
	scenetest.SelfReportOracle(t, root, 210, 310, nil, []func(){
		func() { m.Set(3) },
		func() { m.Set(7) },
		func() { m.Set(0) },
	})
}
```

시그니처는 `SelfReportOracle(t, root, w, h, th, script) (quiet int)`입니다.
`th`는 nil일 수 있으며(기본 라이트 테마), `root`는 `w` x `h`를 채우도록
배치됩니다. 트리는 한 번의 호출로 소비되므로 시나리오마다 새로 만드세요.
손상이 전혀 없던 단계의 수를 반환하므로, 보여야 할 변경이 조용히 사라지지
않았는지 호출자가 확인할 수 있습니다. 키보드만이 아니라 화면을 바꾸는 모든
경로를 다루세요. IME 삽입, 프로그램에서의 setter, 실행 취소는 각각 별도의
진입점을 가집니다. `MarkDirty`를 빠뜨린 단계는 그 단계에서 달라진 픽셀 수로
나타납니다.

## 보고하는 위젯 {#which-widgets-report}

| 위젯 | 보고하는 것 |
|---|---|
| `Entry` | 입력, 커서 키, 포커스, `SetText`, 바인딩된 `Text()`, IME 조합 중 문자열. 캐럿 이동이나 깜박임은 캐럿 선만 보고합니다(toolkit v0.432.0). 아래를 참고하세요 |
| `ListBox` | 선택, 스크롤, 포커스, 드래그 앤 드롭 표시. 스크롤 없는 선택 이동은 이전 행과 새 행만 손상 영역으로 보고합니다(toolkit v0.433.1, 200x400 목록에서 80000 px 대신 7200 px). 아래 참고 |
| `TextView` | 편집, 선택, 스크롤, 포커스, IME 미리보기, 주석, 미니맵 표시, 글꼴. 커서 이동이나 깜박임은 커서의 두 셀만 손상시킵니다(`RowBackground`가 설정되면 뷰 전체). toolkit v0.442.0부터 줄 수가 그대로인 편집은 바뀐 행을, 줄을 추가하거나 삭제하는 편집은 처음 바뀐 줄부터 아래를 손상시킵니다. 내장 비트맵이 아닌 글꼴에서는 손상이 위아래로 글리프 높이만큼 더 포함됩니다. 다음 경우에는 편집이 뷰 전체를 다시 그립니다: 직접 만든 `Font`(v0.446.0), IME 미리보기, 직접 지정한 `RowBackground`나 `Highlighter`, `Syntax`를 쓰는 `CodeEditor`, 자동 완성 팝업이나 주석 패널이 열린 상태, 스크롤 위치·스크롤바·거터 너비의 변화, `Decorations`가 있을 때의 줄 수 변화, 선택, 외부에서 설정한 텍스트 |
| `CodeEditor` | `TextView` 항목에 더해 일치 강조, 현재 일치 띠, 자동 완성 팝업(열기, 닫기, 선택, 스크롤, 새로 고침). 스크롤하지 않는 커서 이동은 이전과 새 현재 줄 띠, 그리고 이전과 새 커서 셀만 손상 영역으로 보고합니다(toolkit v0.433.0, 517x457 px 뷰에서 236269 px 대신 11330 px). 아래 참고 |
| `Table`, `TreeView`, `TreeTable` | 선택, 셀 편집, 스크롤, 정렬, 열 크기 조절, 펼치기와 접기, 행 제거나 재정렬, 포커스, 드롭 표시. 선택 이동은 이전 행과 새 행만 손상 영역으로 보고합니다(toolkit v0.436.0). 아래 참고 |
| `LogView` | 추가된 행, 스크롤, 밀려남, 크기 조절. 스크롤 없는 추가는 새 행과 스크롤바 띠만 손상 영역으로 보고합니다(toolkit v0.437.0). 아래 참고 |
| `Terminal` | 쓰기, 스크롤, 크기 조절, 선택. 쓰기는 바뀐 행마다 띠 하나를 손상 영역으로 보고합니다(toolkit v0.437.0). 아래 참고 |
| `Spreadsheet` | `SetCell`, 선택, 인라인 편집기, 스크롤, 포커스, 크기 조절. `SetCell`은 값이 바뀐 보이는 셀만 손상 영역으로 보고합니다(toolkit v0.437.0). 아래 참고 |
| `virtual.VirtualList` | 휠과 프로그램에 의한 스크롤, 그리고 모델의 모든 변경. `mvvm.ListReplace`로 항목 하나를 바꾸면 행 높이가 그대로일 때 그 행만 손상시킵니다(toolkit v0.435.0). 아래 참고 |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows`와 휠에 의한 스크롤, 그리고 모델의 모든 변경. 항목 하나를 바꾸면 그 셀만 손상시키고, 삽입, 제거, 이동, 초기화는 그리드 전체를 다시 그립니다. `MarkCellDirty(i)`는 애플리케이션이 가진 상태(선택, 호버) 때문에 셀 하나를 보고합니다 |
| `TerminalView` | 쓰기마다 한 셀. 비트맵이 아닌 글꼴에서는 손상이 글리프 잉크가 닿을 수 있는 여백만큼 양옆으로 넓어지고, 각 글리프는 그 영역으로 클리핑됩니다(toolkit v0.452.0). 레이아웃 뒤의 `SetFont`는 뷰 전체를 손상시킵니다(v0.450.0) |

## ListBox: 선택 이동 {#listbox-selection-moves}

toolkit v0.433.1부터 스크롤 없는 선택 이동은 강조가 바뀐 행, 곧 이전 행과 새
행만 손상 영역으로 보고합니다. 200x400 px, 20행 목록에서 스크롤 없는 ArrowDown
한 번은 위젯 전체인 80000 px 대신 7200 px(200x18 두 행, 9 %)를 다시 그립니다.

- 다중 선택 편집은 소속이 바뀐 행만 보고합니다. 바뀐 행이 8개를 넘으면
  (`SelectAll`, 긴 범위) 목록 전체를 다시 그립니다.
- 스크롤하는 이동, 포커스 변경, 드래그 앤 드롭 표시는 여전히 위젯 전체를
  손상시킵니다.
- 행 사각형은 현재 `Items`에서 계산됩니다. `Items`를 제자리에서 편집하는
  호스트는 직접 `MarkDirty()`(또는 `Scene.Invalidate`)를 호출해야 합니다. 이후의
  선택 변경은 건드리지 않은 행을 더 이상 다시 그리지 않습니다.

## CodeEditor: 캐럿 이동 {#codeeditor-caret-moves}

toolkit v0.433.0부터 스크롤하지 않는 캐럿 이동은 이전과 새 현재 줄 띠, 그리고
이전과 새 캐럿 셀만 손상 영역으로 보고합니다. 517x457 px 뷰에서는 236269 px가
11330 px(약 5 %)로 줄며, 뷰 전체가 아닙니다. 이 수치는 인접한 줄로 이동할 때의
값입니다. 많은 줄을 건너뛰는 이동은 멀리 떨어진 두 띠를 보고하고, 씬이 이를
하나의 사각형으로 합칩니다([알려진 한계](#known-limits) 참고).

다음 경우에는 여전히 뷰 전체가 손상됩니다.

- IME 미리보기가 보류 중인 경우.
- 호스트가 `RowBackground`를 설정한 경우: 띠 위에 그리므로 이동할 때마다 전체를
  다시 그립니다.
- 자동 완성 팝업이 열려 있는 경우(`CompletionActive`).

v0.433.0의 동작 변경: `CodeEditor.RowBackground`는 기본값이 nil입니다(띠는 내부
훅을 사용합니다). 이를 감싸는 호스트(`prev := c.RowBackground; ... prev(i)`)는
`prev`의 nil 여부를 확인해야 합니다. nil로 설정해도 더 이상 현재 줄 띠가
숨겨지지 않습니다. 숨기려면 `HighlightCurrentLine = false`로 설정하세요.

## Entry: 캐럿 이동과 깜박임 {#entry-caret-moves-and-blinks}

toolkit v0.432.0부터 캐럿만 바뀔 때 `Entry`는 필드 전체 대신 캐럿 선을
보고합니다. 선은 너비 1 px, 높이는 글리프 하나에 위아래 1 px씩을 더한
크기이며, 필드의 "로컬" 좌표로 표현됩니다. 선은 텍스트 영역으로 좌우만
잘리며, 왼쪽이나 오른쪽 패딩과 테두리를 덮지 않습니다. 높이가 글리프 높이 +
2 또는 + 3 px뿐인 필드에서는 선이 위쪽 테두리 행을 덮으며(+ 2이면 아래쪽
행도), 보고된 사각형은 여전히 실제로 그려진 것과 정확히 같습니다. 이보다
낮은 필드는 필드 전체 보고로 돌아갑니다.

- 이동(화살표, Home, End)은 사각형 두 개를 보고합니다. 떠난 선과 도착한 선입니다.
- 깜박임, 또는 상태를 바꾸는 `SetCaretVisible` 호출은 하나를 보고합니다.

선만 바뀌었음을 증명할 수 없으면 `Entry`는 필드 전체 보고로 돌아갑니다.

- 미리보기(IME 조합 중 문자열)가 대기 중입니다. 캐럿 위치에 그려지고
  캐럿과 함께 움직입니다.
- 캐럿을 따라 텍스트가 스크롤됩니다.
- 필드가 아직 그려진 적이 없어 선을 알 수 없습니다.
- 선이 텍스트 영역에 의해 잘립니다. 텍스트 영역이 없는 필드
  (`W <= 2*pad`)는 페인터가 클리핑할 수 없을 때(`painter.Clipper`) 캐럿을
  패딩 위에 그리므로, 잘린 사각형으로는 덮을 수 없습니다.
- 텍스트가 바뀌거나 필드가 포커스를 얻거나 잃습니다(테두리와 포커스 링도
  바뀝니다).

호스트는 두 메서드로 캐럿을 깜박입니다.

- `SetCaretVisible(v bool)`은 포커스, 텍스트, 미리보기를 건드리지 않고 캐럿을
  표시하거나 숨깁니다. 상태가 바뀌지 않을 때와 필드에 포커스가 없을 때는
  아무것도 보고하지 않습니다. 포커스 없는 필드는 캐럿을 그리지 않기 때문입니다.
- `CaretVisible() bool`은 상태를 돌려주며 기본값은 `true`입니다.

숨겨진 캐럿은 포커스가 바뀌어도 숨겨진 채로 남습니다. 포커스가 돌아오면
호스트가 `SetCaretVisible(true)`를 호출합니다.

```go
// 필드에 포커스가 있는 동안 타이머 틱마다
e.SetCaretVisible(!e.CaretVisible())
```

## Table, TreeView, TreeTable: 행 단위 손상 {#table-tree-row-damage}

toolkit v0.436.0부터 `Table`, `TreeView`, `TreeTable`은 `ListBox`와 같은 방식으로
자신의 손상을 보고합니다.

- 선택 이동(화살표 키, 클릭, `Selected().Set`, 다중 선택 편집)은 이전 행과 새 행만
  손상시킵니다. 바뀐 행이 8개를 넘으면 위젯 전체를 다시 그립니다.
- 셀 편집은 그 행을 손상시킵니다.
- 스크롤, 정렬, 열 크기 조절, 펼치기와 접기, 행 제거나 재정렬, 포커스, 드롭 표시는
  위젯 전체를 다시 그립니다.
- 창 밖의 행은 아무것도 보고하지 않으며, 사각형은 위젯 범위로 잘립니다.
- `Rows`, `Columns` 또는 노드의 `Cells`, `Label`, `Children`을 제자리에서 편집하는
  호스트는 직접 `MarkDirty()`(또는 `Scene.Invalidate`)를 호출해야 합니다.

## 행 손상과 키 큰 글리프 {#row-tall-glyphs}

toolkit v0.448.0부터 `ListBox`, `TreeView`, `TreeTable`, `LogView`의 손상된 행은 글꼴의
글리프가 줄 상자 밖으로 나갈 수 있는 만큼(TrueType 글꼴은 줄 높이 하나, 내장 비트맵은
없음), 그리고 행보다 큰 글꼴이 튀어나오는 만큼 넓어집니다. 잉크 범위를 제한할 수 없는
직접 만든 `Font`는 위젯 전체가 됩니다. 이 한계를 지키기 위해 픽셀 렌더러는 줄 상자
위아래로 줄 높이 하나(줄 메트릭이 없는 글꼴은 em 크기)를 넘는 TrueType 잉크를
잘라냅니다.

toolkit v0.453.0부터 애플리케이션의 그리기 함수도 클리핑됩니다.
`ListBox.ItemRenderer`와 `TreeView.RowRenderer`는 행의 손상 영역으로,
`virtual.VirtualList`와 `virtual.VirtualGrid`의 `Render`는 전달받는 행 또는 셀
사각형으로 클리핑됩니다. 클리핑을 지원하지 않는 painter는 이를 강제하지 않습니다.

## LogView, Terminal, Spreadsheet {#logview-terminal-spreadsheet}

toolkit v0.437.0부터 이 셋은 자신의 손상을 보고합니다.

- **`LogView`**: 스크롤 없는 추가는 새 행만 손상시키며, 스크롤바가 길어지면 그
  띠도 보고합니다. 스크롤, 밀려남, 크기 조절은 뷰 전체를 손상시킵니다.
- **`Terminal`**: 쓰기는 바뀐 행마다 첫 번째부터 마지막으로 바뀐 셀(커서 셀 포함)까지의
  띠 하나를 손상시킵니다. 스크롤과 크기 조절은 뷰 전체를, 선택 변경은 강조가
  바뀐 셀을 손상시킵니다. toolkit v0.456.0부터 글리프 잉크(이탤릭의 기울기, `j`의 갈고리)는
  `TerminalView`가 허용하는 여백까지 셀 밖으로 나갈 수 있고, 손상은 그 여백을
  포함합니다. v0.458.0부터 위젯보다 큰 셀은 위젯 가장자리에서 잘립니다. v0.459.0부터
  `Terminal.Draw`는 `Screen().Resize`로 그리드가 상자보다 커진 경우에도 `Bounds()` 밖에
  아무것도 그리지 않습니다. `painter.Clipper`가 아닌 페인터에서는 배경, 밑줄, 취소선이
  가장자리에서 잘리고, 전체가 들어가지 않는 글리프는 그려지지 않습니다. 글리프 상자를
  벗어나 기울어지는 잉크는 여전히 `Bounds()` 밖으로 나갈 수 있습니다. `Screen()`에 직접
  쓰거나 `Palette`를 바꾸는 호스트는 직접 `MarkDirty()`를 호출합니다.
- **`Spreadsheet`**: `SetCell`은 값이 바뀐 보이는 셀(의존하는 셀 포함)을 손상시키고,
  8개를 넘게 바뀌면 시트 전체를 손상시킵니다. 선택 이동은 이전 셀과 새 셀 및 그
  머리글을, 편집기의 키 입력은 편집 중인 셀을 손상시키며, 스크롤, 포커스 변경,
  크기 조절은 시트 전체를 손상시킵니다. 인라인 편집기는 열릴 때 셀 크기에 맞춰지고,
  편집기 자신의 손상(키 입력, 캐럿 깜박임)은 `SetDamageSink`를 통해 시트의
  좌표로 호스트에 전달됩니다.

## VirtualList: 항목 하나 바꾸기 {#virtuallist-replace}

toolkit v0.435.0부터 `virtual.VirtualList` 모델의 항목 하나를 바꾸면
(`mvvm.ListReplace`) 행 높이가 그대로일 때 그 행만 손상됩니다. 높이 인덱스와
스크롤 오프셋은 그대로입니다. 높이가 바뀌면 예전처럼 높이 인덱스를 다시 만들고
목록 전체를 손상시킵니다. `SelfDamageVirtualList`로 측정한 결과(10회 실행의
중앙값), 씬 경로는 222.1 us에서 107.1 us(2.06배)로, 104 B/op·2 allocs/op에서
8 B/op·1 alloc/op로 줄었습니다.

`RowRect(i)`는 행 `i`의 로컬 사각형(뷰포트로 클리핑됨)을 돌려주고,
`MarkRowDirty(i)`는 그 행만 손상시킵니다. `VirtualGrid.CellRect`와
`MarkCellDirty`에 대응합니다. 목록에는 자체 선택이나 호버가 없으므로, 둘 중 하나를
유지하는 호스트는 떠난 행과 도달한 행에 대해 `MarkRowDirty(i)`를 호출합니다.

`RowHeight`는 바꾸기에서 바뀐 행에 대해서만 다시 읽힙니다. 항목 밖의 상태에
의존한다면 그 상태가 바뀐 뒤 `InvalidateHeights()`를 호출하세요. 모든 행 높이를 다시
읽고, 맨 위 행을 그대로 유지하며, 그 행 안의 오프셋을 새 높이로 제한하고, 목록
전체를 손상시킵니다.

## 컴포지트는 자식의 손상을 전달한다 {#composite-forwarding}

toolkit v0.434.0부터, 스스로 손상을 보고하는 위젯을 `Children()`을 통한 씬 노드가
아닌 비공개 필드로 가진 컴포지트는 그 자식의 손상을 `OffsetSink`를 통해 부모의
좌표로 씬에 전달합니다. 이전에는 자식이 아무도 연결하지 않은 싱크에 보고했기
때문에 이 손상이 사라졌습니다. 이제 다음 위젯이 전달합니다. `FileChooser`(목록과
경로 입력), `ColumnBrowser`(모든 열 목록), `FileTree`(이름 바꾸기와 만들기 편집기),
`Agenda`와 `AgendaSidebar`(인라인 편집기), `Spreadsheet`(셀 편집기), `Table`(인라인
셀 편집기), `MarkdownEditor`(`Source` 뷰이며, 소스가 바뀌면 미리보기도 손상됩니다).
`Inspector`, `DatabaseEditor`, `ForgePane`은 자식이 `Children()`을 통한 씬 노드이므로
아무것도 필요하지 않았습니다. 직접 만든 컴포지트의 규칙은
[위젯이 해야 할 일](#what-a-widget-must-do)에 있습니다.

## 영역 밖에 그리기 {#paint-outside-bounds}

toolkit v0.460.0부터 팝업처럼 `Bounds()` 밖에 그리는 위젯은 선택적 인터페이스
`toolkit.PaintBounder { PaintBounds() Rect }`를 구현할 수 있습니다. 좌표계는
`Bounds()`와 같습니다. 씬이 매 프레임 읽으므로 할당해서는 안 됩니다. 씬은 그 위젯의
보고를 `Bounds()` 대신 이 영역으로 자르고, 지난 프레임에 그린 영역과 지금 그릴 수
있는 영역을 모두 다시 그리므로, 닫히거나 줄어든 팝업이 흔적을 남기지 않습니다.

- `Bounds()`는 항상 다시 그리는 영역에 포함됩니다. 빈 사각형은 아무것도 더하지 않고,
  `Bounds()`를 포함하지 않는 사각형은 거기에 더해집니다. 좌표는 +-2^29로 제한됩니다.
- 자식을 평행 이동하거나 자르는 컨테이너(`ScrollView`)는 계속 그렇게 합니다.
- 그 위치에서 위젯이 불투명해지지 않으며, 클릭이 가는 곳도 바뀌지 않습니다.
- `FileTree`가 이를 구현합니다. 컨텍스트 메뉴와 하위 메뉴는 트리 밖에서도 다시
  그려집니다. `FileTree`를 비공개로 두고 [그 보고를 전달하는](#composite-forwarding)
  컴포지트는 직접 `PaintBounds`를 구현해야 합니다(둘이 같은 좌표계를 쓰면
  `return tree.PaintBounds()`). 그렇지 않으면 바깥 부분은 여전히 컴포지트에서
  잘립니다.

## 공개 필드 대입 {#assigning-a-public-field}

toolkit v0.438.0부터 `Entry`, `ListBox`, `virtual.VirtualList`의 공개 필드를
대입하면 씬이 이를 알아채고 `MarkDirty()` 호출 없이 같은 프레임에 다시 그립니다.

```go
entry.Placeholder = "Search" // 다음 Scene.Render가 다시 그린다
list.Items = newItems        // 이것도 마찬가지
```

- **직접 만든 위젯.** 선택 인터페이스 `toolkit.FieldChecker { CheckFields() }`를
  구현하세요. 씬은 그리기 전에 프레임마다 한 번, `DamageReporter`인 위젯에 대해서만
  이를 호출합니다. 모양을 바꾸는 필드를 이전 호출에서 보관한 사본과 비교하고,
  다르면 `MarkDirty()`를 호출하세요. 첫 호출은 사본만 기록합니다. 정상 상태에서
  메모리를 할당해서는 안 됩니다. 컴포지트가 `Children()`으로 노출하지 않는
  자식은 씬이 확인하지 않습니다.
- **여전히 `MarkDirty()`가 필요한 경우.** 슬라이스는 길이와 첫 요소의 주소로
  비교됩니다. 교체, 확장, 비우기는 감지되지만 요소를 그 자리에서 쓰는 것은
  감지되지 않고, 같은 길이로 같은 배열에 다시 채우는 것
  (`l.Items = append(l.Items[:0], ...)`)도 감지되지 않습니다. func 필드
  (`ItemRenderer`, `Render`, `CacheKey`)는 nil과만 비교됩니다. 설정하거나 지우는
  것은 감지되지만 한 func를 다른 func로 바꾸는 것은 감지되지 않습니다. `Font`는
  비교되지 않습니다. 다만 `Terminal`과 `TerminalView`(toolkit v0.457.0)는
  적용 중인 글꼴을 비교해 바뀌면 격자를 다시 만듭니다. `VirtualList.RowHeight`도 비교되지 않으므로
  `InvalidateHeights()`를 호출하세요. `virtual.CardList`는 v0.439.0부터
  자체 필드도 검사합니다. 대상은 `Selected`, `FetchingTop`, `FetchingBottom`,
  `TopLabel`, `BottomLabel`, 그리고 `Dimmed`와 `CardRender`가 nil인지 여부입니다.
  한 func를 다른 func로 바꾸는 경우에는 여전히 `MarkDirty()`가 필요합니다.
  `CacheKey`를 설정했다면 키가 `Selected`, `Dimmed`, `CardRender`가 그리는 모든
  것을 포함해야 합니다. 대입한 필드는 `MarkDirty()` 없이도 보고되지만, 키가
  바뀌지 않은 행은 캐시된 타일에서 그려집니다. `CardList.Tick`은 위상이 움직인
  각 활성 띠의 스피너만 보고합니다.
  `virtual.VirtualGrid`는 v0.440.0부터 검사됩니다. 대상은 `Model`, `CellSize`,
  `ScrollOffset`, 그리고 `Render`가 설정되거나 해제되었는지 여부입니다. `Render`를
  다른 func로 바꾸는 것은 감지되지 않으므로 `MarkDirty()`를 호출하세요.
- **비용.** 바뀐 것이 없으면 아무것도 할당하지 않습니다. 유휴 프레임은 확인하는
  위젯 하나당 약 4-6 ns가 듭니다.

## VirtualGrid의 선택과 호버 {#selection-and-hover-in-a-virtualgrid}

`virtual.VirtualGrid`(toolkit v0.429.0)는 스크롤과 모델 변경을 스스로
보고하지만, 선택이나 호버는 갖고 있지 않습니다. 그 상태는 애플리케이션과
`Render` 콜백에 있습니다. 두 메서드로 보고합니다.

- `CellRect(i int) (r toolkit.Rect, ok bool)`는 셀 `i`의 사각형을 그리드의
  로컬 좌표로 돌려줍니다. `(0, 0)`은 `Bounds()`의 왼쪽 위 모서리이며, 사각형은
  뷰포트로 클리핑됩니다. 모델에 없거나, 스크롤되어 보이지 않거나, 그리드에 아직
  쓸 수 있는 크기가 없으면(너비 또는 높이 0, 또는 셀 크기 0 이하) `ok`가 false입니다.
- `MarkCellDirty(i int)`는 그 셀의 사각형만 손상시키며, 뷰포트 밖의 셀에 대해서는
  아무것도 보고하지 않습니다.

선택이 움직이면 떠난 셀과 도달한 셀을 보고하세요.

```go
func selectCell(g *virtual.VirtualGrid[Photo], old, i int) {
	selected = i // 애플리케이션의 상태. Render 콜백이 읽음
	g.MarkCellDirty(old)
	g.MarkCellDirty(i)
}
```

`Render`는 전달받은 사각형 `r` 안에만 그려야 합니다. 손상된 셀만 다시 그려집니다.
toolkit v0.453.0부터 그리드는 `Render`를 `r`로 클리핑하므로 `r` 밖에 그린 선택
링은 잘립니다. 클리핑을 지원하지 않는 painter는 이를 강제하지 않으며, 그때는
선택이 움직일 때 링이 오래된 픽셀을 남깁니다.

그리드에는 포인트에서 셀로의 매핑이 없으므로, 호버는 애플리케이션이 인덱스를
직접 계산합니다. 그리드는 `cols = Bounds().W / CellSize.W`개의 열(최소 1)로
배치하고, 행은 스크롤 오프셋에서 구합니다. `x >= cols*CellSize.W`인 점은 마지막
열 오른쪽에 남는 띠에 있으므로 어떤 셀에도 해당하지 않으며, 모델 길이 이상의
인덱스도 마찬가지입니다. v0.440.3부터 `SetBounds`는 공개된 `ScrollOffset`을 새
경계에 맞춰 제한하므로, 그 값으로 계산한 행은 크기를 바꾼 뒤에도 `Draw`, `CellRect`와
일치합니다. v0.440.2까지는 이 필드가 제한되지 않았습니다. 그런 릴리스에서는
`SetBounds` 뒤 히트 테스트 전에 `g.ScrollTo(g.ScrollOffset)`를 호출하세요.

셀 하나보다 좁은 그리드는 한 열로 배치되며, 이때 `Draw`는 페인터가 클리핑을
지원하면(`painter.Clipper`) `Bounds()`로 클리핑하므로 그리기와 `CellRect`가 같은
픽셀을 덮습니다.

## 알려진 한계 {#known-limits}

모두 go-widgets/toolkit#672에서 추적합니다.

- **오버레이는 위젯 영역으로 잘립니다.** 단,
  [`PaintBounder`](#paint-outside-bounds)를 구현하면 예외입니다. 위젯의 손상은 `Bounds()`로
  클리핑되므로, `CodeEditor`의 자동 완성 팝업은 에디터 안에 있는 동안만 다시
  그려집니다. 커서 위로 뒤집힌 팝업이나 에디터보다 높은 팝업은 경계 밖에서
  보고되지 않습니다. 단독으로 쓰는 `ContextMenu`도 이를 구현하지 않습니다.
- **`VirtualGrid.Model`을 대입해도 그리드의 앵커는 옮겨지지 않습니다.** 새
  모델은 다시 그려지지만 그리드는 이전 모델의 앵커 항목을 유지하므로, 새 모델이
  처음 바뀔 때 뷰가 튈 수 있습니다. `Model`을 대입한 뒤 `ScrollTo`를 호출하세요.
  v0.440.4부터는 이 호출(또는 `SetBounds`, `CheckFields`)이 그리드의 구독도 새
  모델로 옮기므로, 다음 그리기 전부터 새 모델의 변경을 듣고 이전 모델의 변경은 더
  이상 듣지 않습니다. v0.440.3까지는 다음 그리기에서만 옮겨졌습니다.
  v0.440.3부터는 `ScrollOffset`이나 `CellSize`를 직접 써도 이 호출이 필요하지
  않습니다. 그리드가 다음 모델 변경 때 이 필드들로 앵커를 다시 만듭니다.
  v0.440.2까지는 이런 쓰기 뒤에도 `ScrollTo`를 호출하세요.
- **대부분의 공개 필드에 대한 쓰기는 보고되지 않습니다.** 필드를 검사하는
  위젯은 `Entry`, `ListBox`, `virtual.VirtualList`, `virtual.CardList`,
  `virtual.VirtualGrid`뿐입니다
  ([공개 필드 대입](#assigning-a-public-field) 참고). `Terminal`과
  `TerminalView`는 `Font`만 검사합니다. `TextView.ShowLineNumbers`나
  `CodeEditor.Language`처럼 다른 위젯의 필드를 직접 대입하면 다시 그려지지
  않습니다. `MarkDirty()` 또는 `Scene.Invalidate`를 호출하거나 setter가 있으면
  그것을 쓰세요. #672의 목록에 위젯별 필드가 나와 있습니다.
- **한 프레임 안의 한 위젯의 보고는 하나의 사각형으로 합쳐집니다.** 씬은
  서로 다른 위젯의 손상을 별개의 사각형으로 유지하며 각각 따로 다시 그리지만,
  같은 위젯의 멀리 떨어진 두 보고(`TerminalView`의 두 셀, `TextView`의 두 줄)는
  그 사이의 모든 것을 다시 그립니다.
- **클리핑할 수 없는 페인터**에서는 글리프가 셀 밖으로 넘칩니다.
- **영값 `toolkit.OffsetSink{}`는 "호스팅되지 않은" 상태입니다**(v0.432.1부터).
  `Damage`는 아무것도 하지 않으며, `Parent`가 nil이거나 nil 포인터일 때도
  같습니다. 호스팅된 `Parent` 아래에서 `Child`가 nil이면 합성 전체를 다시
  그립니다. map이나 함수의 nil 값은 처리되지 않습니다.
