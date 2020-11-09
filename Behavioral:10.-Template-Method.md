## Intent

- superclass에 알고리즘의 skeleton만을 정의하고, subclass에서 알고리즘의 구조를 바꾸지 않고 특정 스텝만을 바꾸는 것.

## Problem

- data mining app에서, 유저가 doc, csv, pdf파일을 데이터 마이닝하여 저장하는 로직을 짠다.
- 그런데 대부분의 로직은 굉장히 비슷할 것.
- 따라서 각각의 `DocDataMiner`, `CSVDataMiner`, `PDFDataMiner` 등은 코드 중복이 많을 것이다.
    - 조그만 변경도 모든 마이너의 로직을 바꿔주어야 할 수도 있다.

## Solution

- Template method에서는, 이러한 알고리즘들을 여러 스탭으로 나누고, 그 스탭들을 메서드로 바꾼 다음에 하나의 template method에서 이 메서드들을 조합하는 로직을 구성한다.
    - 이 메서드들은 default implementation이라 바꿀 필요가 없는 경우도 있어 코드 중복이 줄어든다.
- subclass는 수많은 스탭들 중 자신이 override해야 하는 것들만 override해서 그대로 superclass의 template method를 호출하면 된다.
- 두가지 종류의 스탭이 있다.
    - abstract step은 모든 subclass에 구현되어야 한다.
    - optional step은 default implementation이 있으나 override가능하다.
- `hooks` 라는 또 다른 스탭이 있다.
    - empty body인 optional step.
    - 이것들은 중요한 알고리즘 바로 앞이나 바로 뒤에 위치해 있으며, subclass가 override해 기능을 추가할 수 있게 한다.

## Analogy

- 집을 지을 때, 기본 집을 짓는 기능이 base class에 있다면, 조금 다른 형태의 집을 짓는 것들은 subclass에 해당한다.
- 전략 게임을 만드는 비유
    - `GameAI` 는 base class로, `collectResources()`, `buildStructures()` 등의 메서드를 정의한다.
    - `turn()` 함수는 template method로 step 함수들을 호출한다.
    - `OrcsAI` , `HumansAI` 등은 각 step들을 다르게 정의한다. 종족의 특성을 가진 행위들을 구현한다.

## Structure

- Abstract class는 알고리즘의 각 스탭들을 정의한다.
    - 각 step들은 abstract으로 정의되거나, default implementation이 있을 수 있다.
- Concrete class는 각 step을 override하나, template method 자체를 구현하진 않는다.

## Applicability

- client가 특정 step을 extend할 수 있으나 전체 알고리즘을 만들게 하고 싶지는 않을 때.
    - monolithic algorithm을 여러 스탭으로 나누어 각각을 확장할 수 있으나, 전체적인 구조는 지킬 수 있다.
- 여러 클래스가 있고, 각 클래스가 큰 차이 없이 동일한 알고리즘을 구현할 때.
    - 이 알고리즘을 template method로 구현하면, code duplication을 제거할 수 있다. 각 subclass별로 동일하지 않은 알고리즘은 subclass에 남는다.

## How to implement

- target algorithm을 스탭들로 구분해본다.
    - 어떤 스탭이 공통적이고 어떤 스탭이 유니크한지를 구별한다.
- abstract base class를 만들고, 알고리즘의 각 스탭들을 나타내는 abstract method 들을 만든다.
    - 각 함수들을 이용해 template method를 만들어 알고리즘의 구조를 잡는다.
    - template method를 `final` 로 선언해 subclass가 override할 수 없게 한다.
- 모든 step들이 abstract여도 상관없으나, 특정 step이 default implementation을 가지면 좋은 경우가 있다.
- 알고리즘의 중요한 step 사이에 hook을 심는 것을 고려한다.
- 알고리즘의 variation에 대하여 새로운 subclass를 만든다.
    - 모든 abstract step을 구현해야 한다.
    - optional step을 override한다.

## Pros and cons

- 알고리즘을 여러 부분들로 나누고 클라이언트가 각 부분들만을 override하게 함으로써, 각 step들이 서로 간섭하지 않게 한다.
- 중복 코드를 superclass로 옮길 수 있다.

---

- 제공되는 algorithm의 skeleton은 제약이 많다.
- subclass에 의한 default step implementation을 막으면 [LSP](https://stackify.com/solid-design-liskov-substitution-principle/#:~:text=The%20Liskov%20Substitution%20Principle%20in,the%20objects%20of%20your%20superclass.)을 어길 수 있다.
- template method의 step이 늘어나면 유지보수가 힘들다.

## Relations with other patterns

- Factory method는 template method의 specialization.
    - factory method는 큰 template method의 step역할을 수행한다.
- template method는 상속에 기반한다. strategy는 composition에 기반한다.
    - template method는 따라서 class level로 static하나, strategy는 object level이므로 런타임에 행위를 바꿀 수 있다.