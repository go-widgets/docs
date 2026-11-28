---
title: "GraphView : clusters, nœuds et arêtes"
linkTitle: "GraphView"
weight: 40
description: "toolkit.GraphView dessine un graphe de clusters, nœuds et arêtes avec une disposition interchangeable, des pastilles et des bascules sur les nœuds, un zoom qui met les libellés à l'échelle et un arbre d'accessibilité."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.GraphView` dessine un modèle de **clusters** (groupes), de **nœuds**
(boîtes dans un cluster) et d'**arêtes** (liens entre nœuds). Il défile, se
zoome, sélectionne au pointeur et aux flèches, et expose son contenu aux
technologies d'assistance.

## Dispositions

Une disposition place les clusters et les nœuds. C'est une interface à une
méthode, qui doit être déterministe : même modèle et même fenêtre, même
placement, donc l'image ne bouge pas quand seules les arêtes changent.

```go
type GraphLayout interface {
	Place(m *GraphViewModel, viewport Size, mt GraphMetrics) GraphPlacement
}

g.SetLayout(toolkit.GraphLayoutBands)
```

- `GraphLayoutFlowGrid` (par défaut) : les clusters s'alignent de gauche à
  droite et passent à la ligne, chacun dimensionné par ses membres, dans
  l'ordre du modèle.
- `GraphLayoutBands` : pour les graphes où un nœud relie plusieurs clusters,
  comme un conteneur sur plusieurs réseaux. Les nœuds `GraphShapeGateway`
  forment une bande haute, les `GraphShapeHub` une bande médiane, et les
  boîtes sont dessous, par cluster, ordonnées pour réduire les croisements.
  Tout est trié par identifiant : le placement ne dépend pas de l'ordre du
  modèle.

`GraphMetrics` donne à une disposition personnalisée les tailles mesurées par
la vue (`NodeW`, `NodeH`, `Gap`, `TitleH`, `TitleW`), déjà mises à l'échelle.

## Pastilles, bascules et couleur

```go
node := toolkit.GraphNode{
	ID: "web", Label: "web", Cluster: "front",
	Badges:  []toolkit.GraphBadge{{Glyph: "🔇", Text: "muted"}},
	Toggles: []toolkit.GraphToggle{{ID: "mute", Glyph: "🔊", Label: "Mute", On: false}},
}
g.OnToggle = func(nodeID, toggleID string) { /* inverser On dans le modèle */ }
g.NodeColor = func(n toolkit.GraphNode) (toolkit.RGBA, bool) { return c, true }
```

- Une **pastille** est une petite puce sous le libellé. Si un nœud en a une,
  tous les nœuds gagnent une rangée de puces : la grille reste régulière.
- Une **bascule** est un bouton à glyphe à droite du nœud. La vue n'en possède
  pas l'état : l'hôte inverse `On` dans le modèle depuis `OnToggle`.
- `NodeColor` remplace l'accent d'un nœud ; `false` garde la couleur par défaut.

`GraphNode` contient désormais des tranches (`Badges`, `Toggles`) : il n'est
plus comparable avec `==`. Le code qui comparait des nœuds doit utiliser
`reflect.DeepEqual` ou comparer les identifiants.

## Zoom

Les libellés suivent le zoom par `FontScaler`. Deux limites sont voulues : les
libellés d'arêtes sont masqués sous 50 % de zoom, et la légende garde la
police non mise à l'échelle.

## Accessibilité

`GraphView.A11y()` décrit le graphe à l'arbre d'accessibilité : un groupe dont
les enfants sont les nœuds (rôle `RoleTreeItem`), chacun ayant ses bascules
pour enfants. Un nœud est nommé par son libellé (son identifiant à défaut), les
hubs sur lesquels il se trouve, ses pastilles et les libellés d'arêtes des
passerelles qui l'atteignent. Le zoom n'est annoncé que s'il n'est pas à 100 %.
