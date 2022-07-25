### 컴포넌트와 구성 요소 
 - 리액트로 작성된 화면은 컴포넌트만으로 구성되어 있음. 

## Component?
기존 웹 프레임워크는 MVC(Mode, View, Controller) 방식으로 정보, 화면, 구동 코드를 분리해서 관리함. 
코드 관리를 효율적으로 할 수 있다는 장점이 있지만, MVC 각 요소의 의존성이 높아 재활용이 어려웠음. 

컴포넌트는 MVC의 View를 독립적으로 구성하여 재사용할 수 있고, 컴포넌트를 통해 새로운 컴포넌트를 쉽게 생성할 수도 있음. 
ex) 영상 결과 목록을 감쌀 수 있도록 컴포넌트를 하나 만들고, 그 안에 들어가는 영상 결과 컴포넌트를 1개 만들어 재활용하면 Youtube내 리스트를 구현가능. 

## 구성 요소 (pre-view)
 - 프로퍼티
    - 상위 컴포넌트에서 하위 컴포넌트로 전달되는 읽기 전용 데이터. 
 - state
    - 컴포넌트의 상태를 저장하고 변경할 수 있는 데이터. 
 - 컨텍스트
    - 부모 컴포넌트에서 생성하여 모든 자식 컴포넌트에 전달하는 데이터. 

# 프로퍼티
# state
- state를 사용할 때 주의점
  - 생성자(constructor)에서 반드시 초기화해야함. 
    - 마땅한 초기값이 없다면, 빈 객체라도 넣어야함 ex) this.state = {};
- state 값을 변경할 때는 setState()함수 (상태 관리 함수)를 반드시 사용해야함.
  - state 값을 직접 변경하면 안되는 이유는, render() 함수로 화면을 그려주는 시점을 리액트 엔진이 정하기 때문.
  - 즉, 직접 state 값을 변경해도, render() 함수는 새로 호출되지 않는다. 
- setState()함수는 비동기로 처리되며, setState()코드 이후로 연결된 함수들의 실행이 완료된 시점에 화면 동기화 과정을 거침.

※ setState() 함수의 인자로 함수를 전달하면, 이전 state 값을 따로 읽는 과정을 생략할 수 있다. 

위 항목과 어긋나지만, 반드시 setState() 함수로 state를 관리할 필요는 없다.
setState() 함수를 사용하는 이유는 "리액트 엔진이 state의 변경과 화면 동기화 과정을 처리해야 하기 때문"이다.
만약 출력 검증 없이 함수가 호출될때마다 새롭게 화면을 출력하고 싶다면, 클래스 인스턴스 변수와 화면을 강제로 출력해주는 forceUpdate() 함수를 사용할 수 있다. 
하지만 해당 방법은 리액트 성능에 제약이 있으므로, 매번 새롭게 화면을 출력해야 되는 경우가 아니면 가급적 사용하지 않기를 권고한다. 

### 컴포넌트의 생명주기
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