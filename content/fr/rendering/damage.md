---
title: "Dégâts auto-déclarés"
linkTitle: "Dégâts auto-déclarés"
weight: 46
description: "Un widget du toolkit dit à la scène ce qu'il a changé avec Damager.MarkDirty, et Scene.Render le repeint sans Invalidate côté appelant ; SelfReportOracle le teste, et cette page liste les widgets qui le font et ce qui manque encore."
tags: [rendering, toolkit, scene, testing]
---

Un widget peut dire à la scène ce qu'il a changé, au lieu que l'application
appelle `Scene.Invalidate` après chaque changement. La fonction est livrée dans
toolkit v0.424.0 à v0.453.0 (conception : go-widgets/toolkit#662). Le prochain
`Scene.Render` repeint exactement la région signalée, et plusieurs signalements
dans une même image se fusionnent.

## Ce que doit faire un widget {#what-a-widget-must-do}

Embarquer `toolkit.Damager` une seule fois, et appeler `MarkDirty()` (tout le
widget) ou `MarkDirtyRect(r)` après chaque changement de ce qu'il dessine. `r`
est en coordonnées LOCALES au widget : `(0, 0)` est le coin supérieur gauche de
son `Bounds()`, pas celui de son parent. Un widget dont `Bounds()` vaut
`{0, 54, 210, 256}` signale sa première ligne par
`MarkDirtyRect(Rect{0, 0, 210, 20})`, jamais par `Rect{0, 54, 210, 20}` : la
scène ajoute elle-même la position du widget, et un rectangle en coordonnées du
parent laisse une région périmée à l'écran.

```go
type Meter struct {
	toolkit.Damager
	// ... l'état propre du widget et les méthodes de Widget : Bounds, Draw, HitTest, OnEvent, ...
	value int
}

func (m *Meter) Set(v int) {
	if v == m.value {
		return
	}
	m.value = v
	m.MarkDirty() // pas de Scene.Invalidate chez l'appelant
}
```

- La scène attache son nœud comme `DamageSink` du widget quand celui-ci entre
  dans l'arbre, et ne détache que ce puits quand il en sort : un widget déplacé
  dans une autre scène garde le puits de la nouvelle. Un hôte implémente
  `toolkit.DamageSink` ; un widget l'expose par `toolkit.DamageReporter`
  (`SetDamageSink`, `DamageSink`).
- Hors d'une scène, `MarkDirty` et `MarkDirtyRect` coûtent un test de nil et
  n'allouent rien : un widget peut les appeler sans crainte.
- Chaque appel vient du fil de l'interface, celui qui dessine.
- Embarquez UN seul `Damager` par widget, à la profondeur la plus faible. Un
  enrobage d'un autre widget qui signale fait suivre `SetDamageSink` et
  `DamageSink`.
- Un composite qui dessine des sous-widgets qui signalent eux-mêmes, sans les
  exposer par `Children()`, doit donner à chacun son propre puits (un widget
  exposé par `Children()` reçoit à la place le puits de la scène),
  `sub.SetDamageSink(toolkit.OffsetSink{Parent: c, Child: sub})`. Le puits
  ramène le signalement dans les coordonnées du composite et transforme le
  `Rect` nul (« tout le sous-widget ») en rectangle complet du sous-widget.
  Donner le puits de la scène à chaque sous-widget signalerait leurs rectangles
  dans le mauvais repère.
- `SetDamageSink` ne normalise que le pointeur nil typé, `(*T)(nil)` enveloppé
  dans l'interface, en « pas de puits ». Une map, un slice, une func ou un canal
  nil enveloppé dans un type de puits n'est pas détecté.

`Scene.Invalidate(w)` fonctionne toujours : c'est la façon dont une application
signale un changement qu'un widget ne signale pas lui-même. Il marque sale le
nœud qui reflète `w` et enregistre des dégâts couvrant à la fois l'endroit où
`w` a été dessiné pour la dernière fois et l'endroit où il est maintenant, de
sorte qu'un déplacement ou un redimensionnement repeint aussi la zone libérée.
Invalider un widget absent de l'arbre ne fait rien.

## Ce que la scène fait pour vous {#what-the-scene-does-for-you}

Sans aucun signalement du widget, `Scene` repeint :

- un widget ajouté à l'arbre ;
- le rectangle libéré par un widget retiré (son entrée d'index est libérée) ;
- un widget déplacé par une passe de mise en page ou entre conteneurs, à son
  ancienne et à sa nouvelle place ;
- un `ScrollView` défilé.

Le signalement d'un widget dans un `ScrollView` défilé tombe là où il est
peint, et `Scene.Invalidate` pour un tel widget couvre aussi la position
peinte. Un changement d'ordre en profondeur entre frères n'est pas encore
signalé automatiquement.

## Le tester : l'oracle incrémental contre complet {#testing-it-the-incremental-versus-full-oracle}

`scenetest.SelfReportOracle`, dans
`github.com/go-widgets/toolkit/scene/scenetest`, rejoue un script de
changements de modèle sans jamais appeler `Invalidate`. Il garde un tampon
repeint de façon incrémentale à partir des dégâts que signalent les widgets, et
après l'image initiale puis après chaque étape il échoue si ce tampon diffère
d'un `Draw` complet du même arbre dans un tampon vidé. L'échec nomme l'étape, et l'oracle s'arrête à la première étape qui échoue.

```go
func TestMeterReportsItsOwnDamage(t *testing.T) {
	m := NewMeter()
	root := hostThatHolds(m) // tout conteneur qui a la place du widget
	scenetest.SelfReportOracle(t, root, 210, 310, nil, []func(){
		func() { m.Set(3) },
		func() { m.Set(7) },
		func() { m.Set(0) },
	})
}
```

La signature est `SelfReportOracle(t, root, w, h, th, script) (quiet int)` ;
`th` peut être nil (thème clair par défaut), et `root` est mis en page pour
remplir `w` x `h`. Un arbre n'est consommé que par un appel : construisez-en un
neuf par scénario. La fonction rend le nombre d'étapes qui n'ont produit aucun
dégât, pour qu'un appelant vérifie qu'un changement censé être visible n'a pas
été perdu en silence. Couvrez tous les chemins qui changent l'image, pas
seulement le clavier : une insertion par méthode de saisie, un setter
programmatique et une annulation ont chacun leur point d'entrée. Une étape qui
oublie son `MarkDirty` apparaît comme un nombre de pixels différents à cette
étape.

## Quels widgets signalent {#which-widgets-report}

| Widget | Signale |
|---|---|
| `Entry` | frappe, touches de curseur, focus, `SetText`, un `Text()` lié, une préédition IME. Un déplacement ou un clignotement du curseur ne signale que les traits du curseur (toolkit v0.432.0), voir plus bas |
| `ListBox` | sélection, défilement, focus, l'indicateur de glisser-déposer. Un déplacement de la sélection sans défilement n'endommage que l'ancienne et la nouvelle ligne (toolkit v0.433.1 ; 7200 px au lieu de 80000 px sur une liste de 200x400), voir plus bas |
| `TextView` | éditions, sélection, défilement, focus, aperçu IME, annotations, repères de la minimap, police. Un déplacement ou clignotement du curseur ne touche que ses deux cellules (toute la vue si un `RowBackground` est posé). Depuis toolkit v0.442.0, une édition qui conserve le nombre de lignes endommage les rangées modifiées, et une qui ajoute ou retire des lignes endommage à partir de la première ligne modifiée vers le bas ; avec une police autre que le bitmap intégré, les dégâts prennent une hauteur de glyphe au-dessus et au-dessous. Une édition repeint quand même toute la vue avec une `Font` de votre cru (v0.446.0), un aperçu IME, un `RowBackground` ou un `Highlighter` de votre cru, `CodeEditor` avec `Syntax`, la fenêtre de complétion ou le panneau d'annotations ouvert, un changement de défilement, de barres de défilement ou de largeur de gouttière, un changement du nombre de lignes avec `Decorations`, une sélection ou un texte assigné de l'extérieur |
| `CodeEditor` | l'ensemble de `TextView`, plus les surlignages de correspondances, la bande de la correspondance courante et la fenêtre de complétion (ouverture, fermeture, sélection, défilement, rafraîchissement). Un déplacement du curseur sans défilement n'endommage que les anciennes et nouvelles bandes de ligne courante et les anciennes et nouvelles cellules du curseur (toolkit v0.433.0 ; 11330 px au lieu de 236269 px sur une vue de 517x457 px), voir plus bas |
| `Table`, `TreeView`, `TreeTable` | sélection, édition de cellule, défilement, tri, redimensionnement de colonne, dépliage et repliage, retrait ou réordonnancement de lignes, focus, l'indicateur de dépôt. Un déplacement de la sélection n'endommage que l'ancienne et la nouvelle ligne (toolkit v0.436.0), voir plus bas |
| `LogView` | lignes ajoutées, défilement, éviction, redimensionnement. Un ajout sans défilement n'endommage que les nouvelles lignes et la bande de la barre de défilement (toolkit v0.437.0), voir plus bas |
| `Terminal` | écritures, défilement, redimensionnement, sélection. Une écriture endommage une bande par ligne modifiée (toolkit v0.437.0), voir plus bas |
| `Spreadsheet` | `SetCell`, sélection, l'éditeur en ligne, défilement, focus, redimensionnement. `SetCell` n'endommage que les cellules visibles dont la valeur a changé (toolkit v0.437.0), voir plus bas |
| `virtual.VirtualList` | défilement à la molette et par programme, et chaque changement de son modèle. Remplacer un élément avec `mvvm.ListReplace` n'endommage que sa ligne quand sa hauteur ne change pas (toolkit v0.435.0), voir plus bas |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows` et la molette, et chaque changement de son modèle. Remplacer un élément n'endommage que sa cellule ; une insertion, un retrait, un déplacement ou une réinitialisation repeint toute la grille. `MarkCellDirty(i)` signale une cellule pour un état que garde l'application (sélection, survol) |
| `TerminalView` | une cellule par écriture. Avec une police non bitmap, les dégâts sont élargis de chaque côté de la marge que l'encre d'un glyphe peut atteindre, et chaque glyphe est rogné à cette zone (toolkit v0.452.0). `SetFont` après la mise en page endommage toute la vue (v0.450.0) |

## ListBox : déplacements de la sélection {#listbox-selection-moves}

Depuis toolkit v0.433.1, un déplacement de la sélection sans défilement
n'endommage que les lignes dont la surbrillance a changé, l'ancienne et la
nouvelle. Mesuré sur une liste de 200x400 px et 20 lignes, un ArrowDown sans
défilement repeint 7200 px (deux lignes de 200x18, 9 %) au lieu de 80000 px, le
widget entier.

- Une édition de sélection multiple ne signale que les lignes dont
  l'appartenance a changé. Au-delà de 8 lignes modifiées (`SelectAll`, une longue
  plage), toute la liste est repeinte.
- Un déplacement qui défile, un changement de focus et l'indicateur de
  glisser-déposer endommagent toujours le widget entier.
- Les rectangles de lignes sont calculés à partir des `Items` courants. Un hôte
  qui modifie `Items` sur place doit appeler lui-même `MarkDirty()` (ou
  `Scene.Invalidate`) : un changement de sélection ultérieur ne repeint plus les
  lignes qu'il n'a pas touchées.

## CodeEditor : déplacements du curseur {#codeeditor-caret-moves}

Depuis toolkit v0.433.0, un déplacement du curseur sans défilement n'endommage
que les anciennes et nouvelles bandes de ligne courante et les anciennes et
nouvelles cellules du curseur : sur une vue de 517x457 px, 11330 px au lieu de 236269 px (environ 5 %), au lieu
de toute la vue. Ce chiffre vaut pour un déplacement vers la ligne voisine ; un
saut de plusieurs lignes signale deux bandes éloignées, que la scène réunit en un
seul rectangle (voir [Limites connues](#known-limits)).

Toute la vue reste endommagée lorsque :

- un aperçu IME est en attente ;
- l'hôte a défini un `RowBackground` : il peint par-dessus la bande, donc un
  déplacement repeint tout ;
- la fenêtre de complétion est ouverte (`CompletionActive`).

Changement de comportement dans v0.433.0 : `CodeEditor.RowBackground` vaut nil
par défaut (la bande passe par un crochet privé). Un hôte qui l'enveloppe
(`prev := c.RowBackground; ... prev(i)`) doit tester `prev` contre nil. Le
mettre à nil ne masque plus la bande de la ligne courante : pour cela, mettez
`HighlightCurrentLine = false`.

## Entry : déplacements et clignotement du curseur {#entry-caret-moves-and-blinks}

Depuis toolkit v0.432.0, quand seul le curseur change, `Entry` signale les traits
du curseur au lieu du champ entier. Le trait fait 1 px de large et la hauteur
d'un glyphe plus un pixel au-dessus et en dessous, en coordonnées LOCALES du
champ. Il est rogné latéralement à la zone de texte, jamais sur la marge ni la
bordure gauche ou droite. Dans un champ haut seulement de la hauteur du glyphe +
2 ou + 3 px, le trait couvre sa ligne de bordure du haut (et celle du bas
à + 2) ; le rectangle signalé reste exactement celui qui est peint. Un champ plus
bas retombe sur le champ entier :

- un déplacement (flèches, Début, Fin) signale deux rectangles, le trait quitté
  et le trait atteint ;
- un clignotement, ou tout appel de `SetCaretVisible` qui change l'état, en
  signale un.

`Entry` retombe sur le champ entier quand il ne peut pas prouver que seul le trait
a changé :

- une préédition (IME) est en attente : elle est dessinée au curseur et le suit ;
- suivre le curseur fait défiler le texte ;
- le champ n'a pas encore été dessiné, aucun trait n'est donc connu ;
- le trait est rogné par la zone de texte. Un champ sans zone de texte
  (`W <= 2*pad`) peint son curseur sur la marge quand le peintre ne sait pas
  rogner (`painter.Clipper`), là où un rectangle rogné ne le couvrirait pas ;
- le texte change, ou le champ gagne ou perd le focus (la bordure et l'anneau de
  focus changent aussi).

Un hôte fait clignoter le curseur avec deux méthodes :

- `SetCaretVisible(v bool)` montre ou masque le curseur sans toucher au focus, au
  texte ni à une préédition ; elle ne signale rien quand l'état ne change pas,
  ni tant que le champ n'a pas le focus, puisqu'un champ sans focus ne dessine
  pas de curseur.
- `CaretVisible() bool` donne l'état, `true` par défaut.

Un curseur masqué le reste à travers les changements de focus : l'hôte appelle
`SetCaretVisible(true)` quand le focus revient.

```go
// à chaque tic d'un minuteur, tant que l'entry a le focus
e.SetCaretVisible(!e.CaretVisible())
```

## Table, TreeView et TreeTable : dommage précis par ligne {#table-tree-row-damage}

Depuis toolkit v0.436.0, `Table`, `TreeView` et `TreeTable` signalent leur propre
dommage comme `ListBox` :

- Un déplacement de la sélection (touche fléchée, clic, `Selected().Set`, une
  édition de sélection multiple) n'endommage que l'ancienne et la nouvelle ligne.
  Au-delà de 8 lignes modifiées, tout le widget est repeint.
- Une édition de cellule endommage sa ligne.
- Le défilement, le tri, le redimensionnement de colonne, le dépliage et le
  repliage, le retrait ou le réordonnancement de lignes, le focus et
  l'indicateur de dépôt repeignent tout le widget.
- Les lignes hors de la fenêtre ne signalent rien, et les rectangles sont rognés
  au widget.
- Un hôte qui modifie `Rows`, `Columns` ou les `Cells`, `Label` ou `Children`
  d'un nœud sur place doit appeler lui-même `MarkDirty()` (ou `Scene.Invalidate`).

## Dégâts de rangée et glyphes hauts {#row-tall-glyphs}

Depuis toolkit v0.448.0, une rangée endommagée de `ListBox`, `TreeView`,
`TreeTable` ou `LogView` est élargie de la place que les glyphes de la police
peuvent prendre hors de leur boîte de ligne (une hauteur de ligne pour une
police TrueType, rien pour le bitmap intégré) et de ce qu'une police plus haute
que la rangée dépasse. Une `Font` de votre cru, dont l'encre ne peut pas être
bornée, coûte tout le widget. Pour que cette borne tienne, le moteur de rendu en
pixels coupe l'encre TrueType située à plus d'une hauteur de ligne (le cadratin,
pour une police sans métriques de ligne) au-dessus ou au-dessous de sa boîte de
ligne.

Depuis toolkit v0.453.0, les fonctions de dessin de l'application sont elles
aussi découpées : `ListBox.ItemRenderer` et `TreeView.RowRenderer` aux dégâts de
la rangée, le `Render` de `virtual.VirtualList` et `virtual.VirtualGrid` au
rectangle de rangée ou de cellule qu'il reçoit. Un painter sans découpe n'impose
pas cette coupe.

## LogView, Terminal et Spreadsheet {#logview-terminal-spreadsheet}

Depuis toolkit v0.437.0, ces trois widgets signalent leur propre dommage :

- **`LogView`** : un ajout sans défilement n'endommage que les nouvelles lignes,
  plus la bande de la barre de défilement quand elle grandit. Un défilement, une
  éviction ou un redimensionnement endommage toute la vue.
- **`Terminal`** : une écriture endommage une bande par ligne modifiée, de la
  première à la dernière cellule modifiée, cellules du curseur comprises. Un
  défilement ou un redimensionnement endommage toute la vue, et un changement de
  sélection les cellules dont la surbrillance a basculé. Depuis
  toolkit v0.456.0, l'encre d'un glyphe peut dépasser sa cellule (l'inclinaison
  d'une italique, le crochet d'un `j`), jusqu'à la marge qu'admet
  `TerminalView`, et les dégâts prennent cette marge. Depuis v0.458.0, une
  cellule plus grande que le widget est coupée au bord du widget. Depuis
  v0.459.0, `Terminal.Draw` ne peint rien hors de `Bounds()`, même quand
  `Screen().Resize` a rendu la grille plus grande que la boîte. Avec un painter
  qui n'est pas un `painter.Clipper`, les fonds, le soulignement et le barré sont
  coupés au bord et un glyphe qui ne tient pas entier est omis ; l'encre qui
  déborde de la boîte d'un glyphe peut encore sortir de `Bounds()`. Un hôte qui
  écrit
  directement dans `Screen()` ou change `Palette` doit appeler lui-même
  `MarkDirty()`.
- **`Spreadsheet`** : `SetCell` endommage les cellules visibles dont la valeur a
  changé, dépendantes comprises, et toute la feuille au-delà de 8. Un
  déplacement de la sélection endommage l'ancienne et la nouvelle cellule et
  leurs en-têtes, une frappe dans l'éditeur la cellule éditée ; un défilement, un
  changement de focus ou un redimensionnement endommage toute la feuille.
  L'éditeur en ligne est dimensionné sur sa cellule à l'ouverture, et son propre
  dommage (une frappe, un clignotement du curseur) est transmis à l'hôte par
  `SetDamageSink`, dans les coordonnées de la feuille.

## VirtualList : remplacer un élément {#virtuallist-replace}

Depuis toolkit v0.435.0, remplacer un élément du modèle d'une
`virtual.VirtualList` (`mvvm.ListReplace`) dont la hauteur de ligne ne change pas
n'endommage que cette ligne. L'index des hauteurs et le décalage de défilement
restent intacts. Une hauteur modifiée reconstruit l'index des hauteurs et
endommage toute la liste, comme avant. Mesuré avec `SelfDamageVirtualList`
(médianes de 10 exécutions) : le chemin de la scène passe de 222,1 us à 107,1 us
(2,06x), et de 104 B/op et 2 allocs/op à 8 B/op et 1 alloc/op.

`RowRect(i)` donne le rectangle local de la ligne `i`, rogné au viewport, et
`MarkRowDirty(i)` n'endommage que cette ligne, comme `VirtualGrid.CellRect` et
`MarkCellDirty`. Une liste n'a ni sélection ni survol propres : un hôte qui en
garde un appelle `MarkRowDirty(i)` pour la ligne quittée et la ligne atteinte.

`RowHeight` n'est relue lors d'un remplacement que pour la ligne remplacée. Si
elle dépend d'un état extérieur à l'élément, appelez `InvalidateHeights()` après
que cet état a changé. Elle relit toutes les hauteurs de ligne, garde la même
ligne du haut, borne le décalage dans cette ligne à sa nouvelle hauteur et
endommage toute la liste.

## Les composites transmettent le dommage de leurs enfants {#composite-forwarding}

Depuis toolkit v0.434.0, les composites qui détiennent un widget se signalant
lui-même comme champ privé, qui n'est pas un nœud de la scène via `Children()`,
transmettent le dommage de cet enfant à la scène par `OffsetSink`, dans les
coordonnées du parent. Ils le perdaient avant : l'enfant signalait à un puits que
personne n'avait branché. Ces widgets le font désormais : `FileChooser` (la liste
et le champ de chemin), `ColumnBrowser` (chaque liste de colonne), `FileTree`
(l'éditeur de renommage ou de création), `Agenda` et `AgendaSidebar` (les
éditeurs en ligne), `Spreadsheet` (l'éditeur de cellule), `Table` (l'éditeur de
cellule en ligne) et `MarkdownEditor` (sa vue `Source` ; l'aperçu est endommagé
quand la source change). `Inspector`, `DatabaseEditor` et `ForgePane` n'avaient
besoin de rien, car leurs enfants sont des nœuds de la scène via `Children()`.
La règle pour vos propres composites est celle de
[Ce que doit faire un widget](#what-a-widget-must-do).

## Peindre hors des limites {#paint-outside-bounds}

Depuis toolkit v0.460.0, un widget qui peint hors de ses `Bounds()`, comme une
fenêtre surgissante, peut implémenter l'interface facultative
`toolkit.PaintBounder { PaintBounds() Rect }`, dans les mêmes coordonnées que
`Bounds()`. La scène la lit à chaque image, elle ne doit donc rien allouer. Elle
découpe les signalements de ce widget à cette zone au lieu de `Bounds()`, et
repeint à la fois ce que le widget a peint à l'image précédente et ce qu'il peut
peindre maintenant : un menu qui se ferme ou rétrécit ne laisse rien derrière lui.

- Les `Bounds()` font toujours partie de ce qui est repeint : un rectangle vide
  n'ajoute rien, et un rectangle qui ne les contient pas s'y ajoute. Les
  coordonnées sont bornées à +-2^29.
- Les conteneurs qui déplacent ou découpent leurs enfants (un `ScrollView`)
  continuent de le faire.
- Le widget ne devient pas opaque dans cette zone, et la destination des clics ne
  change pas.
- `FileTree` l'implémente : son menu contextuel et ses sous-menus sont repeints
  aussi hors de l'arbre. Un composite qui garde un `FileTree` privé et
  [transmet ses signalements](#composite-forwarding) doit implémenter
  `PaintBounds` lui-même (`return tree.PaintBounds()` quand les deux utilisent les
  mêmes coordonnées), sinon la partie extérieure reste découpée au composite.

## Affecter un champ public {#assigning-a-public-field}

Depuis toolkit v0.438.0, la scène voit l'affectation d'un champ public de `Entry`,
`ListBox` ou `virtual.VirtualList` et repeint dans la même image, sans appel à
`MarkDirty()` :

```go
entry.Placeholder = "Search" // repeint par le prochain Scene.Render
list.Items = newItems        // de même
```

- **Vos propres widgets.** Implémentez l'interface optionnelle
  `toolkit.FieldChecker { CheckFields() }`. La scène l'appelle une fois par image,
  avant de peindre, et seulement sur les widgets qui sont des `DamageReporter`.
  Comparez les champs qui changent l'aspect du widget à la copie gardée lors de
  l'appel précédent, et appelez `MarkDirty()` si l'un diffère ; le premier appel
  ne fait qu'enregistrer la copie. Il ne doit rien allouer en régime établi. La
  scène n'interroge pas un enfant que son composite n'expose pas par
  `Children()`.
- **Exige toujours `MarkDirty()`.** Un slice est comparé par sa longueur et
  l'adresse de son premier élément : le remplacer, l'agrandir ou le vider est vu,
  mais écrire un élément en place ne l'est pas, ni le remplir de nouveau à la même
  longueur sur le même tableau (`l.Items = append(l.Items[:0], ...)`). Un champ
  func (`ItemRenderer`, `Render`, `CacheKey`) n'est comparé qu'à nil : le poser ou
  l'effacer est vu, remplacer une func par une autre ne l'est pas. `Font` n'est
  pas comparé, sauf par `Terminal` et `TerminalView` (toolkit v0.457.0), qui
  refont leur grille quand la police effective change. `VirtualList.RowHeight` non plus : appelez `InvalidateHeights()`.
  `virtual.CardList` vérifie aussi ses propres champs, depuis v0.439.0 :
  `Selected`, `FetchingTop`, `FetchingBottom`, `TopLabel`, `BottomLabel`, et si
  `Dimmed` et `CardRender` sont nil. Remplacer une func par une autre exige
  toujours `MarkDirty()`. Quand `CacheKey` est défini, la clé doit aussi couvrir
  `Selected`, `Dimmed` et tout ce que peint `CardRender` : un champ affecté est
  signalé sans `MarkDirty()`, mais une ligne dont la clé n'a pas changé est
  servie depuis sa tuile en cache. `CardList.Tick` ne signale que l'indicateur
  de chargement de chaque bande active dont la phase a bougé.
  `virtual.VirtualGrid` est vérifié depuis v0.440.0 : `Model`, `CellSize`,
  `ScrollOffset`, et si `Render` est défini ou effacé. Remplacer une func
  `Render` par une autre n'est pas vu : appelez `MarkDirty()`.
- **Coût.** Rien n'est alloué si rien n'a changé ; une image au repos coûte
  environ 4-6 ns par widget interrogé.

## Sélection et survol dans une VirtualGrid {#selection-and-hover-in-a-virtualgrid}

`virtual.VirtualGrid` (toolkit v0.429.0) signale elle-même le défilement et les
changements de modèle, mais n'a ni sélection ni survol : cet état vit dans
l'application et dans son rappel `Render`. Deux méthodes le signalent :

- `CellRect(i int) (r toolkit.Rect, ok bool)` est le rectangle de la cellule `i`
  dans les coordonnées LOCALES de la grille, `(0, 0)` étant le coin supérieur
  gauche de `Bounds()`, rogné à la zone visible. `ok` est faux pour une cellule
  absente du modèle, défilée hors de la vue, ou quand la grille n'a pas encore de
  taille utilisable (largeur ou hauteur nulle, ou taille de cellule nulle ou négative).
- `MarkCellDirty(i int)` n'endommage que le rectangle de cette cellule, et ne
  signale rien pour une cellule hors de la zone visible.

Quand la sélection bouge, signalez la cellule quittée et la cellule atteinte :

```go
func selectCell(g *virtual.VirtualGrid[Photo], old, i int) {
	selected = i // état de l'application, lu par le rappel Render
	g.MarkCellDirty(old)
	g.MarkCellDirty(i)
}
```

`Render` ne doit peindre qu'à l'intérieur du rectangle `r` qu'on lui donne : seule
la cellule endommagée est repeinte. Depuis toolkit v0.453.0 la grille découpe
`Render` à `r`, donc un anneau de sélection tracé hors de `r` est coupé. Un
painter sans découpe n'impose pas cette coupe, et l'anneau laisse alors des
pixels périmés quand la sélection bouge.

La grille n'offre pas de correspondance point-vers-cellule : pour le survol,
l'application calcule elle-même l'indice. La grille dispose
`cols = Bounds().W / CellSize.W` colonnes (au moins 1), et la ligne se déduit du
décalage de défilement. Un point tel que `x >= cols*CellSize.W` tombe dans la
bande restante à droite de la dernière colonne et ne touche aucune cellule, tout
comme un indice supérieur ou égal à la taille du modèle. Depuis v0.440.3,
`SetBounds` borne le `ScrollOffset` exporté selon les nouvelles bornes : une
ligne calculée à partir de lui concorde avec `Draw` et `CellRect` après un
redimensionnement. Jusqu'à v0.440.2, le champ n'était pas borné : avec ces
versions, appelez `g.ScrollTo(g.ScrollOffset)` après `SetBounds` et avant tout
test de survol.

Une grille plus étroite qu'une cellule dispose une seule colonne, et `Draw` rogne
alors à `Bounds()` lorsque le peintre sait rogner (`painter.Clipper`), si bien que
le dessin et `CellRect` couvrent les mêmes pixels.

## Limites connues {#known-limits}

Toutes sont suivies dans go-widgets/toolkit#672.

- **Les surcouches sont rognées au widget**, sauf s'il implémente
  [`PaintBounder`](#paint-outside-bounds). Les dégâts locaux d'un widget sont
  rognés à `Bounds()` : la fenêtre de complétion de `CodeEditor` n'est donc
  repeinte que tant qu'elle reste dans l'éditeur. Une fenêtre retournée
  au-dessus du curseur, ou plus haute que l'éditeur, n'est pas signalée hors
  des bornes. Un `ContextMenu` utilisé seul ne l'implémente pas non plus.
- **Affecter `VirtualGrid.Model` ne déplace pas l'ancre de la grille.** Le
  nouveau modèle est repeint, mais la grille garde l'élément ancré de l'ancien,
  si bien que la vue peut sauter au premier changement du nouveau modèle.
  Appelez `ScrollTo` après avoir affecté `Model`. Depuis v0.440.4, cet appel
  (ou `SetBounds`, ou `CheckFields`) abonne aussi la grille au nouveau modèle :
  elle entend ses changements avant le prochain dessin et n'entend plus ceux de
  l'ancien ; jusqu'à v0.440.3, seul le dessin suivant le faisait. Depuis v0.440.3, écrire
  directement `ScrollOffset` ou `CellSize` ne demande pas cet appel : la grille
  reconstruit son ancre à partir de ces champs au changement de modèle suivant.
  Jusqu'à v0.440.2, appelez aussi `ScrollTo` après ces écritures.
- **Les écritures dans la plupart des champs publics ne sont pas signalées.**
  Seuls `Entry`, `ListBox`, `virtual.VirtualList`, `virtual.CardList` et
  `virtual.VirtualGrid` vérifient leurs champs (voir
  [Affecter un champ public](#assigning-a-public-field)) ; `Terminal` et
  `TerminalView` ne vérifient que `Font`. Affecter directement
  un champ d'un autre widget, comme `TextView.ShowLineNumbers` ou
  `CodeEditor.Language`, ne repeint rien ; appelez `MarkDirty()` ou
  `Scene.Invalidate`, ou utilisez le setter quand il existe. La liste de #672
  nomme chaque champ par widget.
- **Les signalements d'un même widget dans une image sont réunis en un seul
  rectangle.** La scène garde les dégâts de widgets différents en rectangles
  séparés et repeint chacun à part, mais deux signalements éloignés du même
  widget (deux cellules de `TerminalView`, deux lignes de `TextView`) repeignent
  tout ce qui les sépare.
- **Un peintre qui ne sait pas rogner** laisse un glyphe déborder de sa cellule.
- **Un `toolkit.OffsetSink{}` à valeur zéro est « non hébergé »** (depuis
  v0.432.1) : `Damage` ne fait rien, comme pour un `Parent` nil ou un pointeur
  nil. Un `Child` nil sous un `Parent` hébergé repeint tout le composite. Une
  valeur nil de type map ou fonction n'est pas gérée.
