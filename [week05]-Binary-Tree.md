# 이진 트리 Binary Tree
## 이진 트리란?
이진트리는 각 노드가 최대 두 개의 자식을 갖는 트리를 뜻한다. 즉, 각 노드는 자식이 없거나 한 개 이거나 두 개만을 갖는 것이다.  

<br/>
<br/>

## 이진 트리의 종류
### 전 이진트리 (Full Binary Tree or Strict Binary Tree)
전 이진 트리는 모든 노드가 0개 또는 2개의 자식 노드를 갖는 트리이다.
![](https://i.imgur.com/LMvA6er.png)

<br/>


### 완전 이진 트리 (Complete Binary Tree)
완전 이진 트리는 마지막 레벨을 제외하고 모든 레벨이 완전히 채워져 있는 트리이다.
![](https://i.imgur.com/WjjNo3j.png)

마지막 레벨은 꽉 차 있지 않아도 되지만 노드가 왼쪽에서 오른쪽으로 채워져야한다.

<br/>


### 포화 이진 트리 (Perfect Binary Tree)
포화 이진 트리는 모든 내부 노드가 두 개의 자식 노드를 가지며 모든 잎 노드가 동일한 깊이 또는 레벨을 갖는다.
![](https://i.imgur.com/oMw8qVk.png)

<br/>

### 균형 이진 트리 (Balanced Binary Tree)
균형 이진 트리는 왼쪽과 오른쪽 트리의 높이 차이가 모두 1이하로 나는 트리이다. 예를 들어 AVL 및 Red-Black 트리는 균형 이진 트리이다.
![](https://i.imgur.com/JO5FR0H.png)

<br/>

## 이진 트리 구현
다음과 같은 이진트리를 구현하고자 한다:

![](https://i.imgur.com/OvKhrgT.png)

<br/>


이진 트리에 대한 클래스는 다음과 같이 구현할 수 있다:
```swift
class BinaryNode<Element> {
    
    var value: Element
    var leftChild: BinaryNode?
    var rightChild: BinaryNode?
    
    init(_ value: Element) {
        self.value = value
    }
}
```

<br/>

노드를 생성하는 방법은 다음과 같다:
```swift
let ten = BinaryNode(10)

let nine = BinaryNode(9)
let two = BinaryNode(2)

let one = BinaryNode(1)
let three = BinaryNode(3)

let four = BinaryNode(4)
let six = BinaryNode(6)
```

<br/>

그리고 노드에 연결성을 주기 위해서 다음과 같이 구현할 수 있다:
```swift
ten.leftChild = nine
ten.rightChild = two

nine.leftChild = one
nine.rightChild = three

two.leftChild = four
two.rightChild = six
```

<br/>
<br/>

## 이진 트리 순회
이진 트리의 순회 방식에는 세가지가 있다. 중위 순회(inorder traversal), 후위 순회(postorder traversal), 전위 순회(preorder traversal)이다. 이것의 뜻을 간단히 알아보자면 루트노드의 순회가 왼쪽 서브트리와 오른쪽 서브트리에 중간에 행해지면 중위 순회, 루트노드의 순회가 가장 마지막에 행해지면 후위순회, 루트노드의 순회가 가장먼저 행해지면 전위 순회가 된다.

### 중위 순회(inorder traversal)
> 왼편 서브트리(left subtree)를 중위 순회한다.
> 루트 노드(root node)를 방문한다.
> 오른편 서브트리(right subtree)를 중위 순회한다.

중위 순회에 대한 구현은 다음과 같다:
```swift
extension BinaryNode {
    func traverseInOrder(visit: (Element) -> Void) {
        leftChild?.traverseInOrder(visit: visit)
        visit(value)
        rightChild?.traverseInOrder(visit: visit)
    }
}
```

이때 다음과 같이 stack에 쌓인다:
> stack:
> 10
> 10-9
> 10-9-1
> 10-9
> 10-9-3
> 10-9
> 10
> 
> 2
> 2-4
> 2
> 
> 6
> 
 
출력 결과는 다음과 같이 나온다:
> 1 9 3 10 4 2 6

<br/>


### 후위 순회(postorder traversal)
> 왼편 서브트리(left subtree)를 중위 순회한다.
> 오른편 서브트리(right subtree)를 중위 순회한다.
> 루트 노드(root node)를 방문한다.

후위 순회에 대한 구현은 다음과 같다:
```swift
extension BinaryNode {
    func traversePostOrder(visit: (Element) -> Void) {
        //재귀적으로 기능하기 위해 traverseInOrder 호출
        leftChild?.traverseInOrder(visit: visit)
        rightChild?.traverseInOrder(visit: visit)
        visit(value)
    }
}
```
이때 다음과 같이 stack에 쌓인다:
> stack:
> 10
> 10-9
> 10-9-1
> 10-9
> 10-9-3
> 10-9
> 10
> 10-2
> 10-2-4
> 10-2
> 10-2-6
> 10-2
> 10
 
출력 결과는 다음과 같이 나온다:
> 1 3 9 4 6 2 10

<br/>

### 전위 순회(preorder traversal)
> 루트 노드(root node)를 방문한다.
> 왼편 서브트리(left subtree)를 중위 순회한다.
> 오른편 서브트리(right subtree)를 중위 순회한다.

전위 순회에 대한 구현은 다음과 같다:
```swift
extension BinaryNode {
    func traversePreOrder(visit: (Element) -> Void) {
        visit(value)
        leftChild?.traverseInOrder(visit: visit)
        rightChild?.traverseInOrder(visit: visit)
    }
}
```

이때 다음과 같이 stack에 쌓인다:
> stack:
> 10
> 10-9
> 10-9-1
> 10-9
> 10-9-3
> 10-9
> 10
> 10-2
> 10-2-4
> 10-2
> 10-2-6
> 10
 
 
출력 결과는 다음과 같이 나온다:
> 10 9 1 3 2 4 6

<br/>
<br/>

참조
https://yoongrammer.tistory.com/69
https://kingpodo.tistory.com/28?category=805745