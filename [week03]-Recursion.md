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


## 재귀, 꼬리재귀, 트램펄린, reduce의 비교
* 비교는 ```CFAbsoluteTimeGetCurrent()```을 사용하여 코드 실행시간을 나열할 것이고 일정 값 이상의 경우 스택오버플로우 때문에 꼬리재귀, 트램펄린과 reduce 두개만 비교를 할려고 한다.

#### n = 100일때
```
재귀 - 0.00013697147369384766
꼬리재귀 - 3.933906555175781e-06
트램펄린 - 1.0013580322265625e-05
Reduce - 2.0265579223632812e-06
```
* reduce > 꼬리재귀 > 트램펄린 > 재귀순으로 속도가 빠르다

#### n = 1000일때
```
재귀 - 0.0001360177993774414
꼬리재귀 - 4.0531158447265625e-06
트램펄린 - 6.604194641113281e-05
Reduce - 2.0265579223632812e-06
```
* reduce > 꼬리재귀 > 트램펄린 > 재귀순으로 n=100일때와 같다

#### n = 10000일때
```
재귀 - 0.0002899169921875
꼬리재귀 - 8.940696716308594e-06
트램펄린 - 0.0006979703903198242
Reduce - 7.987022399902344e-06
```
* reduce > 꼬리재귀 > 재귀 > 트램펄린 순으로 값이 커지니 재귀와 트램펄린의 시간이 약간 달라졌다.

#### n = 100000일때
```
재귀 - 0.0012589693069458008
꼬리재귀 - 4.494190216064453e-05
트램펄린 - 0.006783962249755859
Reduce - 5.4955482482910156e-05
```
* 꼬리재귀 > reduce > 재귀 > 트램펄린순으로 n=10000일때와 1, 2위가 달라졌다.

#### n = 10000000일때
* 해당 경우는 stackoverflow 런타임에러가 나기때문에 꼬리재귀, 트램펄린과 reduce만 비교하였다.
```
꼬리재귀 - 0.0035219192504882812
트램펄린 - 0.5289199352264404
Reduce - 0.004956960678100586
```
* 위의 경우에도 꼬리재귀이 빠른 모습을 보여주지만, 막상 값이 크니, reduce와 꼬리재귀는 이전값들 처럼 큰 차이를 보이지 않는다.

* reduce를 이용할 수 있다면 reduce를 이용하자.
* 만약, reduce를 이용할 수 없고 컴파일 설정을 만질 수 있다면 꼬리재귀를 이용하자!!