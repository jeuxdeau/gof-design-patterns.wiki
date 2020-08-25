# Proxy (Surrogate)
## 정의
실제 객체에 대한 접근을 프록시 객체로 제어해서, 실제 객체를 사용할 때까지 객체 생성과 초기화에 들어가는 비용을 물지 않는다.
> 예: 이미지가 100장 들어가는 워드 문서가 있다고 가정하자. 이미지 객체를 생성하는 데는 비용이 많이 든다. 하지만 문서를 읽는 시점에서 모든 이미지가 한꺼번에 보일 필요는 없고, 이미지가 있든 없든 문서 읽기는 빠르게 진행되어야 한다.

문서에서 실제 이미지 객체 대신 대역을 맡을 **프록시 객체**를 사용할 수 있다. 프록시 객체는 이미지처럼 동작하고(즉, 이미지와 같은 인터페이스를 가진다.) 실제 이미지 객체가 필요할 때는 이미지 인스턴스를 만든다.

[Virtual Proxy (code)](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Proxy/virtual_proxy.cc)
![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Proxy/client-imageproxy.png?raw=true)
![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Proxy/structure-imageproxy.png?raw=true)
> C++에서는 `operator->`를 오버로드해서 구현할 수 있다. (책의 구현 파트 참고)

## 구조
![](https://github.com/jeuxdeau/gof-design-patterns/blob/master/src/Proxy/structure-general.png)
### Proxy (ImageProxy)
1. 실제로 참조할 대상인 `Subject`에 대한 참조자를 관리한다.
2. `Subject`와 동일한 인터페이스를 제공하여 `Subject`를 대체한다.
3. `Subject`에 대한 접근을 제어하고 실제 `Subject`의 생성과 삭제를 책임진다.
4. 자신이 받은 요청을 `RealSubject` 객체에 전달한다.

### Subject (Graphic)
`RealSubject`와 `Proxy`에 쓰일 공통 인터페이스.

### RealSubject(Image)
프록시가 대신하는 실제 객체.
> Proxy 클래스는 Subject 추상 인터페이스를 통해서만 일을 하므로, 각 RealSubject별로 Proxy 클래스를 만들 필요는 없다. 프록시는 모든 RealSubject를 Subject로 보고 하나의 인터페이스를 통해 사용한다. 그런데 RealSubject를 생성하는 시점이 되면 어떤 클래스를 생성해야 하는지 알아야 한다. 이때는 파일 이름과 같은 식별자를 사용해야 한다.

## 종류
cf. https://yaboong.github.io/design-pattern/2018/10/17/proxy-pattern/

### virtual proxy
ImageProxy 예시와 같이, 요청이 있을 때만 고비용 객체를 생성하는 것. 실제 접근을 지연해 최적화한다.
#### 기록 시점 복사 (copy-on-write)
- 객체를 복사할 때, 사본이 수정될 때만 실제 복사 비용을 물게 하는 것
- 프록시를 복사할 때는 원본의 참조 카운트를 늘리고 실제로는 복사하지 않는다.
- 사용자가 원본을 수정하는 요청을 할 때만 프록시가 실제로 복사를 진행해 원본과 사본이 다른 값을 가지게 하고, 원본의 참조 카운트를 줄인다.
- 원본의 참조 카운트가 0이 되면 원본을 삭제한다.
### remote proxy
원격 주소 공간에 있는 객체를 가리키는 로컬 프록시. 로컬에서 받은 요청을 인코딩해서 원격에 있는 실제 대상에게 전달한다. 프록시를 이용해 객체가 다른 주소 공간에 있는 것을 숨길 수 있다.
### protection proxy
객체별로 접근 제어 수준이 다를 때, 원래 객체에 대한 접근을 제어하기 위한 프록시. 요청한 사람이 실제 요청할 수 있는 권한이 있는지 확인한다.
### smart reference
원시 포인터를 대체하는 객체. 실제 객체에 접근이 일어날 때 추가적인 행동을 수행한다.
- 실제 객체에 대한 참조 횟수를 저장하다가 0이 되면 객체를 소멸시킴
- 객체가 맨 처음 참조되는 시점에 디스크에서 메모리로 옮김
- 객체에 접근하기 전 다른 객체가 접근하지 못하도록 `lock`을 걺

## 관련 패턴
1. [Adapter](https://github.com/jeuxdeau/gof-design-patterns/wiki/Structural:-1.-Adapter-Pattern): Adapter는 상대하는 객체가 정의된 인터페이스와 다른 인터페이스를 제공하고, 프록시는 동일한 인터페이스를 제공한다.
2. [Decorator](https://github.com/jeuxdeau/gof-design-patterns/wiki/Structural:-4.-Decorator): Decorator의 목적은 기능 추가, Proxy의 목적은 접근 제어라는 점에서 다르다.