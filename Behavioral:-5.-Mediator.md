# 중재자 패턴

## 간단 설명

* 객체들이 서로 독립할 수 없는 상황이 존재하기 마련이다.
* 예를 들어 github 에서 wiki 를 작성할 때도 아래와 같이 본문의 내용과 h1, h2, h3, B, i, 이미지삽입 버튼 등이 상호작용한다.
    * ![image](https://user-images.githubusercontent.com/20185848/95018209-2d050a00-0699-11eb-8e21-293ba48ec4ff.png)
* 이 때 버튼 자체를 extends 해서 현재 페이지에서 무엇을 할 지를 구현하지 않고 (그럼 서로 참조하게 됨 = 의존하게 됨) 중간에 중재자를 만들어서 중재자가 어떤 역할을 할 지 결정하게 만드는 패턴.
* 목적은 loose coupling 촉진 / 개발자가 각 객체를 독립적으로 다양화할 수 있게 함

## 예시 (책 인용)

![image](https://user-images.githubusercontent.com/20185848/95018386-5b371980-069a-11eb-9742-2bc3e5fbdc00.png)

* 위 그림은 한 화면에 3개의 UI 위젯 (`aListBox`, `aButton`, `anEntryField`) 을 띄워놓고
* 각 위젯이 의사소통을 할 때 `aFontDialogDirector` 를 통해서만 하도록 강제한다.
* 이렇게 구성된 요소들이 동작하는 방법은 아래와 같다.

![image](https://user-images.githubusercontent.com/20185848/95018391-64c08180-069a-11eb-82fe-638ef3754516.png)

1. ShowDialog : init 하는 과정
1. 사용자가 리스트 상자 변경 이벤트 발생
1. WidgetChanged : 리스트 상자는 지시자(director, 중재자) 객체에게 자신이 변경되었음을 알린다.
1. GetSelection : 지시자는 리스트 상자에서 선택된 부분을 받아온다.
1. SetText : 지시자는 입력 창에 선택 부분을 전달한다.
1. anEntryField 에는 지시자가 전달한 내용이 포함되게 됩니다.

## 책에서 소개된 개념 (참여자)

![image](https://user-images.githubusercontent.com/20185848/95019188-e9150380-069e-11eb-99be-dbb02a3f8d09.png)

### Meditator (DialogDirector) : 중재자 인터페이스
* Colleague 객체와 교류하는 데 필요한 인터페이스 정의

### ConcreateMeditator (FontDialogDirector) : 구현 중재자
* Colleague 객체와 협력하여 `행동을 구현`
* 자신이 맡을 동료들(colleague)을 참조

### Colleague 클래스들 (ListBox, EntryField)
* 중재자 객체를 참조
* 통신이 필요하면 중재자를 통해 통신

### 협력 방법

* Colleague는 Meditator에게/으로부터 요청을 송수신
* Meditator 는 Colleague 사이에 요청을 전달 (상호작용에 대한 행위 수행)

## 언제 사용해야 하는가? 언제 쓰면 좋은가?

* 여러 객체가 잘 정의되어 있는 형태 + 복잡한 상호작용
    * 복잡한 상호작용 : 객체간 의존성을 구조화하기 힘들고 작용들이 매끄럽게 정리가 안 됨
* 한 객체가 다른 객체를 너무 많이 참조하고 너무 많은 의사소통으로 인해 재사용이 어려워 질 때
    * 이 때 중재자를 만들어서 잘 정의되어 있는 개체는 독립적으로 잘 돌아가게 살리고 중재자가 그 역할을 대신함으로써 희생한다.
* 여러 클래스에 분산된 행동들을 일일이 상속하여 재정의하지 않고 수정하고 싶을 때

## 장단점 / 특징

1. 서브클래싱 제한
    * 분산된 객체의 행동을 중재자가 수행함
    * 이 행동을 변경하려면 Meditator 를 상속하여 사용 (Colleague 들은 여전히 재사용 가능)

1. Colleague 사이의 종속성을 줄임
    * Meditator 와 Colleague 각각을 독립적으로 다양화할 수 있고 재사용할 수 있음.

1. 객체 프로토콜 단순화
    * 多:多 관계를 1:多 로 축소시키기 때문에 이해가 훨씬 쉽고 유지, 확장 용이

1. 객체 간의 협력 방법 추상화
    * 각 객체는 행동과는 상관없이 객체 간 연결 방법에만 집중
    * 행동은 중재자에서 캡슐화 된다
    * 시스템에서 객체가 어떻게 동작하는지 명확하는데 도움 (구조가 간단해진다는 얘기)

1. 통제가 집중화
    * 모든 의사소통이 중재자를 거쳐야만 함
    * 각 객체는 독립적으로 재사용하기 좋을지 몰라도
    * Meditator 는 엄청 복잡해질 수 있고 유지보수도 어려울 수 있음

## 구현 전략

1. 추상 클래스인 Meditator 의 유무
참여자에는 포함되어 있지만 굳이 만들 필요가 없다면 만들지 않아도 된다.

1. `동료 객체 - 중재자 객체` 간의 의사소통을 어떻게?
    * 감시자 패턴 사용
        * 아직 배우지 않은 패턴이지만, Colleague 객체가 주관자(Subject) 객체로 동작하여 상태의 변화가 일어날 때마다 중재자에게 통보하는 방식
    * Colleague 객체가 직접 통신
        * Meditator 에게 자신이 변화했다는 것을 알린다. (책의 예제에서는 Colleague 가 참조하고있는 meditator를 이용하여 `meditator->WidgetChanged(this)` 를 통해 자신이 변경되었다는것을 직접 알린다.)
        * 점점 WidgetChanged 가 복잡해질 수 있다. (구현 예시 참고)

## 구현 예시 (Colleague 객체가 직접 통신하는 방법 - 책 내용)

```cpp
// Colleague
    class Widget {
    public:
        Widget(DialogDirector*);
        virtual void Changed() {
            _director->WidgetChanged(this);
        }
    
        virtual void HandleMouse(MouseEvent& event);
        // ...
    private:
        DialogDirector* _director;
    };

// aColleague
    class ListBox : public Widget {
    public:
        ListBox(DialogDirector*);
    
        virtual const char* GetSelection();
        virtual void SetList(List* listItems);
        virtual void HandleMouse(MouseEvent& event);
        // ...
    };

// aColleague
    class EntryField : public Widget {
    public:
        EntryField(DialogDirector*);
    
        virtual void SetText(const char* text);
        virtual const char* GetText();
        virtual void HandleMouse(MouseEvent& event);
        // ...
    };

// aColleague
    class Button : public Widget {
    public:
        Button(DialogDirector*);
    
        virtual void SetText(const char* text);
        virtual void HandleMouse(MouseEvent& event) {
            // ...
            Changed();
        }
        // ...
    };


// Meditator
    class DialogDirector {
    public:
        virtual ~DialogDirector();
    
        virtual void ShowDialog();
        virtual void WidgetChanged(Widget*) = 0;
    
    protected:
        DialogDirector();
        virtual void CreateWidgets() = 0;
    };

// aMeditator
    class FontDialogDirector : public DialogDirector {
    public:
        FontDialogDirector();
        virtual ~FontDialogDirector();
        virtual void WidgetChanged(Widget*);
    
    protected:
        virtual void CreateWidgets();
    
    private:
        Button* _ok;
        Button* _cancel;
        ListBox* _fontList;
        EntryField* _fontName;
    };

    void FontDialogDirector::CreateWidgets () {
        _ok = new Button(this);
        _cancel = new Button(this);
        _fontList = new ListBox(this);
        _fontName = new EntryField(this);
    
        // fill the listBox with the available font names
    
        // assemble the widgets in the dialog
    }

    void FontDialogDirector::WidgetChanged (
        Widget* theChangedWidget
    ) {
        if (theChangedWidget == _fontList) {
            _fontName->SetText(_fontList->GetSelection());
    
        } else if (theChangedWidget == _ok) {
            // apply font change and dismiss dialog
            // ...
    
        } else if (theChangedWidget == _cancel) {
            // dismiss dialog
        }
    }
```

## 관련 패턴

* 퍼사드 패턴 : 퍼사드는 단방향(Facade -> Sub 만 가능)인데에 반해, 중재자는 양방향이다.
* 감시자 패턴 : 감시자 패턴을 사용해서 상호작용에 이용하면 용이하다.

## 주관적인 생각

mvc 같은 아키텍처 패턴들을 접해보면 각자의 역할군(model, view, controller)에 따라 책임군들을 독립적으로 가지고 controller 같은 역할군이 각 객체들의 상호작용을 관리하는 형태가 있는데 이런 부분이 Meditator 패턴에서 파생된 것이 아닌가 생각한다

> 검색해보니 mvc 는 controller 가 Meditator, model 과 view 가 Colleague 가 된다고 한다.

