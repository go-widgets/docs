---
title: "Daño autodeclarado"
linkTitle: "Daño autodeclarado"
weight: 46
description: "Un widget del toolkit le dice a la escena qué cambió con Damager.MarkDirty, y Scene.Render lo repinta sin Invalidate del llamador; SelfReportOracle lo prueba, y esta página lista qué widgets lo hacen y qué falta."
tags: [rendering, toolkit, scene, testing]
---

Un widget puede decirle a la escena qué cambió, en lugar de que la aplicación
llame a `Scene.Invalidate` tras cada cambio. Llegó en toolkit v0.424.0 a
v0.432.1 (diseño: go-widgets/toolkit#662). El siguiente `Scene.Render` repinta
exactamente la región notificada, y varias notificaciones dentro de un mismo
fotograma se fusionan.

## Lo que debe hacer un widget {#what-a-widget-must-do}

Incrustar `toolkit.Damager` una sola vez y llamar a `MarkDirty()` (todo el
widget) o `MarkDirtyRect(r)`
tras cada cambio de lo que dibuja. `r` está en las coordenadas LOCALES del
widget: `(0, 0)` es la esquina superior izquierda de su `Bounds()`, no la de su
padre. Un widget cuyo `Bounds()` es `{0, 54, 210, 256}` notifica su primera fila
como `MarkDirtyRect(Rect{0, 0, 210, 20})`, nunca como `Rect{0, 54, 210, 20}`; la
escena suma la posición del widget por su cuenta, y un rectángulo en
coordenadas del padre deja una región obsoleta en pantalla.

```go
type Meter struct {
	toolkit.Damager
	// ... el estado propio del widget y los métodos de Widget: Bounds, Draw, HitTest, OnEvent, ...
	value int
}

func (m *Meter) Set(v int) {
	if v == m.value {
		return
	}
	m.value = v
	m.MarkDirty() // sin Scene.Invalidate en el llamador
}
```

- La escena engancha su nodo como `DamageSink` del widget cuando este entra en
  el árbol, y desengancha solo ese sumidero cuando sale, de modo que un widget
  movido a otra escena conserva el sumidero de la nueva. Un anfitrión implementa
  `toolkit.DamageSink`; un widget lo expone mediante `toolkit.DamageReporter`
  (`SetDamageSink`, `DamageSink`).
- Sin anfitrión, `MarkDirty` y `MarkDirtyRect` son una comprobación de nil y no
  asignan memoria, así que un widget puede llamarlos sin reparo.
- Cada llamada viene del hilo de la interfaz, el que dibuja.
- Incruste UN solo `Damager` por widget, a la menor profundidad. Un envoltorio
  de otro widget que notifica reenvía `SetDamageSink` y `DamageSink`.
- Un compuesto que dibuja subwidgets que notifican por sí mismos y que no
  expone mediante `Children()` debe dar a cada uno su propio sumidero (un widget
  expuesto mediante `Children()` recibe en cambio el sumidero de la escena),
  `sub.SetDamageSink(toolkit.OffsetSink{Parent: c, Child: sub})`. El sumidero
  lleva la notificación a las coordenadas del compuesto y convierte el `Rect`
  cero («todo el subwidget») en el rectángulo completo del subwidget. Dar el
  sumidero de la escena a cada subwidget notificaría sus rectángulos en el
  espacio de coordenadas equivocado.
- `SetDamageSink` solo normaliza un puntero nil tipado, `(*T)(nil)` envuelto en
  la interfaz, a «sin sumidero». Un map, slice, func o canal nil envuelto en un
  tipo de sumidero no se detecta.

`Scene.Invalidate(w)` sigue funcionando y sigue siendo la vía con la que una
aplicación notifica un cambio que un widget no notifica por sí mismo. Marca
sucio el nodo que refleja a `w` y registra un daño que cubre tanto donde `w` se
dibujó por última vez como donde está ahora, de modo que un movimiento o un
cambio de tamaño repinta también el área liberada. Invalidar un widget que no
está en el árbol no hace nada.

## Lo que la escena hace por usted {#what-the-scene-does-for-you}

Sin ninguna notificación del widget, `Scene` repinta:

- un widget añadido al árbol;
- el rectángulo liberado por un widget retirado (su entrada de índice se
  libera);
- un widget movido por una pasada de disposición o entre contenedores, en su
  lugar antiguo y en el nuevo;
- un `ScrollView` desplazado.

La notificación de un widget dentro de un `ScrollView` desplazado cae donde se
pinta, y `Scene.Invalidate` para ese widget cubre también la posición pintada.
Un cambio del orden en profundidad entre hermanos todavía no se notifica
automáticamente.

## Probarlo: el oráculo incremental contra completo {#testing-it-the-incremental-versus-full-oracle}

`scenetest.SelfReportOracle`, en `github.com/go-widgets/toolkit/scene/scenetest`,
reproduce un guion de cambios del modelo sin llamar nunca a `Invalidate`.
Mantiene un búfer repintado de forma incremental a partir del daño que
notifican los widgets, y tras el fotograma inicial y tras cada paso falla si ese
búfer difiere de un `Draw` completo del mismo árbol en un búfer vaciado. El fallo
nombra el paso, y el oráculo se detiene en el primer paso que falla.

```go
func TestMeterReportsItsOwnDamage(t *testing.T) {
	m := NewMeter()
	root := hostThatHolds(m) // cualquier contenedor con sitio para el widget
	scenetest.SelfReportOracle(t, root, 210, 310, nil, []func(){
		func() { m.Set(3) },
		func() { m.Set(7) },
		func() { m.Set(0) },
	})
}
```

La firma es `SelfReportOracle(t, root, w, h, th, script) (quiet int)`; `th`
puede ser nil (el tema claro por defecto), y `root` se dispone para llenar
`w` x `h`. Un árbol lo consume una llamada, así que construya uno nuevo por
escenario. Devuelve el número de pasos que no produjeron ningún daño, para que
quien llama compruebe que un cambio que debía verse no se perdió en silencio.
Cubra todos los caminos que cambian la imagen, no solo el teclado: una
inserción por método de entrada, un setter programático y un deshacer tienen
cada uno su propio punto de entrada. Un paso que olvida su `MarkDirty` aparece
como un número de píxeles distintos en ese paso.

## Qué widgets notifican {#which-widgets-report}

| Widget | Notifica |
|---|---|
| `Entry` | escritura, teclas de cursor, foco, `SetText`, un `Text()` enlazado, una preedición IME. Mover o hacer parpadear el cursor notifica solo los trazos del cursor (toolkit v0.432.0), véase más abajo |
| `ListBox` | selección, desplazamiento, foco, el indicador de arrastrar y soltar. Un movimiento de la selección sin desplazamiento daña solo la fila antigua y la nueva (toolkit v0.433.1; 7200 px en lugar de 80000 px en una lista de 200x400), véase más abajo |
| `TextView` | ediciones, selección, desplazamiento, foco, vista previa IME, anotaciones, marcas del minimapa, fuente. Un movimiento o parpadeo del cursor daña solo sus dos celdas (toda la vista si hay un `RowBackground`) |
| `CodeEditor` | el conjunto de `TextView`, más los resaltados de coincidencias, la banda de la coincidencia actual y la ventana de autocompletado (abrir, cerrar, selección, desplazamiento, refresco). Un movimiento del cursor sin desplazamiento daña solo las bandas anterior y nueva de la línea actual y las celdas anterior y nueva del cursor (toolkit v0.433.0; 11330 px en lugar de 236269 px en una vista de 517x457 px), véase más abajo |
| `virtual.VirtualList` | desplazamiento con rueda y por programa, y cada cambio de su modelo |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows` y la rueda, y cada cambio de su modelo. Reemplazar un elemento daña solo su celda; una inserción, una eliminación, un movimiento o un reinicio repinta toda la cuadrícula. `MarkCellDirty(i)` notifica una celda por estado que guarda la aplicación (selección, hover) |
| `TerminalView` | una celda por escritura; cada glifo se recorta a su celda |

## ListBox: movimientos de la selección {#listbox-selection-moves}

Desde toolkit v0.433.1, un movimiento de la selección sin desplazamiento daña
solo las filas cuyo resaltado cambió, la antigua y la nueva. Medido en una lista
de 200x400 px y 20 filas, un ArrowDown sin desplazamiento repinta 7200 px (dos
filas de 200x18, 9 %) en lugar de 80000 px, el widget entero.

- Una edición de selección múltiple informa solo de las filas cuya pertenencia
  cambió. Si cambian más de 8 filas (`SelectAll`, un rango largo), se repinta
  toda la lista.
- Un movimiento que desplaza, un cambio de foco y el indicador de arrastrar y
  soltar siguen dañando el widget entero.
- Los rectángulos de fila se calculan a partir de los `Items` actuales. Un host
  que edita `Items` en el sitio debe llamar él mismo a `MarkDirty()` (o a
  `Scene.Invalidate`): un cambio de selección posterior ya no repinta las filas
  que no tocó.

## CodeEditor: movimientos del cursor {#codeeditor-caret-moves}

Desde toolkit v0.433.0, un movimiento del cursor sin desplazamiento daña solo
las bandas anterior y nueva de la línea actual y las celdas anterior y nueva del
cursor: en una vista de 517x457 px, 11330 px en lugar de 236269 px (alrededor
del 5 %), en lugar de toda la vista. Esta cifra vale para un movimiento a la
línea contigua; un salto de muchas líneas informa de dos bandas lejanas, que la
escena une en un solo rectángulo (véase [Límites conocidos](#known-limits)).

Toda la vista sigue dañada cuando:

- hay una vista previa de IME pendiente;
- el anfitrión ha definido un `RowBackground`: pinta sobre la banda, así que un
  movimiento lo repinta todo;
- la ventana de autocompletado está abierta (`CompletionActive`).

Cambio de comportamiento en v0.433.0: `CodeEditor.RowBackground` es nil por
defecto (la banda usa un gancho privado). Un anfitrión que lo envuelve
(`prev := c.RowBackground; ... prev(i)`) debe comprobar que `prev` no sea nil.
Ponerlo a nil ya no oculta la banda de la línea actual: para eso, use
`HighlightCurrentLine = false`.

## Entry: movimientos y parpadeo del cursor {#entry-caret-moves-and-blinks}

Desde toolkit v0.432.0, cuando solo cambia el cursor, `Entry` notifica los trazos
del cursor en lugar del campo entero. El trazo mide 1 px de ancho y la altura de
un glifo más un píxel por encima y por debajo, en coordenadas LOCALES del campo.
Se recorta lateralmente al área de texto, nunca sobre el relleno ni el borde
izquierdo o derecho. En un campo de solo la altura del glifo + 2 o + 3 px, el
trazo cubre su fila de borde superior (y la inferior con + 2); el rectángulo
notificado sigue siendo exactamente el pintado. Un campo más bajo vuelve a
notificar el campo entero:

- un movimiento (flechas, Inicio, Fin) notifica dos rectángulos, el trazo que
  deja y el trazo al que llega;
- un parpadeo, o cualquier llamada a `SetCaretVisible` que cambie el estado,
  notifica uno.

`Entry` vuelve a notificar el campo entero cuando no puede probar que solo cambió
el trazo:

- hay una previsualización (preedición IME) pendiente: se dibuja en el cursor y se
  mueve con él;
- seguir el cursor desplaza el texto;
- el campo aún no se ha dibujado, así que no se conoce ningún trazo;
- el trazo queda recortado por el área de texto. Un campo sin área de texto
  (`W <= 2*pad`) pinta su cursor sobre el relleno cuando el pintor no sabe
  recortar (`painter.Clipper`), donde un rectángulo recortado no lo cubriría;
- el texto cambia, o el campo gana o pierde el foco (el borde y el anillo de foco
  también cambian).

Un anfitrión hace parpadear el cursor con dos métodos:

- `SetCaretVisible(v bool)` muestra u oculta el cursor sin tocar el foco, el texto
  ni una previsualización; no notifica nada cuando el estado no cambia, ni
  mientras el campo no tiene el foco, pues un campo sin foco no dibuja cursor.
- `CaretVisible() bool` da el estado, `true` por defecto.

Un cursor oculto sigue oculto a través de los cambios de foco: el anfitrión llama
a `SetCaretVisible(true)` cuando el foco vuelve.

```go
// en cada tic de un temporizador, mientras el entry tiene el foco
e.SetCaretVisible(!e.CaretVisible())
```

## Selección y hover en una VirtualGrid {#selection-and-hover-in-a-virtualgrid}

`virtual.VirtualGrid` (toolkit v0.429.0) notifica por sí misma el desplazamiento
y los cambios de modelo, pero no tiene selección ni hover propios: ese estado
vive en la aplicación y en su callback `Render`. Dos métodos lo notifican:

- `CellRect(i int) (r toolkit.Rect, ok bool)` es el rectángulo de la celda `i` en
  las coordenadas LOCALES de la cuadrícula, siendo `(0, 0)` la esquina superior
  izquierda de `Bounds()`, recortado a la zona visible. `ok` es falso para una
  celda que no está en el modelo, que se ha desplazado fuera de la vista, o
  cuando la cuadrícula aún no tiene un tamaño utilizable (ancho o alto cero, o tamaño de
  celda cero o negativo).
- `MarkCellDirty(i int)` daña solo el rectángulo de esa celda, y no notifica nada
  para una celda fuera de la zona visible.

Cuando la selección se mueve, notifique la celda que dejó y la que alcanzó:

```go
func selectCell(g *virtual.VirtualGrid[Photo], old, i int) {
	selected = i // estado de la aplicación, leído por el callback Render
	g.MarkCellDirty(old)
	g.MarkCellDirty(i)
}
```

`Render` debe pintar solo dentro del rectángulo `r` que recibe: únicamente se
repinta la celda dañada, así que un anillo de selección dibujado fuera de `r`
deja píxeles obsoletos cuando la selección se mueve.

La cuadrícula no ofrece una correspondencia punto a celda: para el hover, la
aplicación calcula el índice por sí misma. La cuadrícula dispone
`cols = Bounds().W / CellSize.W` columnas (al menos 1), y la fila se deduce del
desplazamiento. Un punto con `x >= cols*CellSize.W` cae en la franja sobrante a
la derecha de la última columna y no toca ninguna celda, igual que un índice
mayor o igual que la longitud del modelo. El `ScrollOffset` exportado no se
acota al redimensionar la cuadrícula, mientras que `Draw` usa el valor acotado:
una fila calculada a partir de él puede ser incorrecta tras agrandar la
cuadrícula. Tras un redimensionamiento (`SetBounds`), llame a
`g.ScrollTo(g.ScrollOffset)` antes de la detección de impactos: acota el
desplazamiento según los límites actuales.

Una cuadrícula más estrecha que una celda dispone una sola columna, y `Draw`
recorta entonces a `Bounds()` cuando el pintor sabe recortar
(`painter.Clipper`), de modo que el dibujo y `CellRect` cubren los mismos
píxeles.

## Límites conocidos {#known-limits}

Todos se siguen en go-widgets/toolkit#672.

- **Las superposiciones se recortan al widget.** El daño local de un widget se
  recorta a `Bounds()`, así que la ventana de autocompletado de `CodeEditor` solo
  se repinta mientras queda dentro del editor. Una ventana volteada sobre el
  cursor, o más alta que el editor, no se notifica fuera de los límites.
- **Los campos de `VirtualGrid` no se vigilan.** Escribir directamente
  `ScrollOffset`, `CellSize`, `Model` o `Render` no notifica nada. Para
  desplazar, llame a `ScrollTo` en lugar de escribir `ScrollOffset`:
  `MarkDirty()` repinta correctamente pero deja obsoleta el ancla de
  desplazamiento privada de la cuadrícula, y la vista puede saltar en el
  siguiente cambio del modelo. Para `Model` o `Render` basta `MarkDirty()`. Tras
  escribir `CellSize`, llame a `g.ScrollTo(g.ScrollOffset)` y luego a
  `g.MarkDirty()`: `ScrollTo` resincroniza el ancla pero no notifica nada si el
  valor no cambia, así que `MarkDirty()` sigue siendo necesario. Sin la llamada a `ScrollTo`, la
  posición de desplazamiento puede saltar en el siguiente cambio del modelo
  (seguido en
  [toolkit#672](https://github.com/go-widgets/toolkit/issues/672#issuecomment-7669083726)).
- **Las escrituras en campos públicos no se notifican.** Asignar un campo
  directamente, como `Entry.Placeholder`, `ListBox.Items`,
  `TextView.ShowLineNumbers`, `CodeEditor.Language` o `VirtualList.Model`, no
  repinta nada; llame a `Scene.Invalidate` o use el setter cuando exista. La
  lista de #672 nombra cada campo por widget.
- **Las notificaciones de un mismo widget en un fotograma se unen en un único
  rectángulo.** La escena guarda el daño de widgets distintos como rectángulos
  separados y repinta cada uno por su cuenta, pero dos notificaciones lejanas
  del mismo widget (dos celdas de `TerminalView`, dos líneas de `TextView`)
  repintan todo lo que hay entre ellas.
- **Un pintor que no sabe recortar** deja que un glifo se salga de su celda.
- **Un `toolkit.OffsetSink{}` de valor cero está «no alojado»** (desde
  v0.432.1): `Damage` no hace nada, igual que con un `Parent` nil o un puntero
  nil. Un `Child` nil bajo un `Parent` alojado repinta todo el compuesto. Un
  valor nil de tipo mapa o función no se trata.
