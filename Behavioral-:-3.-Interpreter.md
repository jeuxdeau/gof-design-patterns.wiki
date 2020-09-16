# Interpreter
## 의도
* 요구사항에 대해 특정 도메인이나 기능에 특화된 언어로 기술된 표현과, 해당 문장을 해석하는 인터프리터를 정의

## 동기
* 특정 도메인에 대해 더 간결하고 효율적으로 표현할 수 있게 정의된 언어들이 있다
* 해당 언어로 기술된 표현을 사용하기 위해 그 표현을 해석하는 절차가 필요하다
* 어떤 패턴에 부합하는 문자열을 찾고 싶을 때
	* 패턴을 포함하는 문자열을 탐색하는 알고리즘을 작성한다?
		* 찾으려는 패턴이 추가될 때 마다 매번 새로운 알고리즘을 작성?
* 패턴에 부합하는 표현식을 해석하는 알고리즘을 한번만 작성해두면 새로운 패턴에 대한 요구사항이 발생해도 패턴에 부합하는 표현식만 정의하면 된다

## 인터프리터 패턴 동작
* 문법을 정의하는 방법, 문장을 구성하는 방법, 문장을 해석하는 방법
* 클래스로 각각의 문법이 갖는 규칙을 정의
* 문법이 정의한 표현식을 추상 구문 트리로 표현

### 활용성
* 해석이 필요한 언어가 존재할 때
* 추상 구문 트리를 사용해 언어의 문장을 표현할 때
	* 추상 구문 트리를 생성하는 방법은 인터프리터 패턴의 영역이 아님

* 언어의 문법이 간단한 경우 더 효율적
* 복잡한 경우엔 추천하지 않음
* 효율성은 크게 고려할 사항이 아님
	* 애초에 파스 트리를 직접 해석하는게 그렇게 효율적인 방법이 아님

### 구조
![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Interpreter/interpreter003)
* AbstractExpression
	* abstract  `interpret()`  정의
* TerminalExpression

	* 문법에 정의한 터미널 기호에 대한 해석 방법을 구현하고 있는 클래스
* NonterminalExpression
	* AbstractExpression 의 확장
	* 터미널 기호가 아닌 기호들에 대한 해석 방법을 구현하고 있는 클래스
	* 표현식 종류에 따라 해당 표현식이 가지고 있는 표현 기호들에 대응하는 인스턴스 변수를 가지고 있어야 함
		* 즉, 필드에 다른 NonterminalExpression 을 가질 수 있음 (sub expression)
* Context
	* 해석하려는 표현식 or 해석에 필요한 정보들을 가지며 관리하는 객체
* Client
	* 추상 구문 트리
	* NonterminalExpression 과 TerminalExpression 클래스의 인스턴스로 구성
	* 각 인스턴스의 `interpret()` 연산 호출

### 동작
* NonterminalExpression 과 TerminalExpression 인스턴스로 구성된 추상 구문 트리 생성
* `interpret()` 을 호출하여 해석을 시작하는데, 이 때 초기화된 context 는 해석에 필요한 정보들을 가지게 된다
* Expression 인스턴스들은 재귀적으로 `interpret()` 을 호출해가며 처리
	* 처리 과정에서 발생하거나 필요로 하는 상태는 context 로 처리

## 장점
* 문법의 변경과 확장에 용이
	* 문법의 구조를 클래스로 표현하고 있어 문법의 변경이나 확장 요구에 유연하게 대처할 수 있다
* 문법 구현에 용이
	* 추상 구문 트리를 구성하는 각 노드들(클래스들) 의 구현이 비슷하다
	* 각각의 클래스 구현은 단순한 편이라 난이도가 높지 않음
* 새로운 표현식 해석 방식을 추가하는데 용이
	* 추가하려는 새로운 연산을 정의하고 구현하면 됨

## 단점
* 복잡한 문법은 관리가 어려움
	* 문법의 구조를 클래스로 관리하고 있어 문법이 복잡해지면 클래스들의 개수도 늘어나고 관계도 복잡해짐 (컴파일러 생성기, 파서 생성기를 사용하는 게 더 좋은 방법)

## 구현
* 추상 구문 트리 생성
	* 주어진 표현식을 파싱해서 Expression 인스턴스들로 구성된 추상 구문 트리를 만들어야 함
* `interpret()` 연산 정의
	* 표현식을 구현하는 클래스에서 꼭 직접 구현하지 않고 **방문자 패턴**을 사용해 위임하는 방법도 있음 
		* 추가하려는 연산이 많아지는 경우 모든 클래스에서 불필요하게 각각의 연산들을 다 구현해야 할 필요가 발생할 수 있다
* 플라이급 패턴을 사용해 Terminal 기호를 공유

## 예시
```
expression ::= literal | alternation | sequence | repetation | '(' expression ')'
alternation ::= expression '|' expression
sequence ::= expression '&' expression
repetition ::= expression '*'
literal ::= 'a' | 'b' | 'c' | ... { 'a' | 'b' | 'c' ... } *
```
![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Interpreter/interpreter001)

![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Interpreter/interpreter002)