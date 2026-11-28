---
title: "NodeGraph: ein Knoteneditor"
linkTitle: "NodeGraph"
weight: 45
description: "toolkit.NodeGraph bearbeitet einen Graphen aus Knoten mit typisierten Anschlüssen: ziehen zum Verschieben, von einem Ausgang zu einem Eingang ziehen zum Verbinden, Schwenken, Zoom, Tastatur und Barrierefreiheitsbaum, über ein begrenztes NodeGraphModel."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.NodeGraph` ist seit toolkit v0.416.0 ein Editor für einen Graphen aus
**Knoten** mit typisierten **Ein- und Ausgängen**, die durch **Kanten**
verbunden sind. Das Modell besitzt alle Regeln; das Widget zeichnet es und
wandelt Gesten in Modellaufrufe um.

## Das Modell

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

`Connect` lehnt eine Schleife auf denselben Knoten ab, eine Kante, die nicht
von einem Ausgang zu einem Eingang führt, ein Duplikat, eine vergebene ID,
einen unbekannten Knoten oder Anschluss und ein Paar, das der
`Compatible`-Callback verwirft (standardmäßig gleicher `Type`). Ein Eingang
nimmt mehrere Kanten an. `RemoveNode` entfernt die Kanten des Knotens.

`Selected` (`"node:<id>"`, `"edge:<id>"` oder `""`) und `View` (Zoom und
Schwenk) sind `mvvm`-Observables. `Subscribe` liefert pro Änderung ein
`NodeGraphChange` (`NodeAdded`, `NodeRemoved`, `NodeMoved`, `EdgeAdded`,
`EdgeRemoved`); so speichert ein Host den Graphen. `Nodes()` und `Edges()`
lesen ihn.

## Grenzen

Ein Graph aus nicht vertrauenswürdigen Daten ist begrenzt: 2000 Knoten, 8000
Kanten, 32 Anschlüsse pro Seite, Koordinaten innerhalb von ±1e6 (`NaN` wird
0), Texte bis 256 Byte. Darüber liefert das Modell `ErrNodeGraphLimit` oder
`ErrNodeGraphInvalid`.

## Gesten

| Geste | Wirkung |
|---|---|
| Knoten ziehen | verschiebt ihn; ein `NodeMoved` beim Loslassen |
| Von einem Ausgang zu einem Eingang ziehen | verbindet; kompatible Eingänge sind umrandet |
| Hintergrund ziehen oder Mausrad | schwenkt |
| Strg oder Cmd plus Mausrad, `+`, `-`, `0` | zoomt 25 bis 400 % um den Zeiger oder setzt zurück |
| Entf oder Rücktaste | löscht den gewählten Knoten oder die Kante |
| Pfeiltasten, Esc | bewegen die Auswahl, brechen eine Verbindung ab |

Touch-Gesten und Verbinden per Tastatur sind nicht implementiert.

## Barrierefreiheit

`NodeGraph.A11y()` ist eine Gruppe namens „node graph editor“, deren Wert
„N nodes, M edges“ lautet. Ihre Kinder sind je ein Baumelement pro sichtbarem
Knoten und ein Listenelement pro sichtbarer Kante.
