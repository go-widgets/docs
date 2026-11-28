---
title: "GraphView: 클러스터, 노드, 엣지"
linkTitle: "GraphView"
weight: 40
description: "toolkit.GraphView는 교체 가능한 레이아웃, 노드 배지와 토글, 레이블을 확대·축소하는 줌, 접근성 트리를 갖춘 클러스터·노드·엣지 그래프를 그립니다."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.GraphView`는 **클러스터**(그룹), **노드**(클러스터 안의 상자),
**엣지**(노드 사이의 연결)로 이루어진 모델을 그립니다. 스크롤, 확대·축소,
포인터와 화살표 키 선택을 지원하고 내용을 보조 기술에 노출합니다.

## 레이아웃

레이아웃은 클러스터와 노드를 배치합니다. 메서드가 하나뿐인 인터페이스이며
결정적이어야 합니다. 같은 모델과 뷰포트는 같은 배치를 내므로 엣지만 바뀌어도
그림이 움직이지 않습니다.

```go
type GraphLayout interface {
	Place(m *GraphViewModel, viewport Size, mt GraphMetrics) GraphPlacement
}

g.SetLayout(toolkit.GraphLayoutBands)
```

- `GraphLayoutFlowGrid`(기본): 클러스터가 왼쪽에서 오른쪽으로 흐르다 줄바꿈하며,
  각자 구성원에 맞춰 크기가 정해지고 모델의 순서를 따릅니다.
- `GraphLayoutBands`: 여러 네트워크에 속한 컨테이너처럼 한 노드가 여러
  클러스터를 잇는 그래프용입니다. `GraphShapeGateway` 노드는 위쪽 밴드,
  `GraphShapeHub` 노드는 가운데 밴드, 상자는 그 아래에 클러스터별로
  교차가 줄도록 정렬됩니다. 모든 것을 id로 정렬하므로 배치는 모델의 나열
  순서에 의존하지 않습니다.

`GraphMetrics`는 뷰가 측정한 크기(`NodeW`, `NodeH`, `Gap`, `TitleH`,
`TitleW`)를 이미 배율이 적용된 상태로 사용자 레이아웃에 전달합니다.

## 배지, 토글, 색

```go
node := toolkit.GraphNode{
	ID: "web", Label: "web", Cluster: "front",
	Badges:  []toolkit.GraphBadge{{Glyph: "🔇", Text: "muted"}},
	Toggles: []toolkit.GraphToggle{{ID: "mute", Glyph: "🔊", Label: "Mute", On: false}},
}
g.OnToggle = func(nodeID, toggleID string) { /* 모델의 On 뒤집기 */ }
g.NodeColor = func(n toolkit.GraphNode) (toolkit.RGBA, bool) { return c, true }
```

- **배지**는 레이블 아래의 작은 칩입니다. 어느 노드든 가지고 있으면 모든 노드가
  칩 한 줄만큼 높아져 격자가 고르게 유지됩니다.
- **토글**은 노드 오른쪽 끝의 글리프 버튼입니다. 상태는 뷰가 아니라 호스트의
  것이며, `OnToggle`에서 모델의 `On`을 뒤집습니다.
- `NodeColor`는 노드의 강조색을 바꿉니다. `false`를 반환하면 기본값을 씁니다.

`GraphNode`가 슬라이스(`Badges`, `Toggles`)를 가지므로 더 이상 `==`로 비교할 수
없습니다. 노드를 비교하던 코드는 `reflect.DeepEqual`을 쓰거나 id를 비교해야 합니다.

## 줌

레이블은 `FontScaler`로 줌을 따릅니다. 의도된 제한이 두 가지 있습니다. 엣지
레이블은 줌 50 % 미만에서 숨겨지고, 범례는 배율이 적용되지 않은 글꼴을 유지합니다.

## 접근성

`GraphView.A11y()`는 그래프를 접근성 트리에 설명합니다. 자식이 노드
(역할 `RoleTreeItem`)인 그룹이며, 각 노드의 자식은 그 토글입니다. 노드 이름은
레이블(없으면 id), 속한 허브, 배지, 도달하는 게이트웨이의 엣지 레이블로
구성됩니다. 줌은 100 %가 아닐 때만 안내됩니다.
