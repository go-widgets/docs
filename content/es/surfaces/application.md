---
title: "Una aplicación y su bandeja"
linkTitle: "Aplicación y bandeja"
weight: 20
description: "go-widgets/application gestiona el ciclo de vida por encima de una ventana; go-widgets/tray coloca un icono y un menú en la barra de menús o en el área de notificación."
tags: [superficies, aplicación, bandeja]
---

## La aplicación {#the-application}

[`go-widgets/application`](https://github.com/go-widgets/application) es la
capa situada por encima de [`window`]({{< relref "/surfaces/native-window.md" >}}):
abre la ventana, hace girar su bucle, coloca un icono en la bandeja en cuanto
el primer fotograma está listo, pasa a la aplicación la apariencia del sistema
en vivo (oscura o clara, color de acento, fuente del sistema), publica el árbol
de accesibilidad y llama a `onReady` en cuanto el primer fotograma está en
pantalla.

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

`handler` implementa `Handler` —`Frame`, `Resize`, eventos de ratón, de
desplazamiento y de teclado— y puede implementar cualquiera de las capacidades
opcionales: apariencia, atajos, clics y teclas con modificadores, clic
secundario, menús contextuales, portapapeles, accesibilidad, controles nativos.
El bucle nunca envuelve el manejador; hace una aserción de tipo para cada
capacidad y respeta las que encuentra. Una prueba recorre el paquete en busca de
esas aserciones y falla si la documentación del paquete no las nombra todas.

Una bandeja que no puede colocarse es un error de `Run`, no un silencio:
`errors.Is(err, tray.ErrNoBackend)` dice por qué. Una aplicación que quiere su
ventana pase lo que pase con la bandeja deja `Spec.Tray` a nil y ejecuta una
por su cuenta.

`Run` cierra su ventana cuando el bucle termina, de modo que el «Open» de una
aplicación de bandeja puede volver a llamar a `Run` para obtener una ventana
nueva. Para un host que no es una ventana —un shell de escritorio, una pestaña
del navegador—, `Bind` y `BindScaled` devuelven un `*toolkit.Surface`
conectado al mismo manejador.

## Seguir el modo claro u oscuro del sistema {#light-and-dark}

Desde application v0.19.0, un handler que implementa `ThemeSink` sigue el modo
claro u oscuro del sistema, sin nada más que conectar:

```go
func (v *View) UseTheme(t *toolkit.Theme) { v.theme = t } // dibujar con v.theme en Frame
```

`UseTheme` se llama antes del primer fotograma y en cada cambio, siempre en el
hilo de la interfaz. Los widgets no se reconstruyen, así que la selección, el
desplazamiento, el foco y el texto en edición sobreviven a un cambio, y el
fotograma siguiente se presenta entero.

Para ofrecer Sistema / Claro / Oscuro, pase a `Run` un `toolkit.ThemeManager` y
llame a `SetMode` desde cualquier sitio; guardar la elección corresponde a la
aplicación.

```go
family, _ := toolkit.ThemeFamilyNamed("default")
themes := toolkit.NewThemeManager(family)
themes.SetMode(saved) // toolkit.ThemeSystem, ThemeLight o ThemeDark
cfg := application.Config{Title: "App", Theme: themes}
```

Las ventanas abiertas con `OpenWindow` comparten ese gestor. `AppearanceSink`
(el indicador oscuro en bruto, el color de acento y la fuente del sistema) no
cambia; el color de acento no se incorpora al tema. Un anfitrión que use `Bind`
aplica él mismo el tema a su handler.

| back-end | modo del sistema al arrancar | sigue un cambio en vivo |
|---|---|---|
| macOS | sí | sí |
| Windows | sí | sí |
| X11, Wayland, GTK4 | sí, cuando el portal de escritorio XDG indica uno | sí (relectura del portal, caché de 500 ms) |
| pestaña del navegador | sí | sí |
| cliente wasmbox | sí, cuando el compositor envía `color_scheme` | sí |
| Android | sí, cuando el host lo indica | sí (el cambio repinta la ventana) |

Un sistema que no dice nada nunca se interpreta como claro: la aplicación
conserva el último modo indicado por el sistema, o el predeterminado de su tema
si nunca hubo ninguno. `AppearanceSink` lo ve como `SystemAppearance.Unknown`.
En Linux, GTK4 consulta el portal de escritorio XDG, un color de acento fuera
del intervalo de 0 a 1 cuenta como no definido, y una lectura a la que el portal
no responde conserva el último valor.

La tabla describe application v0.21.0, que requiere go-widgets/window v0.116.0 y
go-widgets/android v0.18.1. v0.19.0 seguía el sistema en macOS, Windows, X11 y
Wayland; v0.20.0 añadió GTK4, la pestaña del navegador y wasmbox; Android lo
sigue desde v0.21.0. En Linux, que el portal responda `NotFound` significa que el ajuste no está
definido, un bus de sesión perdido se vuelve a marcar como máximo una vez cada
10 s, se suscribe la señal `SettingChanged` del portal (las lecturas que provoca
se hacen como máximo una vez cada 500 ms) y `dbus-launch` no se inicia nunca.

En Android es el host Java del APK el que indica el modo, así que compílelo con
la misma versión de `go-widgets/android` que requiere `go.mod`: un host anterior
a android v0.17.0 no indica ninguno. Allí no hay color de acento ni fuente del
sistema. Los márgenes bajo las barras del sistema y el teclado se pintan con el
mismo tema que recibe `UseTheme`, o con el del gestor de `Config.Theme`,
incluidos los modos claro y oscuro forzados.

Limitación conocida: en Android, una aplicación sin `ThemeSink` ni
`Config.Theme` conserva márgenes oscuros. Implemente `ThemeSink` o defina
`Config.Theme`.

Sin verificar: un portal de escritorio real, un dispositivo Android real ni un
cambio de tema en vivo en un escritorio en marcha.

## La barra de menús {#menu-bar}

`application.Config.Menu` recibe el mismo `tray.Menu` que un icono de bandeja y
lo instala como barra de menús de la aplicación; `application.SetMenu` la
cambia después, desde cualquier goroutine, y solo la reinstala si el menú
cambió. `tray.EditMenu()` es el menú Edición estándar (Deshacer, Cortar,
Copiar, Pegar, Seleccionar todo).

- macOS: el menú en la parte superior de la pantalla, con el menú de la aplicación primero.
- Windows: la barra de menús de la ventana; los atajos se muestran como texto.
- GTK 4: un `GtkPopoverMenuBar` sobre el contenido de la ventana; los atajos son
  accesos directos de toda la ventana y tienen prioridad sobre el contenido.
- X11, Wayland, wasm y Android: `window.ErrNotSupported`, ignorado por `Run`.

## Una segunda ventana {#second-window}

`application.OpenWindow(cfg, handler)` abre otra ventana de la aplicación en
marcha, con su propio handler, y devuelve un `*Window`. Llámela desde el hilo
de la interfaz (un manejador de clic, por ejemplo); responde `ErrNoWindow`
antes de que `Run` abra la primera ventana y `ErrNotSupported` en un back-end
que no puede.

```go
w, err := application.OpenWindow(
	application.WindowConfig{Title: "Añadir servidor", Width: 420, Height: 320},
	newAddServerForm(),
)
if err == nil {
	w.OnClose(func() { log.Println("formulario cerrado") })
}
```

`(*Window).Close` la cierra, `Raise` la trae al frente (`ErrNoWindow` una vez
cerrada) y `OnClose` registra una llamada que se ejecuta de inmediato si la
ventana ya no existe. Cerrar una ventana secundaria deja en marcha la primera;
cerrar la primera cierra las demás. El handler recibe los mismos servicios de
apariencia, portapapeles y repintado que el principal. La capa inferior es
`window.OpenChild(parent, cfg, root, onClose)`, una capacidad opcional de los
back-ends Cocoa, GTK 4 y Win32; X11, Wayland, wasm y Android responden
`window.ErrNotSupported`. No se ofrecen relaciones de padre ni modales.

## Accesibilidad de los widgets dibujados {#painted-accessibility}

Un manejador que dibuja sus propios widgets del
[toolkit]({{< relref "/rendering/toolkit.md#accessibility" >}}) es un único
rectángulo opaco para la capa de accesibilidad de la plataforma, salvo que
implemente `Accessible`. `application.A11yElementsOf(root)` construye esa
descripción a partir del árbol de widgets (rol, etiqueta, valor y límites de
cada widget, como máximo `MaxA11yElements` = 1000):

```go
func (v *View) A11yElements() []application.A11yElement {
	return application.A11yElementsOf(v.root)
}
```

En macOS, los botones dibujados aparecen entonces en el árbol AX como
`AXButton` con su etiqueta, y `AXPress` sobre uno equivale a un clic; los
controles nativos que el manejador incrusta siguen en el árbol a su lado. Los
back-ends de Windows (UI Automation) y Linux (AT-SPI) consumen la misma
descripción. Un widget deshabilitado se publica como
`A11yElement.Disabled`: `AXEnabled` es false en macOS, `IsEnabled` es false en
UI Automation, y el objeto AT-SPI pierde los estados `ENABLED` y `SENSITIVE`
(una señal `StateChanged` anuncia el cambio). El puente de Windows sigue
rechazando los rectángulos de elementos.

## La bandeja {#the-tray}

Un icono de bandeja es integración con el sistema operativo, no un widget
pintado, así que [`go-widgets/tray`](https://github.com/go-widgets/tray) usa la
API propia de cada plataforma, siempre con `CGO_ENABLED=0`:

| Plataforma | API | A través de |
|---|---|---|
| macOS | `NSStatusItem`, `NSMenu` | purego y el runtime de Objective-C |
| Windows | `Shell_NotifyIcon`, `TrackPopupMenu` | `golang.org/x/sys/windows` |
| Linux | `StatusNotifierItem`, `com.canonical.dbusmenu` | DBus, en Go |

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

Un programa que ya ejecuta el bucle de una ventana no puede ceder a `Run` su
hilo principal: `Attach` coloca el mismo icono y retorna, y `Quit` lo retira.

Los backends nativos están activados por defecto; no hay ninguna etiqueta de
compilación que recordar. En una plataforma sin ninguno, `Run` devuelve
`ErrNoBackend`: la diferencia entre «aquí no hay bandeja» y una bandeja que en
silencio no hace nada. Una prueba o un servicio sin interfaz pasa
`WithBackend(tray.NewHeadless())`.

### Notificaciones

`(*Tray).Notify(tray.Notification{Title, Body, OnClick})` lanza una notificación nativa del sistema: UNUserNotificationCenter en macOS, `org.freedesktop.Notifications` en Linux, un globo de Shell_NotifyIcon en Windows. El título tiene como máximo 63 runas y el cuerpo 255 (`MaxNotificationTitle`, `MaxNotificationBody`); un título vacío da `ErrEmptyTitle`. Los errores nombran la causa: `ErrNoNotifier` (sin back-end), `ErrNotRunning`, `ErrNotBundled` (macOS solo entrega para un paquete de aplicación) y `ErrNotAuthorized` (el usuario la rechazó). `tray.NewHeadless()` registra lo enviado en `Headless.Notified`, para las pruebas.

## El notch {#the-notch}

En un MacBook con notch, varias aplicaciones pueden compartirlo a través del
demonio [notchd](https://github.com/go-macos/notchd): cada una muestra una
*oreja* (un icono y un texto corto) a cada lado, lanza una notificación o pide
al usuario que elija en un menú.
[`go-widgets/notch`](https://github.com/go-widgets/notch) es el lado de
go-widgets: un cliente de ese demonio y no una superficie de dibujo, como
view-model. Es un módulo aparte, no parte de `tray`, porque necesita connect-go
y protobuf, que un back-end de bandeja por sistema operativo no debería cargar.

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

`Start` devuelve el control antes de que la sesión esté conectada, así que un
`Notify` justo después responde `ErrUnavailable`; vuelva a enviarlo cuando
`Status` pase a `Attached`.

`Status`, `Reason`, `Left`, `Right`, `Evicted` y `LastError` son observables a
los que enlazar. Lo que ocurre fuera de la goroutine de la interfaz vuelve por
la `mvvm.Queue` que usted pasa, vaciada en cada fotograma, de modo que un
manejador se ejecuta donde viven los widgets.

Sin notch (cualquier otro sistema operativo, salvo que se configure un socket)
o sin notchd en ejecución, el estado es `Unavailable` con un motivo: `Notify` y
`ShowMenu` devuelven un error, las orejas que establezca se recuerdan hasta que
aparezca notchd, nada se cuelga y nada entra en pánico. Los tamaños de texto e
icono se comprueban contra los límites de notchd antes de enviar nada. Las
pruebas usan un notchd falso sobre un socket Unix temporal; una prueba
`-tags live` habla con el demonio instalado.

## Diálogos nativos

`application.OpenFile`, `SaveFile`, `Alert` y `Confirm` muestran los diálogos propios de la plataforma: NSOpenPanel, NSSavePanel y NSAlert en macOS, GtkFileDialog y GtkAlertDialog (GTK 4.10 o posterior) en GTK, IFileDialog y TaskDialog en Windows.

```go
err := application.OpenFile(application.OpenOptions{
    Title: "Abrir", Multiple: true,
    Filters: []application.Filter{{Name: "Imágenes", Extensions: []string{"png", "jpg"}}},
}, func(r application.OpenResult) { /* r.Paths, o r.Err == application.ErrCancelled */ })
```

La llamada vuelve de inmediato y es segura desde cualquier goroutine; la función de retorno se ejecuta exactamente una vez en su propia goroutine, nunca en el hilo de la interfaz, y no se llama si la propia llamada devuelve un error. `ErrNoWindow` se devuelve antes de que `Run` abra la ventana, `ErrNotSupported` en un back-end sin diálogos nativos (X11, Wayland, wasm) y `ErrInvalidDialog` por un límite superado, un byte NUL o un texto que no es UTF-8. Las rutas se devuelven tal como las da la plataforma, nunca resueltas.

## Abrir un enlace

`application.OpenURL(rawURL)` abre una URL `http` o `https` en el navegador del usuario: NSWorkspace en macOS, ShellExecuteW en Windows, el portal OpenURI y luego `xdg-open` en Linux. La URL necesita un host, un puerto (si lo hay) entre 1 y 65535 y como máximo 8 KiB; cualquier otra cosa se rechaza con `ErrURLScheme` o `ErrURLInvalid`, y una plataforma sin lanzador devuelve `ErrOpenURLUnsupported`.
