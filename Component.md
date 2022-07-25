# 컴포넌트와 구성 요소 
 - 리액트로 작성된 화면은 컴포넌트만으로 구성되어 있음. 

## Component?
기존 웹 프레임워크는 MVC(Mode, View, Controller) 방식으로 정보, 화면, 구동 코드를 분리해서 관리함. <br>
코드 관리를 효율적으로 할 수 있다는 장점이 있지만, MVC 각 요소의 의존성이 높아 재활용이 어려웠음. <br>

컴포넌트는 MVC의 View를 독립적으로 구성하여 재사용할 수 있고, 컴포넌트를 통해 새로운 컴포넌트를 쉽게 생성할 수도 있음. <br>
ex) 영상 결과 목록을 감쌀 수 있도록 컴포넌트를 하나 만들고, 그 안에 들어가는 영상 결과 컴포넌트를 1개 만들어 재활용하면 Youtube내 리스트를 구현가능. <br>

## 구성 요소 (pre-view)
 - 프로퍼티
    - 상위 컴포넌트에서 하위 컴포넌트로 전달되는 읽기 전용 데이터. 
 - state
    - 컴포넌트의 상태를 저장하고 변경할 수 있는 데이터. 
 - 컨텍스트
    - 부모 컴포넌트에서 생성하여 모든 자식 컴포넌트에 전달하는 데이터. 

### 프로퍼티
### state
- state를 사용할 때 주의점
  - 생성자(constructor)에서 반드시 초기화해야함. 
    - 마땅한 초기값이 없다면, 빈 객체라도 넣어야함 ex) this.state = {};
- state 값을 변경할 때는 setState()함수 (상태 관리 함수)를 반드시 사용해야함.
  - state 값을 직접 변경하면 안되는 이유는, render() 함수로 화면을 그려주는 시점을 리액트 엔진이 정하기 때문.
  - 즉, 직접 state 값을 변경해도, render() 함수는 새로 호출되지 않는다. 
- setState()함수는 비동기로 처리되며, setState()코드 이후로 연결된 함수들의 실행이 완료된 시점에 화면 동기화 과정을 거침.

※ setState() 함수의 인자로 함수를 전달하면, 이전 state 값을 따로 읽는 과정을 생략할 수 있다. 

위 항목과 어긋나지만, 반드시 setState() 함수로 state를 관리할 필요는 없다. <br>
setState() 함수를 사용하는 이유는 "리액트 엔진이 state의 변경과 화면 동기화 과정을 처리해야 하기 때문"이다. <br>
만약 출력 검증 없이 함수가 호출될때마다 새롭게 화면을 출력하고 싶다면, 클래스 인스턴스 변수와 화면을 강제로 출력해주는 forceUpdate() 함수를 사용할 수 있다. <br>
하지만 해당 방법은 리액트 성능에 제약이 있으므로, 매번 새롭게 화면을 출력해야 되는 경우가 아니면 가급적 사용하지 않기를 권고한다. <br>


***


# 컴포넌트의 생명주기
 - 컴포넌트의 생성부터 소멸까지의 과정 (LifeCycle)

## 생명주기 함수 
render()를 포함하여 총 8종의 함수가 있으며, 이는 리액트 엔진에서 자동으로 호출.

* 생성
  * constructor
  * getDerivedStateFromProp
  * render 
  * (웹 문서에 출력. DOM 함수 사용 가능 시점)
  * componentDidMount (Props 변경 또는 setState 호출)
* 갱신
  * getDerivedStateFromProp
  * shouldComponentUpdate (true일 때 갱신) 
  * render
  * (DOM 정보 접근 가능)
  * getSnapshotBeforUpdate
  * (DOM 정보 변경 가능)
  * componentDidupdate
* 소멸
  * (DOM 접근 가능)
  * componentWillUnmount
  * (컴포넌트 및 내부 인스턴스 모두 해제)

### constructor(props) 함수
맨 처음에 생성될 때 한번만 호출되는 생성자. 상태(state 또는 객체 변수)를 선언할 때 사용된다. <br>
constructor() 함수를 정의할 때는 **항상 super() 함수를 가장 위에 호출**해야 한다. <br>
(super() 함수에는 프로퍼티와 생명 주기 상태 등을 초기화하는 중요한 과정을 포함하고 있기 때문) <br>
```
...
constructor(props) {
  super(props);
  // 이후 추가적인 state 데이터 혹은 변수를 선언
}
```

### render() 함수
데이터가 변경되어 새 화면을 그려야 할 때 자동으로 호출되는 함수.

### static getDerivedStateFromProps(props, state) 함수
정적 함수로, 함수 안에서 this.props나 this.state와 같은 방법으로 프로퍼티나 state값에 접근할 수 없다. <br>
만약 각 값에 접근해야 하는 경우 반드시 인자로 전달된 props, state를 이용 (이때 props는 상위 컴포넌트에서 전달된 값이며, state는 현재 컴포넌트의 state 값) <br>
이 함수는 상위 컴포넌트에서 전달받은 프로퍼티로 state값을 연동할 때 주로 사용되며, 반환값으로 state를 변경한다. <br>

### componentDidMount() 함수
render() 함수가 jsx를 화면에 그린 이후에 호출되는 함수. 만약 컴포넌트가 화면에 모두 표현된 이후 해야하는 작업들은 이곳에서 수행한다. <br>

### shouldComponentUpdate(nextProps, nextState) 함수 
프로퍼티를 변경하거나 setState() 함수를 호출하여 state 값을 변경하면, **'화면을 새로 출력해야 하는지 판단'**하는 함수 <br>
데이터 변화를 비교하는 작업을 포함하므로 리액트 성능에 영향을 많이 준다. (화면 변경을 위해 검증 작업을 해야하는 경우, 이 함수를 사용) <br>
forceUpdate() 함수를 사용하여 화면을 호출하면, 이 함수는 호출되지 않는다. <br>

### getSnapshotBeforeUpdate(prevProps, prevState) 함수 
컴포넌트의 변경된 내용이 가상 화면에 완성된 이후 호출되는 함수. 컴포넌트가 화면에 실제로 출력되기 전에 호출되므로 <br>
화면에 출력될 엘리먼트의 크기 또는 스크롤 위치 등의 **DOM 정보에 접근할 때 사용한다.** <br>

### componentDidUpdate(prevProps, prevState, snapshot) 함수
컴포넌트가 실제 화면에 출력된 이후 호출되는 함수. <br>
부모 컴포넌트로부터 전달된 이전 프로퍼티와 이전 state값과 함께 getSnapshotBeforeUpdate() 함수에서 반환된 값을 인자로 받음. <br>
이 값을 이용하여 스크롤 위치를 옮기거나 커서를 이동시키는 등의 **DOM 정보를 변경할 때 사용한다. ** <br>

### componentWillUnmount() 함수
컴포넌트가 소멸직전에 호출되는 함수 <br>
보통 컴포넌트에서 감시하고 있는 작업들을 해제할 때 필요한 함수로, 해제 작업이 생략되면 메모리 누수 현상이 발생할 수 있음. <br>


***


# 클래스형 컴포넌트
리액트 생명주기 함수와 컴포넌트 구성 요소를 모두 포함 <br>
Component, PureComponent 차이점과 장단점 <br>

## Component
state와 생명주기 함수가 들어가 있는 구조의 컴포넌트를 만들때 사용.
```
ex)
import React from 'react';
class MyComponent extends React.Component {
 constructor(props) {
  super(props);
  console.log('생성 함수');
 } 
 componentDidMount() {// 상속받은 생명주기 함수 }
 myMethod() { // 추가 확장 함수 }
 render() { // 상속받은 화면 출력 함수 }
}
export default MyComponent;
```

## PureComponent
Component 클래스를 상속받은 클래스. <br>
PureComponent 클래스는 shouldComponentUpdate() 함수를 '얕은 비교'를 하도록 재정의함.즉, PureComponent 클래스로 만들어진 컴포넌트는 '얕은 비교를 통해 데이터가 변경된 경우'에만 render() 함수를 호출. <br>
반명 Component 클래스로 만들어진 컴포넌트는 항상 render() 함수를 호출 <br>



***


# 함수형 컴포넌트
state가 없는 함수형 컴포넌트 (stateless Functional Component; SFC) <br>
함수와 동일한 구조를 가지며, 데이터(프로퍼티, 컨텍스트)를 받아 출력할 컴포넌트(JSX)를 출력 <br>
**state와 생명 주기 함수를 사용할 수 없어 단순한 구조의 UI 컴포넌트를 제작할 때 많이 사용**됨

# 배열 컴포넌트
자바스크립트의 배열은 다양한 자료형을 저장할 수 있다. <br>
이를 이용하면, XML과 JSX도 배열에 저장이 가능하다. <br>
```
const componentList = [<MyComponent />, <MySecondComponent />, <b>Hi</b>];
```
map() 함수를 응용하면 배열로 저장된 데이터를 바로 JSX로 변경할 수 있다. 이를 통해 여러 화면을 손쉽게 출력이 가능 <br>
```
const todoList = [
 { taskName: '빨래', finished: false },
 { taskName: '공부', finished: true },
];
const todos = todoList.map(todo => <div>{todo.taskName}</div>);

// 결과 
// [<div>빨래</div>, <div>공부</div>]
```

컴포넌트 형태의 JSX로 변경할 수도 있음. 
```
const todos = todoList.map(todo => <TodoTask />);

// 결과 
// [<TodoTask />, <TodoTask />]
```

배열 데이터를 컴포넌트의 프로퍼티에 전달할 수도 있음. map() 함수를 응용하면 반복 작업을 쉽게 가능
```
const todoList = [
  { taskName: '빨래', finished: false },
  { taskName: '공부', finished: true },
];
const todos = todoList.map(todo => <TodoTask taskName={todo.taskName} />);

// 결과
// [<TodoTask taskName="빨래"/>, <TodoTask taskName="공부" />]
```

배열 컴포넌트의 경우 배열 요소의 개수만큼 반복하므로, 성능에 영향을 많이 미친다.<br>
따라서 **배열 컴포넌트에는 키값을 key로 반드시 정의해주성야 한다.** <br>
키 값을 정의하여 출력한 배열 컴포넌트는 다시 출력해야 하는 경우, 리액트 엔진이 기존의 컴포넌트를 재활용하여 성능을 높일 수 있기 때문.<br>
```
ex) 

render(){
  const todoList = [
    { taskName: "빨래", finished: false },
    { taskName: "공부", finished: true },
  ];
  return (
    <div>
      {todoList.map((todo, i) => <div key={`tl_${i}`}>{todo.taskName}</div>)}
    </div>
  );
}
```
이 경우, 만약 filter(..) 함수를 추가하여 배열 항목에서 finished의 값이 false인 항목을 제외하는 등, 항목을 변형하는 경우<br>
인덱스 번호를 키로 사용한다면 키 값이 함께 변경되는 문제가 발생한다.<br>
```
{todoList.filter(todo => todo.finished).map((todo, i) => (
  <div key={`tl${i}`}>{todo.taskName}<>/div>
))}
```

위 경우에 '공부하기'의 키 값은 tl_1에서 tl_0으로 변경된다. 그러면 리액트가 해당 항목의 컴포넌트를 재활용하지 못하고 새로 그리게 되어 '비효율 문제'가 발생한다.<br>
문제를 해결하려면 키 값으로 고유한 배열 항목을 사용하면 된다.<br>

# 컴포넌트에서 콜백 함수와 이벤트 처리하기
프로퍼티를 사용하여 상위 컴포넌트에서 데이터를 하위 컴포넌트에 전달할 수 있다는 것을 알았다.<br>
만약 하위 컴포넌트에서 프로퍼티를 변경해야할 때는 어떻게 해야할까?<br>
프로퍼티 원본을 수정할 수 있는 함수를 하위 컴포넌트에 제공하면된다.<br>
콜백 함수란, 정의된 위치에서 실행되지 않고 특정 상황에서 실행되는 함수를 말한다. 즉, 콜백 함수를 프로퍼티로 전달하면 된다. 

