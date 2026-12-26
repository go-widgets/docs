---
title: "Eine Anwendung und ihr Tray"
linkTitle: "Anwendung und Tray"
weight: 20
description: "go-widgets/application besitzt den Lebenszyklus oberhalb eines Fensters; go-widgets/tray setzt ein Symbol und ein Menü in die Menüleiste oder den Infobereich."
tags: [oberflächen, anwendung, tray]
---

## Die Anwendung {#the-application}

[`go-widgets/application`](https://github.com/go-widgets/application) ist die
Schicht oberhalb von [`window`]({{< relref "/surfaces/native-window.md" >}}): Sie öffnet
das Fenster, treibt seine Schleife, hängt ein Tray-Symbol an, sobald der erste Frame steht,
reicht das aktuelle Erscheinungsbild des Systems (dunkel oder hell, Akzentfarbe, Systemschrift)
an die Anwendung weiter, veröffentlicht den Barrierefreiheitsbaum und ruft `onReady` auf,
sobald der erste Frame auf dem Bildschirm ist.

```go
spec := application.Spec{
	Name:       "News Reader",
	Identifier: "com.example.reader",
	Version:    "1.0.0",
	Tray: func() *tray.Menu {
		return tray.NewMenu().Add(
			tray.Item("Refresh", refresh),
			tray.Item("Quit", quit),
		)
	},
}
cfg := application.Config{Title: "News Reader", Width: 1200, Height: 800}
err := application.Run(spec, cfg, handler, func() { log.Println("on screen") })
```

`handler` implementiert `Handler` – `Frame`, `Resize`, Maus-, Scroll- und Tastatur-
Ereignisse – und kann jede der optionalen Fähigkeiten implementieren: Erscheinungsbild,
Tastenkürzel, Klicks und Tasten mit Modifikatoren, Sekundärklick, Kontextmenüs,
Zwischenablage, Barrierefreiheit, native Bedienelemente. Die Schleife umhüllt den Handler nie;
sie macht für jede Fähigkeit eine Typzusicherung und beachtet die, die sie findet. Ein Test durchläuft
das Paket nach diesen Zusicherungen und schlägt fehl, wenn die Paketdokumentation
nicht jede einzelne nennt.

Ein Tray, das nicht angehängt werden kann, ist ein Fehler von `Run`, kein Schweigen:
`errors.Is(err, tray.ErrNoBackend)` sagt, warum. Eine Anwendung, die ihr
Fenster will, egal was mit dem Tray geschieht, lässt `Spec.Tray` auf nil und betreibt selbst
eines.

`Run` schließt sein Fenster, wenn die Schleife zurückkehrt, sodass das „Open" einer Tray-Anwendung
`Run` erneut aufrufen kann, um ein frisches Fenster zu bekommen. Für einen Host, der kein
Fenster ist – eine Desktop-Shell, ein Browser-Tab –, geben `Bind` und `BindScaled` eine
`*toolkit.Surface` zurück, die mit demselben Handler verdrahtet ist.

## Dem hellen oder dunklen Modus des Systems folgen {#light-and-dark}

Seit application v0.19.0 folgt ein Handler, der `ThemeSink` implementiert, dem
hellen oder dunklen Modus des Systems, ohne weitere Verdrahtung:

```go
func (v *View) UseTheme(t *toolkit.Theme) { v.theme = t } // in Frame mit v.theme zeichnen
```

`UseTheme` wird vor dem ersten Frame und bei jeder Änderung aufgerufen, immer
auf dem UI-Thread. Die Widgets werden nicht neu aufgebaut: Auswahl,
Bildlaufposition, Fokus und gerade bearbeiteter Text überstehen einen Wechsel,
und der nächste Frame wird vollständig dargestellt.

Um System / Hell / Dunkel anzubieten, geben Sie `Run` einen
`toolkit.ThemeManager` und rufen `SetMode` von beliebiger Stelle auf; das
Speichern der Wahl ist Sache der Anwendung.

```go
family, _ := toolkit.ThemeFamilyNamed("default")
themes := toolkit.NewThemeManager(family)
themes.SetMode(saved) // toolkit.ThemeSystem, ThemeLight oder ThemeDark
cfg := application.Config{Title: "App", Theme: themes}
```

Mit `OpenWindow` geöffnete Fenster teilen diesen Manager. `AppearanceSink`
(rohes Dunkel-Flag, Akzentfarbe und Systemschrift) ist unverändert; die
Akzentfarbe geht nicht in das Theme ein. Ein Host, der `Bind` verwendet, setzt
das Theme seines Handlers selbst.

| Backend | Systemmodus beim Start | folgt einem Wechsel zur Laufzeit |
|---|---|---|
| macOS | ja | ja |
| Windows | ja | ja |
| X11, Wayland, GTK4 | ja, wenn das XDG-Desktop-Portal einen angibt | ja (Portal wird neu gelesen, 500 ms Cache) |
| Browser-Tab | ja | ja |
| wasmbox-Client | ja, wenn der Compositor `color_scheme` sendet | ja |
| Android | ja, wenn der Host einen angibt | ja (der Wechsel zeichnet das Fenster neu) |

Ein System, das nichts angibt, wird nie als hell gelesen: Die Anwendung behält
den zuletzt vom System genannten Modus oder, wenn es nie einen gab, die Vorgabe
ihres Themes. `AppearanceSink` sieht das als `SystemAppearance.Unknown`. Unter
Linux fragt GTK4 das XDG-Desktop-Portal ab, eine Akzentfarbe außerhalb des
Bereichs 0 bis 1 gilt als nicht gesetzt, und ein vom Portal nicht beantworteter
Lesevorgang behält den letzten Wert.

Die Tabelle beschreibt application v0.21.0, das go-widgets/window v0.116.0 und
go-widgets/android v0.18.1 verlangt. v0.19.0 folgte unter macOS, Windows, X11
und Wayland; v0.20.0 brachte GTK4, den Browser-Tab und wasmbox hinzu; Android
folgt seit v0.21.0. Unter Linux bedeutet die Antwort `NotFound` des Portals, dass die Einstellung nicht
gesetzt ist, ein verlorener Sitzungsbus wird höchstens einmal in 10 s neu
angewählt, das Portalsignal `SettingChanged` wird abonniert (davon ausgelöste
Lesevorgänge erfolgen höchstens einmal je 500 ms), und `dbus-launch` wird nie
gestartet.

Unter Android gibt der Java-Host der APK den Modus an. Bauen Sie ihn daher aus
derselben `go-widgets/android`-Version, die `go.mod` verlangt: Ein Host aus der
Zeit vor android v0.17.0 gibt keinen an. Eine Akzentfarbe und eine
Systemschrift gibt es dort nicht. Die Ränder unter den Systemleisten und der
Tastatur werden mit demselben Theme gezeichnet, das `UseTheme` erhält, oder mit
dem des `Config.Theme`-Managers, auch bei erzwungenem Hell oder Dunkel.

Bekannte Einschränkung: Unter Android behält eine Anwendung ohne `ThemeSink` und
ohne `Config.Theme` dunkle Ränder. Implementieren Sie `ThemeSink` oder setzen
Sie `Config.Theme`.

Nicht überprüft: ein echtes Desktop-Portal, ein echtes Android-Gerät oder ein
Themenwechsel zur Laufzeit auf einem laufenden Desktop.

## Die Menüleiste {#menu-bar}

`application.Config.Menu` nimmt dasselbe `tray.Menu` wie ein Tray-Symbol und
installiert es als Menüleiste der Anwendung; `application.SetMenu` ändert sie
später, aus jeder Goroutine, und installiert sie nur neu, wenn sich das Menü
geändert hat. `tray.EditMenu()` ist das Standardmenü Bearbeiten (Widerrufen,
Ausschneiden, Kopieren, Einsetzen, Alles auswählen).

- macOS: das Menü am oberen Bildschirmrand, das Anwendungsmenü zuerst.
- Windows: die Menüleiste des Fensters; Tastenkürzel erscheinen als Text.
- GTK 4: eine `GtkPopoverMenuBar` über dem Fensterinhalt; Tastenkürzel sind
  fensterweite Shortcuts, die Vorrang vor dem Inhalt haben.
- X11, Wayland, wasm und Android: `window.ErrNotSupported`, von `Run` ignoriert.

## Ein zweites Fenster {#second-window}

`application.OpenWindow(cfg, handler)` öffnet ein weiteres Fenster der
laufenden Anwendung mit eigenem Handler und gibt ein `*Window` zurück. Der
Aufruf gehört in den UI-Thread (etwa ein Klick-Handler); vor dem ersten
Fenster von `Run` antwortet er `ErrNoWindow`, auf einem Backend ohne diese
Fähigkeit `ErrNotSupported`.

```go
w, err := application.OpenWindow(
	application.WindowConfig{Title: "Server hinzufügen", Width: 420, Height: 320},
	newAddServerForm(),
)
if err == nil {
	w.OnClose(func() { log.Println("Formular geschlossen") })
}
```

`(*Window).Close` schließt es, `Raise` holt es nach vorn (`ErrNoWindow`, wenn
es geschlossen ist) und `OnClose` registriert einen Rückruf, der sofort läuft,
wenn das Fenster schon weg ist. Ein zweites Fenster zu schließen lässt das
erste weiterlaufen; schließt man das erste, schließen die anderen mit. Der
Handler erhält dieselben Dienste für Erscheinungsbild, Zwischenablage und
Neuzeichnen wie der Haupt-Handler. Darunter liegt
`window.OpenChild(parent, cfg, root, onClose)`, eine optionale Fähigkeit der
Backends Cocoa, GTK 4 und Win32; X11, Wayland, wasm und Android antworten
`window.ErrNotSupported`. Eltern- und Modalbeziehungen gibt es nicht.

## Barrierefreiheit gezeichneter Widgets {#painted-accessibility}

Ein Handler, der eigene [Toolkit]({{< relref "/rendering/toolkit.md#accessibility" >}})-Widgets
zeichnet, ist für die Zugänglichkeitsschicht der Plattform ein einziges
undurchsichtiges Rechteck, sofern er nicht `Accessible` implementiert.
`application.A11yElementsOf(root)` erzeugt diese Beschreibung aus dem
Widget-Baum (Rolle, Beschriftung, Wert und Grenzen jedes Widgets, höchstens
`MaxA11yElements` = 1000):

```go
func (v *View) A11yElements() []application.A11yElement {
	return application.A11yElementsOf(v.root)
}
```

Unter macOS erscheinen die gezeichneten Schaltflächen dann im AX-Baum als
`AXButton` mit ihrer Beschriftung, und `AXPress` darauf ist ein Klick; die
nativen Steuerelemente, die der Handler einbettet, bleiben daneben im Baum. Die
Back-Ends für Windows (UI Automation) und Linux (AT-SPI) verwenden dieselbe
Beschreibung. Ein deaktiviertes Widget wird als
`A11yElement.Disabled` veröffentlicht: `AXEnabled` ist unter macOS false,
`IsEnabled` ist in UI Automation false, und das AT-SPI-Objekt verliert die
Zustände `ENABLED` und `SENSITIVE` (ein `StateChanged`-Signal meldet die
Änderung). Die Windows-Brücke lehnt weiterhin Element-Rechtecke ab.

## Das Tray {#the-tray}

Ein Tray-Symbol ist Betriebssystemintegration, kein gezeichnetes Widget, deshalb
steuert [`go-widgets/tray`](https://github.com/go-widgets/tray) die eigene API jeder Plattform,
weiterhin mit `CGO_ENABLED=0`:

| Plattform | API | Über |
|---|---|---|
| macOS | `NSStatusItem`, `NSMenu` | purego und die Objective-C-Runtime |
| Windows | `Shell_NotifyIcon`, `TrackPopupMenu` | `golang.org/x/sys/windows` |
| Linux | `StatusNotifierItem`, `com.canonical.dbusmenu` | DBus, in Go |

```go
menu := tray.NewMenu().Add(
	tray.Item("Open", open),
	tray.Checkbox("Notifications", true, setNotify),
	tray.SubMenu("Recent", tray.NewMenu().Add(tray.Item("file.txt", nil))),
	tray.Separator(),
	tray.Item("Quit", func() { t.Quit() }),
)
t := tray.New(iconPNG).SetTooltip("My App").SetMenu(menu)
t.Run() // blocks on the platform's loop until Quit
```

Ein Programm, das bereits die Schleife eines Fensters betreibt, kann `Run` seinen Hauptthread nicht überlassen:
`Attach` zeigt dasselbe Symbol an und kehrt zurück, und `Quit` entfernt es wieder.

Die nativen Back-Ends sind standardmäßig aktiv; es gibt kein Build-Tag, an das man denken müsste.
Auf einer Plattform ohne Back-End gibt `Run` `ErrNoBackend` zurück – der Unterschied
zwischen „hier gibt es kein Tray" und einem Tray, das stillschweigend nichts tut. Ein Test
oder ein Headless-Dienst übergibt `WithBackend(tray.NewHeadless())`.

### Benachrichtigungen

`(*Tray).Notify(tray.Notification{Title, Body, OnClick})` löst eine native Systembenachrichtigung aus: UNUserNotificationCenter unter macOS, `org.freedesktop.Notifications` unter Linux, ein Shell_NotifyIcon-Ballon unter Windows. Der Titel hat höchstens 63 Runen und der Text 255 (`MaxNotificationTitle`, `MaxNotificationBody`); ein leerer Titel ergibt `ErrEmptyTitle`. Die Fehler benennen die Ursache: `ErrNoNotifier` (kein Back-End), `ErrNotRunning`, `ErrNotBundled` (macOS liefert nur für ein App-Bundle) und `ErrNotAuthorized` (der Benutzer hat abgelehnt). `tray.NewHeadless()` hält in `Headless.Notified` fest, was gesendet wurde, für Tests.

## Die Notch {#the-notch}

Auf einem MacBook mit Notch können sich mehrere Anwendungen sie über den
Daemon [notchd](https://github.com/go-macos/notchd) teilen: Jede zeigt auf
beiden Seiten ein *Ohr* (ein Symbol und einen kurzen Text), löst eine
Benachrichtigung aus oder bittet den Nutzer, aus einem Menü zu wählen.
[`go-widgets/notch`](https://github.com/go-widgets/notch) ist die
go-widgets-Seite, ein Client dieses Daemons und keine Zeichenfläche, als
View-Model. Es ist ein eigenes Modul und nicht Teil von `tray`, weil es
connect-go und Protobuf braucht, die ein Tray-Backend pro Betriebssystem nicht
mitbringen soll.

```go
q := mvvm.NewQueue(wake) // wake: ask the UI loop for a frame
m, _ := notch.New(notch.Config{App: "My App", Queue: q})
m.OnMenu(func(path []string) { /* the user's choice, on the UI goroutine */ })
_ = m.SetEar(notch.Left, notch.Ear{Icon: notch.Symbol("bolt.fill"), Text: "42%"})
_ = m.Start() // never blocks: dials, registers, reconnects when notchd restarts
defer m.Close()

if err := m.Notify(notch.Notification{Text: "Build finished", Duration: 3 * time.Second}, nil); errors.Is(err, notch.ErrUnavailable) {
	// not attached yet: retry when Status becomes Attached
}

// each frame, on the UI goroutine:
q.Drain()
```

`Start` kehrt zurück, bevor die Sitzung angebunden ist: Ein `Notify` direkt
danach antwortet mit `ErrUnavailable`; senden Sie es erneut, sobald `Status` zu
`Attached` wird.

`Status`, `Reason`, `Left`, `Right`, `Evicted` und `LastError` sind
Observables, an die man bindet. Was außerhalb der UI-Goroutine geschieht, kehrt
über die `mvvm.Queue` zurück, die Sie übergeben und die in jedem Frame geleert
wird, sodass ein Handler dort läuft, wo die Widgets leben.

Ohne Notch (jedes andere Betriebssystem, sofern kein Socket konfiguriert ist)
oder ohne laufendes notchd ist der Status `Unavailable` mit einem Grund:
`Notify` und `ShowMenu` liefern einen Fehler, gesetzte Ohren werden gemerkt,
bis notchd erscheint, nichts hängt und nichts gerät in Panik. Text- und
Symbolgrößen werden gegen die Grenzen von notchd geprüft, bevor etwas gesendet
wird. Tests verwenden ein falsches notchd über einen temporären Unix-Socket; ein
`-tags live`-Test spricht mit dem installierten Daemon.

## Native Dialoge

`application.OpenFile`, `SaveFile`, `Alert` und `Confirm` zeigen die eigenen Dialoge der Plattform: NSOpenPanel, NSSavePanel und NSAlert unter macOS, GtkFileDialog und GtkAlertDialog (GTK 4.10 oder neuer) unter GTK, IFileDialog und TaskDialog unter Windows.

```go
err := application.OpenFile(application.OpenOptions{
    Title: "Öffnen", Multiple: true,
    Filters: []application.Filter{{Name: "Bilder", Extensions: []string{"png", "jpg"}}},
}, func(r application.OpenResult) { /* r.Paths oder r.Err == application.ErrCancelled */ })
```

Der Aufruf kehrt sofort zurück und ist aus jeder Goroutine sicher; die Rückruffunktion läuft genau einmal in einer eigenen Goroutine, nie im UI-Thread, und wird nicht aufgerufen, wenn der Aufruf selbst einen Fehler liefert. `ErrNoWindow` kommt zurück, bevor `Run` das Fenster geöffnet hat, `ErrNotSupported` bei einem Back-End ohne native Dialoge (X11, Wayland, wasm) und `ErrInvalidDialog` bei überschrittener Grenze, einem NUL-Byte oder Text, der kein UTF-8 ist. Pfade werden so zurückgegeben, wie die Plattform sie liefert, nie aufgelöst.

## Einen Link öffnen

`application.OpenURL(rawURL)` öffnet eine `http`- oder `https`-URL im Browser des Benutzers: NSWorkspace unter macOS, ShellExecuteW unter Windows, das OpenURI-Portal und danach `xdg-open` unter Linux. Die URL braucht einen Host, einen Port (falls vorhanden) zwischen 1 und 65535 und höchstens 8 KiB; alles andere wird mit `ErrURLScheme` oder `ErrURLInvalid` abgelehnt, und eine Plattform ohne Launcher liefert `ErrOpenURLUnsupported`.
