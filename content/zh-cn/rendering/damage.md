---
title: "自报损坏区域"
linkTitle: "自报损坏区域"
weight: 46
description: "工具包控件通过 Damager.MarkDirty 告诉场景哪里变了，Scene.Render 无需调用方 Invalidate 即可重绘；SelfReportOracle 用来测试它，本页列出哪些控件已支持以及还缺什么。"
tags: [rendering, toolkit, scene, testing]
---

控件可以自己告诉场景哪里发生了变化，而不必由应用程序在每次改动后调用
`Scene.Invalidate`。该功能随 toolkit v0.424.0 至 v0.453.0 发布（设计：
go-widgets/toolkit#662）。下一次 `Scene.Render` 只重绘被报告的区域，同一帧内
的多次报告会被合并。

## 控件必须做什么 {#what-a-widget-must-do}

只嵌入一次 `toolkit.Damager`，并在所绘内容每次变化后调用 `MarkDirty()`（整个
控件）或 `MarkDirtyRect(r)`。`r` 使用控件的本地坐标：`(0, 0)` 是该控件
`Bounds()` 的左上角，而不是其父级的左上角。`Bounds()` 为 `{0, 54, 210, 256}`
的控件应把第一行报告为 `MarkDirtyRect(Rect{0, 0, 210, 20})`，绝不能是
`Rect{0, 54, 210, 20}`；场景会自行加上控件的位置，使用父级坐标的矩形会在屏幕上
留下过期区域。

```go
type Meter struct {
	toolkit.Damager
	// ... 控件自己的状态和 Widget 的方法：Bounds、Draw、HitTest、OnEvent、...
	value int
}

func (m *Meter) Set(v int) {
	if v == m.value {
		return
	}
	m.value = v
	m.MarkDirty() // 调用方无需 Scene.Invalidate
}
```

- 控件进入树时，场景把自己的节点挂接为该控件的 `DamageSink`；控件离开时只摘除
  这一个接收器，因此被移到另一个场景的控件会保留新场景的接收器。宿主实现
  `toolkit.DamageSink`；控件通过 `toolkit.DamageReporter`（`SetDamageSink`、
  `DamageSink`）公开它。
- 没有宿主时，`MarkDirty` 和 `MarkDirtyRect` 只是一次 nil 检查，不分配内存，
  所以控件可以放心调用。
- 每次调用都来自 UI 线程，也就是负责绘制的那个线程。
- 每个控件只嵌入一个 `Damager`，并放在最浅的层级。包装另一个自报控件的包装器
  要转发 `SetDamageSink` 和 `DamageSink`。
- 绘制自报子控件、且未通过 `Children()` 暴露它们的复合控件，必须给每个子控件
  各自的接收器（通过 `Children()` 暴露的控件会改用场景的接收器），
  `sub.SetDamageSink(toolkit.OffsetSink{Parent: c, Child: sub})`。该接收器把
  报告换算到复合控件的坐标，并把零值 `Rect`（“整个子控件”）变成子控件的完整
  矩形。若把场景的接收器交给每个子控件，它们的矩形会在错误的坐标空间中被报告。
- `SetDamageSink` 只会把接口中带类型的 nil 指针 `(*T)(nil)` 规范化为“没有接收器”。
  接收器类型里的 nil map、slice、func 或 channel 不会被识别。

`Scene.Invalidate(w)` 依然可用，仍是应用程序报告控件自己没有报告的变化的途径。
它把映射 `w` 的节点标记为脏，并记录一个同时覆盖 `w` 上次绘制位置和当前位置的
损坏区域，因此移动或改变大小时腾出的区域也会被重绘。对不在树中的控件调用
Invalidate 不起作用。

## 场景替你做的事 {#what-the-scene-does-for-you}

即使控件完全不报告，`Scene` 也会重绘：

- 加入树中的控件；
- 被移除控件腾出的矩形（其索引项会被释放）；
- 因布局过程或在容器之间移动而改变位置的控件，旧位置和新位置都会重绘；
- 发生滚动的 `ScrollView`。

滚动的 `ScrollView` 内的控件的报告会落在其绘制位置，对这样的控件调用
`Scene.Invalidate` 同样覆盖绘制位置。兄弟之间 Z 顺序的变化目前还不会自动报告。

## 测试：增量对完整的预言机 {#testing-it-the-incremental-versus-full-oracle}

`github.com/go-widgets/toolkit/scene/scenetest` 中的 `scenetest.SelfReportOracle`
在从不调用 `Invalidate` 的情况下回放一段模型变更脚本。它维护一个仅根据控件所报
告的损坏区域增量重绘的帧缓冲，并在首帧之后及每一步之后检查：若该缓冲与同一棵
树在已清空缓冲上的完整 `Draw` 不同，就判为失败。失败信息会指出是哪一步，预言机在第一个失败的步骤处停止。

```go
func TestMeterReportsItsOwnDamage(t *testing.T) {
	m := NewMeter()
	root := hostThatHolds(m) // 任何容得下该控件的容器
	scenetest.SelfReportOracle(t, root, 210, 310, nil, []func(){
		func() { m.Set(3) },
		func() { m.Set(7) },
		func() { m.Set(0) },
	})
}
```

签名为 `SelfReportOracle(t, root, w, h, th, script) (quiet int)`；`th` 可以为 nil
（默认浅色主题），`root` 会被布局为填满 `w` x `h`。一棵树只供一次调用消耗，
每个场景都要新建一棵。它返回完全没有产生损坏区域的步数，调用方可借此确认本应
可见的变化没有被悄悄丢失。请覆盖所有会改变图像的路径，而不只是键盘：输入法
插入、程序化的 setter 和撤销各有各的入口。忘记 `MarkDirty` 的那一步会表现为该
步中不同像素的数量。

## 哪些控件会报告 {#which-widgets-report}

| 控件 | 报告的内容 |
|---|---|
| `Entry` | 输入、光标键、焦点、`SetText`、绑定的 `Text()`、输入法预编辑。光标移动或闪烁只报告光标线条（toolkit v0.432.0），见下文 |
| `ListBox` | 选择、滚动、焦点、拖放指示。不滚动的选择移动只损坏旧行和新行（toolkit v0.433.1；200x400 的列表由 80000 px 降为 7200 px），见下文 |
| `TextView` | 编辑、选择、滚动、焦点、输入法预览、注释、小地图标记、字体。光标移动或闪烁只损坏光标的两个单元格（设置了 `RowBackground` 时为整个视图）。从 toolkit v0.442.0 起，不改变行数的编辑只损坏发生变化的行，增删行的编辑损坏从第一处变化行向下的部分；使用内置位图以外的字体时，损坏区域上下各多包含一个字形高度。以下情况编辑仍会重绘整个视图：自定义的 `Font`（v0.446.0）、输入法预览、自定义的 `RowBackground` 或 `Highlighter`、带 `Syntax` 的 `CodeEditor`、补全弹窗或注释面板处于打开状态、滚动偏移、滚动条或行号栏宽度发生变化、设置了 `Decorations` 时行数变化、存在选区，或文本由外部设置 |
| `CodeEditor` | `TextView` 的全部内容，外加匹配高亮、当前匹配的色带和补全弹窗（打开、关闭、选择、滚动、刷新）。不滚动的光标移动只报告旧的和新的当前行色带，以及旧的和新的光标单元格（toolkit v0.433.0；517x457 px 视图下由 236269 px 降为 11330 px），见下文 |
| `Table`、`TreeView`、`TreeTable` | 选择、单元格编辑、滚动、排序、列宽调整、展开与折叠、行的删除或重排、焦点、放置指示。选择移动只损坏旧行和新行（toolkit v0.436.0），见下文 |
| `LogView` | 追加的行、滚动、淘汰、调整大小。不滚动的追加只损坏新行和滚动条区域（toolkit v0.437.0），见下文 |
| `Terminal` | 写入、滚动、调整大小、选择。一次写入为每个发生变化的行损坏一条色带（toolkit v0.437.0），见下文 |
| `Spreadsheet` | `SetCell`、选择、行内编辑器、滚动、焦点、调整大小。`SetCell` 只损坏值发生变化的可见单元格（toolkit v0.437.0），见下文 |
| `virtual.VirtualList` | 滚轮和程序化滚动，以及其模型的每一次变化。用 `mvvm.ListReplace` 替换一个条目时，若行高不变，只损坏该行（toolkit v0.435.0），见下文 |
| `virtual.VirtualGrid` | `ScrollTo`、`ScrollBy`、`ScrollByRows` 和滚轮滚动，以及其模型的每一次变化。替换一个条目只损坏它自己的单元格；插入、删除、移动或重置会重绘整个网格。`MarkCellDirty(i)` 为应用程序自己保存的状态（选择、悬停）报告一个单元格 |
| `TerminalView` | 每次写入一个单元格。使用非位图字体时，损坏区域向两侧扩展字形墨迹可能到达的边距，每个字形裁剪到该区域（toolkit v0.452.0）。布局之后调用 `SetFont` 会损坏整个视图（v0.450.0） |

## ListBox：选择移动 {#listbox-selection-moves}

自 toolkit v0.433.1 起，不滚动的选择移动只损坏高亮发生变化的行，即旧行和新行。
在 200x400 px、20 行的列表上，一次不滚动的 ArrowDown 只重绘 7200 px（两行
200x18，9 %），而不是整个控件的 80000 px。

- 多选编辑只报告归属发生变化的行。变化的行超过 8 行（`SelectAll`、长范围）时，
  整个列表重绘。
- 发生滚动的移动、焦点变化和拖放指示仍会损坏整个控件。
- 行矩形由当前的 `Items` 计算。就地修改 `Items` 的宿主必须自己调用
  `MarkDirty()`（或 `Scene.Invalidate`）：之后的选择变化不再重绘它未触及的行。

## CodeEditor：光标移动 {#codeeditor-caret-moves}

自 toolkit v0.433.0 起，不滚动的光标移动只报告旧的和新的当前行色带，以及旧的
和新的光标单元格：在 517x457 px 的视图上，由 236269 px 降为 11330 px（约 5 %），
而不是整个视图。该数字对应移动到相邻行；跨越多行的跳转会报告两个相距很远的
色带，场景会把它们合并为一个矩形（见[已知限制](#known-limits)）。

以下情况仍会损坏整个视图：

- 有待处理的 IME 预览；
- 宿主设置了 `RowBackground`：它绘制在色带之上，因此每次移动都会重绘全部；
- 补全弹窗处于打开状态（`CompletionActive`）。

v0.433.0 的行为变更：`CodeEditor.RowBackground` 默认为 nil（色带使用内部钩子）。
包装它的宿主（`prev := c.RowBackground; ... prev(i)`）必须对 `prev` 做 nil 检查。
将其设为 nil 不再隐藏当前行色带：如需隐藏，请设置 `HighlightCurrentLine = false`。

## Entry：光标移动与闪烁 {#entry-caret-moves-and-blinks}

自 toolkit v0.432.0 起，当只有光标变化时，`Entry` 报告光标线条，而不是整个
输入框。线条宽 1 px，高度为一个字形加上下各 1 px，使用输入框的“局部”坐标，
线条只在左右方向被裁剪到文本区域，绝不覆盖左右内边距或边框。输入框高度仅为
字形高度 + 2 或 + 3 px 时，线条会盖住上边框行（+ 2 时还有下边框行）；报告的
矩形仍然恰好就是绘制的矩形。更矮的输入框则退回到报告整个输入框：

- 移动（方向键、Home、End）报告两个矩形，即离开的线条和到达的线条；
- 闪烁，或任何改变状态的 `SetCaretVisible` 调用，报告一个。

当无法证明只有线条变化时，`Entry` 退回到报告整个输入框：

- 有待处理的预览（输入法预编辑）：它画在光标处并随光标移动；
- 跟随光标导致文本滚动；
- 输入框还没有被绘制过，因此不知道线条位置；
- 线条被文本区域裁剪。没有文本区域的输入框（`W <= 2*pad`）在绘制器不能裁剪
  （`painter.Clipper`）时会把光标画在内边距上，裁剪后的矩形覆盖不到；
- 文本改变，或输入框获得或失去焦点（边框和焦点环也会改变）。

宿主用两个方法让光标闪烁：

- `SetCaretVisible(v bool)` 显示或隐藏光标，不触及焦点、文本或预览；状态未变时
  不报告任何内容，输入框没有焦点时也不报告，因为没有焦点的输入框不绘制光标。
- `CaretVisible() bool` 返回状态，默认为 `true`。

被隐藏的光标在焦点变化后仍保持隐藏：焦点回来时，宿主调用
`SetCaretVisible(true)`。

```go
// 输入框有焦点时，每个定时器节拍
e.SetCaretVisible(!e.CaretVisible())
```

## Table、TreeView 和 TreeTable：按行损坏 {#table-tree-row-damage}

自 toolkit v0.436.0 起，`Table`、`TreeView` 和 `TreeTable` 与 `ListBox` 一样报告自己的损坏：

- 选择移动（方向键、点击、`Selected().Set`、多选编辑）只损坏旧行和新行。变化的行
  超过 8 行时，整个控件重绘。
- 单元格编辑损坏它所在的行。
- 滚动、排序、列宽调整、展开与折叠、行的删除或重排、焦点和放置指示会重绘整个控件。
- 窗口之外的行不报告任何内容，矩形会被裁剪到控件范围内。
- 就地修改 `Rows`、`Columns`，或节点的 `Cells`、`Label`、`Children` 的宿主，必须自己调用
  `MarkDirty()`（或 `Scene.Invalidate`）。

## 行损坏与高字形 {#row-tall-glyphs}

从 toolkit v0.448.0 起，`ListBox`、`TreeView`、`TreeTable` 和 `LogView` 的受损行会按字体
字形可能超出行框的空间（TrueType 字体为一个行高，内置位图为零）以及高于行的字体超出
的部分进行扩展。无法界定墨迹范围的自定义 `Font` 会损坏整个控件。为使该界限成立，像素
渲染器会裁掉超出行框上下一个行高（没有行度量的字体为 em 大小）的 TrueType 墨迹。

从 toolkit v0.453.0 起，应用程序自己的绘制函数同样会被裁剪：`ListBox.ItemRenderer` 和
`TreeView.RowRenderer` 裁剪到行的损坏区域，`virtual.VirtualList` 和
`virtual.VirtualGrid` 的 `Render` 裁剪到传入的行或单元格矩形。不支持裁剪的 painter 不会强制这一点。

## LogView、Terminal 和 Spreadsheet {#logview-terminal-spreadsheet}

自 toolkit v0.437.0 起，这三个控件报告自己的损坏：

- **`LogView`**：不滚动的追加只损坏新行，滚动条变长时再加上滚动条区域。滚动、
  淘汰或调整大小会损坏整个视图。
- **`Terminal`**：一次写入为每个发生变化的行损坏一条色带，范围从第一个到最后一个
  变化的单元格，包括光标单元格。滚动或调整大小会损坏整个视图，选择变化则损坏高亮
  发生翻转的单元格。从 toolkit v0.456.0 起，字形墨迹（斜体的倾斜、`j` 的弯钩）可以超出其单元格，
  最多到 `TerminalView` 允许的边距，损坏区域包含该边距。从 v0.458.0 起，比控件还大的
  单元格在控件边缘处被截断。从 v0.459.0 起，`Terminal.Draw` 不会在 `Bounds()`
  之外绘制任何内容，即使 `Screen().Resize` 使网格大于控件框也是如此。如果画笔
  不是 `painter.Clipper`，背景、下划线和删除线在边缘处截断，放不下的整个字形不绘制；
  超出字形框的倾斜墨迹仍可能越出 `Bounds()`。直接写入 `Screen()` 或修改 `Palette` 的宿主，
  必须自己调用 `MarkDirty()`。
- **`Spreadsheet`**：`SetCell` 损坏值发生变化的可见单元格（包括依赖它的单元格），
  超过 8 个时损坏整张表。选择移动损坏旧单元格和新单元格及其表头，编辑器中的一次
  按键损坏被编辑的单元格；滚动、焦点变化或调整大小会损坏整张表。行内编辑器在打开时
  按其单元格调整大小，它自己的损坏（一次按键、一次光标闪烁）通过 `SetDamageSink`
  以表格的坐标转发给宿主。

## VirtualList：替换一个条目 {#virtuallist-replace}

自 toolkit v0.435.0 起，替换 `virtual.VirtualList` 模型中的一个条目
（`mvvm.ListReplace`），若其行高不变，则只损坏该行。高度索引和滚动偏移保持不变。
行高变化时，与以前一样重建高度索引并损坏整个列表。用 `SelfDamageVirtualList`
测得（10 次运行的中位数）：场景路径由 222.1 us 降为 107.1 us（2.06 倍），
由 104 B/op、2 allocs/op 降为 8 B/op、1 alloc/op。

`RowRect(i)` 返回第 `i` 行的本地矩形（已裁剪到视口），`MarkRowDirty(i)` 只损坏该行，
对应于 `VirtualGrid.CellRect` 和 `MarkCellDirty`。列表自身没有选择和悬停：保存其中
任何一种状态的宿主，要为离开的行和到达的行调用 `MarkRowDirty(i)`。

替换时，`RowHeight` 只为被替换的行重新读取。如果它依赖条目之外的状态，请在该状态
变化后调用 `InvalidateHeights()`。它会重新读取所有行高，保持同一个顶行，把该行内的
偏移限制在它的新高度内，并损坏整个列表。

## 组合控件转发其子控件的损坏 {#composite-forwarding}

自 toolkit v0.434.0 起，把一个自行报告损坏的控件作为私有字段持有、且它并不是通过
`Children()` 暴露的场景节点的组合控件，会通过 `OffsetSink` 以父控件的坐标把该子控件
的损坏转发给场景。此前这些损坏会丢失：子控件向一个无人连接的接收器报告。现在以下
控件会转发：`FileChooser`（列表、路径输入框）、`ColumnBrowser`（每一列的列表）、
`FileTree`（重命名或新建的编辑器）、`Agenda` 和 `AgendaSidebar`（行内编辑器）、
`Spreadsheet`（单元格编辑器）、`Table`（行内单元格编辑器）以及 `MarkdownEditor`
（其 `Source` 视图；源码变化时预览也会被损坏）。`Inspector`、`DatabaseEditor` 和
`ForgePane` 不需要任何改动，因为它们的子控件通过 `Children()` 就是场景节点。自己的
组合控件应遵循的规则见[控件必须做什么](#what-a-widget-must-do)。

## 在边界之外绘制 {#paint-outside-bounds}

从 toolkit v0.460.0 起，像弹窗这样在 `Bounds()` 之外绘制的控件，可以实现可选接口
`toolkit.PaintBounder { PaintBounds() Rect }`，坐标系与 `Bounds()` 相同。场景每一帧都会
读取它，因此它不得分配内存。场景将该控件的报告裁剪到这个区域而不是 `Bounds()`，
并重绘上一帧绘制过的区域和当前可能绘制的区域，所以关闭或缩小的弹窗不会留下残影。

- `Bounds()` 始终属于重绘区域：空矩形不增加任何内容，不包含它的矩形则与它合并。
  坐标限制在 +-2^29 以内。
- 平移或裁剪子控件的容器（`ScrollView`）仍然照常处理。
- 这不会使控件在该处变为不透明，也不改变点击的去向。
- `FileTree` 实现了它：上下文菜单和子菜单在树之外也会被重绘。将 `FileTree` 保持为
  私有并[转发其报告](#composite-forwarding)的组合控件必须自己实现 `PaintBounds`
  （两者使用相同坐标系时写 `return tree.PaintBounds()`），否则外部部分仍会被裁剪到
  组合控件。

## 给公开字段赋值 {#assigning-a-public-field}

自 toolkit v0.438.0 起，给 `Entry`、`ListBox` 或 `virtual.VirtualList` 的公开字段赋值
会被场景发现，并在同一帧重绘，无需调用 `MarkDirty()`：

```go
entry.Placeholder = "Search" // 由下一次 Scene.Render 重绘
list.Items = newItems        // 同样如此
```

- **你自己的控件。** 实现可选接口 `toolkit.FieldChecker { CheckFields() }`。
  场景在绘制之前每帧调用它一次，且只对 `DamageReporter` 控件调用。把会改变
  外观的字段与上次调用时保存的副本比较，不同就调用 `MarkDirty()`；第一次调用
  只记录副本。稳定状态下不得分配内存。复合控件没有通过 `Children()` 公开的子控件，
  场景不会检查。
- **仍然需要 `MarkDirty()` 的情况。** 切片按长度和首元素地址比较：替换、增长
  或清空能被发现，原地写入某个元素则不能，在同一数组上以相同长度重新填充
  （`l.Items = append(l.Items[:0], ...)`）也不能。func 字段（`ItemRenderer`、
  `Render`、`CacheKey`）只与 nil 比较：设置或清除能被发现，把一个 func 换成另一个
  则不能。`Font` 不参与比较，但 `Terminal` 和 `TerminalView`（toolkit v0.457.0）例外：
  生效字体变化时它们会重新划分网格。`VirtualList.RowHeight` 也不参与比较：请调用
  `InvalidateHeights()`。`virtual.CardList` 从 v0.439.0 起也检查它自己的字段：
  `Selected`、`FetchingTop`、`FetchingBottom`、`TopLabel`、`BottomLabel`，以及
  `Dimmed` 和 `CardRender` 是否为 nil。把一个 func 换成另一个仍然需要 `MarkDirty()`。
  设置了 `CacheKey` 时，键还必须涵盖 `Selected`、`Dimmed` 以及 `CardRender` 绘制的
  一切内容：被赋值的字段无需 `MarkDirty()` 即可被报告，但键没有变化的行仍从缓存图块
  提供。`CardList.Tick` 只报告相位发生移动的每个活动条带的旋转指示器。
  `virtual.VirtualGrid` 从 v0.440.0 起被检查：`Model`、`CellSize`、
  `ScrollOffset`，以及 `Render` 是否被设置或清除。把一个 `Render` func 换成另一个不会
  被发现：请调用 `MarkDirty()`。
- **开销。** 没有变化时不分配内存；空闲帧上每个被检查的控件约耗时 4-6 ns。

## VirtualGrid 中的选择与悬停 {#selection-and-hover-in-a-virtualgrid}

`virtual.VirtualGrid`（toolkit v0.429.0）自己报告滚动和模型变化，但它没有自带的
选择或悬停：这类状态保存在应用程序和它的 `Render` 回调里。用两个方法来报告：

- `CellRect(i int) (r toolkit.Rect, ok bool)` 返回单元格 `i` 在网格 LOCAL 坐标中的
  矩形，`(0, 0)` 是 `Bounds()` 的左上角，并被裁剪到视口。对于不在模型中、已滚出
  视野的单元格，或网格尚无可用尺寸时（宽度或高度为 0，或单元格尺寸为 0 或负数），
  `ok` 为 false。
- `MarkCellDirty(i int)` 只损坏该单元格的矩形；对视口之外的单元格不报告任何内容。

选择移动时，报告离开的单元格和到达的单元格：

```go
func selectCell(g *virtual.VirtualGrid[Photo], old, i int) {
	selected = i // 应用程序的状态，由 Render 回调读取
	g.MarkCellDirty(old)
	g.MarkCellDirty(i)
}
```

`Render` 只能在传给它的矩形 `r` 之内绘制：只有被损坏的单元格会被重绘。自 toolkit
v0.453.0 起，网格会把 `Render` 裁剪到 `r`，所以画在 `r` 之外的选择环会被切掉。
不支持裁剪的 painter 不会强制这一点，此时选择环会在选择移动时留下过期的像素。

网格不提供从点到单元格的映射：悬停时由应用程序自己计算索引。网格排成
`cols = Bounds().W / CellSize.W` 列（至少 1 列），行则由滚动偏移得出。满足
`x >= cols*CellSize.W` 的点位于最后一列右侧剩余的条带中，不命中任何单元格；索引
大于等于模型长度时同样如此。自 v0.440.3 起，`SetBounds` 会按新边界限制导出的
`ScrollOffset`，因此调整大小之后，由它算出的行与 `Draw` 和 `CellRect` 一致。
v0.440.2 及更早版本不限制该字段：在这些版本中，请在 `SetBounds` 之后、命中测试
之前调用 `g.ScrollTo(g.ScrollOffset)`。

比一个单元格还窄的网格只排成一列，此时若绘制器支持裁剪（`painter.Clipper`），
`Draw` 会裁剪到 `Bounds()`，因此绘制和 `CellRect` 覆盖相同的像素。

## 已知限制 {#known-limits}

全部在 go-widgets/toolkit#672 中跟踪。

- **叠加层被裁剪到控件范围**，除非控件实现了
  [`PaintBounder`](#paint-outside-bounds)。控件的损坏区域被裁剪到 `Bounds()`，所以
  `CodeEditor` 的补全弹窗只有在位于编辑器内时才会被重绘。翻转到光标上方的弹窗，
  或比编辑器更高的弹窗，在边界之外不会被报告。单独使用的 `ContextMenu` 也没有实现它。
- **给 `VirtualGrid.Model` 赋值不会移动网格的锚点。** 新模型会被重绘，但网格
  保留旧模型的锚定条目，所以新模型第一次变化时视图可能跳动。给 `Model` 赋值之后请
  调用 `ScrollTo`。自 v0.440.4 起，这一调用（或 `SetBounds`、`CheckFields`）还会把
  网格的订阅切换到新模型，因此网格在下一次绘制之前就能收到新模型的变化，并且不再
  收到旧模型的变化；v0.440.3 及更早版本中，只有下一次绘制才会切换。自 v0.440.3 起，直接写入 `ScrollOffset` 或 `CellSize` 不再需要
  这一调用：网格会在下一次模型变化时根据这些字段重建锚点。v0.440.2 及更早版本中，
  这些写入之后也要调用 `ScrollTo`。
- **对大多数公开字段的写入不会被报告。** 只有 `Entry`、`ListBox`、
  `virtual.VirtualList`、`virtual.CardList` 和 `virtual.VirtualGrid` 会检查自己的字段（见[给公开字段赋值](#assigning-a-public-field)）；`Terminal` 和 `TerminalView` 只检查 `Font`。
  直接给其他控件的字段赋值，例如 `TextView.ShowLineNumbers` 或
  `CodeEditor.Language`，不会重绘任何内容；请调用 `MarkDirty()` 或
  `Scene.Invalidate`，或在有 setter 时使用它。#672 中的清单按控件列出了每个字段。
- **同一控件在一帧内的多次报告会被合并为单个矩形。**场景把不同控件的损坏区域
  保留为各自独立的矩形并分别重绘，但同一控件的两处相距很远的报告（`TerminalView`
  的两个单元格、`TextView` 的两行）会重绘它们之间的所有内容。
- **无法裁剪的绘制器**会让字形溢出其单元格。
- **零值 `toolkit.OffsetSink{}` 是“未托管”的**（自 v0.432.1 起）：`Damage`
  什么也不做，`Parent` 为 nil 或 nil 指针时同样如此。在已托管的 `Parent` 之下，
  `Child` 为 nil 会重绘整个复合体。map 或函数的 nil 值不会被处理。
