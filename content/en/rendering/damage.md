---
title: "Self-reported damage"
linkTitle: "Self-reported damage"
weight: 46
description: "A toolkit widget tells the scene what it changed with Damager.MarkDirty, so Scene.Render repaints it without a caller-side Invalidate; SelfReportOracle tests it, and this page lists which widgets report and what is still missing."
tags: [rendering, toolkit, scene, testing]
---

A widget can tell the scene what it changed, instead of the application calling
`Scene.Invalidate` after every change. It shipped in toolkit v0.424.0 to
v0.453.0 (design: go-widgets/toolkit#662). The next `Scene.Render` repaints
exactly the reported region, and several reports inside one frame coalesce.

## What a widget must do

Embed `toolkit.Damager` once, and call `MarkDirty()` (the whole widget) or
`MarkDirtyRect(r)` after every change to what it draws. `r` is in the widget's
LOCAL coordinates: `(0, 0)` is the top-left corner of its `Bounds()`, not of its
parent. A widget whose `Bounds()` is `{0, 54, 210, 256}` reports its first row as
`MarkDirtyRect(Rect{0, 0, 210, 20})`, never `Rect{0, 54, 210, 20}`; the scene
adds the widget's position itself, and a parent-space rectangle leaves a stale
region on screen.

```go
type Meter struct {
	toolkit.Damager
	// ... the widget's own state, and the Widget methods: Bounds, Draw, HitTest, OnEvent, ...
	value int
}

func (m *Meter) Set(v int) {
	if v == m.value {
		return
	}
	m.value = v
	m.MarkDirty() // no Scene.Invalidate in the caller
}
```

- The scene attaches its node as the widget's `DamageSink` when the widget
  enters the tree, and detaches only that sink when it leaves, so a widget moved
  to another scene keeps the new scene's sink. A host implements
  `toolkit.DamageSink`; a widget exposes it through `toolkit.DamageReporter`
  (`SetDamageSink`, `DamageSink`).
- Unhosted, `MarkDirty` and `MarkDirtyRect` are one nil check and allocate
  nothing, so a widget can call them freely.
- Every call comes from the UI thread, the one that renders.
- Embed ONE `Damager` per widget, at the shallowest depth. A wrapper around
  another reporting widget forwards `SetDamageSink` and `DamageSink`.
- A composite that draws sub-widgets which report on their own, and does not
  expose them through `Children()`, must give each one its own sink (a widget
  exposed through `Children()` gets the scene's sink instead), `sub.SetDamageSink(toolkit.OffsetSink{Parent: c, Child: sub})`.
  The sink moves the report into the composite's coordinates and turns the zero
  `Rect` ("the whole sub-widget") into the sub-widget's full rectangle. Handing
  the scene's sink to every sub-widget would report their rectangles in the wrong
  coordinate space.
- `SetDamageSink` normalises only a typed nil pointer, `(*T)(nil)` wrapped in the
  interface, to "no sink". A nil map, slice, func or channel wrapped in a sink
  type is not detected.

`Scene.Invalidate(w)` still works and is still how an application reports a
change a widget does not report itself. It marks the node mirroring `w` dirty and
records damage over both where `w` was last drawn and where it is now, so a move
or a resize repaints the vacated area as well. Invalidating a widget that is not
in the tree is a no-op.

## What the scene does for you

Without any report from the widget, `Scene` repaints:

- a widget added to the tree;
- a removed widget's vacated rectangle (its index entry is freed);
- a widget moved by a layout pass or between containers, at its old and new
  place;
- a scrolled `ScrollView`.

A report from a widget inside a scrolled `ScrollView` lands where it is painted,
and `Scene.Invalidate` for such a widget damages the painted position too. A
change of z-order between siblings is not damaged automatically yet.

## Testing it: the incremental-versus-full oracle

`scenetest.SelfReportOracle` in `github.com/go-widgets/toolkit/scene/scenetest`
replays a script of model changes without ever calling `Invalidate`. It keeps
one framebuffer repainted incrementally from the damage the widgets report, and
after the initial frame and after every step it fails if that framebuffer
differs from a full `Draw` of the same tree into a cleared one. The failure names
the step, and the oracle stops at the first failing step.

```go
func TestMeterReportsItsOwnDamage(t *testing.T) {
	m := NewMeter()
	root := hostThatHolds(m) // any container with room for the widget
	scenetest.SelfReportOracle(t, root, 210, 310, nil, []func(){
		func() { m.Set(3) },
		func() { m.Set(7) },
		func() { m.Set(0) },
	})
}
```

The signature is `SelfReportOracle(t, root, w, h, th, script) (quiet int)`;
`th` may be nil (the default light theme), and `root` is laid out to fill
`w` x `h`. A tree is consumed by one call, so build a fresh one per scenario. It
returns the number of steps that produced no damage at all,
so a caller can assert that a change which should be visible was not silently
dropped. Cover every path that changes the picture, not only the keyboard one: an
input-method insertion, a programmatic setter and an undo each have their own
entry point. A step that forgets its `MarkDirty` shows up as a count of differing
pixels at that step.

## Which widgets report

| Widget | Reports |
|---|---|
| `Entry` | typing, caret keys, focus, `SetText`, a bound `Text()`, an IME preedit. A caret move or blink damages only the caret strokes (toolkit v0.432.0), see below |
| `ListBox` | selection, scroll, focus, the drag-and-drop indicator. A selection move that does not scroll damages only the old and new rows (toolkit v0.433.1; 7200 px instead of 80000 px on a 200x400 list), see below |
| `TextView` | edits, selection, scroll, focus, IME preview, annotations, minimap marks, font. A caret move or blink damages only the two caret cells (the whole view when a `RowBackground` is set). Since toolkit v0.442.0 an edit that keeps the line count damages the changed rows, and one that adds or removes lines damages from the first changed line down; with a font other than the built-in bitmap the damage takes in a glyph height above and below. An edit still repaints the whole view with a `Font` of your own (v0.446.0), an IME preview, a `RowBackground` or a `Highlighter` of your own, `CodeEditor` with `Syntax`, the completion popup or the annotation panel open, a change of scroll offset, scrollbars or gutter width, a line-count change with `Decorations`, a selection, or a text set from outside |
| `CodeEditor` | the `TextView` set, plus match highlights, the current-match band and the completion popup (open, close, selection, scroll, refresh). A caret move that does not scroll damages only the old and new current-line bands and the old and new caret cells (toolkit v0.433.0; 11330 px instead of 236269 px on a 517x457 px view), see below |
| `Table`, `TreeView`, `TreeTable` | selection, cell edits, scroll, sort, column resize, expand and collapse, row removal or reorder, focus, the drop indicator. A selection move damages only the old and new row (toolkit v0.436.0), see below |
| `LogView` | appended rows, scroll, eviction, resize. An append that does not scroll damages only the new rows and the scrollbar strip (toolkit v0.437.0), see below |
| `Terminal` | writes, scroll, resize, selection. A write damages one band per changed row (toolkit v0.437.0), see below |
| `Spreadsheet` | `SetCell`, selection, the inline editor, scroll, focus, resize. `SetCell` damages only the visible cells whose value changed (toolkit v0.437.0), see below |
| `virtual.VirtualList` | wheel and programmatic scrolling, and every change to its model. Replacing one item with `mvvm.ListReplace` damages only that row when its height is unchanged (toolkit v0.435.0), see below |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows` and the wheel, and every change to its model. Replacing one item damages only its cell; an insert, a removal, a move or a reset repaints the whole grid. `MarkCellDirty(i)` reports one cell for state the application keeps (selection, hover) |
| `TerminalView` | one cell per write. With a non-bitmap font the damage is widened on each side by the margin glyph ink may reach into, and each glyph is clipped to that area (toolkit v0.452.0). `SetFont` after layout damages the whole view (v0.450.0) |

## ListBox: selection moves {#listbox-selection-moves}

Since toolkit v0.433.1, a selection move that does not scroll damages only the
rows whose highlight changed, the old one and the new one. Measured on a 200x400
px list of 20 rows, one ArrowDown that does not scroll repaints 7200 px (two rows
of 200x18, 9 %) instead of 80000 px, the whole widget.

- A multi-select edit reports only the rows whose membership changed. When more
  than 8 rows change (`SelectAll`, a long range), the whole list repaints.
- A move that scrolls, a focus change and the drag-and-drop indicator still
  damage the whole widget.
- Row rectangles are computed from the current `Items`. A host that edits `Items`
  in place must call `MarkDirty()` (or `Scene.Invalidate`) itself: a later
  selection change no longer repaints rows it did not touch.

## CodeEditor: caret moves {#codeeditor-caret-moves}

Since toolkit v0.433.0, a caret move that does not scroll damages only the old
and new current-line bands and the old and new caret cells: on a 517x457 px
view, 11330 px instead of 236269 px (about 5 %), not the whole view. That figure is for a move to the adjacent line; a jump over
many lines reports two distant bands, which the scene joins into one rectangle
(see [Known limits](#known-limits)).

The whole view is still damaged when:

- an IME preview is pending;
- the host has set a `RowBackground`: it paints over the band, so a move
  repaints everything;
- the completion popup is open (`CompletionActive`).

Behaviour change in v0.433.0: `CodeEditor.RowBackground` is nil by default (the
band uses a private hook). A host that wraps it (`prev := c.RowBackground; ...
prev(i)`) must nil-check `prev`. Setting it to nil no longer hides the
current-line band: set `HighlightCurrentLine = false` for that.

## Entry: caret moves and blinks {#entry-caret-moves-and-blinks}

Since toolkit v0.432.0, when only the caret changes, `Entry` reports the caret
strokes instead of the whole field. The stroke is 1 px wide and as tall as a
glyph plus one pixel above and below, in the field's LOCAL coordinates. It is
clipped sideways to the text area, never over the left or right padding or
border. A field only glyph height + 2 or + 3 px tall sees the stroke cover its
top border row (and the bottom one at + 2); the reported rectangle is still
exactly the painted one. A shorter field falls back to the whole field:

- a move (arrow keys, Home, End) reports two rectangles, the stroke it left and
  the stroke it reached;
- a blink, or any `SetCaretVisible` call that changes the state, reports one.

`Entry` falls back to damaging the whole field when it cannot prove that only the
stroke changed:

- a preview (IME preedit) is pending: it is drawn at the caret and moves with it;
- following the caret scrolls the text;
- the field has not been drawn yet, so no stroke is known;
- the stroke is clipped by the text area. A field with no text area
  (`W <= 2*pad`) paints its caret on the padding when the painter cannot clip
  (`painter.Clipper`), where a clipped rectangle would not cover it;
- the text changes, or the field gains or loses focus (the border and the focus
  ring change too).

A host blinks the caret with two methods:

- `SetCaretVisible(v bool)` shows or hides the caret without touching focus, text
  or a preview; it reports nothing when the state does not change, and nothing
  while the field is unfocused, since an unfocused field draws no caret.
- `CaretVisible() bool` reports the state, `true` by default.

A hidden caret stays hidden across focus changes: the host calls
`SetCaretVisible(true)` when focus returns.

```go
// on a timer tick, while the entry is focused
e.SetCaretVisible(!e.CaretVisible())
```

## Table, TreeView and TreeTable: row-precise damage {#table-tree-row-damage}

Since toolkit v0.436.0, `Table`, `TreeView` and `TreeTable` report their own
damage the same way `ListBox` does:

- A selection move (arrow key, click, `Selected().Set`, a multi-select edit)
  damages only the old and the new row. When more than 8 rows change, the whole
  widget repaints.
- A cell edit damages its row.
- Scroll, sort, column resize, expand and collapse, row removal or reorder,
  focus and the drop indicator repaint the whole widget.
- Rows outside the window report nothing, and rectangles are cut to the widget.
- A host that edits `Rows`, `Columns` or a node's `Cells`, `Label` or `Children`
  in place must call `MarkDirty()` (or `Scene.Invalidate`) itself.

## Row damage and tall glyphs {#row-tall-glyphs}

Since toolkit v0.448.0 a damaged row of `ListBox`, `TreeView`, `TreeTable` or
`LogView` is padded by the room the font's glyphs may take outside their line box
(one line height of a TrueType face, none for the built-in bitmap) and by what a
font taller than the row sticks out. A `Font` of your own, whose ink cannot be
bounded, costs the whole widget. To make that bound hold, the pixel renderer cuts
TrueType ink lying more than one line height (the em size, for a face with no line
metrics) above or below its line box.

Since toolkit v0.453.0 the application's own row painters are clipped too:
`ListBox.ItemRenderer` and `TreeView.RowRenderer` to the row's damage, the
`Render` of `virtual.VirtualList` and `virtual.VirtualGrid` to the row or cell
rectangle it is given. A painter without clipping does not enforce the cut.

## LogView, Terminal and Spreadsheet {#logview-terminal-spreadsheet}

Since toolkit v0.437.0 these three report their own damage:

- **`LogView`**: an append that does not scroll damages only the new rows, plus
  the scrollbar strip when it grows. A scroll, an eviction or a resize damages
  the whole view.
- **`Terminal`**: a write damages one band per changed row, from the first to the
  last changed cell, cursor cells included. A scroll or a resize damages the
  whole view, and a selection change the cells whose highlight flipped. Since
  toolkit v0.456.0 glyph ink may reach past its cell (an italic lean, the hook
  of a `j`), as far as the margin `TerminalView` allows, and the damage takes in
  that margin. Since v0.458.0 a cell larger than the widget is cut at the
  widget's edge. Since v0.459.0 `Terminal.Draw` paints nothing outside
  `Bounds()`, also when `Screen().Resize` made the grid larger than the box.
  With a painter that is not a `painter.Clipper`, backgrounds, underline and
  strike are cut at the edge and a glyph that does not fit whole is dropped; ink
  leaning past a glyph box can still leave `Bounds()`. A host that writes to
  `Screen()` directly, or changes `Palette`, must call `MarkDirty()` itself.
- **`Spreadsheet`**: `SetCell` damages the visible cells whose value changed,
  dependents included, and the whole sheet when more than 8 changed. A selection
  move damages the old and new cell and their headers, an editor keystroke the
  edited cell; a scroll, a focus change or a resize damages the whole sheet. The
  inline editor is sized to its cell when it opens, and its own damage (a
  keystroke, a caret blink) is forwarded to the host through `SetDamageSink`, in
  the sheet's coordinates.

## VirtualList: replacing one item {#virtuallist-replace}

Since toolkit v0.435.0, replacing one item of a `virtual.VirtualList` model
(`mvvm.ListReplace`) whose row height is unchanged damages only that row. The
height index and the scroll offset are untouched. A changed height rebuilds the
height index and damages the whole list, as before. Measured with
`SelfDamageVirtualList` (medians of 10 runs): the scene path goes from 222.1 us
to 107.1 us (2.06x), and from 104 B/op and 2 allocs/op to 8 B/op and 1 alloc/op.

`RowRect(i)` gives the local rectangle of row `i`, clipped to the viewport, and
`MarkRowDirty(i)` damages only that row, like `VirtualGrid.CellRect` and
`MarkCellDirty`. A list has no selection or hover of its own: a host that keeps
either calls `MarkRowDirty(i)` for the row it left and the row it reached.

`RowHeight` is re-read on a replace for the replaced row only. If it depends on
state outside the item, call `InvalidateHeights()` after that state changes. It
re-reads every row height, keeps the same top row, clamps the offset inside that
row to its new height, and damages the whole list.

## Composites forward their children's damage {#composite-forwarding}

Since toolkit v0.434.0, composites that hold a self-reporting widget as a
private field, one that is not a scene node through `Children()`, forward that
child's damage to the scene through `OffsetSink`, in the parent's coordinates.
They had lost it before: the child reported to a sink nobody had attached.
These widgets now do it: `FileChooser` (list, path entry), `ColumnBrowser` (every
column list), `FileTree` (the rename or create editor), `Agenda` and
`AgendaSidebar` (the inline editors), `Spreadsheet` (the cell editor), `Table`
(the inline cell editor) and `MarkdownEditor` (its `Source` view, and the
preview is damaged when the source changes). `Inspector`, `DatabaseEditor` and
`ForgePane` needed nothing, because their children are scene nodes through
`Children()`. The rule for your own composites is the one in
[What a widget must do](#what-a-widget-must-do).

## Painting outside the bounds {#paint-outside-bounds}

Since toolkit v0.460.0 a widget that paints outside its `Bounds()`, such as a
popup, can implement the optional interface
`toolkit.PaintBounder { PaintBounds() Rect }`, in the same coordinates as
`Bounds()`. The scene reads it on every frame, so it must not allocate. It clips
that widget's reports to the area instead of `Bounds()`, and repaints both what
the widget painted last frame and what it may paint now, so a popup that closes
or shrinks leaves nothing behind.

- The `Bounds()` are always part of what is repainted: an empty rectangle adds
  nothing, and one that does not contain them adds to them. Coordinates are
  clamped to +-2^29.
- Containers that translate or clip their children (a `ScrollView`) still do.
- It does not make the widget opaque there, and it does not change where clicks
  go.
- `FileTree` implements it: its context menu and submenus are repainted also
  outside the tree. A composite that keeps a `FileTree` private and
  [forwards its reports](#composite-forwarding) must implement `PaintBounds`
  itself (`return tree.PaintBounds()` when both use the same coordinates), or
  the outside part is still clipped to the composite.

## Assigning a public field {#assigning-a-public-field}

Since toolkit v0.438.0, assigning a public field of `Entry`, `ListBox` or
`virtual.VirtualList` is seen by the scene and repainted in the same frame, with
no `MarkDirty()` call:

```go
entry.Placeholder = "Search" // repainted by the next Scene.Render
list.Items = newItems        // so is this
```

- **Your own widgets.** Implement the optional interface
  `toolkit.FieldChecker { CheckFields() }`. The scene calls it once per frame,
  before painting, and only on widgets that are `DamageReporter`s. Compare the
  fields that change how the widget looks with the copy you kept at the previous
  call, and call `MarkDirty()` when one differs; the first call only records the
  copy. It must not allocate in the steady state. A child that its composite
  does not expose through `Children()` is not polled by the scene.
- **Still needs `MarkDirty()`.** A slice is compared by length and first-element
  address, so replacing, growing or emptying it is seen, but writing an element
  in place is not, nor is refilling it at the same length over the same backing
  array (`l.Items = append(l.Items[:0], ...)`). A func field (`ItemRenderer`,
  `Render`, `CacheKey`) is compared only against nil: setting or clearing it is
  seen, replacing one func by another is not. `Font` is not compared, except by `Terminal` and
  `TerminalView` (toolkit v0.457.0), which re-tile when the effective font
  changed.
  `VirtualList.RowHeight` is not compared either: call `InvalidateHeights()`.
  `virtual.CardList` checks its own fields too, from v0.439.0: `Selected`,
  `FetchingTop`, `FetchingBottom`, `TopLabel`, `BottomLabel`, and whether
  `Dimmed` and `CardRender` are nil. Swapping one func for another still needs
  `MarkDirty()`. With `CacheKey` set, the key must also cover `Selected`,
  `Dimmed` and whatever `CardRender` paints: an assigned field is reported
  without `MarkDirty()`, but a row whose key did not change is served from its
  cached tile. `CardList.Tick` reports only the spinner of each active strip
  whose phase moved.
  `virtual.VirtualGrid` is checked from v0.440.0: `Model`, `CellSize`,
  `ScrollOffset`, and whether `Render` is set or cleared. Replacing one `Render`
  func by another is not seen: call `MarkDirty()`.
- **Cost.** Nothing is allocated when nothing changed; an idle frame costs roughly
  4-6 ns per polled widget.

## Selection and hover in a VirtualGrid

`virtual.VirtualGrid` (toolkit v0.429.0) reports scrolling and model changes
itself, but it has no selection or hover of its own: that state lives in the
application and in its `Render` callback. Two methods report it:

- `CellRect(i int) (r toolkit.Rect, ok bool)` is the rectangle of cell `i` in the
  grid's LOCAL coordinates, `(0, 0)` being the top-left corner of `Bounds()`,
  clipped to the viewport. `ok` is false for a cell that is not in the model, is
  scrolled out of view, or when the grid has no usable size yet (zero width or
  height, or a zero or negative cell size).
- `MarkCellDirty(i int)` damages only that cell's rectangle, and reports nothing
  for a cell outside the viewport.

When the selection moves, report the cell it left and the cell it reached:

```go
func selectCell(g *virtual.VirtualGrid[Photo], old, i int) {
	selected = i // application state, read by the Render callback
	g.MarkCellDirty(old)
	g.MarkCellDirty(i)
}
```

`Render` must paint only inside the rectangle `r` it is given: only the damaged
cell is repainted. Since toolkit v0.453.0 the grid clips `Render` to `r`, so a
selection ring drawn outside `r` is cut off. A painter without clipping does not
enforce the cut, and the ring then leaves stale pixels behind when the selection
moves.

The grid has no point-to-cell mapping, so for hover the application computes the
index itself: the grid lays out `cols = Bounds().W / CellSize.W` columns (at
least 1), and the row follows from the scroll offset. A point with
`x >= cols*CellSize.W` lies in the leftover strip right of the last column and
hits no cell, and neither does an index at or beyond the model length. From
v0.440.3, `SetBounds` clamps the exported `ScrollOffset` against the new bounds,
so a row computed from it agrees with `Draw` and `CellRect` after a resize. Up
to v0.440.2 the field was left unclamped: on those releases, call
`g.ScrollTo(g.ScrollOffset)` after `SetBounds` and before hit-testing.

A grid narrower than one cell lays out one column, and `Draw` clips to `Bounds()`
in that case when the painter supports clipping (`painter.Clipper`), so painting
and `CellRect` cover the same pixels.

## Known limits

All of these are tracked in go-widgets/toolkit#672.

- **Overlays are clipped to the widget** unless it implements
  [`PaintBounder`](#paint-outside-bounds). Widget-local damage is clipped to
  `Bounds()`, so the `CodeEditor` completion popup is repainted only while it
  stays inside the editor. A popup flipped above the caret, or taller than the
  editor, is not damaged outside the bounds. A `ContextMenu` used on its own
  does not implement it either.
- **Assigning `VirtualGrid.Model` does not move the grid's anchor.** The new
  model is repainted, but the grid keeps the anchored item of the old one, so
  the view can jump at the new model's first change. Call `ScrollTo` after
  assigning `Model`. From v0.440.4 that call (or `SetBounds`, or
  `CheckFields`) also moves the grid's subscription to the new model, so the
  grid hears its changes before the next draw and no longer hears the old
  model's; up to v0.440.3 only the next draw did that. From v0.440.3 a direct write to `ScrollOffset` or
  `CellSize` needs no such call: the grid rebuilds its anchor from those fields
  at the next model change. Up to v0.440.2, call `ScrollTo` after those writes
  too.
- **Writes to most public fields are not reported.** Only `Entry`, `ListBox`,
  `virtual.VirtualList`, `virtual.CardList` and `virtual.VirtualGrid` check their
  fields (see
  [Assigning a public field](#assigning-a-public-field)); `Terminal` and
  `TerminalView` check `Font` only. Assigning a field
  directly on another widget, such as `TextView.ShowLineNumbers` or
  `CodeEditor.Language`, repaints nothing; call `MarkDirty()` or
  `Scene.Invalidate`, or use the setter where one exists. The list in #672 names
  each field per widget.
- **One widget's reports in a frame are unioned into a single rectangle.** The
  scene keeps the damage of different widgets as separate rectangles and
  repaints each on its own, but two distant reports from the same widget (two
  `TerminalView` cells, two `TextView` lines) repaint everything between them.
- **A painter that cannot clip** lets a glyph spill outside its cell.
- **A zero-value `toolkit.OffsetSink{}` is "not hosted"** (since v0.432.1):
  `Damage` does nothing, as it does for a nil or nil-pointer `Parent`. A nil
  `Child` under a hosted `Parent` repaints the whole composite. A nil map or
  func value is not handled.
