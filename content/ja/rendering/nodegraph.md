---
title: "NodeGraph: 編集可能なノードエディタ"
linkTitle: "NodeGraph"
weight: 45
description: "toolkit.NodeGraph は型付きポートを持つノードのグラフを編集します。ドラッグで移動、出力から入力へドラッグで接続、パン、ズーム、キーボード、アクセシビリティツリーに対応し、上限付きの NodeGraphModel の上で動作します。"
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.NodeGraph` は、toolkit v0.416.0 以降、型付きの**入力ポートと出力
ポート**を持つ**ノード**を**エッジ**でつないだグラフのエディタです。規則は
すべてモデルが持ち、ウィジェットはそれを描画し、操作をモデルの呼び出しに
変換するだけです。

## モデル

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

`Connect` は、自己ループ、出力から入力へ向かわないエッジ、重複、使用済みの
ID、未知のノードやポート、`Compatible` コールバックが拒否するポートの組
（既定では同じ `Type`）を拒否します。入力は複数のエッジを受け付けます。
`RemoveNode` はそのノードに接するエッジも削除します。

`Selected`（`"node:<id>"`、`"edge:<id>"`、または `""`）と `View`（ズームと
パン）は `mvvm` のオブザーバブルです。`Subscribe` は編集ごとに
`NodeGraphChange`（`NodeAdded`、`NodeRemoved`、`NodeMoved`、`EdgeAdded`、
`EdgeRemoved`）を流し、ホストはこれでグラフを保存します。`Nodes()` と
`Edges()` で読み取れます。

## 上限

信頼できないデータから作るグラフには上限があります。ノード 2000、エッジ
8000、片側 32 ポート、座標は ±1e6 以内（`NaN` は 0）、テキストは 256 バイト。
超えると、モデルは `ErrNodeGraphLimit` または `ErrNodeGraphInvalid` を返します。

## 操作

| 操作 | 効果 |
|---|---|
| ノードをドラッグ | 移動します。離したときに `NodeMoved` が 1 回 |
| 出力ポートから入力ポートへドラッグ | 接続します。互換のある入力にはリングが付きます |
| 背景をドラッグ、またはホイール | パンします |
| Ctrl または Cmd＋ホイール、`+`、`-`、`0` | ポインタを中心に 25〜400 % でズーム、またはリセット |
| Delete または Backspace | 選択中のノードまたはエッジを削除 |
| 矢印キー、Esc | 選択を移動、接続を取り消し |

タッチ操作とキーボードによる接続は実装されていません。

## アクセシビリティ

`NodeGraph.A11y()` は「node graph editor」という名前のグループで、値は
「N nodes, M edges」です。子は、表示中のノードごとのツリー項目と、表示中の
エッジごとのリスト項目です。
