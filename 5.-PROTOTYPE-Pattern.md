# PROTOTYPE Pattern
## 동작
* 원형이 되는 인스턴스를 복사하여 새로운 객체를 생성합니다

## 문제 상황
* 그래픽 편집용 프레임워크가 살고 있었습니다
* 그 프레임워크는 추상화가 아주 잘 돼있어 그래픽 요소들을 추상화한 Graphic 클래스와, 편집도구를 추상화한 Tool 클래스를 가지고 있었습니다
* 그러던 어느날 프레임워크는 악보를 편집하는 기능이 가지고 싶었습니다
* 훌륭하게도 프레임워크는 먼저 Graphic 객체의 인스턴스를 생성하여 어떤 문서에 추가하는 기능을 가진 GraphicTool 이라는 클래스를 정의했습니다
* 그러나 이 GraphicTool 클래스는 음표나 악보에 대한 정보를 직접 가지고 있지않아서 바로 인스턴스를 생성할 수가 없었습니다
* GraphicTool 를 악보 편집과 관련된 기능을 가진 subclass 들로 확장하자니 기능을 필요로 하는 클래스들의 종류가 너무 많았습니다
* 하지만 똑똑한 프레임워크는 합성을 통해 GraphicTool 이 Graphic 을 멤버로 가짐으로써 문제를 해결할 수 있음을 깨달았지만, 어떻게 필요로 하는 Graphic 타입의 GraphicTool 인스턴스를 만들지 고민에 빠졌습니다.

## prototype 을 이용한 방법
* Graphic 클래스외 그 subclass 들은 자기 자신을 복사하여 새로운 인스턴스를 반환하는 clone() 을 구현하고, GraphicTool 은 Graphic subclass 의 clone() 을 통해 Graphic 인스턴스를 얻는 방법이 있습니다
* GraphicTool 은 어떠한 타입의 Graphic 인스턴스도 clone() 으로 복제하여 생성할 수 있게 됩니다

## 문제 해결
* 음악 객체를 생성하는 도구인 GraphicTool 클래스들은 각각 서로 다른 prototype 을 가지는 Graphic subclass 를 가지는 인스턴스로 초기화되고, 자신이 들고 있는 prototype 객체를 반환하여 매번 필요한 Graphic 타입의 인스턴스를 악보에 추가할 수 있게 되었습니다

## 장점
* subclass 수를 줄일 수 있습니다
	* prototype 객체의 타입으로 매개변수화된 클래스 형태로 사용하여 subclass 의 구현 없이 해당 클래스 하나만으로 기능을 구현할 수 있습니다
	* 필요에 따라 동일한 타입의 클래스라도, 초기화되는 필드의 값에 따라 기능을 구별하는 식으로도 클래스 수를 줄일 수 있습니다
	* 설정값을 통해 적절한 prototype 객체를 찾고 복제하여 사용할 수 있게하는 인터페이스를 제공하는 식으로도 사용이 가능합니다
* 결합도를 낮출 수 있습니다
	* 구현된 clone() 메서드를 통해 객체를 생성하고, 생성자를 호출하여 객체를 생성하지 않기 때문에 만들어지는 구체 클래스와 의존성이 생기지 않습니다
* 런타임에 인스턴스화될 클래스의 타입을 결정할 수 있습니다
	* prototype 객체를 등록하는 registry 를 두고 동적으로 prototype 객체가 등록/삭제되며 등록된 객체를 복제하여 사용할 수 있습니다
	* 동적으로 클래스에 따라 응용프로그램을 설정할 수 있습니다 (ex. 위의 GraphicTool 예시?)
* 생성이 복잡한 객체를 간편하게 생성할 수 있습니다
	* 예시로 해당 객체의 생성비용이 높은 경우 (ex. db 로부터 정보를 읽어와야 함), clone 을 통해 복제함으로써 해당 객체를 여러번 생성하는 경우에 생성 비용을 낮출 수 있다
* 병렬적으로 만드는 팩토리 클래스를 피할 수 있습니다

## 단점
* PROTOTYPE 객체 타입의 모든 subclass 들이 clone() 을 **꼭** 구현해야만 합니다
	* clone 과정에서 reference copy, circular references 등의 문제가 발생할 수 있어 복잡하고 신경쓸게 많다

## 구현
```java
// JAVA 는 Cloneable 이라는 interface 가 있기는 하다
// 해당 인터페이스는 어떠한 메서드도 멤버로 들고있지 않지만 관례적으로 Object 의 clone() 을 public 으로 재정의하며, 이 때 복제되는 클래스는 불변이여야 하는 등의 (ex.변경사항이 원본에까지 반영되는 이슈가 발생할 수 있다) 제약사항이 있다

abstract class Shape {
	private int x;
	private int y;
	private String color;

	public Shape() {
	}

	public Shape(Shape s) {
		this.x = s.x;
		this.y = s.y;
		this.color = s.color;
	}

	// setter, getter ...

	abstract Shape clone();
}

class Rectangle extends Shape {
	private int width;
	private int height;

	public Rectangle() {
		super();
	}

	public Rectangle(Rectangle r) {
		super(r);
		this.width = r.width;
		this.height = r.height;
	}

	// setter, getter ...

	@Override
	public Shape clone() {
		return new Rectangle(this);
	}
}

class Circle extends Shape {
	private int radius;

	public Circle() {
		super();
	}

	public Circle(Circle c) {
		this.super(c);
		this.radius = c.radius;
	}

	// setter, getterr ...

	@Override
	public Shape clone() {
		return new Circle(this);
	}
}
```
1. clone 을 구현하는 interface 혹은 추상클래스 를 정의
2. 자기 자신과 같은 타입의 객체를 파라미터로 받는 생성자를 정의하고, clone 을 재정의할 때 해당 생성자를 호출
	1. 부모 클래스가 존재한다면 부모 클래스의 생성자도 호출해줘야 한다
	2. 보통 clone 로직은 생성자에 구현되어 있으며, 재귀적으로 호출되기 때문에 clone 은 한줄이면 끝남
3. 모든 클래스들이 명시적으로 clone 을 재정의 해야하며, 자기 자신을 반환하는 생성자를 호출해야 한다
4. 자주 쓰이는 prototype 객체를 위해 prototype 객체들을 관리하는 registry(manager) 를 두기도 한다

![registry](https://refactoring.guru/images/patterns/diagrams/prototype/structure-prototype-cache.png)

* client 코드 예제는.. 그냥 위의 Shape subclass 들의 객체를 생성하고 clone 호출하는데 무슨 의미인가 싶어서 따로 추가하지 않았습니다

## 결론
* 생성비용이 높은 객체들에 대해 (ex. db 에서 값을 읽어오거나, network 통신을 통해 정보를 가져와야 할 때?) 효과적으로 사용될 수 있고,
* configuration 이나 특정 연산의 결과 등 주어지는 데이터에 따라 다른 객체를 필요로 하는 구현에서 사용될 수 있어 보입니다.

## 관련 패턴
* prototype 을 사용하여 Abstract Factory 를 구현하기도 한다
* Singleton 으로 구현하여 사용되기도 한다
