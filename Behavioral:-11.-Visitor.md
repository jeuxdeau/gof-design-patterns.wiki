## 의도
* 각 객체별로 수행할 알고리즘을 분리하기 원할 때 사용할 수 있는 행동 패턴

## 문제 상황
* geographic data 를 하나의 그래프로 다루는 어플리케이션이 있다
	* 그래프의 각 node는 도시나 산업시설, 관광지 같은 하나의 복잡하고 큰 entity 이다
	* 인접한 node 에 대응되는 entity 들은 실제로 도로로 연결되어 있다
	* 각 node (entity) 들은 유일한 클래스로 정의된다
* 위의 상황에서 그래프를 XML format 의 파일로 exporting 할 수 있어야 한다는 요구사항이 생겼다
* 우리는 다형성에 대해 이미 배웠으므로, 
1. node 를 표현하는 모든 class 가 `export` 인터페이스를 구현하도록 하고 각 클래스 별 구현체를 만든다
2. 재귀를 통해 각 노드를 순회하며 `export` 를 호출한다
3. 결합도 증가 없이 `export` 를 구현하여 해결할 수 있다 
	* 그런데 해당 어플리케이션은 이미 production 에 배포가 되어 있어 잠재적인 버그의 가능성으로 인해 담당자는 기존 시스템의 구조를 바꾸는 것을 원치 않는다 
	* 또한 해당 클래스들은 geographic 정보를 다루는데 뜬금없이 XML exporting 인터페이스가 추가되는 것도 적절하지 않다고 한다
	* 게다가 XML format 외의 다른 format 으로의 exporting 을 지원해야 할 가능도 존재하는데 이럴때마다 클래스의 구조를 바꿀 것인지도 물어본다

![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Visitor/visitor_1.png)

## 해결방안_part.1
* Visitor 패턴은  여러 클래스들에 새로운 동작을 추가하고 싶을때, 해당 동작들을 클래스에 직접 추가하지 않고  `visitor` 라고 부르는 클래스에 위치시키는 방법이다
* 대상 클래스는 추가한 동작을 수행하기 위해  `visitor` 의 메서드를 호출하면서 자기 자신을 파라미터로 넘긴다
* 대상 클래스는 `visitor` 가 해당 동작을 수행하는데 필요한 데이터들을 노출하고 있어야 한다
```
class ExportVisitor implements Visitor is
    method doForCity(City c) { ... }
    method doForIndustry(Industry f) { ... }
    method doForSightSeeing(SightSeeing ss) { ... }
    // ...
```
> 이렇게 되면 `visitor` 의 메서드를 호출하기 위해 매번 각 node 들의 type check 후 적절한 파라미터르 가진 메서드를 호출해줘야 하나?
```
foreach (Node node in graph)
    if (node instanceof City)
        exportVisitor.doForCity((City) node)
    if (node instanceof Industry)
        exportVisitor.doForIndustry((Industry) node)
    // ...
```
> 동일한 메서드이름을 가지고 파라이터 타입만 다르게 method overloading 을 사용해서 해결할 방법은 없나?
>  > 대부분 OOP 언어들의 method overloading 은 static binding 처리되기 때문에 메서드 파라미터 타입은 compile time 에 결정된다. 즉, 상위 타입인 node 를 인자로 받는 메서드만 호출될 것

## Double Dispatch
* overloaded method (static binding) 와 함께 dynamic binding 이 가능하게 만들어 준다
* Example)
```
// Graphic 인터페이스를 구현한 클래스라면 모두 draw 메서드를 구현할 수 밖에 없다
interface Graphic is
    method draw()

class Shape implements Graphic is
    field id
    method draw()
    // ...

class Dot extends Shape is
    field x, y
    method draw()
    // ...

class Circle extends Dot is
    field radius
    method draw()
    // ...

class Rectangle extends Shape is
    field width, height
    method draw()
    // ...

class CompoundGraphic implements Graphic is
    field children: array of Graphic
    method draw()
    // ...
```
```
// 여러 overloaded export method 들이 있지만, runtime 에 요청한 파라미터의 타입에 맞는 export 메서드가 확실히 존재하는지는 알 수 없다
class Exporter is
    method export(s: Shape) is
        print("Exporting shape")
    method export(d: Dot)
        print("Exporting dot")
    method export(c: Circle)
        print("Exporting circle")
    method export(r: Rectangle)
        print("Exporting rectangle")
    method export(cs: CompoundGraphic)
        print("Exporting compound")
```

### Dynamic Binding
* 어떤 object type 의 메서드를 호출해야 하는지 runtime 에 결정됨
* 보통 method overriding 은 dynamic binding 처리된다
	* overriden method 같은 경우 구현체가 존재함이 보장되기 때문

### Static Binding
* 어떤 object type 의 메서드를 호출해야 하는지 compile time 에 결정됨
* 보통 method overload 는 static binding 처리된다
	* overloaded method 같은 경우 runtime 에 적절한 overload 된 메서드가 존재할 지 보장할 수 없기 때문
```
class App() is
    method export(shape: Shape) is
        Exporter exporter = new Exporter()
        exporter.export(shape);

app.export((Shape)new Circle());
// Unfortunatelly, this will output "Exporting shape".
```

## 해결방안_part.2
```
interface Node is
    method locale()
// visitor 의 메서드를 호출하기 위한 공통 인터페이스
    method accept(v: Visitor)

class City implements Node is
    // ...
    method accept(v: Visitor) is
        v.visit(this)

class Industry implements Node is
    // ...
    method accept(v: Visitor) is
        v.visit(this)

class SightSeeing implements Node is
    // ...
    method accept(v: Visitor) is
        v.visit(this)

interface Visitor is
    method visit(c: City)
    method visit(i: Industry)
    method visit(s: SightSeeing)

class XMLExportVisitor implements Visitor is
    method visit(c: City) is
        // Export the dot's ID and center coordinates.

    method visit(i: Industry) is
        // Export the circle's ID, center coordinates and
        // radius.

    method visit(s: SightSeeing) is
        // Export the rectangle's ID, left-top coordinates,
        // width and height.

class Application is
    field allNodes: array of Nodes

    method export() is
        exportVisitor = new XMLExportVisitor()

        foreach (node in allNodes) do
            node.accept(exportVisitor)
```
* Double Dispatch 를 이용하여 part1 솔루션의 문제점들을 보완한 방법
* 기존 Node 계층구조를 바꾸지 않고 `export` 를 수행할 수 있다
* XML 이 아닌 다른 format 의 exporter 도 현재 구조로 대응 가능하다

![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Visitor/visitor_2.png)

## 구조
* Interface
	* Visitor
		* visit(e: ElementA)
		* visit(e: ElementB)
		* …
		* ConcreteElements 타입에 해당하는 overloaded method 들이 존재해야 함
	* Element
		* accept(v: Visitor)
* Concrete class
	* ConcreteVisitors
		* 각 Visitor 의 행동에 맞는 알고리즘 구현
	* ConcreteElements
		* 반드시 `accept`  메서드를 override 하고 있어야 하며 적절한 visitor 의 메서드를 호출해야 함
* Client
	* Element 의 구체 타입을 알지 못해도 됨
		* 보통 element collection 형태로 자주 다루는 경우가 많다고 함
		* 통신에 있어 인터페이스에만 의존

![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Visitor/visitor_3.png)

## 용례
* 이미 복잡한 구조를 가진 시스템의 각 구성 요소에 특정한 연산이나 행동을 추가하고 싶을 때
	* Visitor Pattern 은 여러 클래스들로 구성된 객체 집합에 동일 인터페이스에 대한 다양한 연산을 제공할 수 있다
* 보조적인 역할을 하는 비지니스로직을 분리할 때
	* 클래스에는 메인 비지니스로직만 남기고 서브 로직은 `visitor` 로 위임할 수 있다
* 반대로 어떤 계층 구조를 가지고 있는 클래스들 사이에 특정 클래스들에만 별도의 연산을 추가하고 싶을 때
	* `visitor` 는 관련된 클래스들에 대한 요청에만 동작하고, 그 외 클래스들에 대한 요청은 특별한 행동을 취하지 않는 방식으로 처리할 수 있다

## 구현
1. 모든 concrete element 에 대한 visiting 메서드 집합을 가지는 `visitor` 인터페이스 정의
2. `accept` 메서드를 가지는 Element  인터페이스를 정의, 만약 이미 존재하는 클래스 계층구조에 추가하고싶다면 `accept` 메서드를 해당 구조의 base class 에 추가
3. `accept` 를 반드시 구현하는 concrete element class 정의, 자신의 타입에 맞는 적절한 `visitor` 의 메서드를 호출해야 함
4. Element class 들은 `visitor` 와 통신할 때 concrete visitor 는 알지 못하고 반드시 visiting 인터페이스만을 사용해야 함. 단, `visitor` 들은 concrete element class 들을 모두 알고 있어야 한다
5. Element class 계층구조 상 추가할 수 없는 동작들에 대해 새로운 concrete visitor 를 구현하여 처리가 가능하다
	1. `visitor` 의 연산 과정에 concrete element 의 private 필드 정보가 필요하다면, public 으로 바꾸거나 `visitor` 를 concrete element 의 nested class 로 선언하는 수밖에 없음
6. Client 는 concrete visitor 객체를 생성하고 element 객체들에 대해 `accept` 를 호출하며 `visitor` 를 넘겨주면서 사용 가능하다 

## 장단점
* 복잡한 객체 구조 위에도 비교적 간단하게 새로운 기능이나 동작을 추가할 수 있다
* 클래스 구조의 변경에 대해 모든 visitor 의 변경이 발생한다
* visitor 가 접근해야 하는 클래스 내 멤버들이 노출되어야 한다
