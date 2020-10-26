# State
Also Known As: Object for State

## Code
![TCPConnection](http://www.cs.unb.ca/~wdu/cs4015w02/ch5j_files/state-eg.gif)
```cpp
class TCPConnection {
 private:
  friend class TCPState;
  // 현재 state를 객체 내부에 두고 state가 바뀔 때마다 인스턴스를 바꿈
  TCPState* _state; 
  void ChangeState(TCPState* s) {
    _state = s;
  };
  
 public:
  TCPConnection() {
    _state = TCPClosedState::Instance();
  };

  // state에 따라 요청에 다르게 반응함
  void Open() { _state->Open(this); }
  void Close() { _state->Close(this); }
  void Send() { _state->Send(this); }
};

// 추상 클래스. State를 표현하는 서브클래스들의 공통 인터페이스를 정의함.
class TCPState {
 public:
  virtual void Open(TCPConnection*);
  virtual void Close(TCPConnection*);
  virtual void Send(TCPConnection*);

 protected:
  void ChangeState(TCPConnection* t, TCPState* s){
    t->ChangeState(s);
  }
};

class TCPEstablishedState : public TCPState {
 public:
  static TCPState* Instance();

  virtual void Close(TCPConnection* t) {
    ChangeState(t, TCPListenState::Instance());
  }
};

class TCPClosedState : public TCPState {
 public:
  static TCPState* Instance();

  virtual void Open(TCPConnection* t) {
    ChangeState(t, TCPEstablishedState::Instance());
  }
};

class TCPListenState : public TCPState {
 public:
  static TCPState* Instance();

  virtual void Send(TCPConnection* t) {
    ChangeState(t, TCPEstablishedState::Instance());
  }
};
```

## Applicability
1. 런타임에 객체(`TCPConnection`)의 행동이 상태(`TCPState`)에 따라서 바뀌는 경우
2. 상태에 따라 달라지는 분기 처리가 너무 많아질 때

## Structure
![Structure](http://www.cs.unb.ca/~wdu/cs4015w02/ch5j_files/state.gif)
- Context(`TCPConnection`): 클라이언트 인터페이스. ConcreteState 인스턴스를 포함함.
- State(`TCPState`): ConcreteState의 인터페이스를 정의하는 추상 클래스
- ConcreteState(`TCPEstablished`, `TCPListen`, `TCPClosed`): Context에 따라 처리되어야 할 실제 행동을 구현함

## Collaborations
1. 클라이언트가 요청(`Open()`, `Close()`, ...)을 보낸다.
2. Context는 요청과 **자기 자신**(`this`)을 현재의 ConcreteState로 전달한다.

## Consequences
### 새로운 상태
1. State 패턴을 사용하는 경우, 새로운 ConcreteState 클래스를 정의하면 된다. 
2. State 패턴을 사용하지 않는 경우, case문이 반복적으로 나오게 되고 새로운 상태가 추가될 때마다 여러 연산을 변경해야 한다.

```cpp
enum State {
  ESTABLISHED,
  LISTEN,
  CLOSED,
  ...,
  NEWSTATE
};

void Open(State s) {
  switch (s) {
    case ESTABLISHED:
      // ...
    case LISTEN:
      // ...
    case NEWSTATE:
      // 새로운 상태에 따라 분기 추가
    }
}

void Close(State s) {
  switch (s) {
    case ESTABLISHED:
      // ...
    case LISTEN:
      // ...
    case NEWSTATE:
      // 새로운 상태에 따라 분기 추가
    }
}
```

### 상태 전이
```cpp
_state = "CLOSED"; // 값을 할당하는 것뿐...
_state = TCPClosedState::Instance(); // 별도의 객체를 만들어서 상태 전이가 명확하다.
```

### 상태 객체 공유
플라이급 객체로 만들어서 여러 Context 클래스의 인스턴스로 공유할 수 있다.

## Implementation
### 상태 전이는 State 객체가 한다.  
자기 다음에 나오는 상태가 무엇이고, 언제 상태 전이가 될지를 정한다. State 객체가 적어도 자기 다음에 오는 다른 State 서브클래스를 알아야 하기 때문에 서브클래스들 사이에 종속성이 생길 수 있다.  

### [State-transition table](https://en.wikipedia.org/wiki/State-transition_table)과의 비교  
![State-transition table](https://img.homeworklib.com/questions/36f7f5a0-9211-11ea-85ae-575a9a8a1475.png)  
현재 상태, 입력 값과 상태 전이를 매핑한 것.

- State 패턴을 사용하지 않으면서, if, switch 같은 조건문을 테이블 탐색 코드로 바꿀 수 있다.
  - 간혹 테이블 탐색이 함수 호출보다 비효율적일 수도 있다. (?)
- 상태 전이 기준이 불명확해지며 이해하기 어렵다.
- 상태 전이에 따른 동작을 추가하기 어렵다. 테이블에 처리 내용도 추가해야 한다.

State 패턴의 주 목적은 상태별로 다른 행동을 별도의 클래스를 만드는 것이고, 테이블 방법은 상태 전이를 정의하는 쪽에 초점을 맞추는 것이다.  

### 상태 객체의 생성과 소멸
1. 필요할 때만 생성하고, 필요 없으면 없앤다. (실행되기 전까지 어떤 상태일지 모르거나, 상태가 자주 변하지 않을 때)
2. 미리 만들어 두고 없애지 않는다. (상태 변화가 수시로 일어날 때)

### 동적 상속
[Self](https://en.wikipedia.org/wiki/Self_(programming_language))와 같은 언어는 Context 객체가 런타임에 자신의 클래스를 변경하도록 할 수 있다. (...)

## Known Uses
1. TCP 연결 프로토콜
2. 그림판 프로그램들  
![painter](http://www.cs.unb.ca/~wdu/cs4015w02/ch5j_files/state012.gif)
- 도구(동그라미, 네모, 세모)를 선택하면, 그림판의 상태가 바뀐다.
- 동그라미, 세모, 네모 등 상태 클래스에서 그리기 동작을 정의한다.