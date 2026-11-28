---
title: "NodeGraph：可编辑的节点编辑器"
linkTitle: "NodeGraph"
weight: 45
description: "toolkit.NodeGraph 编辑带类型端口的节点图：拖动移动，从输出拖到输入以连接，平移、缩放、键盘操作和无障碍树，建立在有上限的 NodeGraphModel 之上。"
tags: [rendering, toolkit, graph, accessibility]
---

自 toolkit v0.416.0 起，`toolkit.NodeGraph` 是一个编辑器，编辑由**节点**
组成的图：节点带有类型化的**输入端口和输出端口**，并由**边**相连。所有规则
都在模型里；组件只负责绘制，并把手势转换为对模型的调用。

## 模型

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

`Connect` 会拒绝自环、不是从输出指向输入的边、重复的边、已被占用的 ID、
未知的节点或端口，以及 `Compatible` 回调拒绝的端口对（默认要求 `Type` 相同）。
一个输入可以接受多条边。`RemoveNode` 会同时删除与该节点相连的边。

`Selected`（`"node:<id>"`、`"edge:<id>"` 或 `""`）和 `View`（缩放与平移）
是 `mvvm` 可观察对象。`Subscribe` 在每次编辑时发出一个 `NodeGraphChange`
（`NodeAdded`、`NodeRemoved`、`NodeMoved`、`EdgeAdded`、`EdgeRemoved`），
宿主据此保存图；`Nodes()` 和 `Edges()` 用于读取。

## 上限

由不可信数据构建的图是有上限的：2000 个节点，8000 条边，每侧 32 个端口，
坐标在 ±1e6 以内（`NaN` 变为 0），文本 256 字节。超出时模型返回
`ErrNodeGraphLimit` 或 `ErrNodeGraphInvalid`。

## 手势

| 手势 | 效果 |
|---|---|
| 拖动节点 | 移动；松开时发出一次 `NodeMoved` |
| 从输出端口拖到输入端口 | 连接；兼容的输入会显示圆环 |
| 拖动背景或滚轮 | 平移 |
| Ctrl 或 Cmd 加滚轮、`+`、`-`、`0` | 以指针为中心缩放 25% 到 400%，或重置 |
| Delete 或 Backspace | 删除所选节点或边 |
| 方向键、Esc | 移动选择、取消连接 |

触摸手势和键盘连接尚未实现。

## 无障碍

`NodeGraph.A11y()` 是一个名为“node graph editor”的分组，其值形如
“N nodes, M edges”。它的子项是每个可见节点一个树项目，每条可见边一个列表项目。
