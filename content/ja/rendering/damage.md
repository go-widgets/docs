---
title: "自己申告ダメージ"
linkTitle: "自己申告ダメージ"
weight: 46
description: "ツールキットのウィジェットは Damager.MarkDirty で変更箇所をシーンに伝え、Scene.Render は呼び出し側の Invalidate なしで再描画します。SelfReportOracle でテストでき、このページでは対応済みのウィジェットと未対応の点を一覧します。"
tags: [rendering, toolkit, scene, testing]
---

ウィジェットは、変更のたびにアプリケーションが `Scene.Invalidate` を呼ぶ代わりに、
自分で何が変わったかをシーンに伝えることができます。この機能は toolkit v0.424.0
から v0.429.0 で提供されました(設計: go-widgets/toolkit#662)。次の
`Scene.Render` は報告された領域だけを再描画し、1 フレーム内の複数の報告は
まとめられます。

## ウィジェットがすべきこと {#what-a-widget-must-do}

`toolkit.Damager` を 1 回だけ埋め込み、描画内容が変わるたびに `MarkDirty()`
(ウィジェット全体)または `MarkDirtyRect(r)` を呼びます。`r` はウィジェットの
ローカル座標です。`(0, 0)` はウィジェットの `Bounds()` の左上であり、親の左上
ではありません。`Bounds()` が `{0, 54, 210, 256}` のウィジェットは、最初の行を
`MarkDirtyRect(Rect{0, 0, 210, 20})` と報告し、`Rect{0, 54, 210, 20}` とは決して
報告しません。位置はシーンが自分で加えるため、親の座標の矩形は画面に古い領域を
残します。

```go
type Meter struct {
	toolkit.Damager
	// ... ウィジェット自身の状態と Widget のメソッド: Bounds, Draw, HitTest, OnEvent, ...
	value int
}

func (m *Meter) Set(v int) {
	if v == m.value {
		return
	}
	m.value = v
	m.MarkDirty() // 呼び出し側の Scene.Invalidate は不要
}
```

- シーンは、ウィジェットがツリーに入るときに自身のノードをそのウィジェットの
  `DamageSink` として接続し、ツリーを出るときは自分のシンクだけを外します。
  そのため別のシーンに移したウィジェットは、新しいシーンのシンクを保ちます。
  ホストは `toolkit.DamageSink` を実装し、ウィジェットは
  `toolkit.DamageReporter`(`SetDamageSink`、`DamageSink`)で公開します。
- ホストがない場合、`MarkDirty` と `MarkDirtyRect` は nil 判定 1 回だけで
  メモリを確保しないので、気兼ねなく呼べます。
- すべての呼び出しは描画を行う UI スレッドから行います。
- ウィジェットごとに `Damager` は 1 つだけ、最も浅い階層に埋め込みます。
  自己報告する別のウィジェットを包むラッパーは、`SetDamageSink` と
  `DamageSink` を転送します。
- 自己報告するサブウィジェットを描画し、それを `Children()` で公開しない複合
  ウィジェットは、それぞれに専用のシンクを与えます(`Children()` で公開された
  ウィジェットは代わりにシーンのシンクを受け取ります)。
  `sub.SetDamageSink(toolkit.OffsetSink{Parent: c, Child: sub})` を
  与えます。このシンクは報告を複合ウィジェットの座標に変換し、ゼロの `Rect`
  (「サブウィジェット全体」)をサブウィジェットの全矩形に変えます。各
  サブウィジェットにシーンのシンクを渡すと、矩形が誤った座標空間で報告されます。
- `SetDamageSink` が「シンクなし」に正規化するのは、インターフェースに入った
  型付き nil ポインタ `(*T)(nil)` だけです。シンク型の中の nil の map、slice、
  func、channel は検出されません。

`Scene.Invalidate(w)` は引き続き動作し、ウィジェット自身が報告しない変更を
アプリケーションが知らせる手段です。`w` を映すノードをダーティにし、`w` が
最後に描画された場所と現在の場所の両方を覆うダメージを記録するので、移動や
リサイズでは空いた領域も再描画されます。ツリーにないウィジェットを無効化
しても何も起きません。

## シーンが代わりにやること {#what-the-scene-does-for-you}

ウィジェットからの報告がなくても、`Scene` は次を再描画します。

- ツリーに追加されたウィジェット。
- 削除されたウィジェットが空けた矩形(そのインデックスエントリは解放されます)。
- レイアウトパスやコンテナ間で移動したウィジェットの、旧位置と新位置。
- スクロールした `ScrollView`。

スクロールした `ScrollView` 内のウィジェットの報告は描画された位置に届き、
そのウィジェットに対する `Scene.Invalidate` も描画位置を覆います。兄弟間の
Z オーダーの変更は、まだ自動では報告されません。

## テスト: 差分描画と全体描画のオラクル {#testing-it-the-incremental-versus-full-oracle}

`github.com/go-widgets/toolkit/scene/scenetest` の `scenetest.SelfReportOracle`
は、`Invalidate` を一度も呼ばずにモデル変更のスクリプトを再生します。
ウィジェットが報告したダメージから差分で再描画するフレームバッファを保持し、
最初のフレームの後と各ステップの後に、そのバッファが同じツリーを消去済み
バッファへ全体 `Draw` した結果と異なれば失敗します。失敗にはステップが
示され、オラクルは最初に失敗したステップで止まります。

```go
func TestMeterReportsItsOwnDamage(t *testing.T) {
	m := NewMeter()
	root := hostThatHolds(m) // ウィジェットが収まる任意のコンテナ
	scenetest.SelfReportOracle(t, root, 210, 310, nil, []func(){
		func() { m.Set(3) },
		func() { m.Set(7) },
		func() { m.Set(0) },
	})
}
```

シグネチャは `SelfReportOracle(t, root, w, h, th, script) (quiet int)` です。
`th` は nil でもよく(既定のライトテーマ)、`root` は `w` x `h` を満たすよう
にレイアウトされます。ツリーは 1 回の呼び出しで消費されるので、シナリオごとに
新しく作ってください。戻り値はダメージを一切出さなかったステップ数で、見える
はずの変更が黙って失われていないか呼び出し側が確認できます。キーボードだけ
でなく、画像を変えるすべての経路を網羅してください。IME の挿入、プログラム
からのセッター、アンドゥにはそれぞれ別の入口があります。`MarkDirty` を
忘れたステップは、そのステップで異なるピクセル数として現れます。

## 報告するウィジェット {#which-widgets-report}

| ウィジェット | 報告する内容 |
|---|---|
| `Entry` | 入力、カーソルキー、フォーカス、`SetText`、バインドされた `Text()`、IME の未確定文字 |
| `ListBox` | 選択、スクロール、フォーカス、ドラッグ&ドロップの表示 |
| `TextView` | 編集、選択、スクロール、フォーカス、IME プレビュー、注釈、ミニマップのマーク、フォント。カーソルの移動や点滅はカーソルの 2 セルだけ(`RowBackground` が設定されていればビュー全体)を損傷させます |
| `CodeEditor` | `TextView` の項目に加え、一致のハイライト、現在の一致の帯、補完ポップアップ(開く、閉じる、選択、スクロール、更新)。カーソルの移動は現在行の帯が動くためビュー全体を再描画します |
| `virtual.VirtualList` | ホイールとプログラムによるスクロール、およびモデルのあらゆる変更 |
| `virtual.VirtualGrid` | `ScrollTo`、`ScrollBy`、`ScrollByRows` とホイールによるスクロール、およびモデルのあらゆる変更。項目を 1 つ置き換えるとそのセルだけを損傷させ、挿入、削除、移動、リセットはグリッド全体を再描画します。`MarkCellDirty(i)` は、アプリケーションが持つ状態(選択、ホバー)のために 1 つのセルを報告します |
| `TerminalView` | 書き込みごとに 1 セル。各グリフはそのセルにクリップされます |

## VirtualGrid の選択とホバー {#selection-and-hover-in-a-virtualgrid}

`virtual.VirtualGrid`(toolkit v0.429.0)はスクロールとモデルの変更を自分で
報告しますが、選択もホバーも持ちません。その状態はアプリケーションと
`Render` コールバックの側にあります。次の 2 つのメソッドで報告します。

- `CellRect(i int) (r toolkit.Rect, ok bool)` は、セル `i` の矩形をグリッドの
  ローカル座標で返します。`(0, 0)` は `Bounds()` の左上隅で、矩形はビューポートに
  クリップされます。モデルにないセル、スクロールで見えないセル、またはグリッドに
  まだ使えるサイズがない場合(幅または高さが 0、またはセルサイズが 0 以下)は `ok` が
  false になります。
- `MarkCellDirty(i int)` はそのセルの矩形だけを損傷させ、ビューポートの外の
  セルについては何も報告しません。

選択が移動したら、離れたセルと到達したセルを報告します。

```go
func selectCell(g *virtual.VirtualGrid[Photo], old, i int) {
	selected = i // アプリケーションの状態。Render コールバックが読む
	g.MarkCellDirty(old)
	g.MarkCellDirty(i)
}
```

`Render` は、渡された矩形 `r` の内側にだけ描画しなければなりません。再描画される
のは損傷したセルだけなので、`r` の外に描いた選択リングは、選択が移動したときに
古いピクセルを残します。

グリッドにはポイントからセルへの対応付けがないため、ホバーではアプリケーション
自身がインデックスを計算します。グリッドは `cols = Bounds().W / CellSize.W` 列
(最低 1)に並べ、行はスクロールオフセットから求まります。`x >= cols*CellSize.W`
の点は最後の列の右に余った帯にあり、どのセルにも当たりません。モデルの長さ以上の
インデックスも同様です。公開されている `ScrollOffset` はグリッドのリサイズ時に
制限されませんが、`Draw` は制限後の値を使うため、そこから求めた行はグリッドが
大きくなった後に誤ることがあります。リサイズ(`SetBounds`)の後、ヒットテストの前に
`g.ScrollTo(g.ScrollOffset)` を呼んでください。現在の境界に合わせてオフセットが
制限されます。

1 セルより狭いグリッドは 1 列に並べられ、その場合 `Draw` はペインタがクリップに
対応していれば(`painter.Clipper`)`Bounds()` にクリップするため、描画と
`CellRect` は同じピクセルを覆います。

## 既知の制限 {#known-limits}

すべて go-widgets/toolkit#672 で追跡されています。

- **オーバーレイはウィジェットにクリップされます。** ウィジェットのダメージは
  `Bounds()` にクリップされるため、`CodeEditor` の補完ポップアップはエディタ内に
  収まる間だけ再描画されます。カーソルの上に反転したポップアップや、エディタ
  より高いポップアップは、境界の外では報告されません。
- **`VirtualGrid` のフィールドは監視されません。** `ScrollOffset`、`CellSize`、
  `Model`、`Render` へ直接書き込んでも何も報告されません。スクロールするには、
  `ScrollOffset` に書き込む代わりに `ScrollTo` を呼んでください。`MarkDirty()` は
  正しく再描画しますが、グリッドの非公開のスクロールアンカーが古いままになり、
  次のモデル変更でビューが飛ぶことがあります。`Model` や `Render` への書き込みは
  `MarkDirty()` だけで足ります。`CellSize` への書き込み後は `g.ScrollTo(g.ScrollOffset)`
  を呼び、続けて `g.MarkDirty()` を呼んでください。`ScrollTo` はアンカーを再同期
  しますが、値が変わらないと何も報告しないため、`MarkDirty()` も必要です。`ScrollTo`
  の呼び出しがないと、次のモデル変更でスクロール位置が飛ぶことがあります
  ([toolkit#672](https://github.com/go-widgets/toolkit/issues/672#issuecomment-7669083726)
  で追跡)。
- **公開フィールドへの書き込みは報告されません。** `Entry.Placeholder`、
  `ListBox.Items`、`TextView.ShowLineNumbers`、`CodeEditor.Language`、
  `VirtualList.Model` などのフィールドへ直接代入しても再描画されません。
  `Scene.Invalidate` を呼ぶか、セッターがあればそれを使ってください。#672 の
  一覧にウィジェットごとのフィールドが挙がっています。
- **1 つのウィジェットの 1 フレーム内の報告は 1 つの矩形に統合されます。**
  シーンは異なるウィジェットのダメージを別々の矩形として保持し、それぞれを
  個別に再描画しますが、同じウィジェットの離れた 2 つの報告(`TerminalView` の
  2 つのセル、`TextView` の 2 行)は、その間のすべてを再描画します。
- **クリップできないペインター**では、グリフがセルからはみ出します。
- **ゼロ値の `toolkit.OffsetSink{}` はパニックします。** `Parent` と `Child` は
  どちらも必須です。
