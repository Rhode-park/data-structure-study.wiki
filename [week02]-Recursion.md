# Recursion 재귀
## 재귀란?
* 함수가 직접 혹은 간접적으로 자신을 호출하는 프로세스(과정)을 의미함

### 재귀함수의 구성
![](https://raw.githubusercontent.com/Rhode-park/data-structure-study/leonFather/image/1.png)
* Base case - 재귀를 끝내는 케이스
* Recursive case - 함수 내에서 호출하는 케이스

#### 틀린 재귀 함수
```swift
func increment(_ index: Int) {
    increment(_ index: Int)		// <- Recursive case
}
increment(0)		// <- Base case??? : No
```
* 재귀함수의 올바른 동작을 위한 Recursive case는 가지고 있지만 Base case는 가지고 있지 않기 때문에 잘못 작성된 재귀함수이다.

#### 올바른 재귀 함수
```swift
func increment(index: Int) -> Int {
    var counter = index
    counter += 1
    
    if counter < 10 {		// <- Base case
        return increment(index: counter) // <- Recursive case
    } else {
        return counter
    }
}

increment(1)
```

## 재귀함수의 동작
* 위 올바른 재귀함수를 토대로 메모리를 그려보자
![2](https://raw.githubusercontent.com/Rhode-park/data-structure-study/leonFather/image/2.png)

* 위와 같이 Stack메모리에 함수가 하나씩 Push되고 if문이 else가 될 때 즉 ```increment(10)```이 될 때까지 Stack메모리에 찰 것이다.
* 이 후 Stack구조이므로 가장 먼저 들어온것이 가장 먼저 나가는 LIFO(Last In - First Out)으로 동작할 것이다.

![3](https://raw.githubusercontent.com/Rhode-park/data-structure-study/leonFather/image/3.png)

* 최종적으로 increment(1)의 함수는 increment(10)의 return값인 10을 리턴할 것이다.

## 재귀함수 구현
#### 팩토리얼 구현
```swift
func factorial(number: Int) -> Int {
    // base case
    if number == 0 {
        return 1
    }
    
    // Recursive case
    return number * factorial(number: number - 1)
}

let result = factorial(number: 5)
print(result)	// print 120
```

#### Power Function(제곱 함수)
```swift
func power(number: Int, n: Int) -> Int {
    // base case
    if n == 0 {
        return 1
    } else {
        return number * power(number: number, n: n - 1) // Recursion case
    }
}
```

![4](https://raw.githubusercontent.com/Rhode-park/data-structure-study/leonFather/image/4.png)