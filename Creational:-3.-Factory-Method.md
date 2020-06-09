# Factory Method
(다른 이름) 가상 생성자

## 의도
1. 객체를 생성하기 위한 인터페이스를 제공한다.
2. 어떤 클래스의 인스턴스를 생성할지에 대한 결정은 서브클래스에서 한다.

## 동기
![motivation](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Factory%20Method/motivation.jpeg?raw=true)

문서를 다루는 프레임워크을 만든다고 생각해보자. 크게 `Application` 클래스와 `Document` 두 개의 추상화가 필요하다.
여기에 프로그램의 유형별로 서브클래스를 정의할 수 있다. 예를 들어 그림 그리기(Drawing) 프로그램이라면 `DrawingApplication` 클래스와 `DrawingDocument` 클래스를 정의해야 한다.

하지만 `Application` 클래스는 **어떤 종류**의 문서를 생성해야 하는지 미리 알 수 없다. 또한 추상 클래스는 (구체) 인스턴스를 가질 수 없다. 팩토리 메서드 패턴을 이용해 `Document`의 서브클래스 중 어느 것을 생성해야 하는지에 대한 정보를 캡슐화한다.


`Application`의 서브클래스는 (`MyApplication`) `CreateDocument()` 연산을 재정의하여 적합한 `Document` 서브클래스를 반환하도록 한다. 여기서 `CreateDocument()` 연산을 팩토리 메서드라고 한다.

## 활용
다음과 같은 상황에 사용한다.

1. 어떤 클래스가 자신이 생성해야 하는 객체의 클래스를 예측할 수 없을 때
2. 객체를 생성하는 책임을 서브클래스에게 넘기고 싶을 때
3. (?) 객체를 생성하는 책임을 여러 서브클래스 중 하나에게 넘기고, 그것이 어떤 서브클래스인지는 최대한 드러내지 않고 싶을 때

## 구조
![structure](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Factory%20Method/structure.jpeg?raw=true)

- **Product**(`document`): 팩토리 메서드로 생성할 객체
- **ConcreteProduct**(`MyDocument`): Product를 실제로 구현
- **Creator**(`Application`)
  - 1) 팩토리 메서드를 선언하고 기본적인 구현을 함 (ConcreteProduct를 반환)
  - 2) 팩토리 메서드를 호출
- **ConcreteCreator**(`MyApplication`): 팩토리 메서드를 재정의하여 ConcreteProduct를 반환

[cf. C++ 순수 가상 함수 (pure virtual function)](https://github.com/jeuxdeau/accelerated-cpp/blob/d7418ddad6ee9f3d3d5292e2cfba31405647d9e7/accelerated-cpp-15.md#%EC%88%9C%EC%88%98-%EA%B0%80%EC%83%81-%ED%95%A8%EC%88%98-pure-virtual-function%EC%99%80--%EC%B6%94%EC%83%81-%EA%B8%B0%EB%B3%B8-%ED%81%B4%EB%9E%98%EC%8A%A4abstract-base-class)

## 결과
### 장점
1. 특정 클래스가 코드에 종속되지 않는다. 프로그램은 어떤 ConcreteProduct 클래스와도 동작할 수 있다.
2. 서브클래스별로 서로 다른 버전과 기능을 제공할 수 있다. (hook 메서드를 제공한다.)
3. 병렬적인 클래스들을 연결한다.

![result](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Factory%20Method/result.jpeg?raw=true)

### 단점
단점: ConcreteProduct 객체 하나만 필요할 때에도 Creator 클래스를 서브클래싱 해야 한다.

## 구현
두 가지 구현 방법이 있다.
1. Creator 클래스는 추상 클래스로, 팩토리 메서드를 정의하되 구현은 하지 않는다.
2. Creator 클래스는 구체 클래스로, 팩토리 메서드에 대한 기본 구현을 제공한다.

또한 팩토리 메서드를 매개변수화할 수 있다. 예를 들어 `createDocument()` 메서드에 생성할 객체의 종류를 매개변수로 넘겨주면 된다.

```cpp
class Creator {
  public:
    virtual Product * Create(ProductId);
};

Product * Creator::Create(ProductId id) {
  if (id == MINE) return new MyProduct;
  if (id == YOURS) return new YourProduct;
  // repeat for remaining products...

  return 0;
}

Product * MyCreator::Create(ProductId id) {
  if (id == YOURS) return new MyProduct;
  if (id == MINE) return new YourProduct;
  // N.B.: switched YOURS and MINE

  if (id == THEIRS) return new TheirProduct;

  return Creator::Create(id); // called if all others fail
}
```

언어마다 구현 방법이 다르다. C++에서 팩토리 메서드는 가상 함수로 정의되어야 할 뿐만 아니라, 순수 가상 함수로 정의될 때도 많다. 따라서 Creator 클래스의 생성자에서 팩토리 메서드를 호출하지 않아야 한다. Creator 클래스의 생성자를 수행하는 중이라는 것은 아직 Creator의 인스턴스를 생성하지 않았다는 의미이고, 이는 팩토리 메서드가 구체적인 모습을 가질 수 없음을 의미한다.

필요하다면 접근자(accessor) 연산을 통해서만 제품에 접근할 수 있다. 아래는 (생성자가 초기화시키는 것이 아니라) 필요한 시점에서 초기화를 수행하는 
 **지연 초기화(lazy initialization)** 기법의 예시이다.

```cpp
class Creator {
 public:
  Product* GetProduct();
 protected:
  virtual Product* CreateProduct();
 private:
  Product* _product;
};

Product* Creator::GetProduct() {
  if (_product == 0) {
    _product = CreateProduct();
  }
  return _product;
}
```

팩토리 메서드의 단점에서, Product 하나를 추가할 때마다 Creator의 서브클래스를 만들어야 하는 문제가 있었다. 이는 템플릿을 사용하여 해결할 수 있다.

```cpp
class Creator {
 public:
  virtual Product* CreateProduct() = 0;
};

template <class T>
class StandardCreator: public Creator {
 public:
  virtual Product* CreateProduct();
};

template <class T>
Product* StandardCreator<T>::CreateProduct() {
  return new T;
}

class MyProduct: public Product {
  public: MyProduct();
  // ...
};

StandardCreator<T> myCreator;
```

팩토리 메서드를 쓴다는 사실을 명확하게 하는 이름을 짓자.

## 예제 코드
- [refactoring.guru의 C++ 코드 수정본](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Factory%20Method/document_application.cc)
- [GOF의 CreateMaze()](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Factory%20Method/maze.cc)

## 관련 패턴
1. [추상 팩토리 패턴](https://github.com/digression99/gof-design-pattern/blob/master/abstract-factory/abstract-factory.ts#L13)
2. [템플릿 메서드 패턴](https://gmlwjd9405.github.io/2018/07/13/template-method-pattern.html): ex. `NewDocument()`
3. 원형 패턴: Creator 객체의 초기화를 위해 초기화 연산을 사용한다. (팩토리 메서드에서는 이 초기화가 필요하지 않다.)