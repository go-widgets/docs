---
title: "GraphView: clusters, nodes and edges"
linkTitle: "GraphView"
weight: 40
description: "toolkit.GraphView draws a graph of clusters, nodes and edges with a pluggable layout, node badges and toggles, a zoom that scales the labels, and an accessibility tree."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.GraphView` draws a model of **clusters** (groups), **nodes** (boxes
inside a cluster) and **edges** (links between nodes). It scrolls, zooms,
selects with the pointer and the arrow keys, and exposes its content to
assistive technology.

## Layouts

A layout places the clusters and nodes. It is a one-method interface and must
be deterministic: the same model and viewport give the same placement, so the
picture does not move when only edges change.

```go
type GraphLayout interface {
	Place(m *GraphViewModel, viewport Size, mt GraphMetrics) GraphPlacement
}

g.SetLayout(toolkit.GraphLayoutBands)
```

- `GraphLayoutFlowGrid` (the default): clusters flow left to right and wrap,
  each sized by its own members, in the model's order.
- `GraphLayoutBands`: for graphs where one node joins several clusters, such as
  a container on several networks. Nodes with `Shape: GraphShapeGateway` sit in
  a top band, `GraphShapeHub` nodes in a middle band, and the boxes below,
  clustered and ordered to reduce crossings. Everything is sorted by id, so the
  placement does not depend on the order the model lists things in.

`GraphMetrics` hands a custom layout the sizes the view measures (`NodeW`,
`NodeH`, `Gap`, `TitleH`, and `TitleW` for a cluster's title), already scaled.

## Badges, toggles and colour

```go
node := toolkit.GraphNode{
	ID: "web", Label: "web", Cluster: "front",
	Badges:  []toolkit.GraphBadge{{Glyph: "🔇", Text: "muted"}},
	Toggles: []toolkit.GraphToggle{{ID: "mute", Glyph: "🔊", Label: "Mute", On: false}},
}
g.OnToggle = func(nodeID, toggleID string) { /* flip On in the model */ }
g.NodeColor = func(n toolkit.GraphNode) (toolkit.RGBA, bool) { return c, true }
```

- A **badge** is a small chip under the label. When any node has one, every
  node is taller by one chip row, so the grid stays regular.
- A **toggle** is a glyph button at the right end of a node. The view does not
  own its state: the host flips `On` in the model from `OnToggle`.
- `NodeColor` overrides a node's accent; returning `false` keeps the default.

`GraphNode` now holds slices (`Badges`, `Toggles`), so it is no longer
comparable with `==`. Code that compared nodes must use `reflect.DeepEqual` or
compare the ids.

## Icons

Since toolkit v0.415.0 a node, a toggle or a badge can carry an icon by name
instead of a text glyph:

```go
import "github.com/go-widgets/toolkit/iconoir"

g.Icons = iconoir.Drawer // resolves the names; the toolkit links no icon set itself
hub := toolkit.GraphNode{ID: "gw", Label: "gateway", Shape: toolkit.GraphShapeGateway, Icon: "wifi"}
mute := toolkit.GraphToggle{ID: "mute", Label: "Mute", Glyph: "S", Icon: "sound-high"} // host picks "sound-off" when muted
badge := toolkit.GraphBadge{Icon: "sound-off", Text: "muted"}
```

- `GraphNode.Icon` is drawn left of the label, which moves right.
- `GraphToggle.Icon` and `GraphBadge.Icon` replace their `Glyph`. The toggle
  icon takes the chip's ink in both states; the host swaps the name with `On`.
- The text `Glyph` stays the fallback: no `Icons`, an empty name, or a name the
  resolver returns `nil` for, draws the glyph.
- `Icons` is any `func(name string) func(painter.Painter, Rect, RGBA)`, so a
  program that needs only a few icons can supply its own small table instead
  of importing the full Iconoir set.
- The new fields are strings: they add nothing non-comparable to `GraphNode`.

## Zoom

The labels follow the zoom through `FontScaler`. Two limits are deliberate:
edge labels are hidden below 50 % zoom, and the legend keeps the unscaled font.

## Accessibility

`GraphView.A11y()` describes the graph to the accessibility tree: a group whose
children are the nodes (role `RoleTreeItem`), each with its toggles as
children. A node is named by its label (its id when it has none), the hubs it
sits on, its badges and the edge labels of the gateways that reach it. The
current zoom is announced only when it is not 100 %.
