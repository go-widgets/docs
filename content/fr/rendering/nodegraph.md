---
title: "NodeGraph : un éditeur de nœuds"
linkTitle: "NodeGraph"
weight: 45
description: "toolkit.NodeGraph édite un graphe de nœuds à ports typés : glisser pour déplacer, glisser d'une sortie vers une entrée pour relier, panoramique, zoom, clavier et arbre d'accessibilité, sur un NodeGraphModel borné."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.NodeGraph` est un éditeur de graphe de **nœuds** à **ports d'entrée
et de sortie** typés, reliés par des **arêtes**, depuis toolkit v0.416.0. Le
modèle porte toutes les règles ; le widget le dessine et traduit les gestes en
appels au modèle.

## Le modèle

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

`Connect` refuse une boucle sur soi-même, une arête qui ne va pas d'une sortie
vers une entrée, un doublon, un identifiant déjà pris, un nœud ou un port
inconnu, et deux ports que le rappel `Compatible` refuse (par défaut, des
ports de même `Type`). Une entrée accepte plusieurs arêtes. `RemoveNode`
supprime les arêtes du nœud.

`Selected` (`"node:<id>"`, `"edge:<id>"` ou `""`) et `View` (zoom et
panoramique) sont des observables `mvvm`. `Subscribe` émet un
`NodeGraphChange` par modification (`NodeAdded`, `NodeRemoved`, `NodeMoved`,
`EdgeAdded`, `EdgeRemoved`) : c'est ainsi qu'un hôte enregistre le graphe ;
`Nodes()` et `Edges()` le lisent.

## Bornes

Un graphe issu de données non fiables est borné : 2000 nœuds, 8000 arêtes, 32
ports par côté, coordonnées dans ±1e6 (`NaN` devient 0), textes de 256 octets.
Au-delà, le modèle renvoie `ErrNodeGraphLimit` ou `ErrNodeGraphInvalid`.

## Gestes

| Geste | Effet |
|---|---|
| Glisser un nœud | le déplace ; un `NodeMoved` au relâchement |
| Glisser d'un port de sortie vers un port d'entrée | relie ; les entrées compatibles sont cerclées |
| Glisser le fond, ou la molette | panoramique |
| Ctrl ou Cmd + molette, `+`, `-`, `0` | zoom de 25 à 400 % autour du pointeur, ou retour |
| Suppr ou Retour arrière | supprime le nœud ou l'arête sélectionné |
| Flèches, Échap | déplacent la sélection, annulent une liaison |

Les gestes tactiles et la liaison au clavier ne sont pas implémentés.

## Accessibilité

`NodeGraph.A11y()` est un groupe nommé « node graph editor » dont la valeur
indique « N nodes, M edges ». Ses enfants sont un élément d'arbre par nœud
visible et un élément de liste par arête visible.
