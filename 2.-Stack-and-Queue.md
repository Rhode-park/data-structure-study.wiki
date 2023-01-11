# Stack and Queue

![](https://i.imgur.com/wl64yPS.png)



**Stack : LIFO (Last In, First Out)**
- 먼저 들어온 값이 아래부터 층층이 쌓이는 구조를 의미한다.
- 값을 빼내올때는 나중에 들어온 값 부터 빼낸다.


**Queue : FIFO (First In, First Out)**
- 먼저 들어온 값이 아래부터 순차적으로 쌓인다.
- 값을 빼내올때는 먼저 들어온 값 부터 빼낸다.


## 코드로 구현하기 

### Stack

```swift
struct Stack<T> {
    
    private var storage: [T] = []
    
    init() { }
    
    mutating func push(_ value: T) { // 값을 입력해줌
        storage.append(value)
    }
    
    mutating func pop() -> T? { // 값을 하나씩 빼줌
        return storage.popLast() 
    }
}
```
- ```push()```는 값을 넣어주는 메서드
- ```pop()```은 마지막 값을 제거해서 반환해주는 메서드
- ```popLast()```swift에서 기본으로 제공해주고 ```Removes and returns the last element of the collection.```를 뜻한다.
```swift
extension Stack: CustomStringConvertible {
    var description: String {
        
        let topDivider = "------Top------\n"
        let bottomDivider = "\n-------------"
        
        let stackElements = storage.map { "\($0) "}.reversed().joined(separator: "\n")
        return topDivider + stackElements + bottomDivider
    }
}
```
- ```CustomStringConvertible```프로토콜을 준수하여 보기 쉽게 구현해준다.
- 고차함수로 stack에 쌓인 값을 출력하는데 stack은 아래부터 층층히 쌓이는 구조이므로 ```reversed()```를 사용한다.
![](https://i.imgur.com/98YrLuH.png)

```swift
var stack = Stack<Int>()
stack.push(30)
stack.push(40)
stack.push(50)
stack.push(2)

print(stack)
stack.pop()
print(stack)
```

**출력문**
```
------Top------
2 
50 
40 
30 
-------------
// pop()실행 후 출력값
------Top------
50 
40 
30 
-------------
```

### Queue
```swift
struct Queue<T> {
    
    var array: [T] = []
    init() { }
    
    var isEmpty : Bool {
        return array.isEmpty
    }
    
    var peek: T? {
        return array.first
    }
    
    mutating func enqueue(_ element: T) -> Bool {
        array.append(element)
        return true
    }
    
    mutating func dequeue() -> T? {
        isEmpty ? nil : array.removeFirst()
    }
}
```
- ```isEmpty``` : 비어있는지 확인, true면 비어있으므로 ```array.isEmpty```를 반환
- ```peek```: 첫번째 값을 삭제하지 않고 반환
- ```func enqueue```: 값을 넣어주는 메서드
- ```func dequeue```: 첫번째 값을 삭제하고 반환하는 메서드 

```swift
extension Queue: CustomStringConvertible {
    var description: String {
        return String(describing: array)
    }
}
```
- ```CustomStringConvertible``` 프로토콜을 준수한다.
- String 값으로 반환하여 출력 (보기쉽게하기위해)

**출력문**
```swift
var queue = Queue<Int>()
queue.enqueue(20)
queue.enqueue(30)
queue.enqueue(3)
queue.enqueue(50)
print(queue)
queue.dequeue()
print(queue)
```
```
[20, 30, 3, 50] // enqueue로 값을 입력
[30, 3, 50] // dequeue로 첫번째 값을 삭제
```