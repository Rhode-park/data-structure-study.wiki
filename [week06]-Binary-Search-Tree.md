# Binary Search Trees (이진 탐색 트리, BST)

<img src ="https://i.imgur.com/73wz1Oh.png" width ="600">

- Root를 기준으로 left에는 작은 숫자, right에는 큰 숫자가 위치한다.
- 중복된 키를 허용하지 않는다.
- left, right도 마찬가지로 이진검색트리의 형태를 지닌다.
- 노드의 데이터값은 항상 존재한다 (nil 이면 안됨)

## Array vs BST

### LookUp
>숫자 105를 찾을때

**Array**
<img src="https://i.imgur.com/YHiTVK0.png" width="500">
- linearSerach => 순차적으로 하나씩 비교해가며 105를 찾음
- 시간복잡도 O(n)

**BST**
<img src="https://i.imgur.com/U81Loqp.png" width="400">
- 105는 40보다 크니까 right 확인 -> 77
- 105는 77보다 크니까 right 확인 -> 105 확인

### Insertion
> 숫자 0을 삽입

**Array**
<img src="https://i.imgur.com/2XNVWfp.png" width="500">

- 0을 넣어주면서 다른 값들을 push 해야함 (시간복잡도가 오래걸림)

**BST**
<img src="https://i.imgur.com/6f04PYg.png" width="400">

- 0은 40보다 작으니까 left -> 18
- 0은 18보다 작으니까 left -> 1
- 0은 1보다 작으니까 left -> 0 삽입

```swift
class BinaryNode<Element> {
    
    var value: Element // 값이 항상 있어야함
    var leftChild: BinaryNode? // child는 없을 수도 있으므로 옵셔널
    var rightChild: BinaryNode?
    
    init(value: Element) {
        self.value = value
    }
}

struct BinarySearchTrees<Element: Comparable> {
    private(set) var root: BinaryNode<Element>?
    
    init() { }
}

extension BinarySearchTrees {
    
    // 값 삽입하기
    mutating func insert(_ value: Element) {
        root = insert(from: root, value: value)
    }
    
    private func insert(from node: BinaryNode<Element>?, value: Element) -> BinaryNode<Element> {
        
        guard let node = node else {
            return BinaryNode(value: value)
        }
        
        if value < node.value { 
            /* 
            0이란 숫자를 insert 한다고 가정하면, value: 0 이고 현재 node의 value: 40 이라면 40의 leftChild에 insert 
            */
            node.leftChild = insert(from: node.leftChild, value: value)
        } else {
            node.rightChild = insert(from: node.rightChild, value: value)
        }
        
        return node
    }
    
    //원하는 값 찾기 : Bool 타입으로 확인
    func contains(_ value: Element) -> Bool {
        
        var current = root
        while let node = current {
            if node.value == value {
                return true
            }
            
            if value < node.value {
                current = node.leftChild
            } else {
                current = node.rightChild
            }
        }
        return false
    }
}
```
- `Comparabel`protocol 채택 : 비교가 가능한 데이터만 저장할 수 있는 [프로토콜](https://developer.apple.com/documentation/swift/comparable)

<img src="https://i.imgur.com/SkJV3xF.png" width="500">


### Removing
> 숫자 25를 삭제

**Array**

<img src="https://i.imgur.com/CFQzXF2.png" width ="500">

- 25가 삭제되면서 배열이 한칸씩 당기게 되면서 시간복잡도가 증가

**BST**

#### case1.leaf node를 삭제
<img src="https://i.imgur.com/XwfAoSE.png" width ="400">

- 25는 40보다 작으니까 left -> 18
- 25는 18보다 크니까 right -> 20
- 25는 20보다 크니까 right -> 25 찾아서 삭제

<img src="https://i.imgur.com/55ROy4q.png" width="600">

#### case2. 1개의 child가 있는 node를 삭제

<img src="https://i.imgur.com/d3Q9J8i.png" width="600">

- 30을삭제하고 30의 child를 root와 직접 연결시켜줌

#### case3. 2개의 child가 있는 node를 삭제  

<img src="https://i.imgur.com/Z3j0Bff.png" width="600">

- 삭제할 노드 50은 2개의 child를 가지고 있다.
- successor 노드 (right subtree의 최소값)를 찾는다. 50의 right child에서 최소값인 60이 successor노드가 된다.
- 삭제할 노드 50과 successor 노드 60의 값을 바꾼다. (60이 위로 올라오고 50이 successor노드의 값이 됨)
- successor 노드를 삭제한다.

**Udemy Code**

```swift
class BinaryNode<Element> {
    
    var value: Element
    var leftChild: BinaryNode?
    var rightChild: BinaryNode?
    
    init(value: Element) {
        self.value = value
    }
    // 노드의 최소값을 찾는 경우
    var minimum: BinaryNode {
        return leftChild?.minimum ?? self
    }
}

extension BinarySearchTrees {
    
    mutating func remove(_ value: Element) {
        root = remove(node: root, value: value)
    }
    
    private func remove(node: BinaryNode<Element>?, value: Element) -> BinaryNode<Element>? {
        guard let node = node else {
            return nil
        }
        
        if value == node.value {
            if node.leftChild == nil && node.rightChild == nil {
                return nil
            }
            
            if node.leftChild == nil {
                return node.rightChild
            }
            
            if node.rightChild == nil {
                return node.leftChild
            }
            
            node.value = node.rightChild!.minimum.value
            node.rightChild = remove(node: node.rightChild, value: value)
            
        } else if value < node.value {
            node.leftChild = remove(node: node.leftChild, value: value)
        } else {
            node.rightChild = remove(node: node.rightChild, value: value)
        }
        
        return node
    }
}
```

**소들이코드**
[참고링크](https://babbab2.tistory.com/91)

```swift
func remove(from data: T) -> Bool {
   guard let root = self.root else { return false }
    
    var parentNode = root // 루트는 무조건 값이 있어야 함
    var currentNode: Node? = root // currentNode는 없을수도 있으니까 옵셔널
    
    //삭제할 노드 탐색
    while let node = currentNode {
        if node.data == data { break }
        if node.data > data { //node.data (현재위치), data(찾는 값)
            currentNode = node.left
        } else {
            currentNode = node.right
        }
        parentNode = node
    }
    
    guard let deleteNode = currentNode else {  //탐색 실패
        return false
    }
}
```

- 자식이 없는 노드 삭제

```swift
if deleteNode.left == nil && deleteNode.right == nil {
    if parentNode.data > data {
        parentNode.left = nil
    } else {
        parentNode.right = nil
    }
    return true
}

```
<img src ="https://i.imgur.com/6RcvU2H.png" width ="500">


- childNode가 1개 있는 노드 삭제

```swift
if (deleteNode.left != nil) && (deleteNode.right == nil) { // 왼쪽 자식 노드가 존재할 경우
    if parentNode.data > data {
        parentNode.left = deleteNode.left
    } else {
        parentNode.right = deleteNode.left
    }
    return true
}
if (deleteNode.left == nil) && (deleteNode.right != nil) { // 오른쪽 자식 노드가 존재할 경우
    if parentNode.data > data {
        parentNode.left = deleteNode.right
    } else {
        parentNode.right = deleteNode.right
    }
    return true
}

```
<img src="https://i.imgur.com/gxoRaLz.png" width ="500">

- childNode가 2개 있는 노드 삭제

```swift
guard let rightNode = deleteNode.right else { return false }
 
var changeNode = rightNode
var changeParentNode = rightNode
 
while let nextNode = changeNode.left {
    changeParentNode = changeNode
    changeNode = nextNode
}
 
if let changeChildNode = changeNode.right {
    changeParentNode.left = changeChildNode
} else {
    changeParentNode.left = nil
}
 
if parentNode.data > data {
    parentNode.left = changeNode
} else {
    parentNode.right = changeNode
}
 
// Delete Node의 왼쪽, 오른쪽 자식을 changeNode에게 이식
changeNode.left = deleteNode.left
changeNode.right = deleteNode.right

return true
```

## BST의 장단점
- 탐색속도가 빠르다
- 일반적으로 시간복잡도는 n개의 노드를 가질때, O(logn) 을 가진다.
- 그러나, 제대로 구현되지 않은 BST는 배열과 탐색시간이 O(n)으로 동일하다.

## 참고
[소스코드](https://github.com/Rhode-park/data-structure-study/tree/riji/Binary%20Search%20Trees)