# Iterator

## 예시
[Java의 Iterator 클래스](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)  
[C++ STL의 Iterator](http://www.cplusplus.com/reference/iterator/)

## 목적
1. 집합 객체(ex. 리스트)의 내부 구현을 몰라도 집합의 원소에 접근하고 싶을 때
2. 하나의 집합을 순회하는 다양한 방법을 사용하고 싶을 때
3. 서로 다른 집합 구조에 대해 동일한 방법으로 순회하고 싶을 때

## 정의
### 반복자
- 집합의 원소들에 접근하는 데 필요한 인터페이스를 제공함
- 현재 접근하고 있는 원소가 무엇인지 관리하고, 이미 방문한 원소들이 무엇인지 저장함
- 집합에 접근해서 새로운 내용을 삽입, 삭제하거나 순회할 수 있음

## 구조
[코드 같이 읽기](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Iterator/Iterator.cc)
![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Iterator/listiterator.png?raw=true)
- `List`
- `CurrentItem()`: 현재 (접근하고 있는) 원소
- `First()`: 현재 원소를 리스트의 첫 번째 원소로 초기화함
- `Next()`: 다음 원소로 넘어감
- `IsDone()`: 순회할 원소가 더 없는지 확인

이처럼 `List`와 `ListIterator`가 분리되어 있기 때문에, `List`의 인터페이스를 변경하지 않고도 다양한 순회 알고리즘을 구현할 수 있다.

### Polymorphic Iteration
`ListIterator`를 사용하려면 순회하려는 클래스가 `List`여야만 한다. `ListIterator`는 `List`에 종속적이기 때문이다.  
`List` 구조를 변경하더라도, 또는 다른 클래스를 사용해도 Iterator를 사용할 수 있게 만드려면 `AbstractList`와 `Iterator`라는 공통 인터페이스 클래스를 만든다.  
사용자는 추상 클래스들만 접근하기 때문에, 구체적 리스트/반복자 구현에 종속적이지 않고 런타임에 구현을 변경할 수도 있다.

![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Iterator/structure.png?raw=true)

[팩토리 메서드](https://github.com/jeuxdeau/gof-design-patterns/wiki/Creational:-3.-Factory-Method)인 `CreateIterator()` 연산을 이용해서 이터레이터 객체를 얻을 수 있다.

### 참여자
- `Iterator`: (추상 클래스) 반복자 인터페이스
- `ConcreteIterator`: `Iterator` 구현
- `Aggregate`: (추상 클래스) 집합 인터페이스 제공
- `ConcreteAggregate`: 집합 구현. `CreateIterator()`에서 `ConcreteIterator` 반환

## 결과
1. 집합을 순회하는 다양한 방법을 제공한다.
2. 집합(`Aggregate`) 클래스를 단순화할 수 있다. 순회하는 기능은 `Aggregate`에서 빼고 `Iterator`에 넣으면 된다.
3. 하나의 집합을 한번에 여러 번 순회시킬 수 있다.

## 구현
### 외부 반복자 vs. 내부 반복자

#### 외부 반복자
사용자가 반복을 제어하는 반복자. 사용자가 명시적으로 다음 원소를 요청해야 한다.
```cpp
for (iter = vec.begin(); iter != vec.end(); ++iter) {
  cout << *iter << endl;
}
```

#### 내부 반복자
사용자가 반복을 제어하지 않고 반복자가 스스로를 제어한다. 반복자에 처리할 연산을 넘겨 주면 반복자는 해당 연산을 모든 원소에 적용한다.

```java
List<String> alphabet = List.of("woobin", "jahun", "ilsik", "myunggeun");
alphabet.stream().forEach(e -> System.out.printf("%s", e));
```

### 커서(cursor)
`Iterator`에는 현재 위치만 정의하고, `Aggregate` 클래스에 `next()`와 같은 실제 순회 알고리즘을 정의할 수 있다. 이런 반복자를 **커서**라고 한다.  
때때로 반복자가 private 변수들에 접근할 필요가 있고, encapsulation 전략을 위배할 수 있다. 이때 반복자를 커서로 만들어줄 수 있다.  
커서 반복자는 위치를 정의하기 어려운 복합체 객체에서도 유용하게 사용할 수 있다. (ex. 한 노드에서 자신의 형제로, 부모로, 자식으로, ...)

### 견고한 반복자(robust iterator)
집합을 순회하는 동안 집합을 수정하면 동일한 원소를 두 번 접근하거나 하나를 빼먹을 수 있다.  
이런 일을 막기 위해 집합의 복사본을 만들어서 복사본을 순회할 수도 있지만 비용이 많이 든다.  
집합 객체 내부에 반복자를 등록해놓고, 삽입이나 삭제를 할 때 반복자의 상태도 함께 변경하도록 한다.

### 기타 유용한 연산
- `Previous()`: `Next()`의 반대
- `SkipTo()`: 특정 위치로 skip

### 널 반복자(NullIterator)
`IsDone()`에서 순회가 끝났는지 판단하는 데 쓴다.

## 관련 패턴
1. [복합체 패턴](https://github.com/jeuxdeau/gof-design-patterns/wiki/Structural:-3.-Composite): 재귀적 구조가 있을 때 자주 사용
2. [팩토리 메서드 패턴](https://github.com/jeuxdeau/gof-design-patterns/wiki/Creational:-3.-Factory-Method): `CreateIterator()`로 적당한 `Iterator`의 서브클래스를 만듦
3. [메멘토 패턴](https://ko.wikipedia.org/wiki/%EB%A9%94%EB%A9%98%ED%86%A0_%ED%8C%A8%ED%84%B4): 순회한 결과를 저장해 둠