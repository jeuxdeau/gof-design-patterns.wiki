## Examples

## Intent

- 구현의 상세한 정보를 공개하지 않고 object의 이전 상태를 저장하고 복원하는 디자인 패턴.
- snapshot 이라고도 불림.

## Problem

- text editor app을 만드는데, undo operation 기능을 넣고 싶다.
- state snapshot을 만들려면, 객체의 모든 필드를 돌면서 값들을 복사해야 한다.
- 그러나 객체의 private field에 있는 정보들은 쉽게 복사할 수 없다.
- 모든 필드가 public이라고 해도, 특정 필드가 변경되면 영향받는 모든 필드들에 대한 복사 코드를 바꿔주어야 한다.
- editor state의 snapshot을 만들려면, text, cursor coordinates, scroll position 등의 정보를 container object 등에 저장해야 한다.
- 이 컨테이너는 메서드는 없고 필드만 있는 클래스가 된다.
- 결국 모든 필드를 public으로 만들거나, snapshot을 만들 수 없거나 둘중 하나이다.

## Solution

- 이 문제는 broken encapsulation때문에 발생한다.
    - 한 객체가 또 다른 객체의 private space를 침범하지 않게 해야 한다.
- 메멘토 패턴은 originator object에 state snapshot을 생성하는 작업을 위임한다.
- object state는 memento라 불리는 특별한 객체에 저장된다.
- memento는 그것을 생성한 객체 말고는 접근할 수 없다.

---

- memento는 caretakers라 불리는 다른 객체 안에 저장되며, limited interface 로만 통신한다.
- originator는 메멘토 안의 필드에 접근할 수 있으며, 이전 state를 언제든지 복원한다.
- text editor에서는 history 가 caretaker의 역할을 한다.
- caretaker안의 메멘토들은 editor에서 어떤 작업을 할 때 마다 늘어난다.
    - memento stack을 렌더할 수도 있다.
- 유저가 undo를 실행하면, history는 most recent memento를 stack에서 가져와 editor에 넘기고, roll-back을 요청한다.

## Structure

### Nested class 구현

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0e9f686b-c72c-44e5-9f49-0e0777c3ffea/Screen_Shot_2020-10-09_at_6.12.08_PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0e9f686b-c72c-44e5-9f49-0e0777c3ffea/Screen_Shot_2020-10-09_at_6.12.08_PM.png)

**Originator**

- 자신의 state에 대한 snapshot을 생성하고 복구한다.

**Memento**

- originator state의 snapshot을 저장하는 value object.
- constructor를 통해 데이터를 한번만 넘기고, immutable하게 관리해야 한다.

**Caretaker**

- originator의 state를 언제, 왜 capture할지, 그리고 언제 복구할지 안다.
- 메멘토 스택을 저장하는 방식으로 originator의 state를 저장한다.
- originator의 restoration method를 이용해 상태를 복구하게 된다.

---

- 이런 구조에서, memento는 originator에 nested 되어 있다.
- originator는 memento의 필드와 메서드에 접근할 수 있다.

### intermediate interface 구현

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c208b3f1-8c4e-4079-9b63-0a294bb3f33d/Screen_Shot_2020-10-09_at_6.12.38_PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c208b3f1-8c4e-4079-9b63-0a294bb3f33d/Screen_Shot_2020-10-09_at_6.12.38_PM.png)

- nested class를 지원하지 않는 경우 유용하다.
- memento와 caretaker는 explicitly declared intermediary interface만으로 통신하게 한다.
    - memento의 메타데이터에 관련된 메서드만을 정의한다.
- originator는 memento object와 직접적으로 통신할 수 있다. 하지만 memento object의 모든 필드와 메서드가 public이어야만 한다.

### stricter encapsulation

- memento를 통한 originator state의 접근을 방지하고자 할 때 사용한다.

---

- 여러 타입의 originator, memento가 존재한다.
- 각 originator는 각각에 해당하는 memento가 있다.
- originator, memento모두 state를 숨긴다.
- caretaker는 originator로부터 독립되었는데, restoration method가 memento에 정의되었기 때문.
- memento의 생성자로 originator가 넘겨진다. memento는 originator state를 복원한다.

## Applicability

object의 상태를 저장하고, 나중에 복원하기 위해 snapshot을 만들 때.

- memento는 object state의 full copy를 저장한다.
- restore기능은 transaction 상황에서도 유용하다.

객체의 필드, getter, setter에 대한 직접 접근이 encapsulation을 위반할 때.

- 원하는 객체가 자신의 state에 대한 snapshot을 만들게 하므로, 안전하게 데이터를 관리한다.

## Implementation

- originator가 무엇인지를 파악한다.
    - 여러개가 될 수도 있다.
- memento class를 만든다.
    - originator class의 필드를 복사한다.
- originator 클래스 안에 nested class로 메멘토를 만든다.
    - nested class가 안되면 blank interface를 만들어 다른 객체들이 메멘토를 참조할 때 사용한다.
    - metadata를 넣을 수는 있으나 originator의 상태를 노출하지는 않는다.
- originator class에 메멘토를 생성하기 위한 메서드를 추가한다.
    - 리턴 타입은 새로 만든 interface
- originator의 상태를 복구하기 위한 메서드를 만든다.
    - memento object를 argument로 받는다.
    - 이 argument도 역시 새로 만든 interface.
- caretaker는 originator에서 언제 새로운 memento를 요청할지 알아야 한다. 또 어떻게 저장하고 언제 복구할지 알아야 한다.

---

- caretaker와 originator사이의 링크는 memento class 내부로 들어갈 수도 있다.
    - 이 경우 메멘토는 그 메멘토를 생성한 originator와 연결되어야 한다.
    - restoration method는 메멘토 클래스 내부로 들어간다.
    - **이때는 memento class가 originator의 nested class로 있거나, originator가 state를 override하기 위한 적절한 메서드가 제공될 때 유효하다.**

## Pros and cons

- encapsulation을 위반하지 않고 snapshot을 만들 수 있다.
- originator state에 관한 history를 caretaker가 관리하게 함으로써 코드를 간결하게 만든다.

---

- client 메멘토가 자주 만들어지면 RAM소모가 심하다.
- caretaker는 obsolete된 메멘토를 제거하기 위해 originator lifecycle을 관리해야 한다.
- dynamic programming language에서는 memento 내부의 state가 안전한지를 보장하지 못한다.

## Relations with other patterns

- undo를 구현할 때 command와 memento를 같이 사용할 수 있다.
- memento와 iterator를 같이 사용해 현재 iteration state를 캡쳐하고 롤백할 수 있다.
- prototype이 memento의 간단한 대안이 될 수 있다.
    - history에 저장하고 싶은 상태가 간단하고 external resource에 대한 링크가 없거나 링크를 재생성하기 간편할 때 사용한다.

## Ideas

- memento + command를 이용해 한번 구현해봐도 좋을듯 싶다.