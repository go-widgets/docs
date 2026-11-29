---
title: "toolkit 变更:v0.418.0"
linkTitle: "toolkit 变更"
weight: 90
description: "toolkit v0.418.0:盒子不再绘制被舍弃的子项,新增 TimeSeriesChart.Location,GraphNode 不再可比较。"
tags: [rendering, toolkit, breaking]
---

## 被舍弃的子项不再绘制

`HBox` 和 `VBox` 会给没有空间容纳的子项(`AddOptional` 子项或被挤出的固定子项)一个空边界,自 v0.418.0 起不再调用它的 `Draw`。此前,边界为空的 `Label` 仍会把文字居中绘制在其上,在负偏移处留下字形,出现在窗口左上角。

## TimeSeriesChart.Location

`TimeSeriesChart.Location`(`*time.Location`)是时间轴标签和纵向网格刻度所用的时区。默认值为 nil,即与以前一样表示 `time.Local`。

```go
c := toolkit.NewTimeSeriesChart()
c.Location = time.UTC // 所有机器上标签相同
```

## 不兼容变更:GraphNode 不再可比较

`toolkit.GraphNode` 含有切片(`Badges`、`Toggles`),因此不再可比较:`a == b`、用作 map 键、对该类型的泛型 `comparable` 约束都无法再编译。请用 `reflect.DeepEqual`、显式的相等函数或按 id 比较节点列表:

```go
same := reflect.DeepEqual(oldNodes, newNodes)
```
