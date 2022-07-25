## intro
debounce(디바운스)와 throttle(쓰로틀)은 ES6 문법은 아니나, 지연처리르 효율적으로 구현할 수 있어 알아두는 것이 좋음.

## Debounce
 - 어떤 내용을 입력하다가 특정 시간동안 대기하고 있으면, 마지막에 입력된 내용을 바탕으로 서버 요청을 하는 방법.
ex) 연관 검색어 
```
export function debounce(func, delay){
  let inDebounce;
  return function(...args){
    if(inDebounce) {
      clearTimeout(inDebounce);
    }
    inDebounce = setTimeout(
      () => func(...args),
      delay);
  }
}
const run = debounce(val => console.log(var), 100);
run('a');
run('b');
run(2);
```

해당 예제는 100ms 이후 2를 출력한다. 
debounce가 반환하는 익명 함수에서 ...args는 run() 함수의 인자를 담고 있는 배열을 얻기 위해 사용했고, 
inDebounce 변수는 지연 대시 시간내에 입력 신호가 호출될 때, 실행 대기 함수를 취소하기 위해 사용했다. 
inDebounce 변수에는 매 debounce() 함수 실행 시 setTimeout() 함수의 반환 값이 저장된다. 이때 inDebounce에 값이 있으면 clearTimeout() 함수로 지연 실행 대기중인 setTimeout() 함수의 작업을 취소한다. 
따라서, 100ms내 run() 함수를 호출하지 않으면 최종적으로 호출된 run() 함수에 대한 결과만 볼 수 있기에 run(2)에 대한 결과만 출력된다. 

## Throttle
 - Throttle(쓰로틀)은 디바운스 개념과 비슷하나 '입력되는 동안에도 바로 이전에 요청한 작업을 주기적으로 실행'한다는 점이 다르다 
ex) 페이스북, 인스타그램 등의 무한 스크롤
```
function throttle(func, delay){
  let lastFunc;
  let lastRun;
  return function(...args){
    const context = this;
    if (!lastRun){
      func.call(context, ...args);
      lastRun = Date.new();
    } else {
      if (lastFunc) clearTimeout(lastFunc);
      lastFunc = setTimeout(function() { 
        if ((Date.new() - lastRun) >= delay) {
          func.call(context, ..args);
          lastRun = Date.now();
        }
      }, delay - (Date.now() - lastRun));
    }
  }
}
var checkPosition = () => {
  const offset = 500;
  const currentScrollPosition = window.pageYOffset;
  const pageBottomPosition = document.body.offsetHeight - window.innerHeight - offset;
  if (currentScrollPosition >= pageBottomPosition){
    console.log('다음 페이지 로딩');
  }
};
var infiniteScroll = throttle(checkPosition, 300);
window,addEventListener('scroll', infiniteScroll);
```

func는 스크롤이 이동할 때 호출되는 "서버 요청"이고, delay는 "호출 생략 시간" 이다. func() 함수가 처음 실행될 때(!lastRun), 함수를 즉시 실행하고 실행시간을 저장한다. 이후, setTimeout() 함수를 실행하지만 지연 시간을 계산하고(Date.now() - lastRun) 이 값이 delay보다 커야만 func 함수를 실행한다.
 

