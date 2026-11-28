---
title: "NodeGraph: un editor de nodos"
linkTitle: "NodeGraph"
weight: 45
description: "toolkit.NodeGraph edita un grafo de nodos con puertos tipados: arrastrar para mover, arrastrar de una salida a una entrada para conectar, desplazamiento, zoom, teclado y árbol de accesibilidad, sobre un NodeGraphModel acotado."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.NodeGraph` es, desde toolkit v0.416.0, un editor de un grafo de
**nodos** con **puertos de entrada y de salida** tipados, unidos por
**aristas**. El modelo posee todas las reglas; el widget lo dibuja y traduce
los gestos en llamadas al modelo.

## El modelo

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

`Connect` rechaza un bucle sobre el mismo nodo, una arista que no va de una
salida a una entrada, un duplicado, un identificador ya usado, un nodo o
puerto desconocido y un par que la devolución `Compatible` rechaza (por
defecto, puertos del mismo `Type`). Una entrada acepta varias aristas.
`RemoveNode` elimina las aristas del nodo.

`Selected` (`"node:<id>"`, `"edge:<id>"` o `""`) y `View` (zoom y
desplazamiento) son observables `mvvm`. `Subscribe` emite un
`NodeGraphChange` por edición (`NodeAdded`, `NodeRemoved`, `NodeMoved`,
`EdgeAdded`, `EdgeRemoved`), que es como un anfitrión guarda el grafo;
`Nodes()` y `Edges()` lo leen.

## Límites

Un grafo construido con datos no fiables está acotado: 2000 nodos, 8000
aristas, 32 puertos por lado, coordenadas dentro de ±1e6 (`NaN` pasa a 0),
textos de 256 bytes. Más allá, el modelo devuelve `ErrNodeGraphLimit` o
`ErrNodeGraphInvalid`.

## Gestos

| Gesto | Efecto |
|---|---|
| Arrastrar un nodo | lo mueve; un `NodeMoved` al soltar |
| Arrastrar de un puerto de salida a uno de entrada | conecta; las entradas compatibles se rodean con un anillo |
| Arrastrar el fondo, o la rueda | desplaza |
| Ctrl o Cmd más rueda, `+`, `-`, `0` | zoom de 25 a 400 % alrededor del puntero, o restablece |
| Supr o Retroceso | elimina el nodo o la arista seleccionados |
| Flechas, Esc | mueven la selección, cancelan una conexión |

Los gestos táctiles y la conexión por teclado no están implementados.

## Accesibilidad

`NodeGraph.A11y()` es un grupo llamado «node graph editor» cuyo valor dice
«N nodes, M edges». Sus hijos son un elemento de árbol por nodo visible y un
elemento de lista por arista visible.
