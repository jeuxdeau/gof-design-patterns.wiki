> 생성 패턴 : 객체를 생성하기 위한 코드를 작성하는 전략

# 추상팩토리 패턴

## 언제 사용해야 하는가?

'객체의 집합'을 정의 해야 할 때

> 예 : look and feel

룩앤필은 앱의 그래픽을 이루는 가장 기본적인 UI, 토대이다.

예를 들어 windows 테마와 linux 테마를 지원하는 그래픽 컴포넌트가 5종류 (스크롤바, 종료버튼, 확인버튼 등등..) 있다고 가정하자.

이때, 새로운 macOS 테마를 지원하고 싶다면 기존에 지원하던 5종류를 모두 구현해야 옳다.

이처럼 이 5종류의 객체 집합 간의 의존성을 부여하고자 한다면 추상팩토리 패턴의 사용이 적합하다.

만약, macOS 의 닫기버튼만 구현해도 상관이 없다면 추상팩토리 패턴을 사용할 필요가 없다.

<u>특정 객체 군이 서로 묶여서 사용되는 편이 유용하다면, 추상팩토리를 강력추천한다.</u>

## 사용 전략

1. 공통점을 갖는 특정 객체 군을 정의한다. 
   - Abstract Model 과 Abstract Factory 를 정의
2. Factory 설계 : 인터페이스 안에 1에서 정의한 객체들을 생성하는 여러 가상 메서드를 작성한다. 
   - 이때, 생성을 담당하는 인스턴스는 싱글톤으로 정의하면 좋다. (안 그럴 이유가 거의 없음)
3. Abstract Model 과 Abstract Factory 를 상속하여 구현한다.

## 예시

https://github.com/digression99/gof-design-pattern/blob/master/abstract-factory/abstract-factory.ts

[@digression99](https://github.com/digression99) 님께서 작성하신 typescript 로 쓴 abstract factory pattern.

## 장점

1. 인터페이스 상속-구현의 구조 
   - 확장에 용이하다.
   - 정의해 둔 객체 군을 토대로 확장해야 할 때 모델 객체와 상속받은 팩토리 객체만 구현하면 큰 문제 (사이드이펙트 우려가) 없다.

## 단점

1. 인터페이스 상속-구현의 구조 
   - 구현 클래스를 만들기 전에 인터페이스(Abstract Factory)와 Abstract Model을 만들고 시작해야 한다. (귀찮다.)
   - 첫 단추를 잘 끼우기 쉽지 않다. (좋은 인터페이스 설계의 어려움)
2. 확장할 때 일이 많아진다. 
   - 조금이라도 형태가 다른 객체가 필요 해지면 
     - 객체 군 (객체 모델 집합) 을 정의 해야할 수 있다.
     - 이때 객체 군 안의 모델 수 만큼 새로 정의해야 한다.

## 특징

1. 단순히 인터페이스를 설계하고 상속-구현 하는 것과 다르지 않다. 
   - 단지, 이를 구성하는 메서드들이 특정 인스턴스들을 생성하는 묶음 (팩토리) 이다.
   - 추상 팩토리가 `하나의 객체` 생성이 아닌 `객체 군`을 생성하도록 강제한다. 
     - 상속받아 구현하는 개발자에게 객체 군에 속한 객체들의 의존 관계를 강요할 수 있다.
2. 대부분의 경우 Singleton (단일체) 패턴 사용을 쓰게 된다. 
   - 보통 인스턴스를 만드는 메서드는 static method 를 사용하지만 static method 는 대부분의 언어에서 상속-구현 이 불가능 
     - 고로, 팩토리 인스턴스 생성이 불가피함.
     - 굳이 인스턴스를 여러 개 만들 필요가 없으니 싱글톤 사용. 
       - static method 를 사용하기 위해 하나의 instance 를 만드는 꼴이다.
   - 상속 받아 구현해서 사용한 클래스가 많을 수록 메모리에 상주하는 싱글톤 객체들이 늘어날 것이다.

## 책에서 이해가 쉽게 되지 않은 것

1. 제품군을 쉽게 대체할 수 있다?
팩토리 객체에 무엇을 대입하느냐에 따라 그 뒤에 따라오는 제품군이 달라진다는 의미.
```code
AbstractFactory factory = InstagramFactory.singleton;
// 위 부분을 `= NotionFactory.singleton` 으로만 변경하면 아래 코드가 쉽게 모두 반영된다는 의미.

factory->createButton();
factory->createInPut();factory->createButton();
factory->createInPut();factory->createButton();
factory->createInPut();factory->createButton();
factory->createInPut();factory->createButton();
factory->createInPut();factory->createButton();
factory->createInPut();factory->createButton();
factory->createInPut();
```

## 여담

1. 무언가를 생성하는 공장 (팩토리) 이라는 뜻에서 팩토리 패턴이라고 칭하였지만, Kit 으로도 불린다.