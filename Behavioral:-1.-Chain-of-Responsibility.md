# 책임 연쇄 패턴

* 책임을 핸들링 하는 핸들러가 있다.
* 이 핸들러는 최대한 해결할 수 있는 만큼 처리를 하고 (아무 일도 할 수 없을 수 있다)
* 다음 핸들러로 책임을 넘긴다.

## 대표적인 예시로 생성자 안에 super 를 넣는 것이 있다.

```java
class AA extends A {
    public AA(){
        Logger.log("AA다");
        super();
    }
}

class A {
    public A() {
        Logger.log("A다");
    }
}
```

## 실제 서비스 안에서 구현하는 경우는 어떤 식인가?

```java
class 나 {
    private AnswerableContact 콜센터;

    public void 내가_모든걸_다_해도_되지만 () {};
    public void 중요한_정보는_전문가에게_물어보자 () {};

    public void 공사_시설_관련정보_찾기(Inquiry inquiry){
        콜센터.answerByCall(new CallInquiry(inquiry));
        return inquiry.getResponse;
    };
}

class 콜센터 extends AnswerableContact {
    private List<AnswerableContact> 전화번호부;

    public AnswerableContact 전화찾기(CallInquiry inquiry) {
        return 전화번호부.get(randomInt(0, 전화번호부.size()));
    }

    @Override
    public void answerByCall(CallInquiry inquiry) {
        inquiry.getResponse.add("전화 돌려 드리겠습니다~");
        전화찾기(inquiry).answerByCall(inquiry);
    }
}

class 시설관리자 extends AnswerableContact {
    private AnswerableContact 공사관리자;

    @Override
    public void answerByCall(CallInquiry inquiry) {
        boolean isSatisfied = processAnswer(inquiry);
        if (!isSatisfied) {
            inquiry.getResponse.add("아 일단은 그 부분은 공사관리소에서 담당하고 있는 일이에요. 그쪽으로 전화를 돌려드릴게요~");
            공사관리자.answerByCall(inquiry);
        }
    }

    @Override
    protected boolean processAnswer(CallInquiry inquiry) {
        inquiry.getResponse.add("네 시설관리소입니다~");
        return inquiry.isSatisfied();
    }
}

class 공사관리자 extends AnswerableContact {
    private Contact 시설관리자;

    @Override
    public void answerByCall(CallInquiry inquiry) {
        boolean isSatisfied = processAnswer(inquiry);
        if (!isSatisfied) {
            inquiry.getResponse.add("아 일단은 그 부분은 시설관리소에서 담당하고 있는 일이에요. 그쪽으로 전화를 돌려드릴게요~");
            시설관리자.answerByCall(inquiry);
        }
    }

    @Override
    protected boolean processAnswer(CallInquiry inquiry) {
        inquiry.getResponse.add("네 공사관리소입니다~");
        return inquiry.isSatisfied();
    }
}
```

> 참고로 위 예시는
>
> 책임 연쇄에 있어 사이클이 발생하며 처리 로직의 종료 가능성이 없을 수도 있기 때문에 프로그램이 위험하고
>
> 처리로직이 CallInquiry::isSatisfied 에 의존하고 있어 썩 좋지 않은 예시입니다.

## 언제 사용해야 하는가?

* `입력 -> 처리 -> 출력` 의 기본적인 시스템 로직이
* 간단하면 하나의 객체에서 처리될 수 있겠지만
* 점점 처리 로직이 복잡해짐에 따라
* `입력` 부분과 `처리` 부분의 결합도가 증가해진다.
* 이를 해소하기 위해 처리를 여러 객체에서 처리될 수 있게 분리하고
* 각 처리 객체들은 하나의 책임을 갖고 `특정 처리`에 집중할 수 있게 구성된다.

## 책에서 소개된 개념

1. 참여자
    1. Client = Sender : 처리 객체를 호출하는 객체 (송신 측 인터페이스)
    1. Handler : 처리 객체 (수신 측 인터페이스)
    1. ConcreteHandler : Handler 를 상속받은 처리 객체. client 나 이전 handler 가 보낸 요청을 처리하고 다시 연결된 다음 후속처리자에게 요청
1. 패턴의 아이디어
    1. 메시지 송신과 수신 측을 분리한다.
    1. 각 연결고리가 같은 핸들링 인터페이스를 가질 수 있게 클래스 계통으로 정의한다.
1. Client 가 처리 요청을 하면 그 요청에 대한 책임이 있는 ConcreteHandler 를 만날때까지 연결고리를 따라 요청이 전달되고 요청 처리가 완료되면 return

## 언제 쓰면 좋은가?

1. 하나 이상의 객체가 요청을 처리했으면 좋겠는가? (요청 처리가 복잡한가?)
1. 그 중 어떤 것이 선행자 인지 애매한가? (모든 책임 연쇄를 거치면서 다 처리해버리면 된다)
1. 받을 객체를 명시하지 않고 여러 객체 중 하나에게 처리를 요청하고 싶을 때 (위와 같은 이유)
1. 요처을 처리할 수 있는 객체 집합이 동적으로 정의되어야 할 때

## 장점

1. 객체간 행동적 결합도가 적어짐
    - 클라이언트는 객체 체인에서 무엇이 일어나는지 알 필요 없음
1. 처리 객체의 책임이 분명하다 = 유연하다
    - 런타임에 객체 연결 고리를 변경하거나 추가하여 책임을 변경/확장 가능하다

## 단점

1. 메시지 수신이 보장되지 않는다.
    - 열심히 요청에 알맞은 ConcreteHandler 를 찾지만 없을 수도 있다. 요청이 처리되지 않은 체로 버려질 수도 있다.

## 구현 전략

1. 후속 처리자 연결 고리 구현
    - 새로운 연결 : 다음 후속처리자를 composite 하든지 해서 만든다.
    - 기존 연결 사용 : 예를 들어 이미 설계된 구조가 [전체-부분] 구조로 되어있어서 상위나 하위에 대해 가리키고 있는 상황일 수 있다. 이 때는 굳이 새로운 연결을 만들지 않아도 기존 인스턴스에 요청하면 된다. 하지만 그 구조가 연결 고리를 정의하기 애매한 구조라면 내용이 중복되더라도 연결 정보를 위한 구현이 필요하다.
1. 후속 처리자 연결
    - Handler 의 구현에서 `(1) 후속처리자 를 (인스턴스든 뭐든) 어떻게 갖고 있을 것인지`, `(2) 후속처리 메서드` 를 구현해야 한다.
    - 아래 예시 (책에서 발췌) 를 참고 바람
    ```cpp
    class HelpHandler { // 인터페이스
    public:
        // (1) 생성 시 후속처리자를 받아 갖고 있겠다
        HelpHandler(HelpHandler* s) : _successor(s) {};

        // (2) 기본 메서드의 기능으로 아무것도 하지 않고 후속처리자에 토스하겠다. 필요시 하위 클래스에서 재정의한다.
        virtual void HandleHelp() {
            if(_successor) {
                _successor->HandleHelp();
            }
        }

    private:
        HelpHandler* _successor;
    };
    ```

1. 처리 요청의 표현부 정의
    - 기본적으로는, 위 예시처럼 (`_successor->HandleHelp()`) HandleHelp 라고 하드코딩 함으로써 후속 처리 요청의 표현이 이루어지고 있다.
        - 이는 Handler 에서 정의한 범위에서만 요청할 수 있는 제한적인 특징을 갖고 있다.
    - 처리를 좀 더 다채롭게 하기 위해서 매개변수와 타입을 활용하면 다음과 같이 구현할 수 있다.
    ```cpp
    void Handler::HandleRequest (Request* theRequest) {
        switch (theRequest->GetKind()) {
            case Help:
                // 인자를 적당한 타입으로 변경
                HandleHelp((HelpRequest*) theRequest);
                break;

            case Print:
                HandlePrint((PrintRequest*) theRequest);
                // …
                break;

            default:
                // …
        }
    }
    ```

    - 이 경우 추가적인 처리로직인 HandleXXXX 가 추가되었다고 가정했을때 상속해서 다음과 같이 구성할 수도 있다.
    ```cpp
    // @Override
    void ExtendedHandler::HandleRequest (Request* theRequest) {
        switch (theRequest->GetKind()) {
            case XXX:
                // handle XXX
                break;

            default:
                Handler::HandleRequest(theRequest);
        }
    }
    ```
1. 스몰 토크 : doesNotUnderstand 메커니즘 사용하면 용이 (자세한 설명 생략)

## 여담

대부분의 경우 연결 고리를 만들기 위해 Composite (복합체 패턴) 하여 사용하게 된다.