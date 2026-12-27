---
title: "Selbstgemeldete Schäden"
linkTitle: "Selbstgemeldete Schäden"
weight: 46
description: "Ein Toolkit-Widget meldet der Szene mit Damager.MarkDirty, was es geändert hat, und Scene.Render zeichnet es ohne Invalidate des Aufrufers neu; SelfReportOracle testet das, und diese Seite listet, welche Widgets es tun und was noch fehlt."
tags: [rendering, toolkit, scene, testing]
---

Ein Widget kann der Szene melden, was es geändert hat, statt dass die Anwendung
nach jeder Änderung `Scene.Invalidate` aufruft. Die Funktion erschien in
toolkit v0.424.0 bis v0.453.0 (Entwurf: go-widgets/toolkit#662). Das nächste
`Scene.Render` zeichnet genau die gemeldete Region neu, und mehrere Meldungen
innerhalb eines Frames werden zusammengefasst.

## Was ein Widget tun muss {#what-a-widget-must-do}

`toolkit.Damager` genau einmal einbetten und nach jeder Änderung an dem, was das
Widget zeichnet, `MarkDirty()` (das ganze Widget) oder `MarkDirtyRect(r)` aufrufen.
`r` steht in den LOKALEN Koordinaten des Widgets: `(0, 0)` ist die obere linke
Ecke seiner `Bounds()`, nicht die seines Eltern-Widgets. Ein Widget mit
`Bounds()` gleich `{0, 54, 210, 256}` meldet seine erste Zeile als
`MarkDirtyRect(Rect{0, 0, 210, 20})`, nie als `Rect{0, 54, 210, 20}`; die Szene
addiert die Position des Widgets selbst, und ein Rechteck in Eltern-Koordinaten
hinterlässt einen veralteten Bereich auf dem Bildschirm.

```go
type Meter struct {
	toolkit.Damager
	// ... der eigene Zustand des Widgets und die Widget-Methoden: Bounds, Draw, HitTest, OnEvent, ...
	value int
}

func (m *Meter) Set(v int) {
	if v == m.value {
		return
	}
	m.value = v
	m.MarkDirty() // kein Scene.Invalidate beim Aufrufer
}
```

- Die Szene hängt ihren Knoten als `DamageSink` des Widgets ein, wenn es in den
  Baum kommt, und löst nur diese Senke, wenn es ihn verlässt; ein Widget, das in
  eine andere Szene wandert, behält also deren Senke. Ein Host implementiert
  `toolkit.DamageSink`; ein Widget stellt sie über `toolkit.DamageReporter`
  bereit (`SetDamageSink`, `DamageSink`).
- Ohne Host sind `MarkDirty` und `MarkDirtyRect` eine einzige nil-Prüfung und
  allozieren nichts; ein Widget darf sie also ungeniert aufrufen.
- Jeder Aufruf kommt vom UI-Thread, dem, der zeichnet.
- Genau EIN `Damager` pro Widget einbetten, in der geringsten Tiefe. Ein Wrapper
  um ein anderes meldendes Widget leitet `SetDamageSink` und `DamageSink` weiter.
- Ein Verbund, der Unter-Widgets zeichnet, die selbst melden und nicht über
  `Children()` sichtbar sind, muss jedem eine eigene Senke geben (ein über
  `Children()` sichtbares Widget bekommt stattdessen die Senke der Szene), `sub.SetDamageSink(toolkit.OffsetSink{Parent: c, Child: sub})`.
  Die Senke rechnet die Meldung in die Koordinaten des Verbunds um und macht aus
  dem Null-`Rect` („das ganze Unter-Widget") das volle Rechteck des
  Unter-Widgets. Würde man jedem Unter-Widget die Senke der Szene geben, kämen
  ihre Rechtecke im falschen Koordinatenraum an.
- `SetDamageSink` normalisiert nur einen getypten nil-Zeiger, `(*T)(nil)` im
  Interface, zu „keine Senke". Eine nil-Map, -Slice, -Func oder -Channel in einem
  Senkentyp wird nicht erkannt.

`Scene.Invalidate(w)` funktioniert weiterhin und bleibt der Weg, auf dem eine
Anwendung eine Änderung meldet, die ein Widget nicht selbst meldet. Es markiert
den Knoten, der `w` spiegelt, als schmutzig und erfasst den Schaden sowohl dort,
wo `w` zuletzt gezeichnet wurde, als auch dort, wo es jetzt ist; eine
Verschiebung oder Größenänderung zeichnet also auch die frei gewordene Fläche
neu. Ein Widget zu invalidieren, das nicht im Baum ist, bewirkt nichts.

## Was die Szene für Sie erledigt {#what-the-scene-does-for-you}

Ohne jede Meldung des Widgets zeichnet `Scene` neu:

- ein in den Baum eingefügtes Widget;
- das frei gewordene Rechteck eines entfernten Widgets (sein Indexeintrag wird
  freigegeben);
- ein Widget, das ein Layout-Durchlauf oder ein Wechsel zwischen Containern
  verschoben hat, an alter und neuer Stelle;
- eine gescrollte `ScrollView`.

Die Meldung eines Widgets in einer gescrollten `ScrollView` landet dort, wo es
gezeichnet wird, und `Scene.Invalidate` für ein solches Widget erfasst auch die
gezeichnete Position. Eine Änderung der Z-Reihenfolge unter Geschwistern wird
noch nicht automatisch gemeldet.

## Testen: das Orakel inkrementell gegen vollständig {#testing-it-the-incremental-versus-full-oracle}

`scenetest.SelfReportOracle` in `github.com/go-widgets/toolkit/scene/scenetest`
spielt ein Skript von Modelländerungen ab, ohne je `Invalidate` aufzurufen. Es
hält einen Framebuffer, der inkrementell aus den von den Widgets gemeldeten
Schäden neu gezeichnet wird, und schlägt nach dem ersten Frame und nach jedem
Schritt fehl, wenn dieser Framebuffer von einem vollständigen `Draw` desselben
Baums in einen geleerten Puffer abweicht. Der Fehler nennt den Schritt, und das Orakel hält beim ersten
fehlschlagenden Schritt an.

```go
func TestMeterReportsItsOwnDamage(t *testing.T) {
	m := NewMeter()
	root := hostThatHolds(m) // ein beliebiger Container mit Platz für das Widget
	scenetest.SelfReportOracle(t, root, 210, 310, nil, []func(){
		func() { m.Set(3) },
		func() { m.Set(7) },
		func() { m.Set(0) },
	})
}
```

Die Signatur ist `SelfReportOracle(t, root, w, h, th, script) (quiet int)`;
`th` darf nil sein (das helle Standardthema), und `root` wird so ausgelegt, dass
es `w` x `h` füllt. Ein Baum wird von einem Aufruf verbraucht; für jedes
Szenario einen frischen bauen. Die Funktion liefert die Zahl der Schritte ohne
jeden Schaden zurück, damit ein Aufrufer prüfen kann, dass eine Änderung, die
sichtbar sein sollte, nicht stillschweigend verloren ging. Decken Sie jeden Weg
ab, der das Bild ändert, nicht nur die Tastatur: Eine Eingabemethoden-Einfügung,
ein programmatischer Setter und ein Rückgängig haben je einen eigenen
Einstiegspunkt. Ein Schritt, der sein `MarkDirty` vergisst, zeigt sich als Zahl
abweichender Pixel in diesem Schritt.

## Welche Widgets melden {#which-widgets-report}

| Widget | Meldet |
|---|---|
| `Entry` | Tippen, Cursortasten, Fokus, `SetText`, ein gebundenes `Text()`, eine IME-Vorbearbeitung. Ein Cursor-Schritt oder -Blinken meldet nur die Cursorstriche (toolkit v0.432.0), siehe unten |
| `ListBox` | Auswahl, Scrollen, Fokus, die Drag-and-drop-Anzeige. Eine Auswahlbewegung ohne Scrollen beschädigt nur die alte und die neue Zeile (toolkit v0.433.1; 7200 px statt 80000 px bei einer Liste von 200x400), siehe unten |
| `TextView` | Änderungen, Auswahl, Scrollen, Fokus, IME-Vorschau, Annotationen, Minimap-Markierungen, Schrift. Eine Cursorbewegung oder ein Blinken beschädigt nur die zwei Cursorzellen (die ganze Ansicht, wenn ein `RowBackground` gesetzt ist). Seit toolkit v0.442.0 beschädigt eine Änderung mit gleicher Zeilenzahl die geänderten Zeilen, eine, die Zeilen hinzufügt oder entfernt, alles ab der ersten geänderten Zeile; mit einer anderen als der eingebauten Bitmap-Schrift umfasst der Schaden je eine Glyphenhöhe darüber und darunter. Eine Änderung zeichnet dennoch die ganze Ansicht neu bei einer eigenen `Font` (v0.446.0), einer IME-Vorschau, einem eigenen `RowBackground` oder `Highlighter`, `CodeEditor` mit `Syntax`, offenem Vervollständigungs-Popup oder Annotationsfeld, geändertem Scrollversatz, geänderten Bildlaufleisten oder geänderter Randspaltenbreite, geänderter Zeilenzahl mit `Decorations`, einer Auswahl oder von außen gesetztem Text |
| `CodeEditor` | die `TextView`-Menge, dazu Treffer-Hervorhebungen, das Band des aktuellen Treffers und das Vervollständigungs-Popup (öffnen, schließen, Auswahl, Scrollen, Aktualisieren). Eine Cursorbewegung ohne Scrollen beschädigt nur die alten und neuen Bänder der aktuellen Zeile und die alten und neuen Cursorzellen (toolkit v0.433.0; 11330 px statt 236269 px bei einer Ansicht von 517x457 px), siehe unten |
| `Table`, `TreeView`, `TreeTable` | Auswahl, Zellbearbeitung, Scrollen, Sortieren, Spaltengröße ändern, Auf- und Zuklappen, Entfernen oder Umordnen von Zeilen, Fokus, die Drop-Anzeige. Eine Auswahlbewegung beschädigt nur die alte und die neue Zeile (toolkit v0.436.0), siehe unten |
| `LogView` | angehängte Zeilen, Scrollen, Verdrängung, Größenänderung. Ein Anhängen ohne Scrollen beschädigt nur die neuen Zeilen und den Streifen der Bildlaufleiste (toolkit v0.437.0), siehe unten |
| `Terminal` | Schreibvorgänge, Scrollen, Größenänderung, Auswahl. Ein Schreibvorgang beschädigt ein Band pro geänderter Zeile (toolkit v0.437.0), siehe unten |
| `Spreadsheet` | `SetCell`, Auswahl, der Inline-Editor, Scrollen, Fokus, Größenänderung. `SetCell` beschädigt nur die sichtbaren Zellen, deren Wert sich geändert hat (toolkit v0.437.0), siehe unten |
| `virtual.VirtualList` | Scrollen per Rad und per Programm sowie jede Änderung ihres Modells. Das Ersetzen eines Eintrags mit `mvvm.ListReplace` beschädigt nur dessen Zeile, wenn ihre Höhe unverändert bleibt (toolkit v0.435.0), siehe unten |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows` und das Rad sowie jede Änderung ihres Modells. Das Ersetzen eines Eintrags beschädigt nur dessen Zelle; Einfügen, Entfernen, Verschieben oder Zurücksetzen zeichnet das ganze Gitter neu. `MarkCellDirty(i)` meldet eine einzelne Zelle für Zustand, den die Anwendung hält (Auswahl, Hover) |
| `TerminalView` | eine Zelle pro Schreibvorgang. Mit einer Nicht-Bitmap-Schrift wird der Schaden auf beiden Seiten um den Rand erweitert, in den die Glyphentinte reichen darf, und jedes Glyph wird auf diesen Bereich beschnitten (toolkit v0.452.0). `SetFont` nach dem Layout beschädigt die ganze Ansicht (v0.450.0) |

## ListBox: Auswahlbewegungen {#listbox-selection-moves}

Seit toolkit v0.433.1 beschädigt eine Auswahlbewegung ohne Scrollen nur die
Zeilen, deren Hervorhebung sich geändert hat, die alte und die neue. Gemessen an
einer Liste von 200x400 px mit 20 Zeilen: ein ArrowDown ohne Scrollen malt
7200 px neu (zwei Zeilen zu 200x18, 9 %) statt 80000 px, dem ganzen Widget.

- Eine Mehrfachauswahl-Änderung meldet nur die Zeilen, deren Zugehörigkeit sich
  geändert hat. Ändern sich mehr als 8 Zeilen (`SelectAll`, ein langer Bereich),
  wird die ganze Liste neu gemalt.
- Eine Bewegung mit Scrollen, ein Fokuswechsel und die Drag-and-drop-Anzeige
  beschädigen weiterhin das ganze Widget.
- Die Zeilenrechtecke werden aus den aktuellen `Items` berechnet. Ein Host, der
  `Items` an Ort und Stelle ändert, muss selbst `MarkDirty()` (oder
  `Scene.Invalidate`) aufrufen: eine spätere Auswahländerung malt Zeilen, die sie
  nicht berührt hat, nicht mehr neu.

## CodeEditor: Cursorbewegungen {#codeeditor-caret-moves}

Seit toolkit v0.433.0 beschädigt eine Cursorbewegung ohne Scrollen nur die
alten und neuen Bänder der aktuellen Zeile und die alten und neuen Cursorzellen:
bei einer Ansicht von 517x457 px 11330 px statt 236269 px (etwa 5 %) statt der
ganzen Ansicht. Diese Zahl gilt für eine Bewegung in die Nachbarzeile; ein Sprung
über viele Zeilen meldet zwei weit entfernte Bänder, die die Szene zu einem
Rechteck vereint (siehe [Bekannte Grenzen](#known-limits)).

Die ganze Ansicht wird weiterhin beschädigt, wenn:

- eine IME-Vorschau aussteht;
- der Host ein `RowBackground` gesetzt hat: es malt über das Band, daher
  zeichnet eine Bewegung alles neu;
- das Vervollständigungs-Popup offen ist (`CompletionActive`).

Verhaltensänderung in v0.433.0: `CodeEditor.RowBackground` ist standardmäßig
nil (das Band nutzt einen privaten Hook). Ein Host, der es umhüllt
(`prev := c.RowBackground; ... prev(i)`), muss `prev` auf nil prüfen. Es auf nil
zu setzen verbirgt das Band der aktuellen Zeile nicht mehr: dafür
`HighlightCurrentLine = false` setzen.

## Entry: Cursor bewegen und blinken {#entry-caret-moves-and-blinks}

Seit toolkit v0.432.0 meldet `Entry`, wenn sich nur der Cursor ändert, die
Cursorstriche statt des ganzen Feldes. Der Strich ist 1 px breit und so hoch wie
ein Glyph plus je ein Pixel darüber und darunter, in LOKALEN Koordinaten des
Feldes. Er wird seitlich auf den Textbereich beschnitten, nie über den linken
oder rechten Innenabstand oder Rahmen. Ist ein Feld nur Glyphenhöhe + 2 oder + 3 px
hoch, überdeckt der Strich seine obere Rahmenzeile (bei + 2 auch die untere); das
gemeldete Rechteck ist weiterhin genau das gemalte. Ein niedrigeres Feld fällt
auf das ganze Feld zurück:

- eine Bewegung (Pfeiltasten, Pos1, Ende) meldet zwei Rechtecke, den verlassenen
  und den erreichten Strich;
- ein Blinken, oder jeder `SetCaretVisible`-Aufruf, der den Zustand ändert,
  meldet eines.

`Entry` fällt auf das ganze Feld zurück, wenn es nicht belegen kann, dass sich nur
der Strich geändert hat:

- eine Vorschau (IME-Vorbearbeitung) steht aus: sie wird am Cursor gezeichnet und
  wandert mit ihm;
- dem Cursor zu folgen scrollt den Text;
- das Feld wurde noch nicht gezeichnet, es ist also kein Strich bekannt;
- der Strich wird vom Textbereich beschnitten. Ein Feld ohne Textbereich
  (`W <= 2*pad`) malt seinen Cursor auf den Innenabstand, wenn der Painter nicht
  beschneiden kann (`painter.Clipper`), wo ein beschnittenes Rechteck ihn nicht
  abdecken würde;
- der Text ändert sich, oder das Feld erhält oder verliert den Fokus (Rahmen und
  Fokusring ändern sich ebenfalls).

Ein Host lässt den Cursor mit zwei Methoden blinken:

- `SetCaretVisible(v bool)` zeigt oder verbirgt den Cursor, ohne Fokus, Text oder
  eine Vorschau anzufassen; sie meldet nichts, wenn sich der Zustand nicht
  ändert, und nichts, solange das Feld keinen Fokus hat, da ein Feld ohne Fokus
  keinen Cursor zeichnet.
- `CaretVisible() bool` liefert den Zustand, standardmäßig `true`.

Ein verborgener Cursor bleibt über Fokuswechsel hinweg verborgen: der Host ruft
`SetCaretVisible(true)` auf, wenn der Fokus zurückkehrt.

```go
// bei jedem Timer-Takt, solange der Entry den Fokus hat
e.SetCaretVisible(!e.CaretVisible())
```

## Table, TreeView und TreeTable: zeilengenaue Beschädigung {#table-tree-row-damage}

Seit toolkit v0.436.0 melden `Table`, `TreeView` und `TreeTable` ihre eigene
Beschädigung wie `ListBox`:

- Eine Auswahlbewegung (Pfeiltaste, Klick, `Selected().Set`, eine
  Mehrfachauswahl-Änderung) beschädigt nur die alte und die neue Zeile. Ändern
  sich mehr als 8 Zeilen, wird das ganze Widget neu gemalt.
- Eine Zellbearbeitung beschädigt ihre Zeile.
- Scrollen, Sortieren, Spaltengröße ändern, Auf- und Zuklappen, Entfernen oder
  Umordnen von Zeilen, Fokus und die Drop-Anzeige malen das ganze Widget neu.
- Zeilen außerhalb des Fensters melden nichts, und Rechtecke werden auf das
  Widget zugeschnitten.
- Ein Host, der `Rows`, `Columns` oder `Cells`, `Label` oder `Children` eines
  Knotens an Ort und Stelle ändert, muss selbst `MarkDirty()` (oder
  `Scene.Invalidate`) aufrufen.

## Zeilenschaden und hohe Glyphen {#row-tall-glyphs}

Seit toolkit v0.448.0 wird eine beschädigte Zeile von `ListBox`, `TreeView`,
`TreeTable` oder `LogView` um den Platz erweitert, den die Glyphen der Schrift
außerhalb ihrer Zeilenbox einnehmen dürfen (eine Zeilenhöhe einer
TrueType-Schrift, nichts bei der eingebauten Bitmap-Schrift), und um den
Überstand einer Schrift, die höher als die Zeile ist. Eine eigene `Font`, deren
Tinte sich nicht begrenzen lässt, kostet das ganze Widget. Damit diese Grenze
hält, schneidet der Pixel-Renderer TrueType-Tinte ab, die mehr als eine
Zeilenhöhe (bei einer Schrift ohne Zeilenmetriken die Em-Größe) über oder unter
ihrer Zeilenbox liegt.

Seit toolkit v0.453.0 werden auch die eigenen Zeichenfunktionen der Anwendung
beschnitten: `ListBox.ItemRenderer` und `TreeView.RowRenderer` auf den Schaden
der Zeile, der `Render` von `virtual.VirtualList` und `virtual.VirtualGrid` auf
das übergebene Zeilen- oder Zellenrechteck. Ein Painter ohne Clipping setzt den
Schnitt nicht durch.

## LogView, Terminal und Spreadsheet {#logview-terminal-spreadsheet}

Seit toolkit v0.437.0 melden diese drei ihre eigene Beschädigung:

- **`LogView`**: Ein Anhängen ohne Scrollen beschädigt nur die neuen Zeilen, dazu
  den Streifen der Bildlaufleiste, wenn sie wächst. Ein Scrollen, eine
  Verdrängung oder eine Größenänderung beschädigt die ganze Ansicht.
- **`Terminal`**: Ein Schreibvorgang beschädigt ein Band pro geänderter Zeile,
  von der ersten bis zur letzten geänderten Zelle, Cursorzellen eingeschlossen.
  Ein Scrollen oder eine Größenänderung beschädigt die ganze Ansicht, eine
  Auswahländerung die Zellen, deren Hervorhebung gewechselt hat. Seit
  toolkit v0.456.0 darf die Glyphentinte über die Zelle hinausreichen (eine
  Kursivneigung, der Haken eines `j`), so weit wie der Rand von `TerminalView`,
  und der Schaden umfasst diesen Rand. Seit v0.458.0 wird eine Zelle, die größer
  als das Widget ist, am Rand des Widgets abgeschnitten. Seit v0.459.0 zeichnet
  `Terminal.Draw` nichts außerhalb von `Bounds()`, auch wenn `Screen().Resize`
  das Raster größer als den Kasten gemacht hat. Mit einem Painter, der kein
  `painter.Clipper` ist, werden Hintergründe, Unter- und Durchstreichung am Rand
  abgeschnitten und eine Glyphe, die nicht ganz passt, weggelassen; Tinte, die
  über eine Glyphenbox hinausragt, kann `Bounds()` weiterhin verlassen. Ein Host, der
  direkt in `Screen()` schreibt oder `Palette` ändert, muss selbst `MarkDirty()`
  aufrufen.
- **`Spreadsheet`**: `SetCell` beschädigt die sichtbaren Zellen, deren Wert sich
  geändert hat, Abhängige eingeschlossen, und das ganze Blatt, wenn mehr als 8
  geändert wurden. Eine Auswahlbewegung beschädigt die alte und die neue Zelle
  und ihre Kopfzellen, ein Tastendruck im Editor die bearbeitete Zelle; Scrollen,
  ein Fokuswechsel oder eine Größenänderung beschädigt das ganze Blatt. Der
  Inline-Editor wird beim Öffnen auf seine Zelle zugeschnitten, und seine eigene
  Beschädigung (ein Tastendruck, ein Cursorblinken) wird über `SetDamageSink` in
  den Koordinaten des Blatts an den Host weitergeleitet.

## VirtualList: einen Eintrag ersetzen {#virtuallist-replace}

Seit toolkit v0.435.0 beschädigt das Ersetzen eines Eintrags im Modell einer
`virtual.VirtualList` (`mvvm.ListReplace`), dessen Zeilenhöhe unverändert bleibt,
nur diese Zeile. Der Höhenindex und der Scroll-Offset bleiben unberührt. Eine
geänderte Höhe baut den Höhenindex neu auf und beschädigt wie zuvor die ganze
Liste. Gemessen mit `SelfDamageVirtualList` (Mediane über 10 Läufe): der
Szenenpfad sinkt von 222,1 us auf 107,1 us (2,06x) und von 104 B/op und 2
allocs/op auf 8 B/op und 1 alloc/op.

`RowRect(i)` liefert das lokale Rechteck der Zeile `i`, auf den Viewport
zugeschnitten, und `MarkRowDirty(i)` beschädigt nur diese Zeile, wie
`VirtualGrid.CellRect` und `MarkCellDirty`. Eine Liste hat keine eigene Auswahl
und kein eigenes Hover: Ein Host, der eines davon hält, ruft `MarkRowDirty(i)`
für die verlassene und die erreichte Zeile auf.

`RowHeight` wird beim Ersetzen nur für die ersetzte Zeile neu gelesen. Hängt sie
von Zustand außerhalb des Eintrags ab, rufen Sie `InvalidateHeights()` auf,
nachdem sich dieser Zustand geändert hat. Es liest alle Zeilenhöhen neu, behält
dieselbe oberste Zeile, begrenzt den Offset in dieser Zeile auf ihre neue Höhe
und beschädigt die ganze Liste.

## Komposita leiten die Beschädigung ihrer Kinder weiter {#composite-forwarding}

Seit toolkit v0.434.0 leiten Komposita, die ein selbst meldendes Widget als
privates Feld halten, das über `Children()` kein Szenenknoten ist, dessen
Beschädigung über `OffsetSink` in den Koordinaten des Elternteils an die Szene
weiter. Zuvor ging sie verloren: Das Kind meldete an eine Senke, die niemand
angeschlossen hatte. Diese Widgets tun es jetzt: `FileChooser` (Liste,
Pfadeingabe), `ColumnBrowser` (jede Spaltenliste), `FileTree` (der Editor zum
Umbenennen oder Anlegen), `Agenda` und `AgendaSidebar` (die Inline-Editoren),
`Spreadsheet` (der Zelleneditor), `Table` (der Inline-Zelleneditor) und
`MarkdownEditor` (seine `Source`-Ansicht; die Vorschau wird beschädigt, wenn sich
die Quelle ändert). `Inspector`, `DatabaseEditor` und `ForgePane` brauchten
nichts, weil ihre Kinder über `Children()` Szenenknoten sind. Die Regel für Ihre
eigenen Komposita steht unter [Was ein Widget tun muss](#what-a-widget-must-do).

## Außerhalb der Grenzen zeichnen {#paint-outside-bounds}

Seit toolkit v0.460.0 kann ein Widget, das außerhalb seiner `Bounds()` zeichnet,
etwa ein Popup, die optionale Schnittstelle
`toolkit.PaintBounder { PaintBounds() Rect }` implementieren, in denselben
Koordinaten wie `Bounds()`. Die Szene liest sie in jedem Frame, sie darf also
nichts allozieren. Die Meldungen dieses Widgets werden auf diesen Bereich statt
auf `Bounds()` beschnitten, und neu gezeichnet wird sowohl, was das Widget im
letzten Frame gezeichnet hat, als auch, was es jetzt zeichnen darf: ein Popup,
das sich schließt oder schrumpft, hinterlässt nichts.

- Die `Bounds()` gehören immer dazu: ein leeres Rechteck fügt nichts hinzu, eines,
  das sie nicht enthält, ergänzt sie. Koordinaten werden auf +-2^29 begrenzt.
- Container, die ihre Kinder verschieben oder beschneiden (ein `ScrollView`), tun
  das weiterhin.
- Das Widget wird dort nicht deckend, und wohin Klicks gehen, ändert sich nicht.
- `FileTree` implementiert sie: Kontextmenü und Untermenüs werden auch außerhalb
  des Baums neu gezeichnet. Ein Composite, das einen `FileTree` privat hält und
  [dessen Meldungen weiterreicht](#composite-forwarding), muss `PaintBounds`
  selbst implementieren (`return tree.PaintBounds()`, wenn beide dieselben
  Koordinaten verwenden), sonst wird der äußere Teil weiter auf das Composite
  beschnitten.

## Ein öffentliches Feld zuweisen {#assigning-a-public-field}

Seit toolkit v0.438.0 bemerkt die Szene die Zuweisung eines öffentlichen Felds von
`Entry`, `ListBox` oder `virtual.VirtualList` und zeichnet im selben Frame neu,
ohne `MarkDirty()`-Aufruf:

```go
entry.Placeholder = "Search" // vom nächsten Scene.Render neu gezeichnet
list.Items = newItems        // ebenso
```

- **Ihre eigenen Widgets.** Implementieren Sie die optionale Schnittstelle
  `toolkit.FieldChecker { CheckFields() }`. Die Szene ruft sie einmal pro Frame
  vor dem Zeichnen auf, und nur bei Widgets, die `DamageReporter` sind. Vergleichen
  Sie die Felder, die das Aussehen des Widgets ändern, mit der Kopie vom letzten
  Aufruf und rufen Sie `MarkDirty()` auf, wenn eines abweicht; der erste Aufruf
  merkt sich nur die Kopie. Im Dauerbetrieb darf nichts alloziert werden. Ein
  Kind, das sein Composite nicht über `Children()` bereitstellt, wird von der
  Szene nicht abgefragt.
- **Braucht weiterhin `MarkDirty()`.** Ein Slice wird nach Länge und Adresse des
  ersten Elements verglichen: Ersetzen, Vergrößern oder Leeren wird bemerkt, das
  Schreiben eines Elements an Ort und Stelle nicht, ebensowenig das Neubefüllen
  mit gleicher Länge über demselben Array (`l.Items = append(l.Items[:0], ...)`).
  Ein Funktionsfeld (`ItemRenderer`, `Render`, `CacheKey`) wird nur gegen nil
  verglichen: Setzen oder Löschen wird bemerkt, der Austausch einer Funktion
  gegen eine andere nicht. `Font` wird nicht verglichen, außer von `Terminal`
  und `TerminalView` (toolkit v0.457.0), die bei geänderter wirksamer Schrift
  neu kacheln. `VirtualList.RowHeight`
  ebenfalls nicht: rufen Sie `InvalidateHeights()` auf. `virtual.CardList` prüft
  ab v0.439.0 auch seine eigenen Felder: `Selected`,
  `FetchingTop`, `FetchingBottom`, `TopLabel`, `BottomLabel` sowie ob `Dimmed`
  und `CardRender` nil sind. Der Austausch einer Funktion gegen eine andere
  braucht weiterhin `MarkDirty()`. Ist `CacheKey` gesetzt, muss der Schlüssel
  auch `Selected`, `Dimmed` und alles abdecken, was `CardRender` zeichnet: ein
  zugewiesenes Feld wird ohne `MarkDirty()` gemeldet, aber eine Zeile, deren
  Schlüssel sich nicht geändert hat, kommt aus ihrer zwischengespeicherten
  Kachel. `CardList.Tick` meldet nur den Spinner jedes aktiven Streifens, dessen
  Phase sich bewegt hat.
  `virtual.VirtualGrid` wird ab v0.440.0 geprüft: `Model`, `CellSize`,
  `ScrollOffset` sowie ob `Render` gesetzt oder gelöscht wird. Der Austausch
  einer `Render`-Funktion gegen eine andere wird nicht bemerkt: rufen Sie
  `MarkDirty()` auf.
- **Kosten.** Ohne Änderung wird nichts alloziert; ein Leerlauf-Frame kostet
  etwa 4-6 ns pro abgefragtem Widget.

## Auswahl und Hover in einem VirtualGrid {#selection-and-hover-in-a-virtualgrid}

`virtual.VirtualGrid` (toolkit v0.429.0) meldet Scrollen und Modelländerungen
selbst, hat aber weder Auswahl noch Hover: dieser Zustand liegt in der Anwendung
und in ihrem `Render`-Callback. Zwei Methoden melden ihn:

- `CellRect(i int) (r toolkit.Rect, ok bool)` ist das Rechteck der Zelle `i` in
  den LOKALEN Koordinaten des Gitters, `(0, 0)` ist die obere linke Ecke von
  `Bounds()`, auf den sichtbaren Bereich beschnitten. `ok` ist false für eine
  Zelle, die nicht im Modell liegt, aus dem Sichtbereich gescrollt ist oder wenn
  das Gitter noch keine nutzbare Größe hat (Breite oder Höhe null, oder Zellgröße null
  oder negativ).
- `MarkCellDirty(i int)` beschädigt nur das Rechteck dieser Zelle und meldet
  nichts für eine Zelle außerhalb des Sichtbereichs.

Wandert die Auswahl, melden Sie die verlassene und die erreichte Zelle:

```go
func selectCell(g *virtual.VirtualGrid[Photo], old, i int) {
	selected = i // Zustand der Anwendung, vom Render-Callback gelesen
	g.MarkCellDirty(old)
	g.MarkCellDirty(i)
}
```

`Render` darf nur innerhalb des Rechtecks `r` zeichnen, das es erhält: nur die
beschädigte Zelle wird neu gezeichnet. Seit Toolkit v0.453.0 beschneidet das
Gitter `Render` auf `r`, ein außerhalb von `r` gezeichneter Auswahlrahmen wird
also abgeschnitten. Ein Painter ohne Clipping setzt den Schnitt nicht durch,
und der Rahmen hinterlässt dann veraltete Pixel, wenn die Auswahl wandert.

Das Gitter bietet keine Zuordnung Punkt zu Zelle: für Hover berechnet die
Anwendung den Index selbst. Das Gitter legt `cols = Bounds().W / CellSize.W`
Spalten aus (mindestens 1), die Zeile folgt aus dem Scroll-Offset. Ein Punkt mit
`x >= cols*CellSize.W` liegt im Reststreifen rechts der letzten Spalte und
trifft keine Zelle, ebenso ein Index ab der Modelllänge. Ab v0.440.3 begrenzt
`SetBounds` den exportierten `ScrollOffset` anhand der neuen Grenzen, sodass eine
daraus berechnete Zeile nach einer Größenänderung mit `Draw` und `CellRect`
übereinstimmt. Bis v0.440.2 blieb das Feld unbegrenzt: Rufen Sie bei diesen
Versionen nach `SetBounds` und vor dem Hit-Test `g.ScrollTo(g.ScrollOffset)`
auf.

Ein Gitter, das schmaler als eine Zelle ist, legt eine Spalte aus, und `Draw`
beschneidet dann auf `Bounds()`, sofern der Painter Beschneiden unterstützt
(`painter.Clipper`), sodass Zeichnen und `CellRect` dieselben Pixel abdecken.

## Bekannte Grenzen {#known-limits}

Alle sind in go-widgets/toolkit#672 erfasst.

- **Überlagerungen werden auf das Widget beschnitten**, sofern es nicht
  [`PaintBounder`](#paint-outside-bounds) implementiert (ein allein verwendetes
  `ContextMenu` tut das nicht). Der Schaden eines
  Widgets wird auf `Bounds()` beschnitten; das Vervollständigungs-Popup des
  `CodeEditor` wird daher nur neu gezeichnet, solange es im Editor bleibt. Ein
  Popup, das über den Cursor geklappt wird oder höher als der Editor ist, wird
  außerhalb der Grenzen nicht gemeldet.
- **Eine Zuweisung von `VirtualGrid.Model` bewegt den Anker des Gitters
  nicht.** Das neue Modell wird neu gezeichnet, aber das Gitter behält das
  verankerte Element des alten, sodass die Ansicht bei der ersten Änderung des
  neuen Modells springen kann. Rufen Sie nach einer Zuweisung von `Model`
  `ScrollTo` auf. Ab v0.440.4 meldet dieser Aufruf (oder `SetBounds` oder
  `CheckFields`) das Gitter auch beim neuen Modell an: Es hört dessen
  Änderungen schon vor dem nächsten Zeichnen und die des alten nicht mehr; bis
  v0.440.3 tat das erst das nächste Zeichnen. Ab v0.440.3 braucht ein direktes Schreiben von `ScrollOffset`
  oder `CellSize` diesen Aufruf nicht: Das Gitter baut seinen Anker bei der
  nächsten Modelländerung aus diesen Feldern neu auf. Bis v0.440.2 rufen Sie
  `ScrollTo` auch nach solchen Schreibzugriffen auf.
- **Schreibzugriffe auf die meisten öffentlichen Felder werden nicht gemeldet.**
  Nur `Entry`, `ListBox`, `virtual.VirtualList`, `virtual.CardList` und
  `virtual.VirtualGrid` prüfen ihre Felder (siehe
  [Ein öffentliches Feld zuweisen](#assigning-a-public-field)); `Terminal` und
  `TerminalView` prüfen nur `Font`. Ein Feld eines
  anderen Widgets direkt zuzuweisen, etwa `TextView.ShowLineNumbers` oder
  `CodeEditor.Language`, zeichnet nichts neu; rufen Sie `MarkDirty()` oder
  `Scene.Invalidate` auf oder nutzen Sie den Setter, wo es einen gibt. Die Liste
  in #672 nennt jedes Feld je Widget.
- **Die Meldungen eines einzelnen Widgets in einem Frame werden zu einem
  einzigen Rechteck vereinigt.** Die Szene hält den Schaden verschiedener
  Widgets als getrennte Rechtecke und zeichnet jedes für sich neu, aber zwei weit
  auseinanderliegende Meldungen desselben Widgets (zwei `TerminalView`-Zellen,
  zwei `TextView`-Zeilen) zeichnen alles dazwischen neu.
- **Ein Painter, der nicht beschneiden kann**, lässt ein Glyph über seine Zelle
  hinausragen.
- **Ein `toolkit.OffsetSink{}` mit Nullwert ist „nicht gehostet“** (seit
  v0.432.1): `Damage` tut nichts, ebenso bei einem `Parent` von nil oder einem
  nil-Zeiger. Ein `Child` von nil unter einem gehosteten `Parent` zeichnet den
  ganzen Verbund neu. Ein nil-Wert einer Map oder Funktion wird nicht behandelt.
