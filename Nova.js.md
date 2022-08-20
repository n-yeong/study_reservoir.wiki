> 생활코딩 node.js 강의 정리

# Syntax
## 1. Number & String
* Number
```Node
console.log(1+1); //연산자 1과 이항연산자 + 가 결합된 형태
console.log(4-1);
console.log(2*2);
console.log(10/2);
```

* String   
   '' or "" 로 문자열 표현
```Node
console.log('1' + '1'); //결합연산자
// = 11

var a = 1 // a = 변수
console.log(a); // = 1
```

- 문자 갯수 세기
```
console.log('문자'.length);
```


## 2. Variable (변수)   
   가독성 ↑, 중복 ↓   
   **중복을 줄일수록 좋은 코딩이 된다**
```node
var a = 1;
console.log(a); // = 1
a = 2;
console.log(a); // = 2

var name = 'egoing';
//변수 치환 시 +name+
var letter = 'Dear '+name+' Lorem ipsum dolor sit amet, '+name+' consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. egoing Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip '+name+' ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim egoing id est laborum.';
console.log(letter); //name 부분이 egoing으로 변환되면서 중복 제거
```

## 3. Literal & Template   
* Array (배열)   
```node
//array literal 방법
var arr = ['A', 'B', 'C', 'D']; //대괄호 안 넣고 싶은 값 넣기(숫자. 문자 상관 없음 / 자릿수 0부터 countiong
console.log(arr[1]);
console.log(arr[3]);

arr[2] = 3; //변수 변경
console.log(arr);

console.log(arr.length);

arr.push('E'); //변수에 추가
console.log(arr);
```
* Literal = 정보를 표현한 기록   
* Template 사용 시 줄바꿈 문자(\n\)필요 없이 줄바꿈 가능   
**따옴표가 아닌 ``로 사용**
```
ex) var a = 'name';   
`What is your ${변수}?`;
```
```node
var name = 'k8805';
//String literals
var letter = 'Dear '+name+'\n\nLorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. '+name+' Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa egoing qui officia deserunt mollit anim id est laborum.';

//Template
var letter = `Dear ${name}

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. ${name} Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa egoing qui officia deserunt mollit anim id est laborum. ${name}`;

console.log(letter);
```

## 4. 정보 처리 시 필요 구문   
**CRUD**   
> Create Read Update Delete
   
**Boolean datatype**   
```
console.log(true);
console.log(false);
```
> 비교연산자나 조건문과 밀접한 관계   
  결과값 = True/False   
  표현식 : = (대입연산자) == (비교연산자) ===(정확하게 같은지 - 비교연산자에서 같다는 뜻으로 사용)  
* 비교연산자 
```node
console.log(1==1); //true
console.log(1==2); //false
console.log(1>2); //false
console.log(1<2); //true
console.log(1===1); //true
console.log(1===2); //false
```
   
* 조건문   
= 제어문 (시간에 따라 다른 것이 실행되는 것을 제어) == 공통된 것을 실행하면서 다른걸 실행하거나 반복함
```
if(조건) { 실행 } else if(조건) { 실행 }else { 실행 }
```
```node
var args = process.argv;
console.log(args[2]); //output에서 2번째 자리의 값 출력

console.log('A');
console.log('B');

if(args[2] === `1`){
console.log('C1');
}
else {
console.log('C2');
}
console.log('D');
// = ABC2D
```
   
**Array datatype (배열)**   


* 반복문 (Loop statement)   
for / while (자유도 ↑) / do-while   
```node
console.log('A');
console.log('B');

var i = 0;
while(i < 2){
  console.log('C1');
  console.log('C2');
  i = i + 1 ;
}

console.log('D');
//ABC1C2C1C2C1C2D
```

* Array + Loop
```node
var number = [1, 400, 12, 34, 5];
var i = 0;
var total = 0;

while(i < number.length){
  //console.log(number[i]);
  total = total + number[i];
  i = i + 1;
}
console.log(`total : ${total}`); // total = 452
```

## 5. Function



