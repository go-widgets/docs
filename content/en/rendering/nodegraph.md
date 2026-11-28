---
title: "NodeGraph: an editable node editor"
linkTitle: "NodeGraph"
weight: 45
description: "toolkit.NodeGraph edits a graph of nodes with typed ports: drag to move, drag from an output to an input to connect, pan, zoom, keyboard and an accessibility tree, over a bounded NodeGraphModel."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.NodeGraph` is an editor for a graph of **nodes** with typed **input
and output ports** joined by **edges**, since toolkit v0.416.0. The model owns
every rule; the widget only draws it and turns gestures into model calls.

## The model

```go
m := toolkit.NewNodeGraphModel()
_ = m.AddNode(toolkit.NodeGraphNode{ID: "a", Label: "Merge", X: 20, Y: 20,
	Outputs: []toolkit.NodeGraphPort{{ID: "o", Label: "out", Type: "pdf"}}})
_ = m.AddNode(toolkit.NodeGraphNode{ID: "b", Label: "Split", X: 300, Y: 40,
	Inputs: []toolkit.NodeGraphPort{{ID: "i", Label: "in", Type: "pdf"}}})
err := m.Connect(toolkit.NodeGraphEdge{
	FromNode: "a", FromPort: "o", ToNode: "b", ToPort: "i"})

g := toolkit.NewNodeGraph(m)
g.OnReject = func(err error) { /* a drop was refused */ }
```

`Connect` refuses a self-loop, an edge that does not run from an output to an
input, a duplicate, a taken ID, an unknown node or port, and a pair of ports
the `Compatible` callback rejects (by default, ports of equal `Type`). An
input accepts several edges. `RemoveNode` removes the edges touching the node.

`Selected` (`"node:<id>"`, `"edge:<id>"` or `""`) and `View` (zoom and pan) are
`mvvm` observables. `Subscribe` streams one `NodeGraphChange` per edit
(`NodeAdded`, `NodeRemoved`, `NodeMoved`, `EdgeAdded`, `EdgeRemoved`), which is
how a host saves the graph; `Nodes()` and `Edges()` read it.

## Bounds

A graph built from untrusted data is bounded: 2000 nodes, 8000 edges, 32 ports
per side, coordinates within 1e6 (`NaN` becomes 0), text of 256 bytes. Past a
limit the model returns `ErrNodeGraphLimit` or `ErrNodeGraphInvalid`.

## Gestures

| Gesture | Effect |
|---|---|
| Drag a node | moves it; one `NodeMoved` on release |
| Drag from an output port to an input port | connects; compatible inputs are ringed |
| Drag the background, or the wheel | pans |
| Ctrl or Cmd plus wheel, `+`, `-`, `0` | zooms 25 to 400 % around the pointer, or resets |
| Delete or Backspace | deletes the selected node or edge |
| Arrow keys, Escape | move the selection, cancel a connection |

Touch gestures and a keyboard-driven connect are not implemented.

## Accessibility

`NodeGraph.A11y()` is a group named "node graph editor" whose value reads
"N nodes, M edges". Its children are one tree item per visible node and one
list item per visible edge.
