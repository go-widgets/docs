---
title: "Une application et son icône de zone de notification"
linkTitle: "Application et zone de notification"
weight: 20
description: "go-widgets/application gère le cycle de vie au-dessus d'une fenêtre ; go-widgets/tray place une icône et un menu dans la barre des menus ou la zone de notification."
tags: [surfaces, application, zone de notification]
---

## L'application {#the-application}

[`go-widgets/application`](https://github.com/go-widgets/application) est la
couche au-dessus de [`window`]({{< relref "/surfaces/native-window.md" >}}) : elle ouvre
la fenêtre, pilote sa boucle, attache une icône de zone de notification une fois la première image affichée,
transmet à l'application l'apparence du système en direct (sombre ou claire, couleur d'accent, police système),
publie l'arbre d'accessibilité, et appelle `onReady`
une fois la première image à l'écran.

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

`handler` implémente `Handler` — `Frame`, `Resize`, les événements de souris, de défilement et de
clavier — et peut implémenter n'importe laquelle des capacités optionnelles : apparence,
raccourcis, clics et touches avec modificateurs, clic secondaire, menus contextuels,
presse-papiers, accessibilité, contrôles natifs. La boucle n'enveloppe jamais le handler ;
elle fait une assertion de type pour chaque capacité et honore celles qu'elle trouve. Un test parcourt
le paquet à la recherche de ces assertions et échoue si la documentation du paquet ne
les nomme pas toutes.

Une icône de zone de notification qui ne peut pas être attachée est une erreur de `Run`, pas un silence :
`errors.Is(err, tray.ErrNoBackend)` dit pourquoi. Une application qui veut sa
fenêtre quoi qu'il arrive à l'icône laisse `Spec.Tray` à nil et en lance une
elle-même.

`Run` ferme sa fenêtre quand la boucle se termine, si bien que l'« Open » d'une application
de zone de notification peut rappeler `Run` pour une nouvelle fenêtre. Pour un hôte qui n'est pas une
fenêtre — un shell de bureau, un onglet de navigateur — `Bind` et `BindScaled` renvoient une
`*toolkit.Surface` branchée sur le même handler.

## Suivre le mode clair ou sombre du système {#light-and-dark}

Depuis application v0.19.0, un handler qui implémente `ThemeSink` suit le mode
clair ou sombre du système, sans autre branchement :

```go
func (v *View) UseTheme(t *toolkit.Theme) { v.theme = t } // dessiner avec v.theme dans Frame
```

`UseTheme` est appelée avant la première image puis à chaque changement,
toujours sur le fil d'exécution de l'interface. Les widgets ne sont pas
reconstruits : la sélection, le défilement, le focus et le texte en cours de
saisie survivent à une bascule, et l'image suivante est présentée en entier.

Pour proposer Système / Clair / Sombre, donnez à `Run` un
`toolkit.ThemeManager` et appelez `SetMode` depuis n'importe où ; l'application
se charge d'enregistrer le choix.

```go
family, _ := toolkit.ThemeFamilyNamed("default")
themes := toolkit.NewThemeManager(family)
themes.SetMode(saved) // toolkit.ThemeSystem, ThemeLight ou ThemeDark
cfg := application.Config{Title: "App", Theme: themes}
```

Les fenêtres ouvertes avec `OpenWindow` partagent ce gestionnaire.
`AppearanceSink` (indicateur sombre brut, couleur d'accent et police système)
est inchangée ; la couleur d'accent n'est pas intégrée au thème. Un hôte qui
utilise `Bind` applique lui-même le thème à son handler.

| back-end | mode du système au démarrage | suit une bascule en direct |
|---|---|---|
| macOS | oui | oui |
| Windows | oui | oui |
| X11, Wayland, GTK4 | oui, quand le portail de bureau XDG en indique un | oui (relecture du portail, cache de 500 ms) |
| onglet de navigateur | oui | oui |
| client wasmbox | oui, quand le compositeur envoie `color_scheme` | oui |
| Android | oui, quand l'hôte l'annonce | oui (la bascule repeint la fenêtre) |

Un système qui ne dit rien n'est jamais lu comme clair : l'application garde le
dernier mode indiqué par le système, ou le mode par défaut de son thème s'il n'y
en a jamais eu. `AppearanceSink` le voit comme `SystemAppearance.Unknown`. Sous
Linux, GTK4 interroge le portail de bureau XDG, une couleur d'accent hors de
l'intervalle 0 à 1 compte comme non définie, et une lecture à laquelle le
portail ne répond pas conserve la dernière valeur.

Le tableau décrit application v0.21.0, qui exige go-widgets/window v0.116.0 et
go-widgets/android v0.18.1. v0.19.0 suivait sous macOS, Windows, X11 et
Wayland ; v0.20.0 a ajouté GTK4, l'onglet de navigateur et wasmbox ; Android
suit depuis v0.21.0. Sous Linux, une réponse `NotFound` du portail signifie que le réglage n'est pas défini, un bus
de session perdu est recontacté au plus une fois toutes les 10 s, le signal
`SettingChanged` du portail est écouté (les lectures qu'il déclenche ont lieu au
plus une fois toutes les 500 ms) et `dbus-launch` n'est jamais lancé.

Sous Android, c'est l'hôte Java de l'APK qui annonce le mode : construisez-le à
partir de la même version de `go-widgets/android` que celle qu'exige `go.mod`,
un hôte antérieur à android v0.17.0 n'en annonce aucun. Il n'y a là ni couleur
d'accent ni police système. Les marges sous les barres système et le clavier
sont peintes avec le même thème que celui reçu par `UseTheme`, ou avec celui du
gestionnaire `Config.Theme`, modes clair et sombre forcés compris.

Limite connue : sous Android, une application sans `ThemeSink` ni `Config.Theme`
garde des marges sombres. Implémentez `ThemeSink` ou définissez `Config.Theme`.

Non vérifié : un portail de bureau réel, un appareil Android réel, ni une
bascule de thème en direct sur un bureau en fonctionnement.

## La barre de menus {#menu-bar}

`application.Config.Menu` prend le même `tray.Menu` qu'une icône de zone de
notification et l'installe comme barre de menus de l'application ;
`application.SetMenu` la change ensuite, depuis n'importe quelle goroutine, et
ne la réinstalle que si le menu a changé. `tray.EditMenu()` est le menu Édition
standard (Annuler, Couper, Copier, Coller, Tout sélectionner).

- macOS : le menu en haut de l'écran, menu de l'application en premier.
- Windows : la barre de menus de la fenêtre ; les raccourcis sont affichés en texte.
- GTK 4 : une `GtkPopoverMenuBar` au-dessus du contenu de la fenêtre ; les
  raccourcis sont des raccourcis de toute la fenêtre, prioritaires sur le contenu.
- X11, Wayland, wasm et Android : `window.ErrNotSupported`, ignoré par `Run`.

## Une seconde fenêtre {#second-window}

`application.OpenWindow(cfg, handler)` ouvre une autre fenêtre de
l'application en cours, avec son propre handler, et renvoie un `*Window`.
Appelez-la depuis le fil de l'interface (un gestionnaire de clic, par
exemple) ; elle répond `ErrNoWindow` avant que `Run` n'ait ouvert la première
fenêtre et `ErrNotSupported` sur un back-end qui ne le peut pas.

```go
w, err := application.OpenWindow(
	application.WindowConfig{Title: "Ajouter un serveur", Width: 420, Height: 320},
	newAddServerForm(),
)
if err == nil {
	w.OnClose(func() { log.Println("formulaire fermé") })
}
```

`(*Window).Close` la ferme, `Raise` la ramène au premier plan (`ErrNoWindow`
une fois fermée) et `OnClose` enregistre un rappel, exécuté aussitôt si la
fenêtre a déjà disparu. Fermer une fenêtre secondaire laisse la première en
marche ; fermer la première ferme les autres. Le handler reçoit les mêmes
services d'apparence, de presse-papiers et de repaint que le principal. La
couche inférieure est `window.OpenChild(parent, cfg, root, onClose)`, une
capacité optionnelle des back-ends Cocoa, GTK 4 et Win32 ; X11, Wayland, wasm
et Android répondent `window.ErrNotSupported`. Les relations parent et modale
ne sont pas proposées.

## Accessibilité des widgets dessinés {#painted-accessibility}

Un gestionnaire qui dessine ses propres widgets du
[toolkit]({{< relref "/rendering/toolkit.md#accessibility" >}}) n'est qu'un
rectangle opaque pour la couche d'accessibilité de la plateforme, sauf s'il
implémente `Accessible`. `application.A11yElementsOf(root)` construit cette
description à partir de l'arbre de widgets (rôle, libellé, valeur et bornes de
chaque widget, au plus `MaxA11yElements` = 1000) :

```go
func (v *View) A11yElements() []application.A11yElement {
	return application.A11yElementsOf(v.root)
}
```

Sous macOS, les boutons dessinés apparaissent alors dans l'arbre AX comme
`AXButton` avec leur libellé, et `AXPress` sur l'un d'eux équivaut à un clic ;
les contrôles natifs que le gestionnaire embarque restent dans l'arbre à leurs
côtés. Les back-ends Windows (UI Automation) et Linux (AT-SPI) consomment la
même description. Un widget désactivé est publié sous
`A11yElement.Disabled` : `AXEnabled` vaut false sous macOS, `IsEnabled` vaut
false dans UI Automation, et l'objet AT-SPI perd les états `ENABLED` et
`SENSITIVE` (un signal `StateChanged` annonce le changement). Le pont Windows
refuse toujours les rectangles d'éléments.

## La zone de notification {#the-tray}

Une icône de zone de notification relève de l'intégration au système, pas d'un widget peint ;
[`go-widgets/tray`](https://github.com/go-widgets/tray) pilote donc l'API propre à
chaque plateforme, toujours avec `CGO_ENABLED=0` :

| Plateforme | API | Par |
|---|---|---|
| macOS | `NSStatusItem`, `NSMenu` | purego et le runtime Objective-C |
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

Un programme qui fait déjà tourner la boucle d'une fenêtre ne peut pas céder son thread principal à `Run` :
`Attach` affiche la même icône et rend la main, et `Quit` la retire.

Les back-ends natifs sont activés par défaut ; il n'y a pas d'étiquette de compilation à retenir.
Sur une plateforme qui n'en a aucun, `Run` renvoie `ErrNoBackend` — toute la différence
entre « il n'y a pas de zone de notification ici » et une icône qui, en silence, ne fait rien. Un test
ou un service headless passe `WithBackend(tray.NewHeadless())`.

### Notifications

`(*Tray).Notify(tray.Notification{Title, Body, OnClick})` émet une notification système native : UNUserNotificationCenter sous macOS, `org.freedesktop.Notifications` sous Linux, une bulle Shell_NotifyIcon sous Windows. Le titre fait au plus 63 runes et le corps 255 (`MaxNotificationTitle`, `MaxNotificationBody`) ; un titre vide donne `ErrEmptyTitle`. Les erreurs nomment la cause : `ErrNoNotifier` (aucun back-end), `ErrNotRunning`, `ErrNotBundled` (macOS ne délivre que pour un paquet d'application) et `ErrNotAuthorized` (l'utilisateur a refusé). `tray.NewHeadless()` enregistre ce qui a été envoyé dans `Headless.Notified`, pour les tests.

## L'encoche {#the-notch}

Sur un MacBook doté d'une encoche, plusieurs applications peuvent la partager
grâce au démon [notchd](https://github.com/go-macos/notchd) : chacune affiche
une *oreille* (une icône et un court texte) de chaque côté, lève une
notification, ou demande à l'utilisateur de choisir dans un menu.
[`go-widgets/notch`](https://github.com/go-widgets/notch) est le côté
go-widgets : un client de ce démon plutôt qu'une surface de dessin, sous forme
de view-model. C'est un module à part, hors de `tray`, parce qu'il a besoin de
connect-go et de protobuf, qu'un back-end de zone de notification propre à
chaque OS ne doit pas embarquer.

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

`Start` rend la main avant que la session soit attachée : un `Notify` juste
après répond `ErrUnavailable` ; renvoyez-le quand `Status` devient `Attached`.

`Status`, `Reason`, `Left`, `Right`, `Evicted` et `LastError` sont des
observables auxquelles se lier. Ce qui se passe hors de la goroutine de
l'interface revient par la `mvvm.Queue` que vous fournissez, vidée à chaque
image : un gestionnaire s'exécute donc là où vivent les widgets.

Sans encoche (tout autre OS, sauf si un socket est configuré) ou sans notchd en
cours d'exécution, le statut est `Unavailable` avec une raison : `Notify` et
`ShowMenu` renvoient une erreur, les oreilles définies sont conservées jusqu'à
l'apparition de notchd, rien ne se bloque et rien ne panique. Les tailles de
texte et d'icône sont vérifiées par rapport aux limites de notchd avant tout
envoi. Les tests utilisent un faux notchd sur un socket Unix temporaire ; un
test `-tags live` parle au démon installé.

## Boîtes de dialogue natives

`application.OpenFile`, `SaveFile`, `Alert` et `Confirm` affichent les boîtes de dialogue propres à la plateforme : NSOpenPanel, NSSavePanel et NSAlert sous macOS, GtkFileDialog et GtkAlertDialog (GTK 4.10 ou plus) sous GTK, IFileDialog et TaskDialog sous Windows.

```go
err := application.OpenFile(application.OpenOptions{
    Title: "Ouvrir", Multiple: true,
    Filters: []application.Filter{{Name: "Images", Extensions: []string{"png", "jpg"}}},
}, func(r application.OpenResult) { /* r.Paths, ou r.Err == application.ErrCancelled */ })
```

L'appel rend la main aussitôt et peut être fait depuis n'importe quelle goroutine ; la fonction de rappel s'exécute exactement une fois sur sa propre goroutine, jamais sur le fil de l'interface, et n'est pas appelée si l'appel lui-même renvoie une erreur. `ErrNoWindow` est renvoyée avant que `Run` ait ouvert la fenêtre, `ErrNotSupported` sur un back-end sans dialogues natifs (X11, Wayland, wasm), et `ErrInvalidDialog` pour une borne dépassée, un octet NUL ou un texte qui n'est pas de l'UTF-8. Les chemins sont rendus tels que la plateforme les donne, jamais résolus.

## Ouvrir un lien

`application.OpenURL(rawURL)` ouvre une URL `http` ou `https` dans le navigateur de l'utilisateur : NSWorkspace sous macOS, ShellExecuteW sous Windows, le portail OpenURI puis `xdg-open` sous Linux. L'URL doit avoir un hôte, un port (s'il y en a un) entre 1 et 65535 et au plus 8 Kio ; tout le reste est refusé avec `ErrURLScheme` ou `ErrURLInvalid`, et une plateforme sans lanceur renvoie `ErrOpenURLUnsupported`.
