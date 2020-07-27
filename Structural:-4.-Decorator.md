# Decorator pattern
## Code Examples in C++
1. `Picture`(그림) 클래스를 구현하려고 한다.
2. `Picture` 클래스에는 `Draw()` 연산이 있다.
3. 그림은 4가지 종류다.
   - 그냥 그림
   - 테두리가 있는 그림
   - 그림자가 있는 그림
   - 테두리와 그림자가 있는 그림
4. 테두리와 그림자는 `Draw()` 연산에서 그린다.

- [without decorator (using inheritance)](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Decorator/picture_inheritance.cc)
- [with decorator](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Decorator/picture_decorator.cc)

Q. 만약 클라이언트 코드에서, "날짜가 찍힌 그림"을 만들고 싶어한다면 어떻게 해야 할까?

## 목표
1. 객체에 동적으로 기능을 추가한다.
2. 서브클래스를 생성하는 것보다 융통성 있게 기능을 추가한다.
> 이해를 돕기 위해, 책에서 `책임`이라고 표현할 것을 여기서는 `기능`이라고 부를 것이다.

## 동기
전체 클래스에는 필요 없는데 개별적인 객체에만 필요한 기능이 있다.

## 활용
- 동적으로 기능을 추가한다.
- 투명하게 기능을 추가한다.
[TODO] transparency 247p.