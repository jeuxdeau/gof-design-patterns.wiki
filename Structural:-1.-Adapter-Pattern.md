- Client code를 바꾸거나, 특정 서비스 코드를 바꾸지 않고 변경을 가하고 싶은 경우.
- Superclass 에 기능을 추가할 수는 없으나 여러개의 subclasses를 이용하고 싶을 때 사용한다.
- adapter는 real work 는 service object에 위임하고, 그저 data format conversion, interface 통일 등만을 제공하게 된다.
- clients 는 client interface를 통해 adapter를 사용한다.

## Examples

- 주식 데이터를 여러 API에서 XML 형식으로 받아와 차트로 그리고 싶은데, 차트는 JSON형식만 받는다. XML을 핸들링하는 코드를 변경하면 코드의 다른 부분에 영향을 주고, 차트 라이브러리의 소스는 바꾸는 게 불가능하다.

## Intent

- 클래스 인터페이스를 사용자가 기대하는 인터페이스 형태로 적응(변환)한다.
- 서로 일치하지 않는 인터페이스를 갖는 클래스들을 함께 동작한다.

> Wrapper 라고도 한다.

## Motivation

- 응용프로그램이 요청하는 인터페이스와 툴킷에 정의된 인터페이스가 일치하지 않을 때가 있음.
- 그림 편집기의 그래픽 요소에 대한 인터페이스는 `Shape` 로 정의됨. `LineShape`, `PolygonShape` 이들의 그리기와 편집 기능은 제한적이기에 그리기 용이함.
- 그러나 `TextShape` 는 구현이 용이하지 않음. 화면 수정, 버퍼 관리 등 복잡한 기능을 구현해야 함. 이는 기존 출시된 사용자 인터페이스 툴킷 중 `TextView` 에 정의된 기능들임.
- 따라서 `TextView` 를 재사용하는 것이 바람직.
- 그러나 문제점이 발생.
    - 기존 툴킷은 지금 개발하는 `Shape` 클래스를 고려해 개발된 게 아님. 따라서 `TextShape` 를 바로 대체할 수 없음.
    - 이런 경우와 같이 **이미 존재하지만 이를 사용하고자 하는 클래스와 아무 연관 없이 개발되었거나, 서로 일치하지 않는 인터페이스를 갖는 클래스들을 잘 통합하여 하나의 응용프로그램을 개발해야 할 때가 있음**.
    - 툴킷의 소스코드를 변경하거나, 툴킷 개발자에게 응용프로그램을 동작하기 위해 인터페이스를 변경해야 함.
- 해결하는 방법은 `Shape` 와 `TextView` 인터페이스 모두에 맞도록 `TextShape` 클래스를 조정해야 함.
    1. `Shape`, `TextView` 의 구현을 모두 상속받음.
        - 적응자 패턴의 클래스 버전
    2. `TextView` 인스턴스를 `TextShape` 에 포함, `TextView` 인터페이스를 사용해 `TextShape` 를 구현.
        - 적응자 패턴의 객체 버전.
- `TextShape` 를 적응자(adapter) 라고 한다.

![https://i.imgur.com/blJtv9W.png](https://i.imgur.com/blJtv9W.png)

- 그림에서, `TextShape` 는 `Shape` 클래스를 상속받고 `TextView` 클래스의 인스턴스를 포함한다.
- `BoundingBox` 는 실제 구현을 제공할 `TextView` 클래스에 정의된 `GetExtent()` 를 호출하도록 구현.
- `TextShape` 는 `TextView` 에 정의된 인터페이스를 바꾸어 `Shape` 에 정의된 인터페이스와 부합하게 처리하여, `TextView`를 `TextShape` 적응자를 통해 **재사용**할 수 있게 됨.
- 적응자는 적응 대상 클래스가 제공하지 않는 기능을 제공하는 책임도 지니게 됨.
    - 사용자는 모든 `Shape` 객체를 다른 위치로 드래그할 수 있으나, `TextView`는 그 기능을 제공하지 않음.
    - `TextShape` 에 `Shape` 에 정의된 `CreateManipulator()` 을 정의.
    - `CreateManipulator()` 연산은 `Manipulator` 의 서브클래스인 `TextManipulator` 의 인스턴스를 생성해 반환함.
    - `Manipulator` 는 사용자 요청에 따라 `Shape` 인스턴스를 어떻게 움직여야 하는지 알고 있는 추상클래스. 따라서 각 그래픽 요소별로 서브클래스의 정의가 필요함.

## Usages

- 기존 클래스를 사용하고 싶은데 인터페이스 맞지 않는 경우 사용.
- 이미 만든 것을 재사용하고자 하나, 이 재사용 가능한 라이브러리를 수정할 수 없을 경우 사용.
- [객체 적응자(object adapter) 에만 해당] 이미 존재하는 여러 서브 클래스를 사용해야 하는데, 이 서브 클래스들의 상속을 통해 이들의 인터페이스를 다 개조하는 게 현실성이 없을 때 사용. 객체 적응자로 부모 클래스의 인터페이스를 변형하는 게 더 바람직함.

## Structure

- 클래스 적응자는 다중 상속을 활용, 한 인터페이스를 다른 인터페이스로 적응시킴.

![https://i.imgur.com/ccneftr.png](https://i.imgur.com/ccneftr.png)

- 객체 적응자는 객체 합성을 써서 이루어짐.

![https://i.imgur.com/J0aATNb.png](https://i.imgur.com/J0aATNb.png)

## Participant

- Target
    - 사용자가 사용할 응용 분야에 종속적인 인터페이스를 정의함.
    - `Shape` 가 해당.
- Client
    - `Target` 인터페이스를 만족하는 객체와 동작할 대상.
    - `DrawingEditor` 가 해당.
- Adaptee
    - 인터페이스의 적응이 필요한 기존 인터페이스를 정의하는 클래스.
    - `TextView` 가 해당.
    - `Service` 라고도 함. 3rd party 혹은 legacy code일 수 있음.
- Adapter
    - Target 인터페이스에 Adaptee의 인터페이스를 적응시키는 클래스.

## 협력 방법

- 사용자는 적응자(adpter)에 해당하는 클래스의 인스턴스에게 연산을 호출함.
- 적응자는 해당 요청을 수행하기 위해 적응대상자(adaptee)의 연산을 호출.
- user → client → adapter → adaptee

## Result

### 클래스 적응자

- `Adapter` 는 `Adaptee` 를 `Target` 클래스로 변형하는데, 이를 위해 `Adaptee` 클래스를 상속받아야 하므로 하나의 클래스와 이 클래스의 모든 서브클래스들을 개조할 때라면 클래스 적응자 방식을 사용할 수 없음.
    - `Adapter` 는 `Adaptee` 를 상속받고 `Adaptee`의 서브클래스는 상속받지 않으므로 `Adaptee`의 서브클래스에 정의된 기능들을 사용할 수 없음.
- `Adapter` 는 `Adaptee` 를 상속하므로 `Adaptee` 에 정의된 행동을 재정의할 수도 있음.
    - Wrapping이 필요없고, Adaptation은 오버라이드한 메서드에서 일어나게 된다.
- 한 개의 객체(Adapter)만 사용하며 `Adaptee`로 가기 위한 추가적인 포인터 간접화는 필요하지 않음.
    - 객체 적응자처럼 내부에 포인터나 레퍼런스 변수를 두지 않는 것을 말하는 듯 하다.
- compile time에 이루어진다.

### 객체 적응자

- `Adapter` 클래스 하나로 수많은 `Adaptee` 클래스와 동작할 수 있게 됨.
    - `Adaptee`의 인스턴스를 관리할 수도, `Adaptee` 를 상속받는 다른 서브클래스들의 인스턴스로 관리할 수 있음.
- `Adaptee` 클래스 행동을 재정의하기가 어려움.
    - 하려면 `Adaptee` 클래스를 상속받은 새로운 서브클래스를 만들고 `Adapter` 에서 그 클래스를 참조하도록 해야함.
- run time에 이루어진다.

### 고려해야 할 추가 사항들

1. `Adapter` 클래스가 실제 적응 작업을 위해 들어가는 품?
    - 작업량을 결정짓는 요인은 `Target` 인터페이스와 `Adaptee` 간에 얼마만큼의 유사성을 갖는가.
    - 가장 단순하게는 연산의 이름을 변경하는 정도.
2. 대체 가능(Pluggable) 적응자
    - 클래스의 재사용성을 높이려면 누가 이 클래스를 사용할지에 대한 생각을 **최소화**해야.
    - 인터페이스의 변경이 필요하다면 클래스를 만들어 해결하면 됨.
    - 하나의 클래스를 설계할 때 모든 사용자가 원하는 표준화된 인터페이스를 정의해야 한다는 부담을 덜 수 있음.
        - 내가 개발한 클래스를 사용할 모든 사용자에게 동일한 인터페이스를 제공해야 한다는 가정을 배제할 수 있음.
        - (다른 말로, 클래스를 만들 때 모든 컨벤션이나 사용되는 인터페이스를 파악할 필요없이 구현해도 된다는 의미이지 않을까)
    - 인터페이스 개조를 담당하는 클래스를 대체 가능 적응자(pluggable adapter) 라고도 함.
    - 예시
        - `TreeDisplay` 위젯은 트리 구조를 그래픽적으로 보여주는 것. 어떤 특정 응용 프로그램에서 사용하는 특수 목적의 위젯.
        - `TreeDisplay` 위젯이 디스플레이할 객체들은 특정 인터페이스를 갖도록 해야 함. 이 객체들은 `Tree` 추상 클래스를 상속해야 함.
        - 이를 사용하는 응용프로그램은 디렉토리 구조가 될 수도, 클래스 구조가 될 수도 있음. 이들은 각각 다른 인터페이스를 가짐.
            - `GetSubdirectories()`, `GetSubclasses()` 등으로 표현됨.
        - `TreeDisplay` 위젯의 재사용이 가능하려면 서로 다른 인터페이스를 갖는 두 종류의 계층 구조라도 이들을 화면에 표시할 수 있어야 함.
        - `TreeDisplay` 는 자신이 아는 `Tree` 클래스의 인터페이스에 맞도록 이 인터페이스들을 적응시켜야 함.
3. 양방향 적응자를 통한 투명성 제공
    - 적응자가 모든 사용자에게 투명하지 않다는 문제.
    - 적응된 객체는 `Adaptee` 인터페이스를 만족하지 않고 `Target` 인터페이스를 만족함.
    - `Target` 이 필요한 사용자에게는 적응된 클래스를 사용할 수 있으나, `Adaptee` 객체를 통해 `Target` 을 사용해야 한다면 적응된 객체를 사용할 수 없음.
    - 양방향 적응이 되려면 두 상황을 모두 지원해야.
    - 양방향 적응자(two-way adapter)는 개조되는 두 클래스의 인터페이스를 모두 상속받아 정의. 다중상속을 이용하는게 좋음.
    - 예시
        - `Unidraw` 그래픽 편집기 프레임워크와 `QOCA` 제약 해결용 툴킷은, 서로 변수를 명시적으로 표현하는 클래스가 다름.
        - `Unidraw` 는 `StateVariable` 로 정의, `QOCA` 는 `ConstraintVariable` 로 정의.
        - 서로 처리를 전달하기 위해 `ConstraintStateVariable` 양방향 적응자를 두어 두 인터페이스에 대한 적응을 맡음.
            - 서로 다른 두 인터페이스간 데이터 변환을 맡을 듯.

## Implementation

### 1. 클래스 적응자를 구현

- `Adapter` 클래스는 `Target` 클래스에서 pubic으로 상속받고 `Adaptee` 는 private 으로 상속받아야 함.
- `Target` 에 정의된 인터페이스는 `Adapter` 에서도 public 으로 공개되지만, `Adaptee` 는 내부구현에 필요한 것이므로 사용자에게 알려질 필요가 없음.
- `Adapter`는 `Target`의 서브클래스이긴 하지만 `Adaptee` 의 서브클래스는 아니게 됨.

### 2. 대체 가능 적응자

- `Adaptee` 에 정의된 인터페이스들 중 적응이 필요한 연산의 최소 집합을 만든다.
- `TreeDisplay`를 위한 최소 인터페이스가 정의된 `Adapter`는 최소 두 개의 연산을 가질 것.
    - 계층 구조를 어떻게 그래픽적으로 노드화하여 보여줄 것인가 정의하는 연산(CreateGraphicNode), 자식 노드들을 어떻게 검색할 것인가 정의하는 연산(GetChildren).
- 세가지 구현 방법이 있음.

**(a) 추상 연산 사용**

- 범위가 제한된 `Adaptee` 인터페이스를 추상 연산으로 `TreeDisplay` 클래스에 정의.
    - `TreeDisplay` 의 모든 인터페이스를 추상 연산으로 정의해야 하지 않을까 싶다.
- 이 클래스를 상속받는 서브클래스를 정의하여 이 추상 연산에 대한 구현을 제공함.
    - `DirectoryTreeDisplay` 서브클래스에서 연산을 구현.
- `BuildTree()` 를 수행하면 `FileSystemEntity`로 접근하여 자식 노드를 얻어 그래픽 노드 처리를 하게 됨.
- 다른 서브클래스를 가지면 다른 개조 결과를 얻게됨.

![https://i.imgur.com/ukyzE8W.png](https://i.imgur.com/ukyzE8W.png)

**(b) 위임 객체를 사용**

- `TreeDisplay` 클래스가 자신에게 요청된 메시지를 다른 위임 객체에게 전달.
- 다른 위임 객체를 사용함으로써 다른 적응 전략을 구사함.
- `DirectoryBrowser` 클래스는 트리 구조를 계층적 디렉토리 구조로 개조하는 위임자 역할을 수행함.
- 위임 처리하려면 위임자를 맡은 명시적인 인터페이스 정의가 필요함.
- `TreeDisplay` 클래스가 요구하는 최소 인터페이스를 `TreeAccessorDelegate` 클래스에 넣음으로써 정의함.
- `TreeAccessorDelete` 에서는 위임받을 연산만 정의해야 함. 이 클래스는 추상 클래스.
- `TreeAccessorDelegate`를 상속하여 실제로 위임할 대상(DirectoryBrowser)에 이 인터페이스를 섞음.
- 이 방법이 `TreeDisplay` 클래스의 새로운 서브클래스를 정의하고 각 연산을 복합하는 것보다 쉽다.
    - `TreeDisplay` 를 `delegate`를 사용하도록 리팩토링할 수 있을 때 가능한 방법인 듯 하다.
    - 또한 `TreeAccessorDelegate` 를 명시적으로 상속받아 정의할 수 있을 때 가능.

![https://i.imgur.com/1yeCGDP.png](https://i.imgur.com/1yeCGDP.png)

**(c) 매개변수화된 적응자를 사용**

- 적응자의 매개변수화를 통해 대체 가능한 적응자를 만들 수 있음.
- 매개변수가 될 수 있는 블록 요소들은 서브클래싱 없이 개조를 지원함.
- 블록은 요청을 개조하고 적응자는 각 요청별로 하나의 블록을 저장함.
- `TreeDisplay` 클래스가 노드를 `GraphicNode` 로 바꾸는 블록과 노드의 자식들에 접근하려는 또 다른 블록을 저장한다.

```
directoryDisplay :=
	(TreeDisplay on: treeRoot)
		getChildrenBlock:
			[:node | node getSubdirectories]
		createGraphicNodeBlock:
			[:node | node createGraphicNode]
```

### pros and cons

**pros**

- Single Responsibility Priciple - every module or class should have responsibility over a single part of the functionality. that functionality should be entirely encapsulated by the class, module, or function.
    - 인터페이스나 데이터 변환 코드를 비즈니스 로직에서 분리할 수 있다.
- Open/Closed Principle - software entity의 source code를 변경하지 않고 extend할 수 있어야 한다.
    - client code를 변경하지 않고 새로운 adapter를 만들 수 있다.
    - polymorphism을 통해 다른 Adapter로 바꿀 수 있다.

**cons**

- service class를 바꿔서 클라이언트 코드에 맞추는 게 더 간단할 수도 있다.

### relations with other patterns

- Adapter는 현 객체의 인터페이스를 바꾼다. 하지만 Decorator는 객체의 인터페이스를 변경하지 않고 강화(기능 추가)한다. 따라서 Decorator는 재귀 포함(recursive composition)이 가능하지만 Adapter는 불가능하다.
- Adapter는 다른 인터페이스를 만든다. Proxy는 같은 인터페이스를 제공한다. Decorator는 강화된 인터페이스를 제공한다.
- Facade는 존재하는 객체의 새로운 인터페이스를 정의한다. Adapter는 존재하는 인터페이스를 사용 가능하도록 만든다. Adapter는 하나의 객체를 감싸지만, Facade는 전체 객체의 하위 시스템을 목표로 한다.
- Bridge, State, Strategy, Adapter는 모두 포함을 활용한다. 이는 특정 작업을 다른 객체에 위임하는 것을 의미한다.

## 해결하고 싶었던 의문점들

- 내부에 존재하는 라이브러리의 인터페이스를 위한 option, configuration object를 그대로 노출하는 게 옳을까?

## Offline notes
- Pluggable adapter. Does the word "pluggable" have a special meaning? Is this different from general adapters?
- How to read SmallTalk code - where are the parameters?

## ref

- [https://refactoring.guru/design-patterns/adapter](https://refactoring.guru/design-patterns/adapter)
- [https://www.dofactory.com/javascript/adapter-design-pattern](https://www.dofactory.com/javascript/adapter-design-pattern)
- [https://medium.com/better-programming/design-patterns-adapter-efb73c5090e6](https://medium.com/better-programming/design-patterns-adapter-efb73c5090e6)
- [https://www.programmingwithwolfgang.com/adapter-pattern/](https://www.programmingwithwolfgang.com/adapter-pattern/)
- [https://stackify.com/design-patterns-explained-adapter-pattern-with-code-examples/](https://stackify.com/design-patterns-explained-adapter-pattern-with-code-examples/)
- [https://www.oodesign.com/adapter-pattern.html](https://www.oodesign.com/adapter-pattern.html)
- [https://www.tutorialspoint.com/design_pattern/adapter_pattern.htm](https://www.tutorialspoint.com/design_pattern/adapter_pattern.htm)
- [https://sourcemaking.com/design_patterns/adapter](https://sourcemaking.com/design_patterns/adapter)
- [https://www.geeksforgeeks.org/adapter-pattern/](https://www.geeksforgeeks.org/adapter-pattern/)
- [https://en.wikipedia.org/wiki/Adapter_pattern](https://en.wikipedia.org/wiki/Adapter_pattern)