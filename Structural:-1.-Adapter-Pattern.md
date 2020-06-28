## 의도

- 클래스 인터페이스를 사용자가 기대하는 인터페이스 형태로 적응(변환)한다.
- 서로 일치하지 않는 인터페이스를 갖는 클래스들을 함께 동작한다.

> Wrapper 라고도 한다.

## 동기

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

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/26b90031-3045-4d32-881d-a2ebace9a2f4/Screen_Shot_2020-06-28_at_10.28.35_AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/26b90031-3045-4d32-881d-a2ebace9a2f4/Screen_Shot_2020-06-28_at_10.28.35_AM.png)

- 그림에서, `TextShape` 는 `Shape` 클래스를 상속받고 `TextView` 클래스의 인스턴스를 포함한다.
- `BoundingBox` 는 실제 구현을 제공할 `TextView` 클래스에 정의된 `GetExtent()` 를 호출하도록 구현.
- `TextShape` 는 `TextView` 에 정의된 인터페이스를 바꾸어 `Shape` 에 정의된 인터페이스와 부합하게 처리하여, `TextView`를 `TextShape` 적응자를 통해 **재사용**할 수 있게 됨.
- 적응자는 적응 대상 클래스가 제공하지 않는 기능을 제공하는 책임도 지니게 됨.
    - 사용자는 모든 `Shape` 객체를 다른 위치로 드래그할 수 있으나, `TextView`는 그 기능을 제공하지 않음.
    - `TextShape` 에 `Shape` 에 정의된 `CreateManipulator()` 을 정의.
    - `CreateManipulator()` 연산은 `Manipulator` 의 서브클래스인 `TextManipulator` 의 인스턴스를 생성해 반환함.
    - `Manipulator` 는 사용자 요청에 따라 `Shape` 인스턴스를 어떻게 움직여야 하는지 알고 있는 추상클래스. 따라서 각 그래픽 요소별로 서브클래스의 정의가 필요함.

## 활용성

- 기존 클래스를 사용하고 싶은데 인터페이스 맞지 않는 경우 사용.
- 이미 만든 것을 재사용하고자 하나, 이 재사용 가능한 라이브러리를 수정할 수 없을 경우 사용.
- [객체 적응자(object adapter) 에만 해당] 이미 존재하는 여러 서브 클래스를 사용해야 하는데, 이 서브 클래스들의 상속을 통해 이들의 인터페이스를 다 개조하는 게 현실성이 없을 때 사용. 객체 적응자로 부모 클래스의 인터페이스를 변형하는 게 더 바람직함.

## 구조

- 클래스 적응자는 다중 상속을 활용, 한 인터페이스를 다른 인터페이스로 적응시킴.

[Imgur](https://i.imgur.com/blJtv9W.png)

![imgur image](https://i.imgur.com/blJtv9W.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f4dcff07-7c60-457d-91e5-316d624da7ed/Screen_Shot_2020-06-28_at_10.53.36_AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f4dcff07-7c60-457d-91e5-316d624da7ed/Screen_Shot_2020-06-28_at_10.53.36_AM.png)

- 객체 적응자는 객체 합성을 써서 이루어짐.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/719c0e0e-d8d1-4a48-9c2b-2ec3862014ad/Screen_Shot_2020-06-28_at_10.53.40_AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/719c0e0e-d8d1-4a48-9c2b-2ec3862014ad/Screen_Shot_2020-06-28_at_10.53.40_AM.png)

## 참여자

- Target
    - 사용자가 사용할 응용 분야에 종속적인 인터페이스를 정의함.
    - `Shape` 가 해당.
- Client
    - `Target` 인터페이스를 만족하는 객체와 동작할 대상.
    - `DrawingEditor` 가 해당.
- Adaptee
    - 인터페이스의 적응이 필요한 기존 인터페이스를 정의하는 클래스.
    - `TextView` 가 해당.
- Adapter
    - Target 인터페이스에 Adaptee의 인터페이스를 적응시키는 클래스.

## 협력 방법

- 사용자는 적응자(adpter)에 해당하는 클래스의 인스턴스에게 연산을 호출함.
- 적응자는 해당 요청을 수행하기 위해 적응대상자(adaptee)의 연산을 호출.
- user → client → adapter → adaptee

## 결과

### 클래스 적응자

- `Adapter` 는 `Adaptee` 를 `Target` 클래스로 변형하는데, 이를 위해 `Adaptee` 클래스를 상속받아야 하므로 하나의 클래스와 이 클래스의 모든 서브클래스들을 개조할 때라면 클래스 적응자 방식을 사용할 수 없음.
    - `Adapter` 는 `Adaptee` 를 상속받고 `Adaptee`의 서브클래스는 상속받지 않으므로 `Adaptee`의 서브클래스에 정의된 기능들을 사용할 수 없음.
- `Adapter` 는 `Adaptee` 를 상속하므로 `Adaptee` 에 정의된 행동을 재정의할 수도 있음.
- 한 개의 객체(Adapter)만 사용하며 `Adaptee`로 가기 위한 추가적인 포인터 간접화는 필요하지 않음.
    - 객체 적응자처럼 내부에 포인터나 레퍼런스 변수를 두지 않는 것을 말하는 듯 하다.

### 객체 적응자

- `Adapter` 클래스 하나로 수많은 `Adaptee` 클래스와 동작할 수 있게 됨.
    - `Adaptee`의 인스턴스를 관리할 수도, `Adaptee` 를 상속받는 다른 서브클래스들의 인스턴스로 관리할 수 있음.
- `Adaptee` 클래스 행동을 재정의하기가 어려움.
    - 하려면 `Adaptee` 클래스를 상속받은 새로운 서브클래스를 만들고 `Adapter` 에서 그 클래스를 참조하도록 해야함.

### 고려해야 할 추가 사항들