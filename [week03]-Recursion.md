## Recursion 재귀
## 재귀란?
* 함수가 직접 혹은 간접적으로 자신을 호출하는 프로세스(과정)을 의미함


|장점|단점|
|:--:|:--:|
| 코드가 간결해진다. | 반복문 보다 더 많은 메모리 공간을 차지한다. |
| 그래프와 트리같은 자료구조의 경우에 사용이 용이하다. | 실행시간이 많이 길어지며, 반복문보다 디버깅 하기 어려워 진다. |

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
* 재귀 함수의 Base case가 없을 경우 스택에 해당 데이터가 무한으로 쌓이게 되고 이로 인해 스택오버플로우(Stack Over Flow)가 발생하게 된다.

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

## 꼬리재귀 함수 구현
* 꼬리재귀함수는 기존 스택에 쌓이는 형태가 아닌 지속적으로 값을 리턴하면서 메모리를 효율적으로 사용하는 방법이다.
```swift
func TailFactorial(n: Int, answer: Int = 1) -> Int {
    if n == 1 { return answer }
    
    return TailFactorial(n: n-1, answer: answer * n)
}

TailFactorial(n: 5)	// 120
```

* 다만, 스위프트는 참조타입의 메모리를 관리하는 ARC로 인해 꼬리재귀 함수가 제대로 동작을 안할 수 도있다.
* 그렇기 때문에 트램폴린이라는 것을 사용한다.

## 트램폴린
> [꼬리재귀 최적화와 트램폴린 · Wireframe](https://soooprmx.com/%EA%BC%AC%EB%A6%AC%EC%9E%AC%EA%B7%80-%EC%B5%9C%EC%A0%81%ED%99%94%EC%99%80-%ED%8A%B8%EB%9E%A8%ED%8F%B4%EB%A6%B0/)
> 
> [Recursive Tail Calls and Trampolines in Swift - uraimo.com](https://www.uraimo.com/2016/05/05/recursive-tail-calls-and-trampolines-in-swift/)

* 트램폴린은 함수를 호출하고 그 결과를 통해 다시 그 함수를 호출하는 식으로  트램폴린 처럼 점프하는 것을 의미한다.

```swift
enum Result<T> {
    case Done(T)
    case Call(() -> Result<T>)
}

func sum(n: Int, acc: Int = 0) -> Int {
    func helper(n: Int, acc: Int) -> Result<Int> {
        if n < 1 { return .Done(acc)}
        
        return .Call({helper(n: n - 1, acc: n + acc)})
    }
    
    var res = helper(n: n, acc: acc)
    repeat {
        switch res {
        case let .Done(r):
            return r
        case let .Call(f):
            res = f()
        }
    } while true
}
```

## 결론
* 값을 지속적으로 더하는 함수(트램폴린, 꼬리재귀, 재귀함수) 코드 실행속도를 비교

#### 트램폴린
```swift
enum Result<T> {
    case Done(T)
    case Call(() -> Result<T>)
}

func sumTrampoline(n: Int, acc: Int = 0) -> Int {
    func helper(n: Int, acc: Int) -> Result<Int> {
        if n < 1 { return .Done(acc)}
        
        return .Call({helper(n: n - 1, acc: n + acc)})
    }
    
    var res = helper(n: n, acc: acc)
    repeat {
        switch res {
        case let .Done(r):
            return r
        case let .Call(f):
            res = f()
        }
    } while true
}
```

#### 재귀
```swift
func sumRecursion(n: Int) -> Int {
    if n == 1 {
        return 1
    }
    
    return n + sumRecursion(n: n-1)
}
```

#### 꼬리재귀
```swift
func sumTail(n: Int, answer: Int = 0) -> Int {
    if n == 0 {
        return answer
    }
    
    return sumTail(n: n-1, answer: answer + n)
}
```

#### 실행속도 비교
```swift
var start = CFAbsoluteTimeGetCurrent()
let sumValue = sumTrampoline(n: 10)
var diff = CFAbsoluteTimeGetCurrent() - start
print(sumValue)
print("트램폴린 : \(diff)")

start = CFAbsoluteTimeGetCurrent()
let sumRecursionValue = sumRecursion(n: 10)
diff = CFAbsoluteTimeGetCurrent() - start
print(sumRecursionValue)
print("재귀함수 : \(diff)")

start = CFAbsoluteTimeGetCurrent()
let sumTailValue = sumTail(n: 10)
diff = CFAbsoluteTimeGetCurrent() - start
print(sumTailValue)
print("꼬리재귀 : \(diff)")
```

* n = 10일 경우
```
55
트램폴린 : 0.011335968971252441
55
재귀함수 : 4.100799560546875e-05
55
꼬리재귀 : 4.506111145019531e-05
```

* n = 100일 경우
```
5050
트램폴린 : 0.03719604015350342
5050
재귀함수 : 0.00031495094299316406
5050
꼬리재귀 : 0.00031697750091552734
```

* n = 1000일 경우
```
트램폴린 : 0.0661400556564331
500500
재귀함수 : 0.002618074417114258
500500
꼬리재귀 : 0.0025980472564697266
```

* n = 70000 이상일 경우 재귀와 꼬리재귀는 오랜시간이 걸리거나 실행되지 않는다.(그러나 트램폴린의 경우 큰 수에도 상관없이 시간만 오래걸릴뿐이지 스택오버플로우는 걸리지 않는다.)

* 위 함수들을 비교하면 적은 수의 경우 재귀 >= 꼬리재귀 > 트램폴린의 속도를 가진다.
* 다만 n의 값이 점점 커질경우 트램폴린 > 재귀 >= 꼬리재귀의 속도로 가진다.
* n의 값이 엄청 커질 경우 재귀와 꼬리재귀는 스택오버플로우가 나타날 수도 있다.