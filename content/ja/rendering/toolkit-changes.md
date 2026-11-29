---
title: "toolkit の変更: v0.418.0"
linkTitle: "toolkit の変更"
weight: 90
description: "toolkit v0.418.0: ボックスは除外した子を描画しなくなり、TimeSeriesChart.Location が加わり、GraphNode は比較できなくなりました。"
tags: [rendering, toolkit, breaking]
---

## 除外された子は描画されません

`HBox` と `VBox` は、置き場所のない子(`AddOptional` の子や押し出された固定の子)に空の境界を与え、v0.418.0 からはその `Draw` を呼びません。以前は、空の境界を持つ `Label` でもその上にテキストを中央揃えで描き、負のオフセットにグリフが残って、ウィンドウの左上隅に現れていました。

## TimeSeriesChart.Location

`TimeSeriesChart.Location`(`*time.Location`)は、時間軸のラベルと縦のグリッド目盛りのタイムゾーンです。既定値は nil で、これまでどおり `time.Local` を意味します。

```go
c := toolkit.NewTimeSeriesChart()
c.Location = time.UTC // どのマシンでも同じラベル
```

## 互換性なし: GraphNode は比較できなくなりました

`toolkit.GraphNode` はスライス(`Badges`、`Toggles`)を持つため比較できません。`a == b`、マップのキー、この型への `comparable` 制約はコンパイルできなくなります。ノードのリストは `reflect.DeepEqual`、明示的な等価関数、または id で比較してください。

```go
same := reflect.DeepEqual(oldNodes, newNodes)
```
