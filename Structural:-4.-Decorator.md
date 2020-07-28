# Decorator pattern (Wrapper)
## Code Examples in C++

[without decorator (using inheritance)](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Decorator/picture_inheritance.cc)  
[with decorator](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Decorator/picture_decorator.cc)

1. `Picture`(그림) 클래스를 구현하려고 한다.
2. `Picture` 클래스에는 `Draw()` 연산이 있다.
3. 그림은 4가지 종류다.
   - 그냥 그림
   - 테두리가 있는 그림
   - 그림자가 있는 그림
   - 테두리와 그림자가 있는 그림
4. 테두리와 그림자는 `Draw()` 연산에서 그린다.

**Q. 만약 클라이언트 코드에서, "날짜가 찍힌 그림"을 만들고 싶어한다면 어떻게 해야 할까?**  
* A1. 1) 날짜가 찍힌 그림, 2) 테두리가 있고 날짜가 찍힌 그림, 3) 그림자가 있고 날짜가 찍힌 그림, 4) 테두리와 그림자가 있고 날짜가 찍힌 그림 클래스가 있어야 한다.
* A2. 날짜를 찍는 데코레이터를 만든다.

## 용도
1. 전체 클래스에는 필요 없는데, 개별적인 객체에만 필요한 기능을 추가한다.
> 이해를 돕기 위해, 책에서 `책임`이라고 표현할 것을 여기서는 `기능`이라고 부를 것이다.
2. 동적으로 기능을 추가한다.
3. 투명하게 기능을 추가한다.
> 여기서 **투명하다**는 말은, 원래 클래스(component)가 자신을 둘러싼 데코레이터에 대해 알 필요가 없다는 것이다. 데코레이터는 자신이 둘러싸고 있는 클래스의 인터페이스를 동일하게 제공한다. 사용자는 데코레이터의 존재를 알 수 없고, 데코레이터가 추가되었다고 해서 클라이언트 코드를 변경할 필요가 없다.
4. 기능을 계속 추가할 수 있다.
5. 다른 객체에 영향을 주지 않는다.
6. 제거될 수 있는 기능에 대해 사용한다.
7. 상속이 효율적이지 않을 때, 즉 너무 많은 수의 서브클래싱이 필요할 때 가능한 모든 조합을 지원하기 위해 사용한다.

## 구조
![](https://raw.githubusercontent.com/jeuxdeau/gof-design-patterns/e07cc9be9b884a3e25ab4ed216b926d95faf76f5/src/Decorator/structure.jpg)

- **Component**(Picture): 원래 객체에 대한 인터페이스. 동적으로 기능을 추가할 가능성이 있다.
- **ConcreteComponent**(p): 기능이 추가되어야 할 객체
- **Decorator**: Component의 인터페이스와 똑같은 인터페이스를 제공하지만, 실제로는 Component 객체 포인터를 관리함
  - Decorator는 자신이 받은 요청을 Component에게 전달한다. 요청을 전달하기 전/후에 자신만의 연산을 수행할 수도 있다.
- **ConcreteDecorator**(BorderDecorator, ShadowDecorator, ...): Component에 추가할 기능을 구현

## 구현
1. 인터페이스 일치: Decorator와 Component는 인터페이스가 동일해야 한다. (Decorator 클래스에서만 정의된 연산은 `private`로 만들어서 직접 호출되지 않도록 한다.)
2. Decorator 추상 클래스 생략: 추가할 기능이 한 가지밖에 없을 때는 Decorator 클래스를 생략하고 ConcreteDecorator만 만들 수도 있다. (처음부터 데코레이터 설계를 할 때는 이런 일이 별로 안 생기지만, 이미 존재하는 클래스에 갑자기 기능을 추가할 때는 이럴 수도 있다.)
3. Decorator와 Decorator가 감싸고 있는 Component가 동일한 것은 아니다. 두 객체는 다른 이름을 가질 수 있다.
4. Component 클래스는 최대한 가볍게 만들기: 주요 함수, 연산만 정의하고, 데이터 저장 등은 서브클래스에서 한다. 그렇지 않으면 Component를 상속받는 데코레이터들도 이를 모두 상속하고 무거워지기 때문이다.

> Component 클래스가 본질적으로 무겁다면, 전략 패턴을 사용하는 편이 더 낫다.

## 장점
1. 설계의 융통성
   - 서브클래싱을 하면, 기능이 추가될 때마다 클래스의 수가 계속 늘어나야 한다.
   - 데코레이터를 활용해 런타임에 기능을 추가하거나 삭제할 수 있다.

2. 상위 클래스에 너무 많은 기능이 누적되지 않게 한다.
   - 사용될지 아닐지 모르는 기능을 Component 클래스에 한번에 다 개발하기보다는 데코레이터를 통해 지속적으로 추가할 수 있다.

3. _Single Responsibility Principle_
   - 하나의 클래스에 모든 기능을 우겨넣기 보다는, 여러 개의 작은 클래스로 나눌 수 있다.

## 단점
1. 여러 데코레이터가 중첩되어 있을때, 특정 데코레이터만 제거하기 어렵다.
2. 데코레이터가 중첩되는 순서가 객체의 행동에 영향을 줄 수 있다. (ex. 빨간 테두리 그리기=>파란 테두리 그리기, 반대로...)
3. 데코레이터 레이어를 구성하는 코드가 ugly할 수 있다.

```cpp
new BorderDecorator(
  new ScrollDecorator(
     new ShadowDecorator(
       myObject)
     )
  )
)
```

## 관련 패턴
1. 데코레이터는 일종의 어댑터이다. 원래 어댑터는 인터페이스를 변경하였지만, 데코레이터는 기능과 행동을 변화시킨다.
2. 데코레이터는 하나의 구성요소만을 갖는 복합체로 볼 수 있다. 그러나 목적은 새로운 객체를 합성하는 것이 아니라 행동을 추가하기 위한 것이다.
3. 전략 패턴과도 관련이 있다. 데코레이터는 객체의 겉모습을 변경한다면, 전략 패턴은 객체의 내부를 변화시킨다.