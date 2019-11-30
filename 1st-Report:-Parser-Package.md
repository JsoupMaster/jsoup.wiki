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


##### Problems
state 추가될 때 : <br>
state에서 하는 일의 업데이트가 있을 때 : <br><br>

##### 궁금증
enum에 정의된 상수들 안에 abstract 메소드인 read함수 구현했는데 이 read함수는 구현 필수인지. <br>
enum에 정의된 상수들 안에 각기 다른 함수들도 더 정의할 수 있는지. <br>
state가 추가될 때, state에서 하는 일의 업데이트가 있을 때 문제가 없는지. <br>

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
XmlTreeBuilder에는 왜 state pattern 안썼는지. <br>

