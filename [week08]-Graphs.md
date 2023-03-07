# 1. 그래프란
vertex(정점)과 vertex를 연결하는 간선(edge)를 하나로 모아 놓은 자료구조

<img src="https://i.imgur.com/dR3uqyp.png" width=600>

## 1-1. 용어정리
### 1. 정점 (vertex = node)
정점=노드
### 2. 간선 (edge = branch)
노드와 노드 사이를 연결하는 선
### 3. 인접 정점 (adjacent vertex)
간선에 의해 직접 연결되는 노드
1강. 무방향 그래프와 방향 그래프

# 2. 그래프의 종류
## 2-1. 방향 그래프

<img src="https://i.imgur.com/rUanYvG.png" width=600>

## 2-2. 무방향 그래프

<img src="https://i.imgur.com/kF1Rnhn.png" width=600>

## 2-3. 가중치 그래프

<img src="https://i.imgur.com/s1bc7Hm.png" width=600>

# 3. 그래프 표현 방법
## 3-1. 인접 행렬 그래프
### 노드를 2차원 배열 형태로 만들어서 이동할 수 있으면 1, 없으면 0으로 표기

<img src="https://i.imgur.com/mos7Uhb.png" width=600>

## 3-2. 인접 리스트 방식 (유데미에서 이 방식으로 구현)

<img src="https://i.imgur.com/6MsOgYF.png" width=600>

## 3-3. 그래프 표현 방법 비교

<img src="https://i.imgur.com/92xFW6L.png" width=600>

# 그래프 구현 코드 (유데미, 인접 리스트 방식)

## 참고 링크

[유데미 코드 기반으로 인접 행렬 방식도 구현한 블로그](https://devmjun.github.io/archive/Graph)

### EdgeType 구현
``` swift
enum EdgeType {
    case directed
    case undirected
}
```

### Vertex 구현
``` swift
struct Vertex<T> {
    let data :T
    let index :Int
}

extension Vertex: Hashable where T: Hashable {}
extension Vertex: Equatable where T: Equatable {}

extension Vertex: CustomStringConvertible {
    var description: String {
        return "\(index): \(data)"
    }
}
```

### Edge 구현
``` swift
struct Edge<T> {
    let source: Vertex<T>
    let destination: Vertex<T>
    let weight: Double?
}
```

### Graph, AdjacencyList 구현
``` swift
protocol Graph {
    
    associatedtype Element
    func createVertex(data: Element) -> Vertex<Element>
    func addDirectedEdge(from source: Vertex<Element>, to destination: Vertex<Element>, weight: Double?)
    func addUndirectedEdge(between source: Vertex<Element>, and destination: Vertex<Element>, weight: Double?)
    func add(_ edge: EdgeType, from source: Vertex<Element>, to destination: Vertex<Element>, weight: Double?)
    func edges(from source: Vertex<Element>) -> [Edge<Element>]
    func weight(from source:Vertex<Element>, to destination: Vertex<Element>) -> Double?
}

extension Graph {
    // addUndirectedGraph
    func addUndirectedEdge(between source: Vertex<Element>, and destination: Vertex<Element>, weight: Double?) {
        
        addDirectedEdge(from: source, to: destination, weight: weight)
        addDirectedEdge(from: destination, to: source, weight: weight)
    }
    
    func add(_ edge: EdgeType, from source: Vertex<Element>, to destination: Vertex<Element>, weight: Double?) {
        
        switch edge {
        case .directed:
            addDirectedEdge(from: source, to: destination, weight: weight)
        case .undirected:
            addUndirectedEdge(between: source, and: destination, weight: weight)
        }
    }
}

class AdjacencyList<T: Hashable> :Graph {
    private var adjancencies: [Vertex<T>:[Edge<T>]] = [:]
    
    init() { }
    
    func createVertex(data: T) -> Vertex<T> {
        let vertex = Vertex(data: data, index: adjancencies.count)
        adjancencies[vertex] = []
        return vertex
    }
    
    func addDirectedEdge(from source: Vertex<T>, to destination: Vertex<T>, weight: Double?) {
        let edge = Edge(source: source, destination: destination, weight: weight)
        adjancencies[source]?.append(edge)
    }
    
    func edges(from source: Vertex<T>) -> [Edge<T>] {
        return adjancencies[source] ?? []
    }
    
    func weight(from source:Vertex<T>, to destination: Vertex<T>) -> Double? {
        return edges(from: source).first { $0.destination == destination }?.weight
    }
}
```

### description 출력을 위한 extension
``` swift
extension AdjacencyList: CustomStringConvertible {
    public var description: String {
        var result = ""
        for (vertex, edges) in adjancencies { // 1
            var edgeString = ""
            for (index, edge) in edges.enumerated() { // 2
                if index != edges.count - 1 {
                    edgeString.append("\(edge.destination), ")
                } else {
                    edgeString.append("\(edge.destination)")
                }
            }
            result.append("\(vertex) ---> [ \(edgeString) ]\n") // 3
        }
        return result
    }
}
```

### 그래프 세팅
``` swift
let graph = AdjacencyList<String>()

let singapore = graph.createVertex(data: "Singapore")
let tokyo = graph.createVertex(data: "Tokyo")
let hongKong = graph.createVertex(data: "Hong Kong")
let detroit = graph.createVertex(data: "Detroit")
let sanFrancisco = graph.createVertex(data: "San Francisco")
let washingtonDC = graph.createVertex(data: "Washington DC")
let austinTexas = graph.createVertex(data: "Austin Texas")
let seattle = graph.createVertex(data: "Seattle")

graph.add(.undirected, from: singapore, to: hongKong, weight: 300)
graph.add(.undirected, from: singapore, to: tokyo, weight: 500)
graph.add(.undirected, from: hongKong, to: tokyo, weight: 250)
graph.add(.undirected, from: tokyo, to: detroit, weight: 450)
graph.add(.undirected, from: tokyo, to: washingtonDC, weight: 300)
graph.add(.undirected, from: hongKong, to: sanFrancisco, weight: 600)
graph.add(.undirected, from: detroit, to: austinTexas, weight: 50)
graph.add(.undirected, from: austinTexas, to: washingtonDC, weight: 292)
graph.add(.undirected, from: sanFrancisco, to: washingtonDC, weight: 337)
graph.add(.undirected, from: washingtonDC, to: seattle, weight: 277)
graph.add(.undirected, from: sanFrancisco, to: seattle, weight: 218)
graph.add(.undirected, from: austinTexas, to: sanFrancisco, weight: 297)

print(graph)
/*
1: Tokyo ---> [ 0: Singapore, 2: Hong Kong, 3: Detroit, 5: Washington DC ]
5: Washington DC ---> [ 1: Tokyo, 6: Austin Texas, 4: San Francisco, 7: Seattle ]
0: Singapore ---> [ 2: Hong Kong, 1: Tokyo ]
4: San Francisco ---> [ 2: Hong Kong, 5: Washington DC, 7: Seattle, 6: Austin Texas ]
6: Austin Texas ---> [ 3: Detroit, 5: Washington DC, 4: San Francisco ]
7: Seattle ---> [ 5: Washington DC, 4: San Francisco ]
2: Hong Kong ---> [ 0: Singapore, 1: Tokyo, 4: San Francisco ]
3: Detroit ---> [ 1: Tokyo, 6: Austin Texas ]
*/
```

---
