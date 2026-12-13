---
title: "Selbstgemeldete Schäden"
linkTitle: "Selbstgemeldete Schäden"
weight: 46
description: "Ein Toolkit-Widget meldet der Szene mit Damager.MarkDirty, was es geändert hat, und Scene.Render zeichnet es ohne Invalidate des Aufrufers neu; SelfReportOracle testet das, und diese Seite listet, welche Widgets es tun und was noch fehlt."
tags: [rendering, toolkit, scene, testing]
---

Ein Widget kann der Szene melden, was es geändert hat, statt dass die Anwendung
nach jeder Änderung `Scene.Invalidate` aufruft. Die Funktion erschien in
toolkit v0.424.0 bis v0.429.0 (Entwurf: go-widgets/toolkit#662). Das nächste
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
| `Entry` | Tippen, Cursortasten, Fokus, `SetText`, ein gebundenes `Text()`, eine IME-Vorbearbeitung |
| `ListBox` | Auswahl, Scrollen, Fokus, die Drag-and-drop-Anzeige |
| `TextView` | Änderungen, Auswahl, Scrollen, Fokus, IME-Vorschau, Annotationen, Minimap-Markierungen, Schrift. Eine Cursorbewegung oder ein Blinken beschädigt nur die zwei Cursorzellen (die ganze Ansicht, wenn ein `RowBackground` gesetzt ist) |
| `CodeEditor` | die `TextView`-Menge, dazu Treffer-Hervorhebungen, das Band des aktuellen Treffers und das Vervollständigungs-Popup (öffnen, schließen, Auswahl, Scrollen, Aktualisieren). Eine Cursorbewegung zeichnet die ganze Ansicht neu, weil das Band der aktuellen Zeile wandert |
| `virtual.VirtualList` | Scrollen per Rad und per Programm sowie jede Änderung ihres Modells |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows` und das Rad sowie jede Änderung ihres Modells. Das Ersetzen eines Eintrags beschädigt nur dessen Zelle; Einfügen, Entfernen, Verschieben oder Zurücksetzen zeichnet das ganze Gitter neu. `MarkCellDirty(i)` meldet eine einzelne Zelle für Zustand, den die Anwendung hält (Auswahl, Hover) |
| `TerminalView` | eine Zelle pro Schreibvorgang; jedes Glyph wird auf seine Zelle beschnitten |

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
beschädigte Zelle wird neu gezeichnet, ein außerhalb von `r` gezeichneter
Auswahlrahmen hinterlässt also veraltete Pixel, wenn die Auswahl wandert.

Das Gitter bietet keine Zuordnung Punkt zu Zelle: für Hover berechnet die
Anwendung den Index selbst. Das Gitter legt `cols = Bounds().W / CellSize.W`
Spalten aus (mindestens 1), die Zeile folgt aus dem Scroll-Offset. Ein Punkt mit
`x >= cols*CellSize.W` liegt im Reststreifen rechts der letzten Spalte und
trifft keine Zelle, ebenso ein Index ab der Modelllänge. Der exportierte
`ScrollOffset` wird beim Ändern der Gittergröße nicht begrenzt, `Draw` nutzt
aber den begrenzten Wert: eine daraus berechnete Zeile kann nach dem Vergrößern
des Gitters falsch sein. Rufen Sie nach einer Größenänderung (`SetBounds`) vor dem
Hit-Test `g.ScrollTo(g.ScrollOffset)` auf: es begrenzt den Offset anhand der
aktuellen Grenzen.

Ein Gitter, das schmaler als eine Zelle ist, legt eine Spalte aus, und `Draw`
beschneidet dann auf `Bounds()`, sofern der Painter Beschneiden unterstützt
(`painter.Clipper`), sodass Zeichnen und `CellRect` dieselben Pixel abdecken.

## Bekannte Grenzen {#known-limits}

Alle sind in go-widgets/toolkit#672 erfasst.

- **Überlagerungen werden auf das Widget beschnitten.** Der Schaden eines
  Widgets wird auf `Bounds()` beschnitten; das Vervollständigungs-Popup des
  `CodeEditor` wird daher nur neu gezeichnet, solange es im Editor bleibt. Ein
  Popup, das über den Cursor geklappt wird oder höher als der Editor ist, wird
  außerhalb der Grenzen nicht gemeldet.
- **Felder von `VirtualGrid` werden nicht beobachtet.** Ein direktes Schreiben
  von `ScrollOffset`, `CellSize`, `Model` oder `Render` meldet nichts. Zum
  Scrollen rufen Sie `ScrollTo` auf, statt `ScrollOffset` zu schreiben:
  `MarkDirty()` zeichnet korrekt neu, lässt aber den privaten Scroll-Anker des
  Gitters veraltet, und die Ansicht kann bei der nächsten Modelländerung
  springen. Für `Model` oder `Render` genügt `MarkDirty()`. Nach einem Schreiben
  von `CellSize` rufen Sie `g.ScrollTo(g.ScrollOffset)` und dann `g.MarkDirty()`
  auf: `ScrollTo` synchronisiert den Anker, meldet bei unverändertem Wert aber
  nichts, daher bleibt `MarkDirty()` nötig. Ohne den `ScrollTo`-Aufruf kann die Scrollposition bei
  der nächsten Modelländerung springen (erfasst in
  [toolkit#672](https://github.com/go-widgets/toolkit/issues/672#issuecomment-7669083726)).
- **Schreibzugriffe auf öffentliche Felder werden nicht gemeldet.** Ein Feld
  direkt zuzuweisen, etwa `Entry.Placeholder`, `ListBox.Items`,
  `TextView.ShowLineNumbers`, `CodeEditor.Language` oder `VirtualList.Model`,
  zeichnet nichts neu; rufen Sie `Scene.Invalidate` auf oder nutzen Sie den
  Setter, wo es einen gibt. Die Liste in #672 nennt jedes Feld je Widget.
- **Die Meldungen eines einzelnen Widgets in einem Frame werden zu einem
  einzigen Rechteck vereinigt.** Die Szene hält den Schaden verschiedener
  Widgets als getrennte Rechtecke und zeichnet jedes für sich neu, aber zwei weit
  auseinanderliegende Meldungen desselben Widgets (zwei `TerminalView`-Zellen,
  zwei `TextView`-Zeilen) zeichnen alles dazwischen neu.
- **Ein Painter, der nicht beschneiden kann**, lässt ein Glyph über seine Zelle
  hinausragen.
- **Ein `toolkit.OffsetSink{}` mit Nullwert gerät in Panik**: `Parent` und
  `Child` sind beide erforderlich.
