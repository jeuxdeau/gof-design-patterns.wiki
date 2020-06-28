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

![adapter pattern 1](https://imgur.com/jXDKKIL)

- 그림에서, `TextShape` 는 `Shape` 클래스를 상속받고 `TextView` 클래스의 인스턴스를 포함한다.
- `BoundingBox` 는 실제 구현을 제공할 `TextView` 클래스에 정의된 `GetExtent()` 를 호출하도록 구현.
- `TextShape` 는 `TextView` 에 정의된 인터페이스를 바꾸어 `Shape` 에 정의된 인터페이스와 부합하게 처리하여, `TextView`를 `TextShape` 적응자를 통해 **재사용**할 수 있게 됨.
- 적응자는 적응 대상 클래스가 제공하지 않는 기능을 제공하는 책임도 지니게 됨.
    - 사용자는 모든 `Shape` 객체를 다른 위치로 드래그할 수 있으나, `TextView`는 그 기능을 제공하지 않음.
    - `TextShape` 에 `Shape` 에 정의된 `CreateManipulator()` 을 정의.
    - `CreateManipulator()` 연산은 `Manipulator` 의 서브클래스인 `TextManipulator` 의 인스턴스를 생성해 반환함.
