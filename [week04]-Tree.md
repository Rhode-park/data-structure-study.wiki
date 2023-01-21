# 자료구조 스터디 자료 : [week04] Tree

# :book: 트리란?
노드 간의 계층(level)으로 이루어진 자료구조

<img src="https://i.imgur.com/ivs4kYP.png" width=350>
<br>

- 노드는 여러개의 **child** 노드를 가질 수 있음
- 노드는 단 하나의 **Parent** 노드만을 가질 수 있음
<br>

## :point_right: 용어 정리

<br>
<img src="https://i.imgur.com/aPJMVK5.png" width=500>
<br>

- **Root**: 트리에서 가장 위에 있는 노드. 뿌리 노드
- **Leaf**: 자식노드가 없는 노드. 잎사귀 노드
- **Level**: Root 노드부터 Level 0으로 시작해서, 트리의 '깊이'가 깊어질 수록 Level이 1씩 증가

# :book: 트리 구현
### 트리 클래스 구현
``` swift
class TreeNode<T> {
    var value: T
    var children: [TreeNode] = []

    init(_ value: T) {
        self.value = value
    }

    func add(_ child: TreeNode) {
        self.children.append(child)
    }
}
```
### 트리 데이터 생성 예시
``` swift
let beverages = TreeNode("Beverages")

let hot = TreeNode("Hot")
let cold = TreeNode("Cold")

let tea = TreeNode("Tea")
let coffee = TreeNode("Coffee")

hot.add(tea)
hot.add(coffee)

let soda = TreeNode("Soda")
let milk = TreeNode("Milk")

cold.add(soda)
cold.add(milk)

beverages.add(hot)
beverages.add(cold)
```
<br>

<img src="https://i.imgur.com/025vaHG.png" width=450>
<br>

---

# :book: 탐색

## 💡깊이 우선 탐색과 너비 우선 탐색 비교



| 깊이 우선 탐색 | 너비 우선 탐색 |
| -------- | -------- |
| 현재 정점에서 갈 수 있는 깊이의<br> 노드까지 들어가면서 탐색 | 현재 정점에 연결된 가까운<br> 점들부터 탐색 |
|스택 또는 재귀함수로 구현| 큐를 이용해서 구현|

### 💡시간복잡도
두 방식 모두 조건 내의 모든 노드를 검색한다는 점에서 시간 복잡도는 동일함
DFS와 BFS 둘 다 다음 노드가 방문하였는지를 확인하는 시간과 각 노드를 방문하는 시간을 합하면 된다.


## :point_right: 깊이 우선 탐색 (Depth First Traversal)
- DFS (Depth-First Search, 깊이 우선 탐색)

<img src="https://i.imgur.com/zsKYyhJ.png" width=450>
<br><br>

``` swift
extension TreeNode {

    func forEachDepthFirst(_ visit: (TreeNode) -> Void) {
        visit(self)    // 아래 호출 예시: print(self.value)

        children.forEach {
            $0.forEachDepthFirst(visit)
        }
    }
}

...

beverages.forEachDepthFirst {
    print($0.value)
}
```

## :point_right: 레벨 정렬 탐색 (Level Order Traversal)
- BFS (Breadth-First Search, 너비 우선 탐색) 라고도 함.
<img src="https://i.imgur.com/Mhq4Ou5.png" width=450>
<br><br>

### Queue 구현
``` swift
struct Queue<Element> {

    var elements :[Element] = []

    @discardableResult
    mutating func enqueue(_ value :Element) -> Bool {
        elements.append(value)
        return true
    }

    var isEmpty :Bool {
        return elements.isEmpty
    }

    mutating func dequeue() -> Element? {
        return isEmpty ? nil : elements.removeFirst()
    }

}
```
### forEachLevelOrder 메서드 구현
``` swift 
extension TreeNode where T: Equatable {

    func forEachLevelOrder(_ visit: (TreeNode) -> Void) {

        visit(self) // 아래 호출 예시: print(self.value)

        var queue = Queue<TreeNode>()

        children.forEach {
            queue.enqueue($0)
        }

        while let node = queue.dequeue() {
            visit(node)
            node.children.forEach { queue.enqueue($0) }
        }
    }
}

...

beverages.forEachLevelOrder {
    print($0.value)
}
```

<img src="https://i.imgur.com/n8Odemk.png" width=650>

## :point_right: 값 찾기 (Search)

``` swift
extension TreeNode where T: Equatable {
    func forEachLevelOrder(_ visit: (TreeNode) -> Void) {

        visit(self)

        var queue = Queue<TreeNode>()

        children.forEach {
            queue.enqueue($0)
        }

        while let node = queue.dequeue() {
            visit(node)
            node.children.forEach { queue.enqueue($0) }
        }
    }

    func search(_ value: T) -> TreeNode? {

        var result: TreeNode?

        forEachLevelOrder { node in
            if node.value == value {
                result = node
            }
        }
        return result
    }
}

...

if let searchResult = beverages.search("Milkk") {
    print(searchResult.value)
}
```

# 전체 소스코드
<details>
<summary>펼치기</summary>
<div markdown="1">

``` swift
struct Queue<Element> {

    var elements :[Element] = []

    @discardableResult
    mutating func enqueue(_ value :Element) -> Bool {
        elements.append(value)
        return true
    }

    var isEmpty :Bool {
        return elements.isEmpty
    }

    mutating func dequeue() -> Element? {
        return isEmpty ? nil : elements.removeFirst()
    }

}

class TreeNode<T> {
    var value: T
    var children: [TreeNode] = []

    init(_ value: T) {
        self.value = value
    }

    func add(_ child: TreeNode) {
        self.children.append(child)
    }
}

extension TreeNode where T: Equatable {

    func forEachDepthFirst(_ visit: (TreeNode) -> Void) {
        visit(self)

        children.forEach {
            $0.forEachDepthFirst(visit)
        }
    }

    func forEachLevelOrder(_ visit: (TreeNode) -> Void) {

        visit(self)

        var queue = Queue<TreeNode>()

        children.forEach {
            queue.enqueue($0)
        }

        while let node = queue.dequeue() {
            visit(node)
            node.children.forEach { queue.enqueue($0) }
        }
    }

    func search(_ value: T) -> TreeNode? {

        var result: TreeNode?

        forEachLevelOrder { node in
            if node.value == value {
                result = node
            }

        }

        return result
    }
}

let beverages = TreeNode("Beverages")

let hot = TreeNode("Hot")
let cold = TreeNode("Cold")

let tea = TreeNode("Tea")
let coffee = TreeNode("Coffee")

hot.add(tea)
hot.add(coffee)

let soda = TreeNode("Soda")
let milk = TreeNode("Milk")

cold.add(soda)
cold.add(milk)

beverages.add(hot)
beverages.add(cold)

// DFT (Depth First Traversal, 깊이 우선 탐색)
print("==========DFT==========")
beverages.forEachDepthFirst {
    print($0.value)
}

// LOT (Level Order Traversal, 레벨 정렬 탐색)
print("==========LOT==========")
beverages.forEachLevelOrder {
    print($0.value)
}

// Search
print("==========Search==========")
if let searchResult = beverages.search("Milk") {
    print(searchResult.value)
}
print("-end-")
/*
        Beverages
        /       \
       /         \
      hot        cold
     / \         / \
    /   \       /   \
   tea coffee  soda milk
*/

```

</div>
</details>
    
# reference
[씩이 머릿속 - Tree](https://the-brain-of-sic2.tistory.com/24) <br>
[튜나 개발일기](https://devuna.tistory.com/32) <br>
[유데미](https://www.udemy.com/course/data-structures-and-algorithms-in-swift/learn/lecture/12156490#content)