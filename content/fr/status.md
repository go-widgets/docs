---
title: "État"
weight: 60
description: "Ce qui a été prouvé sur un vrai écran, un vrai appareil ou un vrai terminal ; ce qui est seulement compilé ; et ce que la CI ne couvre pas encore."
tags: [état]
---

Ces pages ont été vérifiées par rapport aux modules aux étiquettes listées dans
[Modules]({{< relref "/modules.md" >}}). Quand le README d'un module et son code
divergent, les pages suivent le code.

## Prouvé en conditions réelles {#proven-live}

Un codec testé dans le processus prouve le codec. Voici les endroits où l'on a interrogé
la plateforme elle-même :

| Quoi | Où cela a été prouvé |
|---|---|
| Fenêtre X11 | CI, sous Xvfb : un motif connu présenté, capturé et échantillonné ; un clic et une touche synthétisés avec `xdotool` et le `toolkit.Event` distribué vérifié ; `Show`/`Hide`/`Raise` relus auprès du serveur |
| Fenêtre Cocoa | une voie de CI macOS : une fenêtre ouverte et rendue, des pixels échantillonnés, un clic et une touche synthétisés ; `Show`/`Hide`/`Raise` demandés à une vraie `NSWindow` depuis une autre goroutine et relus auprès d'AppKit |
| Fenêtre Win32 | une VM Windows 11 arm64 : une vraie fenêtre rendant une `VBox`, un `Label` et un `Button`, trois clics injectés faisant passer son compteur de 0 à 3 via la procédure de fenêtre |
| Menu natif et image (GTK4, Win32) | CI : GTK4 sous Xvfb construit le menu popover, place une image dans un vrai bouton et traite une demande de fermeture ; Win32 construit un vrai `HMENU` depuis le descripteur, relit ses lignes et pose un bitmap sur une vraie fenêtre fille |
| Fenêtre Wayland | face à un faux compositeur qui impose les règles de map et d'unmap de xdg-shell |
| Fenêtre wasmbox | un Chromium headless pilotant le vrai compositeur wasmdesk : les pixels composités relus, un vrai clic acheminé jusqu'au widget |
| Android | un appareil Android 15 arm64 : copies limitées aux zones endommagées mesurées, mémoire sale du memfd mesurée, arbre d'accessibilité évalué sur l'appareil |
| Zone de notification macOS | une vraie session macOS : l'icône quitte la barre des menus quand le programme s'arrête, revient quand il démarre, et ouvre son menu |
| Zone de notification Linux | CI face à un vrai bus de session : le nom est réclamé, le menu répond à `GetLayout`, `Quit` le retire |
| Zone de notification Windows | l'icône et son menu sur une VM Windows 11 |
| Notifications et `OpenURL` | macOS : un vrai onglet de navigateur ouvert, et le vrai centre de notifications refusant un exécutable nu. Linux : faux démon et portail sur un vrai bus de session. Windows : compilé en croisé et vérifié par vet seulement. Une bannière macOS depuis une application empaquetée n'est pas encore prouvée en direct |
| Démos en terminal | un vrai pty en CI : octets de touches envoyés, image rendue vérifiée |

## Compilé, non exécuté {#compiled-not-run}

- `Show`/`Hide`/`Raise` sous Win32 : la table de décision est testée unitairement, les appels
  sur le thread de la fenêtre sont seulement compilés.
- L'`Attach` de la zone de notification Windows.
- La boucle DOM de `webcanvas` (`run_js.go`) : derrière une étiquette de compilation `js && wasm`, elle
  est donc hors de la couverture mesurée ; les applications qui l'utilisent l'exercent.
- Le `Run` natif d'`application` : l'ouverture d'une vraie fenêtre est exclue de sa
  barrière de couverture ; le contrat, la traduction des événements et le compteur de disponibilité
  sont couverts.

## Non fait {#not-done}

- Les zones de notification Windows et Linux ignorent `MenuItem.Icon` : une ligne avec une icône
  se dessine sans elle.
- Le back-end Wayland de `window` ne sait pas faire `Raise` : xdg-shell n'a pas de telle requête,
  et xdg-activation exige un jeton issu d'une action de l'utilisateur lui-même.
- Un vrai clic droit au pointeur sous GTK4 et la boucle modale de `TrackPopupMenu` sous Win32
  ne sont pas pilotés : le menu est construit et relu, et un choix est invoqué directement.
  Sous Windows, l'image à côté du libellé exige un manifeste que le binaire de test n'a pas ;
  la CI ne prouve donc que l'image seule.
- Android : `android/arm64` uniquement, car c'est la seule cible Android que Go
  sait lier sans cgo.
- `window.Screens` renvoie `ErrScreensUnsupported` sur `js/wasm`.

## Ce que la CI couvre {#what-ci-does-not-cover-yet}

Le 2026-10-10, les cinq manques que cette page listait ont été comblés :

| Module | Avant | Maintenant |
|---|---|---|
| `mvvmtk` | pas de barrière de couverture ; amd64 et arm64 seulement | exactement la barrière de 100 % qu'utilise le toolkit (il était déjà à 100,0 %) ; Linux sur les six |
| `application` | Linux, macOS et Windows sur amd64 seulement | Linux sur les six ; macOS et Windows sur amd64 et arm64 |
| `tray` | cinq paires système/architecture | Linux sur les six, macOS sur deux, Windows sur une |
| `mvvmlint` | pas de compilation croisée | Linux sur les six, macOS et Windows |
| `bricolint` | une étape « 6 arches » qui en compilait cinq | loong64 ajouté |

Les dix-sept bibliothèques et outils faisaient donc tous alors une compilation croisée pour les six
architectures Linux 64 bits, et les dix-neuf avaient tous une barrière à 100 % de couverture des instructions.
Les cinq ajoutés depuis (`gpupainter`, `lineedit`, `shellterm`, 2026-11-09, `vcs`, 2026-11-10, et `vt`, 2026-11-11) font de même : un job
`cross` vérifie chaque architecture, tests compris. Cela fait aujourd'hui vingt-trois bibliothèques et outils et
vingt-six modules.

`notch` v0.1.0 est construit pour linux amd64, arm64 et riscv64, darwin amd64 et arm64, et windows amd64 (six cibles OS/architecture) ; son test en conditions réelles ne tourne que sous macOS, contre le notchd installé.

`app-template` et `gallery` sont des applications de navigateur et se compilent pour `js/wasm`,
qui est leur seule cible.

## Sécurité {#security}

Mesuré avec `govulncheck` (au niveau des symboles : seul le code que le module peut atteindre) le
2026-10-10 :

- 15 des 19 modules atteignaient du code vulnérable : dans la bibliothèque standard de
  go1.27.1 (`html/template`, `net/http`, `crypto/tls`, `mime/multipart` ; corrigé
  dans go1.27.2) et dans `golang.org/x/net` v0.58.0 (`http2`, via gRPC dans
  `data` ; corrigé dans v0.60.0).
- Corrigé le soir même. La CI de chaque module compile avec go1.27.2, et chaque
  module exige `x/net` v0.60.0. C'est une dépendance indirecte dans la plupart
  d'entre eux, que Renovate ne met pas à jour : elle a donc été relevée à la
  main. Un second passage de `govulncheck` sur les 19 modules ne trouve aucune
  vulnérabilité atteignable.
- Publiés : android v0.16.0, app-template v0.5.0, application v0.9.0,
  bricolint v0.4.1, data v0.4.0, mvvm v0.15.0, mvvmlint v0.4.1, mvvmtk
  v0.15.0, painter v0.16.0, skin v0.3.0, svg v0.7.0, tray v0.16.0, webcanvas
  v0.4.1, window v0.89.0, chaque version déduite de son API par `gorelease`.
  Le 2026-10-11 : toolkit v0.329.0, puis tui v0.62.0, desktop v0.20.0, gallery
  v0.7.0 et isoicons v0.4.0. Pour ces quatre-là, `gorelease` ne peut pas charger
  le graphe de modules, qui atteint `github.com/ajroetker/go-highway/hwy/goat`
  v0.0.0, une version jamais publiée
  ([ajroetker/go-highway#73](https://github.com/ajroetker/go-highway/issues/73)) :
  leurs versions ont donc été déduites avec `apidiff` sur linux, darwin et
  windows, selon la même règle.
- Les workflows des 23 dépôts (31 fichiers) ont été audités avec
  `actionlint` et `wfaudit` : aucun déclencheur privilégié, aucune permission d'écriture au
  niveau du workflow, aucun jeton laissé dans un checkout téléversé, aucune
  expression non fiable dans une étape shell. Chaque workflow déclare ses permissions, si bien
  qu'aucun ne dépend du jeton par défaut d'un dépôt.
