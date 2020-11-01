# 전략 (정책, policy) 패턴

동일 계열의 알고리즘군을 정의하고 알고리즘(전략)을 런타임에 선택하게 만드는 설계 패턴.

## 코드 예시

java 에서 제공하는 strategy pattern 중 하나는 암호화 모듈인 cipher 를 예로 들 수 있다.
> 편의상 필요하다고 생각되는 내용만 넣었습니다.

### javax.crypto.Cipher : 알고리즘 선택 / 암호화 인터페이스의 책임을 가짐
```java
// 알고리즘 선택
public static final Cipher getInstance(String transformation)
        throws NoSuchAlgorithmException, NoSuchPaddingException
{
    if ((transformation == null) || transformation.equals("")) {
        throw new NoSuchAlgorithmException("Null or empty transformation");
    }
    ...
    if ( ... ) {
        return new Cipher(null, s, t, transformation, transforms);
    }
    throw new NoSuchAlgorithmException
        ("Cannot find any provider supporting " + transformation, failure);
}

// 암호화 인터페이스
public final byte[] doFinal()
        throws IllegalBlockSizeException, BadPaddingException {
    checkCipherState();
    chooseFirstProvider();
    return spi.engineDoFinal(null, 0, 0);
}
```

### javax.crypto.CipherSpi (Cipher Service Provider Interface) : 암호화 알고리즘 인터페이스
```java
protected abstract byte[] engineDoFinal(byte[] input, int inputOffset,
                                        int inputLen)
    throws IllegalBlockSizeException, BadPaddingException;
```

### com.sun.crypto.provider.RSACipher : 구체화된 암호화 알고리즘
```java
protected byte[] engineDoFinal(byte[] in, int inOfs, int inLen)
        throws BadPaddingException, IllegalBlockSizeException {
    update(in, inOfs, inLen);
    return doFinal();
}
```

### Client
```java
Cipher rsaCipher = Cipher.getInstance("RSA"); // 알고리즘 선택
rsaCipher.init(Cipher.ENCRYPT_MODE, publicKey);
byte[] bytePlain = rsaCipher.doFinal(plainText.getBytes()); // 암호화 요청

/* 만약 다른 알고리즘을 쓰고 싶었다면?
 * 
 * Cipher.getInstance("다른 알고리즘");
 */
```

---

스타벅스 리저브에 가서 커피를 시키면

CLOVER, BLACK EAGLE, POC, SIPHON, CHEMEX, COLD BREW 등 다양한 추출 방식으로 커피를 내려달라고 요구할 수 있다.

Strategy 패턴을 쓰면 대충 이런 느낌
```java
Coffee myCoffee = StarbucksRsv.getInstance(request.extraction)   // client가 런타임에 알고리즘 선택
                              .make(request.coffeeBean);         // client가 선택한 알고리즘을 가지고 작동하는 결과물을 기대함
```


## 참여자

![image](https://user-images.githubusercontent.com/20185848/97807836-88c9af80-1ca6-11eb-9de5-95e1e6d780bf.png)

### Context(Composition) : Cipher

* 구현된 strategy 의 참조자를 관리
* `ContextInterface()`를 호출하면 내부적으로 composite 하고 있는 strategy 를 가지고 `strategy->AlgorithmInterface()` 를 호출하게 된다.
* 참고 : 위 예제에서 `doFinal()` 을 호출했을 때 내부적으로 `spi.engineDoFinal(null, 0, 0)`를 호출함

### Compositor : CipherSpi

* 제공하는 모든 알고리즘의 공통 연산을 인터페이스로 정의
* context 에서 이 인터페이스를 통해 세부 알고리즘을 사용한다.

### ConcreteStrategy : RSACipher, AESCipher, DESCipher, ...

* strategy 인터페이스를 실제 알고리즘으로 구현
* 참고 : 위 예제에서 Cipher(context)가 내부적으로 `spi.engineDoFinal(null, 0, 0)` 을 호출하는데, 이 인터페이스를 구현한 내용이 RSACipher 에 구현되어 있었음.

### 협력 방법

1. Strategy 클래스와 Context 클래스가 의사교환을 통해 알고리즘을 선택 / 사용
    1. Context 클래스는 알고리즘 선택에 필요한 정보를 Strategy 클래스로 전송
    1. 또는 매 순간 Context 자기자신을 Strategy 클래스의 연산에다가 인자로 전송할 수도 있음
1. 일반적인 흐름
    1. 사용자가 ConcreteStrategy 객체를 생성하여 Context 클래스에 전송 (Cipher 의 경우 객체 생성대신 객체 생성 방법론에 대한 string 을 전송함. 아무튼 사용자가 런타임에 알고리즘을 특정한다.)
    1. 사용자가 Context 에 원하는 내용 요청
    1. Context 는 해당 내용을 인자로 ConcreteStrategy 에 전송하여 사용자가 원하는 output 을 만든다.

## 언제 쓰면 좋을까?

* 행동들이 조금씩 다를 뿐 해결하는 단계가 비슷한 것들로 그룹화 할 수 있을 때
    * 행동을 대분류 소분류 로 나눈다면, 대분류는 같은데 소분류가 달라서 결과가 달라지는 경우
* 알고리즘의 변형이 필요할 때
    * 기억 공간 <-> 처리 속도 간의 절충에 따라 서로 다른 알고리즘
    * A알고리즘 암호화, B알고리즘 암호화, C알고리즘 암호화 등..
* Client 가 몰라도 되는 데이터를 사용한다면 그런 복잡한 것은 Strategy 클래스 안에만 둬도 된다.
* 하나의 클래스가 많은 행동을 정의하고 있고, 이 행동들이 특정 연산 안에서 복잡한 다중 조건문 모습을 취한다면 각각을 Strategy 클래스로 옮기면 좋다.

줄바꾸기
화면크기가 바뀌는것에 따라 redraw

## 장단점 / 특징

### 동일 계열의 알고리즘군을 정의하게 됨

* 알고리즘들 자체의 재사용도 (상속 등을 통해) 가능해짐

### 불필요한 서브클래싱을 안 쓸 수 있다.

* 만약 Context 를 상속받아 다른 내용을 쓰고 싶은데 이미 Context 안에 알고리즘들이 하드코딩 되어있다면 이들을 수정하거나 재사용하기 까다롭다.
* Context 안에서의 알고리즘을 밖으로 꺼냈기 때문에 내부 알고리즘의 변화에 따른 Context 의 불필요한 서브클래싱은 피할 수 있다.

### 조건문을 없앨 수 있다.

* Context 에 여러 행위가 정의되어 있다면 그 행위군 중에서 하나를 특정해야 하는 것은 필수적이다.
* 그 때 조건문을 쓸 것인가? 아니면 행위를 내부에 정의하지 않고 ★Strategy Pattern☆ 을 쓸 것인가?

### 구현의 선택이 가능

* 사용자가 직접 특정 알고리즘 구현을 선택할 수 있다.
* 그렇다는 것은 즉, 서로다른 전략의 특징과 구현 내용에 대해 사용자가 숙지하고 있어야 한다.

### Strategy <-> Context 사이의 의사소통 오버헤드

* 어떤 ConcreteStrategy 는 Context 가 보낸 n개의 인자 중에서 몇개는 사용하지 않기도 한다.
* 근데 인터페이스를 요청을 통해 받기 때문에 메서드를 구현할 때 그냥 인자를 뚫어놔야 한다.
* 결국 특정 인자는 사용하지도 않는데 Context 나 Client 가 이미 생성하고 초기화하고 있을 수도 있다.
* Strategy 와 Context 클래스 사이에 좀 더 높은 결합도가 필요할지도 모르게 된다. (어떤 Strategy 는 초기화 안하고, 어떤건 하고 이런식으로 결합도 증가.. 정말 안 좋은 것 같다)

### 객체 수가 증가한다

* 필요할 때마다 ConcreteStrategy 를 계속 생성하게 된다.
* 이를 방지하기 위해 ConcreteStrategy 를 flyweight (상태없는 singleton?) 으로 구현하고 Context 가 상태를 가지도록 할 수도 있음

## 구현 전략

1. Strategy 및 Context 인터페이스를 정의할 때

    * Context 가 Strategy 의 연산 쪽으로 데이터를 매개변수에 담아 보내는 방법
        * Strategy 와 Context 간의 결합도를 낮출 수 있음
        * 쓸모없는 데이터도 전달할 수 있음
    * Context 가 자기 자신을 인자로 보내거나 Strategy가 Context 클래스의 참조 정보를 저장
        * 메서드 호출시 어떤 것도 전송할 필요가 없어진다
        * Strategy 가 Context 의 데이터에 접근하기 위한 인터페이스가 정교하게 설계되어있어야 함
        * 결합도도 증가함

1. 템플릿 매개변수 사용하기 (C++)

    * 조건
        * strategy 객체를 컴파일 타임에 결정할 수 있고 + 런타임에 바꿀 필요가 없을 때
    * Context 를 템플릿 클래스로 만들고 Strategy 클래스를 템플릿 매개변수로 활용한다.
        * ```
          template <Class AStrategy>
          class Context {
              void Operation() { theStrategy.DoAlgorithm(); }
              // ...
          private:
              AStrategy theStrategy;
          };

          class MyStrategy {
          public:
              void DoAlgorithm();
          };

          Context<MyStrategy> aContext;
          ```
    * Strategy 인터페이스를 정의하는 추상 클래스를 정의할 필요가 없음.

1. 기본 값 Strategy 객체를 만들어 두는 방법

    * 기본 strategy 를 정의해두면 client 가 특정 strategy 를 특정하지 않아도 결과물이 나올 수 있다.

## 알려진 사용 예

1. ET++ 과 InterViews : 줄 분리를 위해 사용
1. 컴파일러 코드 최적화를 위해 만든 RTL 시스템 : 여러가지 레지스터 할당 방법 / 명령어 집합 스케줄링 정책
1. 등등..

## 관련 패턴

Strategy 객체는 규모가 작은 클래스들이므로 플라이급 패턴으로 정의하는 것이 좋다.

## 사족

strategy pattern 이라고 해서 전략적으로 뭘 한다 라는 것이 아니고
전략(알고리즘)을 어떻게 다루는 것이 좋은가?
라고 생각하고 이름을 붙인 것이 아닐까 생각이 듭니다