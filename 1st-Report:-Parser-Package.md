## How it works

1. `Jsoup` is the entry point of the whole program.
2. `Jsoup` will call `Parser`'s method to parse a given string or URI.
3. `Parser` does not do the real parsing works. It just passes the request to `TreeBuilder`.
4. In `TreeBuilder`, there is a `parse()` method, it will:
   1. Do initialization by `initialiseParse()` method.
   2. call `runParse()` to start parsing.
      1. `runParse()` get token from `Tokeniser`
      2. then depend on the type of `Token`, call corresponding `process()` method to build DOM tree
5. `TreeBuilder` is an abstract class, there are two children concrete class of it:
   1. `HtmlTreeBuilder` for HTML targets.
   2. `XmlTreeBuilder` for XML targets.
6. `HtmlTreeBuilderState` and `TokeniserState` have similar working flow:
   1. Depends on the state, use different `process()` to parsing tokens.
   2. Depends on the state, use different `read()` method to read tokens.
   3. They are both `enum` class, each state of them contains an overloading method.

## Class Diagram of Parser Package
![Class Diagram of Parser Package](https://user-images.githubusercontent.com/19328795/69492151-e1fb6180-0ee1-11ea-87c2-293be48bd955.jpg)

## Existing Patterns
### State Pattern
#### TokeniserState
![Class Diagram of TokeniserState](https://user-images.githubusercontent.com/47529632/69894882-72fe8c80-1369-11ea-988e-f39dba476b5e.PNG)<br><br>
##### TokeniserState Enum Class
![TokeniserState_Enum](https://user-images.githubusercontent.com/47529632/69894896-bbb64580-1369-11ea-8845-1018e140be42.PNG)<br><br>
##### Abstract Method in TokeniserState Enum Class
![TokeniserState_abstract_method](https://user-images.githubusercontent.com/47529632/69894945-ab529a80-136a-11ea-97db-e99558fcb34e.PNG)
<br><br>
##### Tokeniser Class
![tokeniser_code](https://user-images.githubusercontent.com/47529632/69894966-100df500-136b-11ea-98d0-6590aab3b0b8.PNG)<br><br>
![tokeniser_code](https://user-images.githubusercontent.com/47529632/69894967-100df500-136b-11ea-8499-8e572ced656a.PNG)<br><br>
![tokeniser_code](https://user-images.githubusercontent.com/47529632/69894968-100df500-136b-11ea-9c01-fd1f377a2722.PNG)<br><br>

##### description(+ reason)
* State Interface
  * Reason : enumeration which has abstract method<br>

Enum 클래스형을 기반으로 한 클래스형 선언을 함. 즉, enum을 통해 상태를 정의함. <br><br>
abstract method인 abstract void read(Tokeniser t, CharacterReader r)를 <br>
각 상수로 나타낸 state에서 구현한 후, 각 상태에서 다른 read함수가 불리도록 함. <br><br>
기존에는 state interface에 각 state에서 꼭 구현되어야 하는 함수를 선언해둔 뒤, <br>
그 인터페이스를 구현하는 여러 Concrete class들을 singleton으로 만들어 state 패턴을 구현하지만, <br><br>
여기서는 Enum 클래스를 써서 state interface의 역할과 singleton의 효과를 대체했으며, state간의 transition및 <br>
각 state에의 delegation을 가능케함으로써 기존의 state pattern 구현과 같은 효과를 냄. <br><br>
즉, 우리가 배운 state pattern과는 구현 방식만 다름. <br>

#### HtmlTreeBuilderState
![Class Diagram of HtmlTreeBuilderState](https://user-images.githubusercontent.com/47529632/69895137-8a3f7900-136d-11ea-9450-7c856f4bf1ee.PNG)

##### HtmlTreeBuilderState Enum Class
![HtmlTreeBuilderState_Enum](https://user-images.githubusercontent.com/47529632/69895135-8a3f7900-136d-11ea-9c61-086acb61b517.PNG)<br><br>
##### Abstract Method in HtmlTreeBuilderState Enum Class
![HtmlTreeBuilderState_abstract_method](https://user-images.githubusercontent.com/47529632/69895136-8a3f7900-136d-11ea-9488-d737587bc658.PNG)
<br><br>

##### HtmlTreeBuilder Class
![htmltreebuilder_code1](https://user-images.githubusercontent.com/47529632/69895131-890e4c00-136d-11ea-9faa-a6033470654f.PNG)<br><br>
![htmltreebuilder_code2](https://user-images.githubusercontent.com/47529632/69895132-89a6e280-136d-11ea-9e82-27d6e099ed9e.PNG)<br><br>
![htmltreebuilder_code3](https://user-images.githubusercontent.com/47529632/69895133-89a6e280-136d-11ea-88de-25babd95c08b.PNG)<br><br>
![htmltreebuilder_code4](https://user-images.githubusercontent.com/47529632/69895134-89a6e280-136d-11ea-8b72-6c1c13209a03.PNG)<br><br>

##### description(+ reason)
* State Interface
  * Reason : enumeration which has abstract method <br>

Enum 클래스형을 기반으로 한 클래스형 선언을 함. 즉, enum을 통해 상태를 정의함. <br><br>
abstract method인 abstract void process(Token t, HtmlTreeBuilder tb)를 <br>
각 상수로 나타낸 state에서 구현한 후, 각 상태에서 다른 read함수가 불리도록 함. <br><br>
기존에는 state interface에 각 state에서 꼭 구현되어야 하는 함수를 선언해둔 뒤, <br>
그 인터페이스를 구현하는 여러 Concrete class들을 singleton으로 만들어 state 패턴을 구현하지만, <br><br>
여기서는 Enum 클래스를 써서 state interface의 역할과 singleton의 효과를 대체했으며, state간의 transition및 <br>
각 state에의 delegation을 가능케함으로써 기존의 state pattern 구현과 같은 효과를 냄. <br><br>
즉, 우리가 배운 state pattern과는 구현 방식만 다름. <br>


##### Problems
state 추가될 때 : <br>
state에서 하는 일의 업데이트가 있을 때 : <br><br>

##### 궁금증
enum에 정의된 상수들 안에 abstract 메소드인 read함수 구현했는데 이 read함수는 구현 필수인지. <br>
enum에 정의된 상수들 안에 각기 다른 함수들도 더 정의할 수 있는지. <br>
state가 추가될 때, state에서 하는 일의 업데이트가 있을 때 문제가 없는지. <br>
[참고 페이지](https://sticky32.tistory.com/entry/%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4%EB%94%94%EC%9E%90%EC%9D%B8%ED%8C%A8%ED%84%B4-%EC%8A%A4%ED%85%8C%EC%9D%B4%ED%8A%B8-%ED%8C%A8%ED%84%B4State-Pattern).<br>
XmlTreeBuilder에는 왜 state pattern 안썼는지. <br>

### Strategy pattern
#### Parser
![Class Diagram of Parser_TreeBuilder](https://user-images.githubusercontent.com/47529632/69896307-4b1b2300-1381-11ea-94cc-ee7fa92b3449.PNG)

#### Parser Class(Context)
![Parser_code1](https://user-images.githubusercontent.com/47529632/69896472-2aec6380-1383-11ea-8ae8-bad64f71bd7b.PNG)<br>
![Parser_code2](https://user-images.githubusercontent.com/47529632/69896468-29bb3680-1383-11ea-9b1a-a8920a5d68a4.PNG)<br><br>

#### TreeBuilder(Abstract Strategy)
![TreeBuilder_code1](https://user-images.githubusercontent.com/47529632/69896744-1198e680-1386-11ea-86d3-f0f0b7b4febb.PNG)<br>
![TreeBuilder_code2](https://user-images.githubusercontent.com/47529632/69896740-11005000-1386-11ea-8a29-5e350ed0de4b.PNG)<br>
![TreeBuilder_code3](https://user-images.githubusercontent.com/47529632/69896741-11005000-1386-11ea-886f-e5e1727b2c35.PNG)<br>
![TreeBuilder_code4](https://user-images.githubusercontent.com/47529632/69896742-1198e680-1386-11ea-937b-9211c2663b8b.PNG)<br><br>

#### HtmlTreeBuilder(Concrete Strategy)
![HtmlTreeBuilder_code1](https://user-images.githubusercontent.com/47529632/69896764-37be8680-1386-11ea-9132-67f39cfacd2a.PNG)<br>
![HtmlTreeBuilder_code2](https://user-images.githubusercontent.com/47529632/69896765-37be8680-1386-11ea-8aa0-fe784ea10d63.PNG)<br>
![HtmlTreeBuilder_code3](https://user-images.githubusercontent.com/47529632/69896766-38571d00-1386-11ea-8542-11c8ed4afd6c.PNG)<br>
![HtmlTreeBuilder_code4](https://user-images.githubusercontent.com/47529632/69896767-38571d00-1386-11ea-85c3-8691637586c1.PNG)<br><br>

#### XmlTreeBuilder(Concrete Strategy)
![XmlTreeBuilder_code1](https://user-images.githubusercontent.com/47529632/69896878-612be200-1387-11ea-91d3-0b141b8b70f2.PNG)<br>
![XmlTreeBuilder_code2](https://user-images.githubusercontent.com/47529632/69896879-61c47880-1387-11ea-95f3-ffef311a2eed.PNG)<br>
![XmlTreeBuilder_code3](https://user-images.githubusercontent.com/47529632/69896880-61c47880-1387-11ea-825a-0679a937681b.PNG)<br>
![XmlTreeBuilder_code4](https://user-images.githubusercontent.com/47529632/69896881-61c47880-1387-11ea-90c3-d30f3e50caaa.PNG)<br><br>

##### description(+ reason)

* Context : Parser
 * Reason : Store object that inherits an abstract class and use abstract method of it as subroutine of method.

* Strategy : TreeBuilder
 * Reason : Interface for object which stored in Parser.

* Concrete Strategy : HtmlTreeBuilder, XmlTreeBuilder
 * Reason : Concrete Strategy class that inherits an abstract strategy class TreeBuilder.
 * Reason : Parser replace and use Concrete Strategy HtmlTreeBuilder and XmlTreeBuilder using TreeBuilder interface variable.

두 strategy에서 중복되어 쓰이는 함수 및 abstract함수 상속, 구현 등 구체적인 함수 명 언급을 통한 설명 추가. <br><br>

##### Problems
새로운 Builder 추가될 때 : <br>
특정 Builder들에서 하는 일의 업데이트가 있을 때 : <br><br>

##### 궁금증
![다른 패턴 숨어 있는듯_TreeBuilder](https://user-images.githubusercontent.com/47529632/69897013-2b87f880-1389-11ea-936b-5d7452699106.PNG)<br>
![다른 패턴 숨어 있는듯_HtmlTreeBuilder](https://user-images.githubusercontent.com/47529632/69897012-2b87f880-1389-11ea-8335-21a93a001b4c.PNG)<br>
상위 클래스를 상속받는 클래스에서 해당 일을 처리하게 하는 패턴 의심.<br>

### Singleton pattern
#### Tag
![Class Diagram of Tag](https://user-images.githubusercontent.com/47529632/69899408-bdebc480-13a8-11ea-8e52-ba3946a5c2cb.PNG)

#### Tag Class
##### Implemetation of singleton pattern. 
![Tag_code1](https://user-images.githubusercontent.com/47529632/69897386-d353f500-138e-11ea-9c17-226aa3efd45b.PNG)<br>
![Tag_code2](https://user-images.githubusercontent.com/47529632/69897387-d353f500-138e-11ea-955a-e8f65124b284.PNG)<br>
![Tag_code3](https://user-images.githubusercontent.com/47529632/69897388-d3ec8b80-138e-11ea-9db8-7c6d62feee24.PNG)<br>
![Tag_code4](https://user-images.githubusercontent.com/47529632/69897389-d3ec8b80-138e-11ea-8a05-c974986dbe4e.PNG)<br>
##### Methods that is provided externally.
![Tag_code5_외부적으로 제공하는 함수들](https://user-images.githubusercontent.com/47529632/69897392-d8b13f80-138e-11ea-9559-0eadcca25bb4.PNG)<br><br>

##### description(+ reason)
* Singleton : Tag
 * Reason : All objects are created statically.

싱글톤 패턴의 경우, One of a Kind Oject를 만드는 것이 목적이다.<br>
외부에서 객체를 생성하지 못하게 하고, 객체를 단 한번만 생성하여 초기화 시키는 패턴이다.<br>
즉, 특정 객체 생성에 제한을 두는 패턴이다.<br><br>
Tag 클래스 또한 생성자를 private으로 선언하여 외부에서 객체를 생성하는 것을 막고, <br>
내부에서 static 배열에 정의된 tagName들 만으로 태그 object들을 만든 후, <br>
그것을 tag 객체 생성 전 단 한번, 하나만 만들어진 private으로 선언된 hashmap에 넣어놓고 <br>
외부에서 valueOf 등의 메소드로 단 한번 초기화된 '태그 hashmap'(tags)에 접근하는 방식으로 구현되어 있다. <br>

##### Problems
tags를 static 변수로 선언 후 compile time에 바로 초기화 하여,<br>
multi thread 측면에서 문제는 없지만, tag가 필요하지 않은 상황에서<br>
memory를 과하게 차지할 수 있다는 단점이 존재 가능.<br>

##### 궁금증
tags를 항상 compile time에 미리 생성해둘 필요가 있나?
memory를 과하게 차지하나?
multi thread 측면에서도 해결할 수 있고, 메모리도 미리 차지 하지 않게 하는 방식으로
바꾸는게 더 좋을까?(우리가 배운 가장 좋은 singleton 구현 방법으로)

### Facade pattern
#### Parser
![Parser Class Diagram Facade](https://user-images.githubusercontent.com/47529632/69897705-f08ac280-1392-11ea-81a6-f7103423cb5e.jpg)



##### description(+ reason)
* Singleton : Tag
 * Reason : All objects are created statically.

싱글톤 패턴의 경우, One of a Kind Oject를 만드는 것이 목적이다.<br>
외부에서 객체를 생성하지 못하게 하고, 객체를 단 한번만 생성하여 초기화 시키는 패턴이다.<br>
즉, 특정 객체 생성에 제한을 두는 패턴이다.<br><br>
Tag 클래스 또한 생성자를 private으로 선언하여 외부에서 객체를 생성하는 것을 막고, <br>
내부에서 static 배열에 정의된 tagName들 만으로 태그 object들을 만든 후, <br>
그것을 tag 객체 생성 전 단 한번, 하나만 만들어진 private으로 선언된 hashmap에 넣어놓고 <br>
외부에서 valueOf 등의 메소드로 단 한번 초기화된 '태그 hashmap'(tags)에 접근하는 방식으로 구현되어 있다. <br>

##### Problems
tags를 static 변수로 선언 후 compile time에 바로 초기화 하여,<br>
multi thread 측면에서 문제는 없지만, tag가 필요하지 않은 상황에서<br>
memory를 과하게 차지할 수 있다는 단점이 존재 가능.<br>

##### 궁금증
tags를 항상 compile time에 미리 생성해둘 필요가 있나?
memory를 과하게 차지하나?
multi thread 측면에서도 해결할 수 있고, 메모리도 미리 차지 하지 않게 하는 방식으로
바꾸는게 더 좋을까?(우리가 배운 가장 좋은 singleton 구현 방법으로)
