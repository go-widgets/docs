---
title: "Changements du toolkit : v0.418.0"
linkTitle: "Changements du toolkit"
weight: 90
description: "toolkit v0.418.0 : les boîtes ne dessinent plus les enfants qu'elles écartent, TimeSeriesChart.Location, et GraphNode n'est plus comparable."
tags: [rendering, toolkit, breaking]
---

## Les enfants écartés ne sont pas dessinés

`HBox` et `VBox` donnent des bornes vides à un enfant pour lequel elles n'ont
pas de place (un enfant `AddOptional`, ou un enfant fixe évincé) et, depuis la
v0.418.0, n'appellent plus son `Draw`. Avant, un `Label` aux bornes vides
centrait quand même son texte dessus et laissait des glyphes à des décalages
négatifs, visibles dans le coin supérieur gauche de la fenêtre.

## TimeSeriesChart.Location

`TimeSeriesChart.Location` (`*time.Location`) est le fuseau des libellés de
l'axe du temps et des graduations verticales de la grille. Il vaut nil par
défaut, ce qui signifie `time.Local`, comme avant.

```go
c := toolkit.NewTimeSeriesChart()
c.Location = time.UTC // les mêmes libellés sur toutes les machines
```

## Rupture : GraphNode n'est plus comparable

`toolkit.GraphNode` contient des slices (`Badges`, `Toggles`) et n'est donc plus
comparable : `a == b`, une clé de map ou une contrainte générique `comparable`
sur ce type ne compilent plus. Comparez les listes de nœuds avec
`reflect.DeepEqual`, avec une fonction d'égalité explicite, ou par identifiant :

```go
same := reflect.DeepEqual(oldNodes, newNodes)
```
