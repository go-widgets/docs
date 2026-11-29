---
title: "Änderungen am Toolkit: v0.418.0"
linkTitle: "Toolkit-Änderungen"
weight: 90
description: "toolkit v0.418.0: Boxen zeichnen abgewiesene Kinder nicht mehr, TimeSeriesChart.Location, und GraphNode ist nicht mehr vergleichbar."
tags: [rendering, toolkit, breaking]
---

## Abgewiesene Kinder werden nicht gezeichnet

`HBox` und `VBox` geben einem Kind, für das sie keinen Platz haben (ein
`AddOptional`-Kind oder ein verdrängtes festes Kind), leere Grenzen und rufen
seit v0.418.0 sein `Draw` nicht mehr auf. Früher zentrierte ein `Label` mit
leeren Grenzen seinen Text trotzdem darauf und hinterließ Glyphen bei
negativen Versätzen, sichtbar in der oberen linken Fensterecke.

## TimeSeriesChart.Location

`TimeSeriesChart.Location` (`*time.Location`) ist die Zeitzone der
Zeitachsenbeschriftungen und der vertikalen Gitterstriche. Der Standard ist nil,
das bedeutet `time.Local`, wie bisher.

```go
c := toolkit.NewTimeSeriesChart()
c.Location = time.UTC // dieselben Beschriftungen auf jedem Rechner
```

## Inkompatibel: GraphNode ist nicht mehr vergleichbar

`toolkit.GraphNode` enthält Slices (`Badges`, `Toggles`) und ist daher nicht mehr
vergleichbar: `a == b`, ein Map-Schlüssel oder eine generische
`comparable`-Einschränkung auf diesen Typ lassen sich nicht mehr kompilieren.
Vergleichen Sie Knotenlisten mit `reflect.DeepEqual`, mit einer expliziten
Gleichheitsfunktion oder über die ID:

```go
same := reflect.DeepEqual(oldNodes, newNodes)
```
