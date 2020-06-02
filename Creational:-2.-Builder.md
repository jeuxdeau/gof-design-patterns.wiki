![Imgur](https://i.imgur.com/GQj10oU.png)

## Examples

- [TypeScript example](https://github.com/digression99/gof-design-pattern/blob/master/builder/builder-example-2.ts) from [refactoring.guru](https://refactoring.guru/design-patterns/builder/typescript/example)
- [TypeScript example 2](https://github.com/digression99/gof-design-pattern/blob/master/builder/builder-example-1.ts)
- [Functional Builder](https://github.com/digression99/gof-design-pattern/blob/master/builder/builder-example-3.ts)

## What is it

- 복잡한 객체를 생성하는 방법과 표현하는 방법을 정의하는 클래스를 별도로 분리하여, 서로 다른 표현이라도 이를 생성할 수 있는 동일한 절차를 제공한다.

---

**참여자**

- Director, Builder, ConcreteBuilder, Product 등으로 구성된다.
    - Builder
        - product 객체의 일부 요소를 생성하기 위한 추상 인터페이스.
    - ConcreteBuilder
        - Builder 클래스에 정의된 인터페이스를 구현.
        - 생성된 요소의 표현을 정의하고 관리함.
        - 제품을 검색하는 데 필요한 인터페이스를 제공. `getSomeProduct` 등을 의미하는 듯.
    - Director
        - Builder 인터페이스를 사용하는 객체를 합성함.
    - Product
        - 생성할 복합 객체를 표현.

**협력 방법**

- 사용자는 Director 객체를 생성. 생성한 객체를 자신이 원하는 Builder 객체로 합성해 나감.
- 제품의 일부가 구축될 때 마다 Director는 Builder에 통보.
- Builder는 Director의 요청을 처리하여 제품에 부품을 추가함.
- 사용자는 Builder에서 제품을 검색함.
    - get method를 의미하는 듯.

**결과**

- 제품에 대한 내부 표현을 다양하게 변화할 수 있다
    - 빌더를 사용하면 제품이 어떤 요소에서 복합되는지, 그리고 각 요소들의 표현 방법이 무엇인지 가릴 수 있게 된다.
    - 어떤 요소로 전체 제품을 복합하고 그 요소들이 어떤 타입들로 구현되는지 알고 있는 쪽은 빌더뿐.
    - 새로운 제품 표현 방법이나 복합 방법이 바뀔때, 빌더에서 상속을 통해 새로운 서브클래스를 정의하면 됨.
- 생성과 표현에 필요한 코드를 분리
    - 복합 객체를 생성하고 복합 객체의 내부 표현 방법을 별도의 모듈로 정의할 수 있음.
    - 사용자는 제품 내부 구조를 정의한 클래스(Product)는 전혀 모른 채, 빌더와 상호작용하여 복합 객체를 생성하게 됨.
- 복합 객체를 생성하는 절차를 세밀하게 나눌 수 있음
    - Builder 클래스의 인터페이스에는 제품을 생성하는 과정 자체가 반영되어 있음.

**구현**

- 추상 클래스 Builder에 디렉터가 요청하는 각각의 요소들을 생성하는 연산을 정의함.
- 이때 연산은 단순한 인터페이스.
- 서브 클래스가 부모 클래스의 연산을 재정의.

---

- 빌더는 모든 종류의 제품을 생성하는 데 필요한 일반화된 연산들을 정의함.
    - 생성과 조합을 위한 모델 구축이 중요.
    - 구축해 달라고 요청이 오면, 요소를 제품에 단순히 추가하는 것으로 충분.
- 서로 다른 제품에 공통적인 기본 클래스를 준다고 얻을 게 별로 없음.
    - 결국 Builder의 서브클래스로 구축할 것이므로.
- Builder메서드에 대한 구현은 제공하지 않는 게 일반적.
    - 서브 클래스에서 모든 가상 함수가 아니라 필요한 메서드만 재정의한다.

**관련 패턴**

- 관련 객체를 생성해야 할 때, 추상 팩토리와 빌더는 비슷한 모습. 그러나 차이점 존재.
    - 빌더는 복잡한 객체의 단계별 생성에 중점. 추상 팩토리는 제품의 유사군들이 존재할 때 유연한 설계에 중점.
    - 빌더는 생성의 마지막 단계에서 생성한 제품을 반환. 추상 팩토리에서는 만드는 즉시 제품을 반환. 만드는 제품이 꼭 모여야만 의미있는 게 아니라 하나만으로 의미가 있기 때문.
- factory method에서 abstract factory, prototype, builder 등으로 진화함.
    - builder는 flexible하지만 더욱 복잡함.
- composite tree를 만드는 데 builder를 활용할 수 있음.
- builder, bridge를 같이 조합할 수 있음.
    - 여러개의 director가 abstraction의 역할, builder는 implementation의 역할.
- singleton 으로 만들 수 있음.

## When we use it

- 객체에 대한 구현이 굉장히 다양함.
- configuration, option 등으로 대표되는 객체 내부의 다양성이 존재함.
- 생성 방법이 굉장히 다양하고, 이에 따라 생성자가 여러개 생겨 코드가 복잡해짐.

## Pros and Cons

**pros**

- 객체를 step by step으로 생성할 수 있음. 생성 단계를 늦출 수 있음.
- 같은 construction code를 재사용할 수 있음.
- SRP. complex construction code와 business logic을 분리할 수 있음.

**cons**

- 여러개의 새로운 클래스를 만듦으로 코드 전체의 복잡성 증가.
- builder class가 mutable함.
- dependency injection이 잘 지원되지 않음.

## Things to note

- method chaining 기법으로 빌더 코드를 작성할 수 있음. - person example

```js
const personBuilder = new PersonBuilder();

personBuilder
  .withFirstName('Ilsik')
  .withMiddleName('Genius')
  .withLastName('Kim')
  .withSuffix('Jr.')
  .createPerson()
  .printMyName();
```

- Java 8에서 lambda expression을 활용, consumer를 써서 단순화할 수 있음.
    - 그러나 builder member field가 public이어야 함.
- 여러 builder들의 interface가 다 같을 필요는 없음.
- Director는 옵셔널하게 사용할 수 있음. 클라이언트 코드에서 builder를 직접 만들 수 있기 때문.
- builder와 director가 따로 존재하므로, director를 통해 원하는 방향으로의 제품 구현을 제공하되, 사용자에게 원하는 제품을 구축할 자유도 제공할 수 있다.

```js
const builder = new ConcreteBuilder1();
director.setBuilder(builder);

console.log('Standard basic product : ');
director.buildMinimalViableProduct();
builder.getProduct().listParts();

console.log('Standard full featured product : ');
director.buildFullFeaturedProduct();
builder.getProduct().listParts();

console.log('custom product : ');
builder.producePartA();
builder.producePartC();
builder.getProduct().listParts()
```

- telescopic constructor를 피할 수 있다.
    - 수많은 optional parameter를 넘기는 대신, builder를 만들어서 명시적으로 구축하는 방법이 낫다고 생각함.
- 빌더는 빌딩이 끝나지 않은 객체를 노출하지 않는다.
    - 안전하게 구현하도록 할 수 있다.

## References

- GOF design pattern
- [https://refactoring.guru/design-patterns/builder](https://refactoring.guru/design-patterns/builder)
- [https://en.wikipedia.org/wiki/Builder_pattern](https://en.wikipedia.org/wiki/Builder_pattern)
- [https://medium.com/beingprofessional/think-functional-advanced-builder-pattern-using-lambda-284714b85ed5](https://medium.com/beingprofessional/think-functional-advanced-builder-pattern-using-lambda-284714b85ed5)
