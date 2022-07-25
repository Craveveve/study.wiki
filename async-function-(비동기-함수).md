### 자바스크립트의 비동기 함수
## intro
비동기 함수는 비동기 처리를 위해 사용하며, 작업 시간이 많이 필요한 작업을 처리하느랴 나머지 작업이 대기하고 있는 상태일 경우 
효율적인 처리를 위해 다른 작업들을 먼저 진행하고 작업 A와, 이에 연관된 작업들을 이후에 처리하는 방식. 
ex) 서버에 데이터를 요청하고 결과를 기다리는 과정 

## 기존 자바스크립트의 비동기 함수 처리 방법 
기존에는 비동기 작업을 위해 지연 작업이 필요한 함수에 setTimeout() 함수를 사용했음.
그리고 지연 작업 완료 후 실행되어야 하는 함수는 지연 작업 함수의 인자로(콜백 함수로) 전달하여 처리.
```
function work1(onDone){
  setTimeout(() => onDone('작업1 완료'), 100);
}
function work2(onDone){
  setTimeout(() => onDone('작업2 완료'), 200);
}
function urgentWork(){
  console.log('긴급 작업');
}

work1(function (msg1){
  console.log('done after 100ms:' + msg1);
  works2(function (msg2) {
    console.log('done after 200ms:' + msg2);
  });
});
urgentWork();
```

위 예에서, work1() 함수는 setTimeout() 함수를 포함하여 비동기로 처리된다. 
그래서 work1() 함수를 기다리는게 아니고 바로 urgentWork() 함수를 실행한다. 실행 수 100ms 이후 "done after 100ms: 작업1 완료' 메세지가 출력되고 works2() 함수를 실행하게 된다. 
하지만 위 예제는 2개의 콜백 함수를 계단식으로 사용하고 있다. 이를 callback hell(콜백 지옥)이라고 일컫는다.
(만약 지연 작업이 100개라면 100개의 계단 형태로?)

## ES6에서의 비동기 함수 처리 방법
ES6에는 이러한 콜백 지옥을 해결할 수 있는 비동기 함수 표현법이 추가되었다. 
아래 예를 통해 Promise 클래스 함수와 비동기 함수 처리 방법을 이해해보자
```
class Promise{
  constructor(fn) {
    const resolv = (...args) => {
      if (typeof this.onDone === 'function') {
        this.onDone(...args);
      }
      if (typeof this.onComplete === 'function') {
        this.onComplete();
      }
    }
    const reject = (...args) => {
      if (typeof this.onError === 'function') {
        this.onError(...args);
      }
      if (typeof this.onComplete === 'function') {
        this.onComplete();
      }
    }
    fn(resolve, reject);
  }
  then(onDone, onError){
    this.onDone = onDone;
    this.onError = onError;
    return this;
  }
  catch(onError){
    this.onError = onError;
    return this;
  }
  finally(onComplete) {
    this.onComplete = onComplete;
    return this;
  }
}
```

Promise 객체를 생성할 때는, 다음과 같이 클래스의 resolve()함수 또는 reject() 함수에 해당하는 콜백 함수를 직접 전달해야한다.
resolve() 함수는 이후 then() 함수에 인자로 전달할 콜백함수 onDone()과 일치한다. 
```
const work1 = () =>
  new Promise((resolve) => {
    setTimeout(() => resolve('작업1 완료'), 100);
  });
const work2 = () => 
  new Promise((resolve) => {
    setTimeout(() => resolve('작업2 완료'), 200);
  });
const work3 = () => 
  new Promise((resolve) => {
    setTimeout(() => resolve('작업3 완료'), 300);
  });
function urgentWork(){
  console.log('긴급 작업');
}

const nextWorkOnDone = (msg1) => {
  console.log('done after 100ms:' + msg1);
  return work2();
};

work1()
  .then(nextWorkOnDone)
  .then((msg2) => {
    console.log('done after 200ms:' + msg2);
    return work3();
  });
  .then((msg3) => {
    console.log('done after 300ms:' + msg3);
  });
urgentWork();
```
 - work1().then() 함수의 인자로 전달된 nextWorkOnDone() 함수를 주목
 - nextWorkOnDone() 함수가 Promise 안에 정의된 resolve() 함수로 전달됨. 그래서, resolve('작업1 완료')는 실제로 nextWorkOnDone('작업1 완료')와 동일하게 실행 
 - then() 함수가 Promise 객체를 반환하므로, 각 지연 작업들을 나누거나 다시 합칠 수 있다. 
```
const work1and2 = () = work1()
  .then((msg1) => {
    console.log('done after 100ms:' + msg1);
    return work2();
  });

work1and2() 
  .then((msg2) => {
    console.log('done after 200ms:' + msg2);
    return work3();
  });
  .then((msg3) => {
    console.log('done after 300ms:' + msg3);
  });
```


