---
title: "toolkit 변경 사항: v0.418.0"
linkTitle: "toolkit 변경 사항"
weight: 90
description: "toolkit v0.418.0: 박스는 제외한 자식을 더 이상 그리지 않고, TimeSeriesChart.Location이 추가되었으며, GraphNode는 더 이상 비교할 수 없습니다."
tags: [rendering, toolkit, breaking]
---

## 제외된 자식은 그려지지 않습니다

`HBox`와 `VBox`는 자리가 없는 자식(`AddOptional` 자식이나 밀려난 고정 자식)에게 빈 경계를 주며, v0.418.0부터 그 `Draw`를 호출하지 않습니다. 이전에는 빈 경계를 가진 `Label`도 그 위에 텍스트를 가운데 정렬해 그렸고, 음수 오프셋에 글리프가 남아 창의 왼쪽 위 모서리에 나타났습니다.

## TimeSeriesChart.Location

`TimeSeriesChart.Location`(`*time.Location`)은 시간 축 레이블과 세로 그리드 눈금의 시간대입니다. 기본값은 nil이며, 이전처럼 `time.Local`을 뜻합니다.

```go
c := toolkit.NewTimeSeriesChart()
c.Location = time.UTC // 어느 기기에서나 같은 레이블
```

## 호환성 깨짐: GraphNode는 더 이상 비교할 수 없습니다

`toolkit.GraphNode`는 슬라이스(`Badges`, `Toggles`)를 가지므로 비교할 수 없습니다. `a == b`, 맵 키, 이 타입에 대한 `comparable` 제약은 더 이상 컴파일되지 않습니다. 노드 목록은 `reflect.DeepEqual`, 명시적인 동등 함수, 또는 id로 비교하세요.

```go
same := reflect.DeepEqual(oldNodes, newNodes)
```
