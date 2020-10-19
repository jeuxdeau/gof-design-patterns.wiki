# Observer
## 동기
* 발생한 event 를 구독자들에게 전달, 통지하는 방법을 정의한 패턴

## 문제상황
* `Customer` 와  `Store` 라는 두 객체가 있을 때
* `Customer` 는 `Store` 에 새로 들어올 새로운 제품에 관심이 있다
* `Customer` 가 `Store` 에 해당 제품이 들어왔는지 알 수 있는 방법
	1. `Customer` 는 주기적으로 `Store` 에 해당 제품이 들어왔는지 확인한다
	2. `Store` 는 제품이 입고되면 모든 `Customer` 들에게 제품입고에 대한 메세지를 날린다
* 1 번의 문제는 `Customer` 의  리소스가 `Store` 의 상태를 확인하기 위해 불필요하게 낭비된다
* 2 번의 문제는 `Store` 의 해당 상태를 필요로 하지 않는 `Customer` 에게까지 전달이 되고, 역시 `Store` 의 리소스가 불필요하게 낭비된다

## 해결책
* 위의 경우에서  `Store` 는 `Customer`  들이  관심이 있는 상태를 가지고 있다
	* 이 때 다른 객체들이 관심있어 하는 상태를 가진 `Store` 를 `Subject` 라고 한다
	* 또한 `Store` 는 자신의 상태, 상태 변화를 `Customer` 에게 알리기도 하는데 이 때문에 `Store` 를 `Publisher` 라고도 한다
* `Customer` 는 `Store` 로부터 상태, 상태 변화에 대한 정보를 받는다
	* `Customer` 는 `Store` 의 상태를 관찰하고 있기 때문에 `Observer` 라고 한다
	* 또한 `Store (publisher`) 로부터 알림을 받기 때문에 `Subscriber` 라고도 한다
* 다시 문제 상황으로 돌아와서,
* `Customer` 는 자신이 관심이 있는 물건이 있을 때 `Store` 에 자신을 등록하고, `Store` 는 해당 제품에 대한 정보가 생기면 등록된 `Customer` 들에게 알림을 전송한다
	* 1번과 2번의 단점들을 보완하여 문제를 해결할 수 있게 됨

## 구조
* `Publisher` 의 member
	* `Subscriber` 의 리스트 
		* `subscribers: Subscriber[]`
	* `Subscriber` 를 리스트에 등록하는 메서드 
		* `subscribe(s: Subscriber)`
	* `Subscriber` 를 리스트에서 제거하는 메서드
		* `unsubscribe(s: Subscriber)`
* `Subscriber` 의 member
	* `Publisher` 의 상태를 전달받는 메서드
		* `update(c: context)`

[image:C7C5761B-4F72-4A2F-949E-86026119D5B4-525-0000240CBCCE6A1C/8D940525-BCDF-47F9-85E8-8EFED23B43E1.png]

1. `Publisher` 의 상태가 변화한다
	1. `mainBusinessLogic` 에 의해 `Publisher` 의 상태 변경
	2. `Subscriber` 의 추가, 제거 인터페이스를 포함한다
2. `Publisher` 는 `notifySubscribers` 를 통해 상태변화 event 를 `Subscriber` 에 알린다
3. `Subscriber` 는 `update` 인터페이스를 통해 event 발생을 통지받을 수 있다
	1. 필요에 따라 parameter 형태로 `Publisher` 에게 더 자세한 정보를 받을 수 있음
4. `Concrete Subscriber` 는 event 수신에 따른 구체로직을 수행한다
5. `Publisher` 는 `update` 를 통해 자기 자신을 넘겨 `Subscriber` 가 직접 정보를 가져가게 하는 경우도 있다
6. Client 는 `Publisher` 와 `Subscriber` 객체를 각각 생성하고,  `subscribe` 를 호출하여 `Subscriber`  를 `Publisher` 에 등록한다

## 구현
1. Business logic 의 핵심 기능과 그렇지 않은 부분으로 분리. 핵심 기능부분이 `Publisher`, 나머지가 `Subscriber` 가 된다
2. `Subscriber` 인터페이스 정의. 인터페이스는 최소한 `update` 메서드가 정의해야 함
3. `Publisher` 인터페이스 정의. 인터페이스는 `Subscriber` 추가, 제거 메서드를 정의해아 함
4. `Publisher`  의 구현체 작성 `Subscriber` 인터페이스와 통신하는 것 외엔 아무런 책임도 가지면 안된다
	1. Subscription 을 위해 이 구현체에 접근하는 클래스들엔 단지  `Publisher` 인터페이스에 접근하는 것으로 보임
	2. 이미 존재하는 클래스 계층 구조에 넣기 위한 방법으로, 해당 인터페이스를 구현하는 대신 **Subscription 메서드들을 구현한 별도 클래스를 정의**한 뒤 기존 클래스의 **필드에 추가하는 Composition 기반의 접근법**도 존재한다
5. `Subscriber` 구현체 작성. `update` 를 구현하는 과정에서 필요한 데이터는 `Publisher` 로부터 `update` 의 parameter 형태로 받을 수 있다
	1. 혹은, parameter 로 `Publisher` 를 받아 `Publisher` 객체에서 직접 데이터를 가져오는 접근법도 존재

### 주의사항
* `Publisher` 와 `Subscriber` 는 인터페이스로, event publisher 와 subscriber 들은 반드시 인터페이스를 통해서만 통신한다
	* Concrete publisher 와 Concrete subscriber 는 서로에 대해 전혀 알지 못해도 된다
		* Concrete publisher 를 구현할 때 각 구체 subscriber 에 대해 고려하지 않아도 됨
		* Concrete 구현체들은 서로에 대해 아무런 의존 관계가 존재하지 않게 됨

## 예제
[image:B847AE27-EAC9-4877-A8AD-6C1344EF8AFD-525-00002656AA78B31F/5F181C60-BFB7-4728-83F8-FE353406CBCA.png]

```java
// this interface can be optional in this example
interface Publisher {
	void subscribe(EventType eventType, Subscriber subscriber);
	void unsubscribe(EventType eventType, Subscriber subscriber);
	void notify(EvnetType eventType, String data);
}

public class EventManager implements Publisher {
	private final Map<EventType, List<Subscriber>> subscribers;
	
	public EventManager() {
		this.subscribers = new HashMap<>();
	}

	@Override
	public void subscribe(EventType eventType, Subscriber subscriber) {
		subscribers.compute(eventType, (k, v) -> {
			List<Subscriber> list = isNull(v) ? new ArrayList<>() : v;
			list.add(subscriber);
			return list;
		});
	}

	@Override
	public void unsubscribe(EventType eventType, Subscriber subscriber) {
		subscribers.computeIfPresent(eventType, (k, v) -> v.remove(subscriber));
	}

	@Override
	public void notify(EvnetType eventType, String data) {
		subscribers.computeIfPresent(eventType, (k, v) -> v.forEach(subscriber -> subscriber.update(data));
}

public class Editor {
	public final EventManager events;

	private Path path;
  private byte[] data;
	
	public Editor() {
		this.events = new EventManager();
	}

	public void openFile(Path path) {
		this.path = path;
		events.notify("open", path.toString());	
	}

	public void saveFile() {
		if (nonNull(path)) {
			Files.write(path, data, StandardOpenOption.APPEND);
			events.notify("save", path,toString());
		}		
	}

	// the rest of business logics ...
}
```

```java
interface EventSubscriber {
	void update(String fileName);
}

public class LoggingListener implements EventSubscriber {
	private final Path log;
	private final String message;

	public LoggingListener(Path log, String message) {
		this.log = log;
		this.message = message;
	}

	@Override
	public void update(String fileName) {
		Files.write(path, String.format(message, fileName), StandardOpenOption.APPEND);
	}
}

public class EmailAlertsListener implemets EventSubscriber {
	private final MimeMessage message;

	public EmailAlertsListener(MimeMessage message) {
		this.message = message;
	}

	@Override
	public void update(String fileName) {
		message.setText(String.format(message, fileName));
		Transport.send(message);
	}
}
```

```java
public class Application {
	public void main(String[] args) {
		Editor editor = new Editor();
		LoggingListener logger = new LoggingListener("/paht/to/log.txt", "Someone has opened the file: %s");
		editor.events.subscribe("open", logger);		

		MimeMessage message;
		// set up email session and properties in message ...
		EmailAlertsListener emialAlert = new EmailAlertListener(message);
		
		editor.events.subscribe("save", emailAlert);
	}
}
```

## 사용 예
* 특정 객체의 상태 변경으로 인한 다른 객체들의 변경이 요구될 때
	* 일반적인 GUI 환경에서 특정 버튼을 눌렀을 때 다른 버튼들의 변경이 필요한 경우 Observer 패턴을 사용하여 구현할 수 있다
* 제한적인 상황이나 횟수에 한해서 다른 객체의 상태를 확인해야 할 때
	* `Subscriber` 는 동적으로 추가, 제거가 가능하다

## 장점
* 구체 publisher code 와 subscriber code 간 의존성 제거
* 동적으로 객체 사이의 관계를 생성할 수 있음
	* 동적으로 subscriber 를 추가하여 publisher 와 subscriber 의 상호작용이 가능하게 함
