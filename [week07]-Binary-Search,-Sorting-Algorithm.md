# 이진탐색 알고리즘
* 중간 값(Root Node)부터 찾고자하는 값의 크고 작음을 확인하는 것을 지속적으로 반복
* O(logN)

![](https://github.com/Rhode-park/data-structure-study/blob/leonFather/Sorting/image/1.gif?raw=true)

![](https://github.com/Rhode-park/data-structure-study/blob/leonFather/Sorting/image/2.gif?raw=true)

### 반복문(Udemy)
```swift
extension Array where Element == Int {
    func containsUsingBinarySearch(_ value: Int) -> Bool {
        var lowerBound = 0
        var upperBound = self.count - 1
        var middle = 0
        var found = false

        while lowerBound <= upperBound {
            // find Middle
            middle = (lowerBound + upperBound) / 2
            
            if self[middle] == value {
                found = true
                break
            } else if self[middle] < value {
                lowerBound = middle + 1
            } else {
                upperBound = middle - 1
            }
        }
        
        return found
    }
}

let numbers = [1, 5, 7, 17, 19, 22, 34]
print(numbers.containsUsingBinarySearch(27))
```

### 재귀
```swift
func binarySearch(array: [Int], _ value: Int) -> Bool {
    var arr = array

    if arr.count == 1 {
        return arr[0] == value ? true : false
    }
    
    let middle = arr.count / 2
    
    if arr[middle] == value {
        return true
    } else {
        if arr[middle] < value {
            arr = Array(arr[(middle + 1)..<arr.count])
            return binarySearch(array: arr, value)
        } else {
            arr = Array(arr[0..<middle])
            return binarySearch(array: arr, value)
        }
    }
}
```

# 버블정렬 알고리즘
* 큰 수부터 정렬
* O(n) ~ O(n^2)의 시간복잡도를 가진다.
* O(n)의 시간복잡도는 배열이 정렬되어 있을 때에만의 시간복잡도이다.

### Udemy
```swift
for i in 0..<numbers.count {
    for j in 0..<numbers.count {
        if numbers[i] < numbers[j] {
            numbers.swapAt(i, j)
        }
    }
}
```

### 조금 더 이해하기 쉽게
```swift
for _ in 0..<numbers.count {
    for j in 0..<numbers.count - 1 {
        if numbers[j] > numbers[j+1] {
            numbers.swapAt(j, j+1)
        }
    }
    print(numbers)
}
```

### O(n)의 시간복잡도를 가지기 위한 코드
```swift
for _ in 0..<numbers.count {
    var checker = true
    for j in 0..<numbers.count - 1 {
        if numbers[j] > numbers[j+1] {
            numbers.swapAt(j, j+1)
            checker = false
        }
    }
    if checker { break }
}
```

## Phase 1
![](https://github.com/Rhode-park/data-structure-study/blob/leonFather/Sorting/image/3.gif?raw=true)

## Phase 2
![](https://github.com/Rhode-park/data-structure-study/blob/leonFather/Sorting/image/4.gif?raw=true)

## Phase 3
![](https://github.com/Rhode-park/data-structure-study/blob/leonFather/Sorting/image/5.gif?raw=true)


# 선택정렬 알고리즘
* 시간복잡도 - O(n^2)
* 가장 작은 값을 찾아 정렬함

```swift
var numbers = [4, 6, 2, 1]

var minIndex = 0

for i in 0..<numbers.count {
    minIndex = i
    
    for j in (i+1)..<numbers.count {
        if numbers[j] < numbers[minIndex] {
            minIndex = j
        }
        numbers.swapAt(i, minIndex)
    }
}
```

![](https://github.com/Rhode-park/data-structure-study/blob/leonFather/Sorting/image/6.png?raw=true)

# 삽입정렬
* O(n^2)의 시간복잡도를 가짐
* 자료 배열 중 기준 요소를 토대로 앞에서부터 차례대로 삽입하여 정렬하는 방식

![](https://upload.wikimedia.org/wikipedia/commons/4/42/Insertion_sort.gif)

```swift
for i in 0..<numbers.count {
    
    let key = numbers[i]
    var j = i - 1 
    
    while(j >= 0 && numbers[j] > key) {
        numbers[j+1] = numbers[j]
        j = j - 1
    }
    numbers[j + 1] = key
}
```

# 이외의 정렬 알고리즘들
* 퀵 정렬
* 합병 정렬
* 힙 정렬
* ….