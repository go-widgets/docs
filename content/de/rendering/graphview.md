---
title: "GraphView: Cluster, Knoten und Kanten"
linkTitle: "GraphView"
weight: 40
description: "toolkit.GraphView zeichnet einen Graphen aus Clustern, Knoten und Kanten mit austauschbarem Layout, Knoten-Badges und -Schaltern, einem Zoom, der die Beschriftungen skaliert, und einem Barrierefreiheitsbaum."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.GraphView` zeichnet ein Modell aus **Clustern** (Gruppen), **Knoten**
(Kästen in einem Cluster) und **Kanten** (Verbindungen zwischen Knoten). Es
scrollt, zoomt, wählt per Zeiger und Pfeiltasten aus und stellt seinen Inhalt
assistiven Technologien bereit.

## Layouts

Ein Layout platziert Cluster und Knoten. Es ist eine Schnittstelle mit einer
Methode und muss deterministisch sein: gleiches Modell und gleicher
Ausschnitt ergeben dieselbe Platzierung, das Bild springt also nicht, wenn sich
nur Kanten ändern.

```go
type GraphLayout interface {
	Place(m *GraphViewModel, viewport Size, mt GraphMetrics) GraphPlacement
}

g.SetLayout(toolkit.GraphLayoutBands)
```

- `GraphLayoutFlowGrid` (Standard): Cluster fließen von links nach rechts und
  umbrechen, jeder nach seinen Mitgliedern bemessen, in Modellreihenfolge.
- `GraphLayoutBands`: für Graphen, in denen ein Knoten mehrere Cluster
  verbindet, etwa ein Container in mehreren Netzen. `GraphShapeGateway`-Knoten
  liegen in einem oberen Band, `GraphShapeHub`-Knoten in einem mittleren, die
  Kästen darunter nach Cluster, zur Verringerung von Kreuzungen geordnet.
  Alles wird nach ID sortiert, die Platzierung hängt also nicht von der
  Reihenfolge im Modell ab.

`GraphMetrics` gibt einem eigenen Layout die von der Ansicht gemessenen Größen
(`NodeW`, `NodeH`, `Gap`, `TitleH`, `TitleW`), bereits skaliert.

## Badges, Schalter und Farbe

```go
node := toolkit.GraphNode{
	ID: "web", Label: "web", Cluster: "front",
	Badges:  []toolkit.GraphBadge{{Glyph: "🔇", Text: "muted"}},
	Toggles: []toolkit.GraphToggle{{ID: "mute", Glyph: "🔊", Label: "Mute", On: false}},
}
g.OnToggle = func(nodeID, toggleID string) { /* On im Modell umschalten */ }
g.NodeColor = func(n toolkit.GraphNode) (toolkit.RGBA, bool) { return c, true }
```

- Ein **Badge** ist ein kleiner Chip unter der Beschriftung. Hat ein Knoten
  einen, wird jeder Knoten um eine Chipzeile höher, das Raster bleibt regelmäßig.
- Ein **Schalter** ist ein Glyphenknopf am rechten Ende des Knotens. Die Ansicht
  besitzt seinen Zustand nicht: der Host kippt `On` im Modell aus `OnToggle`.
- `NodeColor` ersetzt den Akzent eines Knotens; `false` behält den Standard.

`GraphNode` enthält jetzt Slices (`Badges`, `Toggles`) und ist daher nicht mehr
mit `==` vergleichbar. Code, der Knoten verglich, nutzt `reflect.DeepEqual`
oder vergleicht die IDs.

## Zoom

Die Beschriftungen folgen dem Zoom über `FontScaler`. Zwei Grenzen sind
gewollt: Kantenbeschriftungen verschwinden unter 50 % Zoom, und die Legende
behält die unskalierte Schrift.

## Barrierefreiheit

`GraphView.A11y()` beschreibt den Graphen für den Barrierefreiheitsbaum: eine
Gruppe, deren Kinder die Knoten sind (Rolle `RoleTreeItem`), jeweils mit ihren
Schaltern als Kindern. Ein Knoten heißt nach seiner Beschriftung (sonst ID),
den Hubs, auf denen er sitzt, seinen Badges und den Kantenbeschriftungen der
Gateways, die ihn erreichen. Der Zoom wird nur angesagt, wenn er nicht 100 %
beträgt.
