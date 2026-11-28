---
title: "GraphView：集群、节点与边"
linkTitle: "GraphView"
weight: 40
description: "toolkit.GraphView 绘制由集群、节点和边组成的图，支持可替换的布局、节点徽章与开关、随缩放变化的标签，以及无障碍树。"
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.GraphView` 绘制由**集群**（分组）、**节点**（集群内的方框）和**边**
（节点之间的连线）组成的模型。它可以滚动、缩放，用指针和方向键选择，并把内容
暴露给辅助技术。

## 布局

布局负责放置集群和节点。它是只有一个方法的接口，并且必须是确定性的：相同的
模型和视口得到相同的位置，因此只有边变化时画面不会移动。

```go
type GraphLayout interface {
	Place(m *GraphViewModel, viewport Size, mt GraphMetrics) GraphPlacement
}

g.SetLayout(toolkit.GraphLayoutBands)
```

- `GraphLayoutFlowGrid`（默认）：集群从左到右排列并换行，各自按成员确定大小，
  顺序与模型一致。
- `GraphLayoutBands`：适用于一个节点连接多个集群的图，例如接入多个网络的
  容器。`GraphShapeGateway` 节点位于顶部带，`GraphShapeHub` 节点位于中间带，
  方框在下方按集群排列，并经排序以减少交叉。所有内容按 id 排序，因此位置
  不依赖模型中的列出顺序。

`GraphMetrics` 把视图测得的尺寸（`NodeW`、`NodeH`、`Gap`、`TitleH`、`TitleW`）
以已缩放的形式交给自定义布局。

## 徽章、开关与颜色

```go
node := toolkit.GraphNode{
	ID: "web", Label: "web", Cluster: "front",
	Badges:  []toolkit.GraphBadge{{Glyph: "🔇", Text: "muted"}},
	Toggles: []toolkit.GraphToggle{{ID: "mute", Glyph: "🔊", Label: "Mute", On: false}},
}
g.OnToggle = func(nodeID, toggleID string) { /* 在模型中翻转 On */ }
g.NodeColor = func(n toolkit.GraphNode) (toolkit.RGBA, bool) { return c, true }
```

- **徽章**是标签下方的小标记。只要有一个节点带徽章，所有节点都会增高一行，
  网格保持规整。
- **开关**是节点右端的字形按钮。其状态不归视图所有：宿主在 `OnToggle` 中翻转
  模型里的 `On`。
- `NodeColor` 覆盖节点的强调色；返回 `false` 则保持默认。

`GraphNode` 现在包含切片（`Badges`、`Toggles`），因此不能再用 `==` 比较。
原先比较节点的代码应改用 `reflect.DeepEqual`，或比较 id。

## 缩放

标签通过 `FontScaler` 跟随缩放。有两个有意的限制：缩放低于 50 % 时隐藏边的
标签，图例保持未缩放的字体。

## 无障碍

`GraphView.A11y()` 向无障碍树描述该图：一个以节点为子项的分组（角色
`RoleTreeItem`），每个节点的子项是它的开关。节点名称由其标签（没有则用 id）、
所在的枢纽、徽章以及到达它的网关的边标签组成。仅当缩放不是 100 % 时才播报缩放。
