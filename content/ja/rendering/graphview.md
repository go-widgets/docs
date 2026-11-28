---
title: "GraphView: クラスタ、ノード、エッジ"
linkTitle: "GraphView"
weight: 40
description: "toolkit.GraphView は、差し替え可能なレイアウト、ノードのバッジとトグル、ラベルを拡縮するズーム、アクセシビリティツリーを備え、クラスタ・ノード・エッジのグラフを描画します。"
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.GraphView` は、**クラスタ**(グループ)、**ノード**(クラスタ内の
ボックス)、**エッジ**(ノード間のリンク)から成るモデルを描画します。
スクロール、ズーム、ポインタと矢印キーによる選択ができ、内容を支援技術に
公開します。

## レイアウト

レイアウトはクラスタとノードを配置します。メソッドが 1 つのインターフェース
で、決定的でなければなりません。同じモデルと同じビューポートなら同じ配置に
なるため、エッジだけが変わっても絵は動きません。

```go
type GraphLayout interface {
	Place(m *GraphViewModel, viewport Size, mt GraphMetrics) GraphPlacement
}

g.SetLayout(toolkit.GraphLayoutBands)
```

- `GraphLayoutFlowGrid`(既定): クラスタは左から右へ流れて折り返し、各々
  メンバーに応じた大きさで、モデルの順に並びます。
- `GraphLayoutBands`: 複数ネットワーク上のコンテナのように、1 つのノードが
  複数のクラスタを結ぶグラフ向けです。`GraphShapeGateway` のノードは上の
  帯、`GraphShapeHub` は中央の帯、ボックスは下にクラスタごとに、交差が
  減るよう並びます。すべて id で整列されるので、配置はモデルの順序に
  依存しません。

`GraphMetrics` は、ビューが測ったサイズ(`NodeW`、`NodeH`、`Gap`、`TitleH`、
`TitleW`)を、拡縮済みでカスタムレイアウトに渡します。

## バッジ、トグル、色

```go
node := toolkit.GraphNode{
	ID: "web", Label: "web", Cluster: "front",
	Badges:  []toolkit.GraphBadge{{Glyph: "🔇", Text: "muted"}},
	Toggles: []toolkit.GraphToggle{{ID: "mute", Glyph: "🔊", Label: "Mute", On: false}},
}
g.OnToggle = func(nodeID, toggleID string) { /* モデルの On を反転 */ }
g.NodeColor = func(n toolkit.GraphNode) (toolkit.RGBA, bool) { return c, true }
```

- **バッジ**はラベルの下の小さなチップです。どれかのノードにあると、全ノードが
  チップ 1 行分高くなり、グリッドは揃ったままです。
- **トグル**はノード右端のグリフボタンです。状態はビューではなくホストが持ち、
  `OnToggle` からモデルの `On` を反転します。
- `NodeColor` はノードのアクセント色を置き換えます。`false` を返すと既定のままです。

`GraphNode` はスライス(`Badges`、`Toggles`)を持つため、`==` で比較できなく
なりました。ノードを比較していたコードは `reflect.DeepEqual` を使うか、id を
比較してください。

## ズーム

ラベルは `FontScaler` でズームに追従します。意図的な制限が 2 つあります。
エッジのラベルは 50 % 未満のズームで非表示になり、凡例は拡縮されない
フォントのままです。

## アクセシビリティ

`GraphView.A11y()` はグラフをアクセシビリティツリーに記述します。子がノード
(ロール `RoleTreeItem`)のグループで、各ノードの子はそのトグルです。ノード名は
ラベル(なければ id)、載っているハブ、バッジ、到達するゲートウェイの
エッジラベルから成ります。ズームは 100 % でないときだけ通知されます。
