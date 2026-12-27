---
title: "Daño autodeclarado"
linkTitle: "Daño autodeclarado"
weight: 46
description: "Un widget del toolkit le dice a la escena qué cambió con Damager.MarkDirty, y Scene.Render lo repinta sin Invalidate del llamador; SelfReportOracle lo prueba, y esta página lista qué widgets lo hacen y qué falta."
tags: [rendering, toolkit, scene, testing]
---

Un widget puede decirle a la escena qué cambió, en lugar de que la aplicación
llame a `Scene.Invalidate` tras cada cambio. Llegó en toolkit v0.424.0 a
v0.453.0 (diseño: go-widgets/toolkit#662). El siguiente `Scene.Render` repinta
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
| `TextView` | ediciones, selección, desplazamiento, foco, vista previa IME, anotaciones, marcas del minimapa, fuente. Un movimiento o parpadeo del cursor daña solo sus dos celdas (toda la vista si hay un `RowBackground`). Desde toolkit v0.442.0, una edición que conserva el número de líneas daña las filas modificadas, y una que añade o quita líneas daña desde la primera línea modificada hacia abajo; con una fuente distinta del mapa de bits integrado, el daño abarca la altura de un glifo por encima y por debajo. Una edición repinta aun así toda la vista con una `Font` propia (v0.446.0), una vista previa IME, un `RowBackground` o un `Highlighter` propios, `CodeEditor` con `Syntax`, la ventana de autocompletado o el panel de anotaciones abiertos, un cambio de desplazamiento, de barras de desplazamiento o de ancho del margen, un cambio del número de líneas con `Decorations`, una selección o un texto asignado desde fuera |
| `CodeEditor` | el conjunto de `TextView`, más los resaltados de coincidencias, la banda de la coincidencia actual y la ventana de autocompletado (abrir, cerrar, selección, desplazamiento, refresco). Un movimiento del cursor sin desplazamiento daña solo las bandas anterior y nueva de la línea actual y las celdas anterior y nueva del cursor (toolkit v0.433.0; 11330 px en lugar de 236269 px en una vista de 517x457 px), véase más abajo |
| `Table`, `TreeView`, `TreeTable` | selección, edición de celdas, desplazamiento, ordenación, cambio de tamaño de columnas, expandir y contraer, eliminación o reordenación de filas, foco, el indicador de soltar. Un movimiento de la selección daña solo la fila antigua y la nueva (toolkit v0.436.0), véase más abajo |
| `LogView` | filas añadidas, desplazamiento, expulsión, cambio de tamaño. Una adición sin desplazamiento daña solo las filas nuevas y la franja de la barra de desplazamiento (toolkit v0.437.0), véase más abajo |
| `Terminal` | escrituras, desplazamiento, cambio de tamaño, selección. Una escritura daña una banda por fila modificada (toolkit v0.437.0), véase más abajo |
| `Spreadsheet` | `SetCell`, selección, el editor en línea, desplazamiento, foco, cambio de tamaño. `SetCell` daña solo las celdas visibles cuyo valor cambió (toolkit v0.437.0), véase más abajo |
| `virtual.VirtualList` | desplazamiento con rueda y por programa, y cada cambio de su modelo. Reemplazar un elemento con `mvvm.ListReplace` daña solo su fila si su altura no cambia (toolkit v0.435.0), véase más abajo |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows` y la rueda, y cada cambio de su modelo. Reemplazar un elemento daña solo su celda; una inserción, una eliminación, un movimiento o un reinicio repinta toda la cuadrícula. `MarkCellDirty(i)` notifica una celda por estado que guarda la aplicación (selección, hover) |
| `TerminalView` | una celda por escritura. Con una fuente que no es de mapa de bits, el daño se ensancha a cada lado con el margen al que puede llegar la tinta del glifo, y cada glifo se recorta a esa zona (toolkit v0.452.0). `SetFont` después de la disposición daña toda la vista (v0.450.0) |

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

## Table, TreeView y TreeTable: daño por filas {#table-tree-row-damage}

Desde toolkit v0.436.0, `Table`, `TreeView` y `TreeTable` notifican su propio
daño igual que `ListBox`:

- Un movimiento de la selección (tecla de flecha, clic, `Selected().Set`, una
  edición de selección múltiple) daña solo la fila antigua y la nueva. Si
  cambian más de 8 filas, se repinta todo el widget.
- Una edición de celda daña su fila.
- El desplazamiento, la ordenación, el cambio de tamaño de columnas, expandir y
  contraer, la eliminación o reordenación de filas, el foco y el indicador de
  soltar repintan todo el widget.
- Las filas fuera de la ventana no notifican nada, y los rectángulos se recortan
  al widget.
- Un host que edita `Rows`, `Columns` o los `Cells`, `Label` o `Children` de un
  nodo en el sitio debe llamar él mismo a `MarkDirty()` (o a `Scene.Invalidate`).

## Daño de filas y glifos altos {#row-tall-glyphs}

Desde toolkit v0.448.0, una fila dañada de `ListBox`, `TreeView`, `TreeTable` o
`LogView` se amplía con el espacio que los glifos de la fuente pueden ocupar
fuera de su caja de línea (una altura de línea de una fuente TrueType, nada para
el mapa de bits integrado) y con lo que sobresale una fuente más alta que la
fila. Una `Font` propia, cuya tinta no se puede acotar, cuesta todo el widget.
Para que la cota se cumpla, el renderizador de píxeles corta la tinta TrueType
situada a más de una altura de línea (el tamaño em, para una fuente sin métricas
de línea) por encima o por debajo de su caja de línea.

Desde toolkit v0.453.0 también se recortan las funciones de pintado de la
aplicación: `ListBox.ItemRenderer` y `TreeView.RowRenderer` al daño de la fila,
y el `Render` de `virtual.VirtualList` y `virtual.VirtualGrid` al rectángulo de
fila o celda que recibe. Un painter sin recorte no impone ese corte.

## LogView, Terminal y Spreadsheet {#logview-terminal-spreadsheet}

Desde toolkit v0.437.0, estos tres notifican su propio daño:

- **`LogView`**: una adición sin desplazamiento daña solo las filas nuevas, más
  la franja de la barra de desplazamiento cuando crece. Un desplazamiento, una
  expulsión o un cambio de tamaño daña toda la vista.
- **`Terminal`**: una escritura daña una banda por fila modificada, de la primera
  a la última celda modificada, incluidas las celdas del cursor. Un
  desplazamiento o un cambio de tamaño daña toda la vista, y un cambio de
  selección las celdas cuyo resaltado cambió. Desde
  toolkit v0.456.0 la tinta de un glifo puede sobresalir de su celda (una
  inclinación cursiva, el gancho de una `j`), hasta el margen que admite
  `TerminalView`, y el daño incluye ese margen. Desde v0.458.0 una celda mayor
  que el widget se corta en el borde del widget. Desde v0.459.0 `Terminal.Draw`
  no pinta nada fuera de `Bounds()`, tampoco cuando `Screen().Resize` ha hecho la
  cuadrícula más grande que la caja. Con un painter que no es un
  `painter.Clipper`, los fondos, el subrayado y el tachado se cortan en el borde
  y un glifo que no cabe entero se omite; la tinta que sobresale de la caja de un
  glifo aún puede salir de `Bounds()`. Un host que escribe directamente en `Screen()` o cambia
  `Palette` debe llamar él mismo a `MarkDirty()`.
- **`Spreadsheet`**: `SetCell` daña las celdas visibles cuyo valor cambió,
  dependientes incluidas, y toda la hoja si cambian más de 8. Un movimiento de la
  selección daña la celda antigua y la nueva y sus cabeceras, una pulsación en el
  editor la celda editada; un desplazamiento, un cambio de foco o un cambio de
  tamaño daña toda la hoja. El editor en línea se dimensiona a su celda al abrirse
  y su propio daño (una pulsación, un parpadeo del cursor) se reenvía al host
  mediante `SetDamageSink`, en las coordenadas de la hoja.

## VirtualList: reemplazar un elemento {#virtuallist-replace}

Desde toolkit v0.435.0, reemplazar un elemento del modelo de una
`virtual.VirtualList` (`mvvm.ListReplace`) cuya altura de fila no cambia daña solo
esa fila. El índice de alturas y el desplazamiento quedan intactos. Una altura
distinta reconstruye el índice de alturas y daña toda la lista, como antes.
Medido con `SelfDamageVirtualList` (medianas de 10 ejecuciones): la ruta de la
escena pasa de 222,1 us a 107,1 us (2,06x), y de 104 B/op y 2 allocs/op a 8 B/op
y 1 alloc/op.

`RowRect(i)` da el rectángulo local de la fila `i`, recortado al viewport, y
`MarkRowDirty(i)` daña solo esa fila, como `VirtualGrid.CellRect` y
`MarkCellDirty`. Una lista no tiene selección ni hover propios: un host que
guarda alguno de los dos llama a `MarkRowDirty(i)` para la fila que dejó y la que
alcanzó.

`RowHeight` se vuelve a leer en un reemplazo solo para la fila reemplazada. Si
depende de un estado ajeno al elemento, llame a `InvalidateHeights()` cuando ese
estado cambie. Relee todas las alturas de fila, conserva la misma fila superior,
limita el desplazamiento dentro de ella a su nueva altura y daña toda la lista.

## Los compuestos reenvían el daño de sus hijos {#composite-forwarding}

Desde toolkit v0.434.0, los compuestos que guardan un widget que notifica por sí
mismo como campo privado, que no es un nodo de la escena mediante `Children()`,
reenvían el daño de ese hijo a la escena a través de `OffsetSink`, en las
coordenadas del padre. Antes lo perdían: el hijo notificaba a un destino que
nadie había conectado. Ahora lo hacen estos widgets: `FileChooser` (la lista y la
entrada de ruta), `ColumnBrowser` (cada lista de columna), `FileTree` (el editor
de renombrar o crear), `Agenda` y `AgendaSidebar` (los editores en línea),
`Spreadsheet` (el editor de celda), `Table` (el editor de celda en línea) y
`MarkdownEditor` (su vista `Source`; la vista previa se daña cuando cambia el
origen). `Inspector`, `DatabaseEditor` y `ForgePane` no necesitaron nada, porque
sus hijos son nodos de la escena mediante `Children()`. La regla para sus propios
compuestos es la de [Lo que debe hacer un widget](#what-a-widget-must-do).

## Pintar fuera de los límites {#paint-outside-bounds}

Desde toolkit v0.460.0, un widget que pinta fuera de sus `Bounds()`, como una
ventana emergente, puede implementar la interfaz opcional
`toolkit.PaintBounder { PaintBounds() Rect }`, en las mismas coordenadas que
`Bounds()`. La escena la lee en cada fotograma, así que no debe asignar memoria.
Recorta las notificaciones de ese widget a esa zona en lugar de a `Bounds()`, y
repinta tanto lo que el widget pintó en el fotograma anterior como lo que puede
pintar ahora: una ventana que se cierra o encoge no deja restos.

- Los `Bounds()` siempre forman parte de lo repintado: un rectángulo vacío no
  añade nada, y uno que no los contiene se suma a ellos. Las coordenadas se
  limitan a +-2^29.
- Los contenedores que desplazan o recortan a sus hijos (un `ScrollView`) lo
  siguen haciendo.
- No hace opaco al widget en esa zona ni cambia adónde van los clics.
- `FileTree` la implementa: su menú contextual y sus submenús se repintan también
  fuera del árbol. Un composite que guarda un `FileTree` privado y
  [reenvía sus notificaciones](#composite-forwarding) debe implementar
  `PaintBounds` él mismo (`return tree.PaintBounds()` cuando ambos usan las mismas
  coordenadas), o la parte exterior se sigue recortando al composite.

## Asignar un campo público {#assigning-a-public-field}

Desde toolkit v0.438.0, la escena detecta la asignación de un campo público de
`Entry`, `ListBox` o `virtual.VirtualList` y repinta en el mismo fotograma, sin
llamar a `MarkDirty()`:

```go
entry.Placeholder = "Search" // repintado por el siguiente Scene.Render
list.Items = newItems        // igual aquí
```

- **Sus propios widgets.** Implemente la interfaz opcional
  `toolkit.FieldChecker { CheckFields() }`. La escena la llama una vez por
  fotograma, antes de pintar, y solo en los widgets que son `DamageReporter`.
  Compare los campos que cambian el aspecto del widget con la copia guardada en la
  llamada anterior y llame a `MarkDirty()` si alguno difiere; la primera llamada
  solo registra la copia. En régimen estable no debe reservar memoria. La escena
  no consulta a un hijo que su composite no expone mediante `Children()`.
- **Sigue necesitando `MarkDirty()`.** Un slice se compara por longitud y
  dirección del primer elemento: reemplazarlo, hacerlo crecer o vaciarlo se
  detecta, pero escribir un elemento en su sitio no, ni tampoco rellenarlo con la
  misma longitud sobre el mismo array (`l.Items = append(l.Items[:0], ...)`). Un
  campo func (`ItemRenderer`, `Render`, `CacheKey`) solo se compara con nil:
  asignarlo o borrarlo se detecta, cambiar una func por otra no. `Font` no se
  compara, salvo en `Terminal` y `TerminalView` (toolkit v0.457.0), que rehacen
  la rejilla cuando cambia la fuente efectiva. `VirtualList.RowHeight` tampoco: llame a `InvalidateHeights()`.
  `virtual.CardList` comprueba también sus propios campos, desde v0.439.0:
  `Selected`, `FetchingTop`, `FetchingBottom`, `TopLabel`, `BottomLabel` y si
  `Dimmed` y `CardRender` son nil. Cambiar una func por otra sigue requiriendo
  `MarkDirty()`. Si `CacheKey` está definido, la clave debe cubrir también
  `Selected`, `Dimmed` y todo lo que pinte `CardRender`: un campo asignado se
  notifica sin `MarkDirty()`, pero una fila cuya clave no cambió se sirve desde
  su tesela en caché. `CardList.Tick` señala solo el indicador de carga de cada banda
  activa cuya fase avanzó.
  `virtual.VirtualGrid` se comprueba desde v0.440.0: `Model`, `CellSize`,
  `ScrollOffset` y si `Render` se define o se borra. Sustituir una func `Render`
  por otra no se detecta: llame a `MarkDirty()`.
- **Coste.** No se reserva memoria si nada cambió; un fotograma en reposo cuesta
  aproximadamente 4-6 ns por widget consultado.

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
repinta la celda dañada. Desde toolkit v0.453.0 la cuadrícula recorta `Render`
a `r`, así que un anillo de selección dibujado fuera de `r` queda cortado. Un
painter sin recorte no impone ese corte, y entonces el anillo deja píxeles
obsoletos cuando la selección se mueve.

La cuadrícula no ofrece una correspondencia punto a celda: para el hover, la
aplicación calcula el índice por sí misma. La cuadrícula dispone
`cols = Bounds().W / CellSize.W` columnas (al menos 1), y la fila se deduce del
desplazamiento. Un punto con `x >= cols*CellSize.W` cae en la franja sobrante a
la derecha de la última columna y no toca ninguna celda, igual que un índice
mayor o igual que la longitud del modelo. Desde v0.440.3, `SetBounds` acota el
`ScrollOffset` exportado según los nuevos límites, así que una fila calculada a
partir de él coincide con `Draw` y `CellRect` tras un redimensionamiento. Hasta
v0.440.2 el campo quedaba sin acotar: con esas versiones, llame a
`g.ScrollTo(g.ScrollOffset)` después de `SetBounds` y antes de la detección de
impactos.

Una cuadrícula más estrecha que una celda dispone una sola columna, y `Draw`
recorta entonces a `Bounds()` cuando el pintor sabe recortar
(`painter.Clipper`), de modo que el dibujo y `CellRect` cubren los mismos
píxeles.

## Límites conocidos {#known-limits}

Todos se siguen en go-widgets/toolkit#672.

- **Las superposiciones se recortan al widget** salvo que implemente
  [`PaintBounder`](#paint-outside-bounds) (un `ContextMenu` usado solo tampoco lo
  hace). El daño local de un widget se
  recorta a `Bounds()`, así que la ventana de autocompletado de `CodeEditor` solo
  se repinta mientras queda dentro del editor. Una ventana volteada sobre el
  cursor, o más alta que el editor, no se notifica fuera de los límites.
- **Asignar `VirtualGrid.Model` no mueve el ancla de la cuadrícula.** El nuevo
  modelo se repinta, pero la cuadrícula conserva el elemento anclado del
  anterior, de modo que la vista puede saltar en el primer cambio del nuevo
  modelo. Llame a `ScrollTo` tras asignar `Model`. Desde v0.440.4, esa llamada
  (o `SetBounds`, o `CheckFields`) también suscribe la cuadrícula al nuevo
  modelo: oye sus cambios antes del siguiente dibujado y deja de oír los del
  anterior; hasta v0.440.3 solo lo hacía el siguiente dibujado. Desde v0.440.3, escribir
  directamente `ScrollOffset` o `CellSize` no requiere esa llamada: la
  cuadrícula reconstruye su ancla a partir de esos campos en el siguiente cambio
  del modelo. Hasta v0.440.2, llame también a `ScrollTo` tras esas escrituras.
- **Las escrituras en la mayoría de los campos públicos no se notifican.** Solo
  `Entry`, `ListBox`, `virtual.VirtualList`, `virtual.CardList` y
  `virtual.VirtualGrid` comprueban sus campos (véase
  [Asignar un campo público](#assigning-a-public-field)); `Terminal` y
  `TerminalView` comprueban solo `Font`. Asignar directamente un
  campo de otro widget, como `TextView.ShowLineNumbers` o `CodeEditor.Language`,
  no repinta nada; llame a `MarkDirty()` o a `Scene.Invalidate`, o use el setter
  cuando exista. La lista de #672 nombra cada campo por widget.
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
