---
title: "Dégâts auto-déclarés"
linkTitle: "Dégâts auto-déclarés"
weight: 46
description: "Un widget du toolkit dit à la scène ce qu'il a changé avec Damager.MarkDirty, et Scene.Render le repeint sans Invalidate côté appelant ; SelfReportOracle le teste, et cette page liste les widgets qui le font et ce qui manque encore."
tags: [rendering, toolkit, scene, testing]
---

Un widget peut dire à la scène ce qu'il a changé, au lieu que l'application
appelle `Scene.Invalidate` après chaque changement. La fonction est livrée dans
toolkit v0.424.0 à v0.432.1 (conception : go-widgets/toolkit#662). Le prochain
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
| `TextView` | éditions, sélection, défilement, focus, aperçu IME, annotations, repères de la minimap, police. Un déplacement ou clignotement du curseur ne touche que ses deux cellules (toute la vue si un `RowBackground` est posé) |
| `CodeEditor` | l'ensemble de `TextView`, plus les surlignages de correspondances, la bande de la correspondance courante et la fenêtre de complétion (ouverture, fermeture, sélection, défilement, rafraîchissement). Un déplacement du curseur sans défilement n'endommage que les anciennes et nouvelles bandes de ligne courante et les anciennes et nouvelles cellules du curseur (toolkit v0.433.0 ; 11330 px au lieu de 236269 px sur une vue de 517x457 px), voir plus bas |
| `virtual.VirtualList` | défilement à la molette et par programme, et chaque changement de son modèle |
| `virtual.VirtualGrid` | `ScrollTo`, `ScrollBy`, `ScrollByRows` et la molette, et chaque changement de son modèle. Remplacer un élément n'endommage que sa cellule ; une insertion, un retrait, un déplacement ou une réinitialisation repeint toute la grille. `MarkCellDirty(i)` signale une cellule pour un état que garde l'application (sélection, survol) |
| `TerminalView` | une cellule par écriture ; chaque glyphe est rogné à sa cellule |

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
la cellule endommagée est repeinte, donc un anneau de sélection tracé hors de `r`
laisse des pixels périmés quand la sélection bouge.

La grille n'offre pas de correspondance point-vers-cellule : pour le survol,
l'application calcule elle-même l'indice. La grille dispose
`cols = Bounds().W / CellSize.W` colonnes (au moins 1), et la ligne se déduit du
décalage de défilement. Un point tel que `x >= cols*CellSize.W` tombe dans la
bande restante à droite de la dernière colonne et ne touche aucune cellule, tout
comme un indice supérieur ou égal à la taille du modèle. Le `ScrollOffset`
exporté n'est pas borné quand la grille est redimensionnée, alors que `Draw`
utilise la valeur bornée : une ligne calculée à partir de lui peut être fausse
après un agrandissement de la grille. Après un redimensionnement (`SetBounds`),
appelez `g.ScrollTo(g.ScrollOffset)` avant tout test de survol : il borne le
décalage selon les bornes courantes.

Une grille plus étroite qu'une cellule dispose une seule colonne, et `Draw` rogne
alors à `Bounds()` lorsque le peintre sait rogner (`painter.Clipper`), si bien que
le dessin et `CellRect` couvrent les mêmes pixels.

## Limites connues {#known-limits}

Toutes sont suivies dans go-widgets/toolkit#672.

- **Les surcouches sont rognées au widget.** Les dégâts locaux d'un widget sont
  rognés à `Bounds()` : la fenêtre de complétion de `CodeEditor` n'est donc
  repeinte que tant qu'elle reste dans l'éditeur. Une fenêtre retournée
  au-dessus du curseur, ou plus haute que l'éditeur, n'est pas signalée hors
  des bornes.
- **Les champs de `VirtualGrid` ne sont pas surveillés.** Écrire directement
  `ScrollOffset`, `CellSize`, `Model` ou `Render` ne signale rien. Pour défiler,
  appelez `ScrollTo` au lieu d'écrire `ScrollOffset` : `MarkDirty()` repeint
  correctement mais laisse périmée l'ancre de défilement privée de la grille, et
  la vue peut sauter au changement de modèle suivant. Écrire `Model` ou `Render`
  n'exige que `MarkDirty()`. Après une écriture de `CellSize`, appelez
  `g.ScrollTo(g.ScrollOffset)` puis `g.MarkDirty()` : `ScrollTo` resynchronise
  l'ancre mais ne signale rien quand la valeur est inchangée, donc `MarkDirty()`
  reste nécessaire. Sans l'appel à `ScrollTo`, la position de défilement peut sauter au
  changement de modèle suivant (suivi dans
  [toolkit#672](https://github.com/go-widgets/toolkit/issues/672#issuecomment-7669083726)).
- **Les écritures dans les champs publics ne sont pas signalées.** Affecter
  directement un champ, comme `Entry.Placeholder`, `ListBox.Items`,
  `TextView.ShowLineNumbers`, `CodeEditor.Language` ou `VirtualList.Model`, ne
  repeint rien ; appelez `Scene.Invalidate`, ou utilisez le setter quand il
  existe. La liste de #672 nomme chaque champ par widget.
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
