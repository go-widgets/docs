---
title: "GraphView: clústeres, nodos y aristas"
linkTitle: "GraphView"
weight: 40
description: "toolkit.GraphView dibuja un grafo de clústeres, nodos y aristas con una disposición intercambiable, insignias e interruptores en los nodos, un zoom que escala las etiquetas y un árbol de accesibilidad."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.GraphView` dibuja un modelo de **clústeres** (grupos), **nodos**
(cajas dentro de un clúster) y **aristas** (enlaces entre nodos). Se desplaza,
se amplía, selecciona con el puntero y las flechas, y expone su contenido a las
tecnologías de apoyo.

## Disposiciones

Una disposición coloca clústeres y nodos. Es una interfaz de un método y debe
ser determinista: el mismo modelo y la misma ventana dan la misma colocación,
así que la imagen no se mueve cuando solo cambian las aristas.

```go
type GraphLayout interface {
	Place(m *GraphViewModel, viewport Size, mt GraphMetrics) GraphPlacement
}

g.SetLayout(toolkit.GraphLayoutBands)
```

- `GraphLayoutFlowGrid` (por defecto): los clústeres fluyen de izquierda a
  derecha y saltan de línea, cada uno dimensionado por sus miembros, en el
  orden del modelo.
- `GraphLayoutBands`: para grafos donde un nodo une varios clústeres, como un
  contenedor en varias redes. Los nodos `GraphShapeGateway` van en una banda
  superior, los `GraphShapeHub` en una central y las cajas debajo, por
  clúster, ordenadas para reducir cruces. Todo se ordena por id, así que la
  colocación no depende del orden del modelo.

`GraphMetrics` da a una disposición propia los tamaños que mide la vista
(`NodeW`, `NodeH`, `Gap`, `TitleH`, `TitleW`), ya escalados.

## Insignias, interruptores y color

```go
node := toolkit.GraphNode{
	ID: "web", Label: "web", Cluster: "front",
	Badges:  []toolkit.GraphBadge{{Glyph: "🔇", Text: "muted"}},
	Toggles: []toolkit.GraphToggle{{ID: "mute", Glyph: "🔊", Label: "Mute", On: false}},
}
g.OnToggle = func(nodeID, toggleID string) { /* invertir On en el modelo */ }
g.NodeColor = func(n toolkit.GraphNode) (toolkit.RGBA, bool) { return c, true }
```

- Una **insignia** es una pequeña ficha bajo la etiqueta. Si algún nodo la
  tiene, todos crecen una fila de fichas y la cuadrícula sigue regular.
- Un **interruptor** es un botón con glifo al final del nodo. La vista no es
  dueña de su estado: el anfitrión invierte `On` en el modelo desde `OnToggle`.
- `NodeColor` sustituye el acento de un nodo; `false` mantiene el de defecto.

`GraphNode` contiene ahora slices (`Badges`, `Toggles`), por lo que ya no es
comparable con `==`. El código que comparaba nodos debe usar
`reflect.DeepEqual` o comparar los id.

## Zoom

Las etiquetas siguen el zoom mediante `FontScaler`. Dos límites son
deliberados: las etiquetas de aristas se ocultan por debajo del 50 % y la
leyenda conserva la fuente sin escalar.

## Accesibilidad

`GraphView.A11y()` describe el grafo al árbol de accesibilidad: un grupo cuyos
hijos son los nodos (rol `RoleTreeItem`), cada uno con sus interruptores como
hijos. Un nodo se nombra por su etiqueta (su id si no tiene), los hubs en que
está, sus insignias y las etiquetas de arista de las pasarelas que lo
alcanzan. El zoom solo se anuncia cuando no es 100 %.
