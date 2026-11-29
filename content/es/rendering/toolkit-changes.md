---
title: "Cambios del toolkit: v0.418.0"
linkTitle: "Cambios del toolkit"
weight: 90
description: "toolkit v0.418.0: las cajas ya no dibujan los hijos que descartan, TimeSeriesChart.Location, y GraphNode ya no es comparable."
tags: [rendering, toolkit, breaking]
---

## Los hijos descartados no se dibujan

`HBox` y `VBox` dan límites vacíos a un hijo para el que no tienen sitio (un
hijo `AddOptional` o un hijo fijo desplazado) y, desde la v0.418.0, ya no
llaman a su `Draw`. Antes, un `Label` con límites vacíos centraba igualmente su
texto en ellos y dejaba glifos en desplazamientos negativos, visibles en la
esquina superior izquierda de la ventana.

## TimeSeriesChart.Location

`TimeSeriesChart.Location` (`*time.Location`) es la zona horaria de las
etiquetas del eje de tiempo y de las marcas verticales de la cuadrícula. Por
defecto es nil, que significa `time.Local`, como antes.

```go
c := toolkit.NewTimeSeriesChart()
c.Location = time.UTC // las mismas etiquetas en todas las máquinas
```

## Incompatible: GraphNode ya no es comparable

`toolkit.GraphNode` contiene slices (`Badges`, `Toggles`), así que ya no es
comparable: `a == b`, una clave de mapa o una restricción genérica `comparable`
sobre este tipo ya no compilan. Compare las listas de nodos con
`reflect.DeepEqual`, con una función de igualdad explícita o por id:

```go
same := reflect.DeepEqual(oldNodes, newNodes)
```
