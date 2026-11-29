---
title: "Toolkit changes: v0.418.0"
linkTitle: "Toolkit changes"
weight: 90
description: "toolkit v0.418.0: boxes no longer draw the children they shed, TimeSeriesChart.Location, and GraphNode is no longer comparable."
tags: [rendering, toolkit, breaking]
---

## Shed children are not drawn

`HBox` and `VBox` give a child they have no room for (an `AddOptional` child, or
a fixed one squeezed out) empty bounds, and since v0.418.0 they no longer call
its `Draw`. Before, a `Label` with empty bounds still centred its text on them
and left glyphs at negative offsets, which showed up in the top-left corner of
the window.

## TimeSeriesChart.Location

`TimeSeriesChart.Location` (`*time.Location`) is the zone of the time-axis labels
and of the vertical grid ticks. It is nil by default, which means `time.Local`,
as before.

```go
c := toolkit.NewTimeSeriesChart()
c.Location = time.UTC // the same labels on every machine
```

## Breaking: GraphNode is no longer comparable

`toolkit.GraphNode` holds slices (`Badges`, `Toggles`), so it is no longer
comparable: `a == b`, a map key or a generic `comparable` constraint on it no
longer compiles. Compare node lists with `reflect.DeepEqual`, with an explicit
equal function, or by id:

```go
same := reflect.DeepEqual(oldNodes, newNodes)
```
