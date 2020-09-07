[example 1](https://github.com/digression99/gof-design-patterns/blob/master/command/example-1.ts)

## intent

- request를 stand-alone object로 바꾸는 행동 패턴.
- 이렇게해서, request를 delay하거나, queueing하거나, undoable operation(undo)을 지원한다.

## problem

- text-editor app을 만드는데, `Button` 클래스는 툴바의 수많은 기능을 구현한다.
- `OKButton`, `CancelButton`, `ApplyButton` 등등을 만들어야 하는데, 핸들러를 구현하기 위해 모든 버튼에 대해 `Button` 에 대한 subclass를 만들 수 있다.
- 하지만 이 방법은, Subclass수를 늘려, 상위 `Button` 클래스에 수정이 발생했을 때 하위 클래스를 모두 바꿔주어야 할 수 있다.
- copy/paste 라는 operation을 구현할 때, 해당 동작은 버튼뿐만 아니라 직접 ctrl+c를 누르는 등 다른 상황에서도 일어날 수 있다.
- 이 기능을 다른 곳에서 똑같이 구현하면, 코드는 더러워질 것.

## solution

- the principle of separation of concerns에 의해 이 문제를 해결한다.
- GUI layer, business logic layer를 나눈다.
- 하나의 객체가, 다른 객체에 요청을 보내는 것.
- GUI object들은 이 요청을 직접 보내지 않는다. 대신 이 요청에 대한 디테일은 command클래스에 맡기고, 해당 GUI object들은 그 command class의 method를 실행하기만 하면 되게끔.

**command object**

- command object는 다양한 GUI와 business logic object의 link가 된다.
- GUI object는 어떤 business logic object가 특정 request를 받아 처리할지 알 필요가 없게 된다.
- GUI는 그저 command를 트리거 하기만 하면 된다.
- 그 다음으로 commands가 같은 interface를 구현하게 한다.
    - 대부분 parameter가 없는 하나의 메서드.
- 이 인터페이스는 같은 request sender로 concrete commands와의 커플링 없이 여러 커맨드를 사용할 수 있게 한다.
- sender에 연결된 command object를 런타임에 바꿀 수도 있다.

**command execution method는 파라미터가 없는데, 어떻게 request detail을 sender에게 보낼까?**

- command는 pre-configured되거나, 알아서 정보를 알아내야만 한다.

**text editor button 해결**

- `Button` 에는 command 레퍼런스가 있다.
- 클릭시, 버튼은 해당 커맨드를 실행하게 된다.
- 다양한 커맨드에 대한 객체를 구현하며, 이 커맨드 객체를 특정 버튼과 연결시킨다.
- menu, shortcut 등의 다른 GUI도 마찬가지로 구현될 수 있다.
- 유저와의 interaction이 있을 때, 특정 command가 실행되게 한다.
- 결국 command는 GUI와 business layer의 coupling을 줄이는 middle layer가 된다.

![structure](https://imgur.com/ZbWGFoN.png)

## Structure

**Sender(invoker)**

- request를 초기화한다.
- command object에 대한 reference를 가진다.
- sender는 receiver에게 request를 보내지 않고 command를 실행한다.
- client에게서 미리 만들어진 command를 받는다.

**Command**

- 주로 `execute()` 하나를 선언한다.

**Concrete Commands**

- 여러 종류의 요청을 직접 구현한다.
- concrete command 자체에서 요청을 처리하기보다는, 관련 business logic object에게 해당 요청을 전송하게 된다.
    - 하지만 코드를 간단하게 만들기 위해 기능이 합쳐질 수도 있다.
- 전송받은 객체에 대한 요청을 실행하기 위한 parameter를 필드로 가지고 있을 수 있다.
- 이 필드에 대한 초기화를 생성자에서만 할 수 있게 해, immutability를 보장할 수 있다.

**Receiver**

- business logic을 포함한다.
- 대부분의 command는 어떻게 request가 receiver에게 전달될지만을 핸들링한다. 사실상 receiver가 실제 일을 하는 것.

**Client**

- concrete command object를 만드는 역할을 수행한다.
- request parameter와 receiver instance를 command constructor에 전달한다.

---

- 커맨드 자체를 캐시할 수도 있다.

## **Pseudocode**

- editor의 state를 바꾸는 command는 editor state의 backup copy를 만든다.
- command가 실행되면, command history에 넣어진다.
- 유저가 revert를 원한다면, 가장 최근의 history를 꺼내서 editor state를 복구한다.
- client code는 concrete command class와 커플링이 없는데, 그 이유는 command interface와 통신하기 때문.

## Applicability

**operation을 객체로 바꾸고 싶을 때 사용한다**

- 어떤 method call을 객체로 바꾼다.
- operation을 함수의 인자로 전달하거나, 다른 객체 내부에 저장하거나, 연결된 커맨드를 바꾸는 등의 행위가 가능하다.

**operation을 queueing하거나, 스케쥴하거나, remote에서 실행할때 사용한다**

- operation을 string으로 serialize하여 DB 등에 저장할 수 있다.
- 이 string은 원래 initial command object가 된다.
- 따라서 operation을 연기하거나, 특정 시간에 실행되도록 스케쥴할 수 있다.
- 추가로, queue에 넣거나, log를 찍을 때도 좋다.

**reversable operation을 구현할 때 사용한다**

- 특정 operation을 되돌리기 위해서는 operation의 히스토리가 필요하다.
- command history는 app state와 함께 실행된 command를 저장하는 stack이다.
- 단점은, 특정 app state가 private일 수 있어 저장하기 쉽지 않다는 점.
    - 이것은 memento pattern으로 해결한다.
- state backup은 ram을 많이 잡아먹는다.
    - 과거 state를 복구하기보다는, inverse operation을 실행하도록 하여 해결한다.
    - 하지만 굉장히 어렵거나, 구현하기 불가능할 수도 있다.

## Implementation

- command interface를 하나의 실행 메서드로 선언한다.
- 개별 request를 concrete command class들로 하나씩 구별한다.
- request arguments, receiver object reference 등을 생성자의 인자로 받아야 한다.
- sender 역할을 할 클래스를 만든다.
    - sender는 command interface로만 통신하게 된다.
    - sender는 직접 command object를 생성하지 않고, client code로부터 얻는다.
- sender가 receiver에게 직접 요청을 전달하기 보다는, 커맨드를 실행하게 구현한다.
- client는 다음 순서로 객체를 초기화한다.
    - receiver를 만든다.
    - command를 만들어 receiver와 연동한다.
    - sender를 만들어 특정 command와 연동한다.

---

- receiver에 전달하지 않고, 그냥 커맨드가 요청을 처리할 수도 있다.

## Pros and cons

- SRP - operation을 발생하는 객체와 처리하는 객체를 구분한다.
- OCP - 존재하는 client code를 건드리지 않고 새로운 command를 추가할 수 있다.
- undo/redo, deferred execution 등을 구현한다.
- 간단한 여러개의 커맨드를 한개의 복잡한 커맨드로 만든다.

---

- sender와 receiver 사이의 전혀 새로운 layer를 만들어, 코드를 더 복잡하게 만든다.

## Relations with other patterns

- chain of responsibility는 요청을 receiver의 chain으로 보낸다.
- command는 sender, receiver간 unidirectional connection을 만든다.
- mediator는 sender, receiver간 direct connection을 제거하고, mediator object를 통해 통신하도록 강제한다.
- observer는 receiver가 동적으로 요청을 구독하거나, 구독 취소를 할 수 있게 한다.

---

- chain of responsibility의 핸들러는 command 패턴으로 구현될 수 있다.
- 같은 context object안에서 서로 다른 operation을 실행할 수 있게 된다.
- 요청 자체가 command object라면, 같은 operation을 서로 다른 context에서 실행하게 된다.

---

- command, memento를 함께 사용하여 undo를 구현한다.
- memento는 command가 실행되기 전에 state를 저장한다.

---

- command, strategy는 비슷하게 보이는데, 특정 action를 pameterize할 수 있기 때문이다.
- 하지만 차이점이 존재한다.
    - strategy는 같은 것을 하기 위한 서로 다른 방법을 정의한다.
    - 하나의 context class안에서 서로 다른 방법을 사용하게 한다.

---

- prototype은 history에 command를 저장할때 도움된다.
    - command의 clone을 만들어, history에 넣는다.

---

- visitor를 command의 강력한 버전으로 볼 수 있다.
- 서로 다른 다양한 객체에 대해 operation을 실행하게 된다.

## Ideas

- `execute()` 는 인자가 없긴 하지만, application을 직접 변경한다는 점에서 side effect가 있다고 할 수 있다.
- `MacroCommand` 는 다른 커맨드를 실행시켜주는 커맨드.

## ref

- [https://refactoring.guru/design-patterns/command](https://refactoring.guru/design-patterns/command)
- [https://en.wikipedia.org/wiki/Command_pattern](https://en.wikipedia.org/wiki/Command_pattern)
- [https://medium.com/@abhiaiyer/the-command-pattern-c51292e22ea7](https://medium.com/@abhiaiyer/the-command-pattern-c51292e22ea7)
- [https://medium.com/front-end-weekly/the-command-design-pattern-in-javascript-e0e202d04903](https://medium.com/front-end-weekly/the-command-design-pattern-in-javascript-e0e202d04903)