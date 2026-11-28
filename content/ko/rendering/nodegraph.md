---
title: "NodeGraph: 편집 가능한 노드 편집기"
linkTitle: "NodeGraph"
weight: 45
description: "toolkit.NodeGraph는 타입이 있는 포트를 가진 노드 그래프를 편집합니다. 드래그로 이동, 출력에서 입력으로 드래그해 연결, 이동, 확대·축소, 키보드, 접근성 트리를 지원하며 한도가 있는 NodeGraphModel 위에서 동작합니다."
tags: [rendering, toolkit, graph, accessibility]
---

`toolkit.NodeGraph`는 toolkit v0.416.0부터, 타입이 있는 **입력·출력 포트**를
가진 **노드**를 **엣지**로 이은 그래프의 편집기입니다. 모든 규칙은 모델이
갖고, 위젯은 그것을 그리고 제스처를 모델 호출로 바꿀 뿐입니다.

## 모델

```go
m := toolkit.NewNodeGraphModel()
_ = m.AddNode(toolkit.NodeGraphNode{ID: "a", Label: "Merge", X: 20, Y: 20,
	Outputs: []toolkit.NodeGraphPort{{ID: "o", Label: "out", Type: "pdf"}}})
_ = m.AddNode(toolkit.NodeGraphNode{ID: "b", Label: "Split", X: 300, Y: 40,
	Inputs: []toolkit.NodeGraphPort{{ID: "i", Label: "in", Type: "pdf"}}})
err := m.Connect(toolkit.NodeGraphEdge{
	FromNode: "a", FromPort: "o", ToNode: "b", ToPort: "i"})

g := toolkit.NewNodeGraph(m)
g.OnReject = func(err error) { /* a drop was refused */ }
```

`Connect`는 자기 자신으로의 루프, 출력에서 입력으로 향하지 않는 엣지, 중복,
이미 쓰인 ID, 알 수 없는 노드나 포트, `Compatible` 콜백이 거부하는 포트
쌍(기본값은 같은 `Type`)을 거부합니다. 입력은 여러 엣지를 받을 수 있습니다.
`RemoveNode`는 그 노드에 닿은 엣지도 지웁니다.

`Selected`(`"node:<id>"`, `"edge:<id>"` 또는 `""`)와 `View`(확대·축소와
이동)는 `mvvm` 옵저버블입니다. `Subscribe`는 편집마다 `NodeGraphChange`
(`NodeAdded`, `NodeRemoved`, `NodeMoved`, `EdgeAdded`, `EdgeRemoved`)를
내보내며, 호스트는 이것으로 그래프를 저장합니다. `Nodes()`와 `Edges()`로
읽습니다.

## 한도

신뢰할 수 없는 데이터로 만든 그래프에는 한도가 있습니다. 노드 2000개, 엣지
8000개, 한 쪽 포트 32개, 좌표 ±1e6 이내(`NaN`은 0), 텍스트 256바이트. 넘으면
모델이 `ErrNodeGraphLimit` 또는 `ErrNodeGraphInvalid`를 반환합니다.

## 제스처

| 제스처 | 효과 |
|---|---|
| 노드 드래그 | 이동합니다. 놓을 때 `NodeMoved` 한 번 |
| 출력 포트에서 입력 포트로 드래그 | 연결합니다. 호환되는 입력에 고리가 표시됩니다 |
| 배경 드래그 또는 휠 | 이동합니다 |
| Ctrl 또는 Cmd＋휠, `+`, `-`, `0` | 포인터를 중심으로 25~400 % 확대·축소, 또는 초기화 |
| Delete 또는 Backspace | 선택한 노드나 엣지를 삭제 |
| 방향키, Esc | 선택 이동, 연결 취소 |

터치 제스처와 키보드로 연결하기는 구현되어 있지 않습니다.

## 접근성

`NodeGraph.A11y()`는 이름이 "node graph editor"인 그룹이며 값은
"N nodes, M edges"입니다. 자식은 보이는 노드마다 트리 항목 하나, 보이는
엣지마다 목록 항목 하나입니다.
