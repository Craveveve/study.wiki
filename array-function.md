# ES5, ES6 forEach(), map(), reduce() 사용

## 기존 array function 사용 
 - Query string을 분리하여 객체에 담아 변환하는 함수를 통해 forEach(), map(), recude()를 확인해보자.

```
function parse(qs) { 
  var queryString = qs.substr(1); // queryString = 'banana=10&apple=20&orange=30'
  var chunks = qs.split('&');
  var result = {};
  for (var i = 0; i < chunks.length; i++){
    var parts = chunks[i].split('=');
    var key = parts[0];  // key = 'banana'
    var value = parts[1];  // value = '10'
    result[key] = value;  // result = = {banana: 10}
  }
  return result;
}
```

for문을 통해 banana, apple, orange를 분리한다. 
이 과정에서 value를 숫자로 변환하려면 아래와 같이 수정한다

```
var value = Number.isNaN(Number(parts[1])) ? parts[1] : Number(parts[1]);
```

해당 코드를 forEach() 함수를 사용하도록 변환하면 아래와 같다.

```
function parse(qs) { 
  var queryString = qs.substr(1); // queryString = 'banana=10&apple=20&orange=30'
  var chunks = qs.split('&');  // chunks = ['banana=10', 'apple=20', 'orange=30']
  var result = {};
  chunks.forEach((chunk) => {
    var parts = chunks[i].split('=');  // chunk = 'banana=10', parts = ['banana', '10']
    var key = parts[0];  // key = 'banana'
    var value = Number.isNaN(Number(parts[1])) ? parts[1] : Number(parts[1]);
    result[key] = value;  // result = = {banana: 10}
  });
  return result;
}  
```

해당 구문의 키와 키값을 구조 분해 할당 방식으로 변환하면 아래와 같이 간결하게 변경할 수 있다.

```
function parse(qs) { 
  var queryString = qs.substr(1); // queryString = 'banana=10&apple=20&orange=30'
  var chunks = qs.split('&');  // chunks = ['banana=10', 'apple=20', 'orange=30']
  var result = {};
  chunks.forEach((chunk) => {
    const [key, value] = chunk.split('=');  // key = 'banana', value = '10'
    result[key] = value;  // result = = {banana: 10}
  });
  return result;
}  
```

위의 모든 과정을 가변 변수를 사용하지 않고, 불변 변수를 사용한다면 map() 함수로 작성할 수 있다.
map() 함수는 각 배열 요소를 정의된 함수를 통해 변환한 결과 값들로 새 배열을 변환한다. 
(쉽게 풀면, 기존 배열을 가공하여 새 배열을 만든다) 

```
function parse(ps) {
  const queryString = qs.substr(1);  // quesyString = 'banana=10&apple=20&orange=30'
  const chunks = qs.split('&');  // chunks = ['banana=10', 'apple=20', 'orange=30']
  const result = chunks.map((chunk) => {
    const [ key, value ] = chunk.split('=');
    return { key: key, value: value };
  });
  return result;
}
```

위 과정을 통해 return 받은 값은 배열로, 만약 객체로 변환하고 싶을 경우는 reduce() 함수를 사용할 수 있다. 
recude() 함수는 첫 번째 인자로 변환 함수, 두 번째 인자로 초기 값을 전달하며 변환 함수의 첫 번째 인자를 이전 결과 값, 두 번째 인자를 배열의 각 요소 값으로 생각하여 순환 할당한다. 
해당 과정에 대한 예는 아래와 같다. 
```
function sum(numbers){
  return numbers.reduce((total,num) => total + num, 0);
}

sum([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]); // 55

순환 1회차 total = 0                       num:1
순환 2회차 total = 0 + 1                   num:2
순환 3회자 total = 0 + 1 + 2               num:3
...
순환 10회차 total = 0 + 1 + 2 ... + 9      num:10
최종 결과값 total = 0 + 1 + 2 ... + 9 + 10  num:55
``` 

이를 적용하여 parse() 함수의 결과 값을 객체로 변환하는 과정은 아래와 같다.
```
function parse(qs){
  const queryString = qs.substr(1);
  const chunks = qs.split('&');
  return chunks
    .map((chunk) => {
      const [ key, value ] = chunk.split('=');
      return { key, value };
    })
    .reduce((result, item) => {
      result[item,key] = item.value;
      return result;
    }, {});
}

순환 1회차 result = {}                                            item: {key:'banana', value: '10'}
순환 2회차 result = {banana: '10'}                                item: {key:'apple', value: '20'}
순환 3회차 result = {banana: '10', apple='20'}                    item: {key:'orange', value: '30'}
최종 반환값 result = {banana: '10', apple='20', orange='30'}
```

map() 함수가 반환한 배열에는 {key:key, value:value} 구조로 구성된 객체들이 있다.
reduce() 함수는 key를 키 값으로, value를 값으로 하는 하나의 객체로 반환한다. 