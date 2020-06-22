# 단일체 패턴

## 언제 사용해야 하는가?

1. 전역에서 쉽게 접근하도록 하고 싶을 때 (전역변수 처럼)
2. 해당 클래스가 또 다른 인스턴스를 만들지 않았으면 할 때

#### 문제 상황

당신은 부루마블을 만들고 있습니다.

은행을 만들고 있는 당신은 문득 생각이 듭니다.

```bash
은행이 2개면 재산들을 관리하기 너무 복잡할 것 같은데...

예를 들어서 파산한 사람인지 판별하는 로직이 있다고 치면,
이 판별 주체는 은행이 되어야 하는데

은행이 2개가 되어버리면
한 쪽에서는 파산이다.
다른 한 쪽에서는 파산이 아니다.
라고 주장할 수 있지 않을까?

이게 뭐야..

아, 은행은 무조건 하나만 만들어야지.
```

근데 또 하나의 고민이 생깁니다.

```bash
다른 개발자가 새로운 은행 인스턴스를 만들어버리면 어떡하지?
생성자에 주석만 달아 주면 괜찮을까?

그래도 불안하다...
```

#### 해결 방법

1. 외부에서 생성자를 호출할 수 없게 합니다.
2. 대신 미리 클래스 로드와 동시에 인스턴스를 생성해놓거나, 호출 시점에 null 이라면 인스턴스를 생성하도록 합니다.
3. 외부에서는 static method (getInstance) 호출을 통해 단 하나의 인스턴스만을 호출하도록 합니다.

### 어떤 식으로 쓰는가?

#### 예시 코드

```cpp
// 정적객체
static Bank* instance = new Bank();

class SomeObject() {
public:
    void something(){};
}

void main() {
    instance->something();
    ...
    new Bank(); // 문제점
}

// 싱글톤
class Singleton
{
private:
    static Singleton instance;
    Singleton(){};

public:
    static Singleton* sharedInstance() {
        if (instance == NULL)
            instance = new Singleton();
        return instance;
    }

    void something(){};
};

void main () {
    Singleton::sharedInstance()->something();
}
```

C++ 에서는 템플릿 싱글톤 이라는 기법도 존재한다.

```cpp
template < typename T >
class TemplateSingleton
{
protected:
    TemplateSingleton()
    {
             
    }
    virtual ~TemplateSingleton()
    {
 
    }
 
public:
    static T * GetInstance()
    {
        if (m_pInstance == NULL)
            m_pInstance = new T;
        return m_pInstance;
    };
 
    static void DestroyInstance()
    {
        if (m_pInstance)
        {
            delete m_pInstance;
            m_pInstance = NULL;
        }
    };
 
private:
    static T * m_pInstance;
};
 
template <typename T> T * TemplateSingleton<T>::m_pInstance = 0;
 
//!< 사용법
class CObject : public TemplateSingleton<cobject>
{
public:
    CObject();
    ~CObject();
};

```

출처: https://vallista.tistory.com/entry/1-Singleton-Pattern-in-C [VallistA]

### 특, 장단점들에 대해..

#### 전역 정적 객체와의 비교

> 싱글턴은 정적 객체를 전역에 적지 않고 클래스 안에 래핑한 구조

전역에서 쉽게 접근할 수 있는 정적 객체보다 좋은 점은.

1. 유일한 인스턴스를 보장할 수 있다.
    - 프로그램의 다른 부분에서 생성자를 호출할 수 없음
2. 초기화 시점이 프로그램 중간일 수 있다.
    - 필요한 값들이 맨 처음에 모두 주어지지 않는 경우가 있고, 변동이 필요한 경우도 있음
3. 사용 유무에 따라 초기화가 될 수도 안 될 수도 있다.
    - 전역 객체는 처음에 모두 초기화가 되기때문에 낭비

#### 장점

1. 전역에서 접근할 수 있으면서 정적 객체보다 좋은 점이 많다.
    - 바로 위에서 서술
2. 전역에서 접근하면서 전역을 흐리지 않는다.
    - C++ 로 치면 글로벌 네임스페이스를 건들지 않기 때문에 코드관리에 좋다
3. 딱 1개만이 아니고 여러 개를 제한해서 사용해야 할 때도 유용한 기법이다. 생성은 해당 클래스에서만 할 수 있다.

#### 단점

책에는 서술되어있지 않지만
[refactoring.guru](http://refactoring.guru/) 에 서술되어 있는 대표적인 단점은 다음과 같다.

1. 단일 책임 원칙을 위반
2. 대부분의 언어에서 정적메서드의 재정의가 불가능하기 때문에 단위테스트의 어려움이 있다.

#### 여담

멀티스레드 방어 코드를 적어주어야 한다.