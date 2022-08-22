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
> Array, Object = data 정리   
> Function = JS에서 처리하는 연관된 코드를 정리(gruoping) -> statement이자 값 (구문이자 값) 역할을 함   
   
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

* Object (각각에게 이름을 부여 / key : value)
```node
//array (순서)
var members = ['egoing', 'k8805', 'hoya'];
console.log(members[1]); // = k8805

var i = 0;
while(i < members.length){
  console.log('array loop', members[i]);
  i = i+1;
} //array 반복

// object
var roles = {'programmer' : 'egoing',
              'designer' : 'k8805',
              'manager' : 'hoya'};

console.log(roles.designer); // = k8805
console.log(roles['designer']); // = k8805

for(var name in roles){
  console.log('object =>', name, 'value =>', roles[name]);
}
//object 반복문 : key가 들어오도록 약속
//name은 아무 이름이나 해도 됨
```
```node
//var i = if(true){console.log(1)}; ->값이 안됨
//var w = while(true){console.log}; ->값이 안됨
//var f = function(){console.log(1+1);} = 값이 될 수 있음

var f = function(){
  console.log(1+1);
  console.log(1+2);
}

var a = [f]; //배열의 원소로써 함수가 존재할 수 있음
a[0](); //배열에서 원소 출력
// = 2 3

var o = {
  func : f
}
//객체의 원소(*property:원소(함수))가 될 수 있음 -> 이름으로 함수를 부를 수 있음
o.func(); //object에서 원소 출력
// = 2 3
```
```node
var q = {
  v1 : 'v1',
  v2 : 'v2',
  f1 : function(){
    console.log(this.v1); //함수가 객체 안에 있을 때는 this 사용 (함수 포함한 객체 이름이 바뀌어도 실행됨)
  },
  f2 : function(){
    console.log(this.v2);
  }
}
//여기저기 있는 코드를 한 번에 정리정돈 할 수 있음

q.f1();
q.f2();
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
어떤 logic에 이름을 붙이는 과정   
가독성 ↑, 동시다발적(asynchronous / 병렬적 처리) - 유지보수의 편의성 ↑   

```node
f123();
console.log('A');
console.log('Z');
console.log('B');
f123();
console.log('F');
console.log('C');
console.log('P');
console.log('J');
f123();
console.log('U');
console.log('A');
console.log('Z');
console.log('J');
console.log('I');
f123();

function f123(){ //함수 정의
  console.log(1);
  console.log(2);
  console.log(3);
  console.log(4);
}
```

```node
console.log(Math.round(1.6)); //javascript에 내장된 객체(math).함수(round-반올림) = 내장함수
console.log(Math.round(1.4));
// = 2 1

function sum(first, second){ //sum의 입력값을 받는 매개변수(parameter = first, second)
  console.log('a');
  return first+second; //sum함수가 시작되면 함수의 시작을 멈추고 return 뒤의 값을 반환함 + 뒤의 코드는 출력되지 않음
  console.log('b');
}
// = a

sum(2,4); //argument(인자) -> first = 2, second 4
```

```
function(err, result) {  };
         error가 있다면 =  err
         file 내용을 인자로 공급 = result
```

## 6. Sync / Callback
```node
var fs = require('fs');

//readFileSync = 동기적 처리

console.log('A');
var result = fs.readFileSync('syntax/sample.txt','utf8');
console.log(result);
console.log('C');

//비동기적 처리
console.log('A');

fs.readFile('syntax/sample.txt','utf8',function(err, result){
  console.log(result);
});
//1번 파일 읽기 -> 작업이 끝난 다음 3번째 함수 실행하기(호출) =callback

console.log('C');
```
```node
//callback에서 함수의 역할
function a(){
  console.log('A');
}
a();

var a = function(){
  console.log('A');
}
a();

//같은 코드지만 형식이 다름
//변수 a의 값을 함수로 정의함
//= Javascript에서 함수가 값임 !

//slow callback
var a = function(){
  console.log('A');
}
function slowfunc(callback){
  callback();
}

slowfunc(a);

//오랜 시간이 걸려서 동작하는 함수(slowfunc)에 a라는 인자를 정의하면
//callback이라는 parameter에 a의 값인 함수가 들어가게 됨
//A가 출력
```

* * *
# HTML 홈페이지 만들기   

## URL   
>http://hostd:3000/main?id=HTML   
>protocol://host(domain)=인터넷에 연결된 컴퓨터 : port번호(어떤 서버에 접속했는지) / directory의 어떤 파일인지 알려주는 path ? query string   
* Query String = 변경되면서 client에게 보여지는 동적인 data가 변함
  - ?로 시작 / &으로 값들을 연결 (값 & 값)   

### url 분석 (url parse)   
```node
var url = require('url') // 'url' 모듈이 필요한 url

var queryData = new URL('URL 주소' + _url.searchParams);
console.log(queryData.get('id'); // -> HTML (?id=HTML일 경우)
```
**console.log를 넣어보면서 어떻게 출력되는지 확인하면서 진행하는게 편함**
```node
var pathname = new URL('URL 주소' + _url).pathname;
console.log(pathname); // -> /main
```

## 기본 코드   
### 1. readdir
```node
var testFolder = 'data';
var fs = require('fs');

fs.readdir(testFolder, function(error, filelist){
  console.log(filelist);
})
//testFolder에서 filelist를 출력하는 함수 실행
// = data
```

### 2. Fileread   
```node
var fs = require('fs'); //fs 변수 정의

fs.readFile('sample.txt','utf8', function(err, data){ //'sample.txt'폴더를 utf-8 언어로 가져오고, data를 출력하는 함수 실행 
  console.log(data);
});
```

### 3. Javascript 기능 출력
```node
var M = {
  v:'v',
  f:function(){
    console.log(this.v);
  }
}

module.exports = M; //약속 mpart.js 안 기능에서 M이 가르키는 객체를 모듈 밖에서 사용할 수 있도록 exports
// 출력 코드 -> M.f();
```
->
```node
var part = require('./mpart.js'); //mpart.js의 객체를 가져옴

part.f();
```

## Form   
(Submit 시 query string 형식으로 보내기)
```node
<form action="http://localhost:3000/process_create" // Submit 시 해당 url로 보냄
method="post"> // 수정, 삭제, 생성 시 사용                                     * method="get" or method 생략 == data를 가져옴(무한한 data를 가져올 수 있음)
<p><input type="text" name = "title"></p> //Title이라는 이름으로 text가 보내짐 (글 작성 칸 생성 + 작성 전 text가 적혀있음)
<p>
  <textarea name="description"></textarea> //여러 줄로 글을 쓸 수 있음 (description이라는 이름으로 형성됨)
  </p>
<p>
  <input type="submit"> //Submit 버튼 형성
  </p>
</form>
```
```node
<form action="delete_process" method="post" onsubmit="Delete"> //Delete 버튼 형성
              <input type="hidden" name="id" value="${sanitizedTilte}"> //type = hidden : 삭제 후 기록 남지 않게 함
              <input type="submit" value="delete">
            </form>
```

## Package manager   
소프트웨어 관리 프로그램 (node - NPM 사용)   
* pm2 start (node.js 이름) --> 페이지 실행   
* pm2 start (node) --watch --> 코드 바뀌는 걸 실시간으로 업데이트할 수 있음   
* pm2 log --> 코드 log를 터미널에 보여주면서 error 확인 가능   

* * *
# 전체 코드
```node
var http = require('http');
var fs = require('fs');
var url = require('url');
var qs = require('querystring');
//refactory = 같은 기능으로 가동되지만 코드를 다른 식으로 짜내서 개선시키는 것이 것 이 중 요 함 !
var template = require('./lib/template.js');
var path = require('path');
var sanitizeHtml = require('sanitize-html'); //예민한 태그 (script) 삭제

var app = http.createServer(function(request,response){
var _url = request.url;
var queryData = new URL('http://localhost:3000' + _url).searchParams;
var pathname = new URL('http://localhost:3000' + _url).pathname;
var id = queryData.get('id');

if(pathname === '/'){
  if(id === null){
    fs.readdir('data',function(error, filelist){
            var title = 'Welcome';
            var description = 'Hello, node.js';
            /* var list = v<ul>
             <li><a href="/?id=HTML">HTML</a></li>
              <li><a href="/?id=CSS">CSS</a></li>
              <li><a href="/?id=Javascript">JavaScript</a></li>
            </ul> */
            /* var list = templatelist(filelist);
            var template = templateHTML(title, list,
              `<h2>${title}</h2>${description}`,
              `<a href="/create">create</a>`);

            //console.log(__dirname + url);
            response.writeHead(200);
            response.end(template); */

            var list = template.list(filelist);
            var html = template.html(title, list,
              `<h2>${title}</h2>${description}`,
              `<a href="/create">create</a>`);

            //console.log(__dirname + url);
            response.writeHead(200);
            response.end(html);
    })

 } else{
   fs.readdir('data',function(error, filelist){
     var filteredid = path.parse(`${id}`).base; //보안
   fs.readFile(`./data/${filteredid}`, 'utf8', function(err, description){
        //var description = data;
          var title = id;
          var sanitizedTilte = sanitizeHtml(title);
          var sanitizedDescription = sanitizeHtml(description, {
            allowedTags:['h1'] //tag 허용
          });
          var list = template.list(filelist);
          var html = template.html(sanitizedTilte, list, `<h2>${sanitizedTilte}</h2>${sanitizedDescription}`,
           `<a href="/create">create</a>
            <a href="/update?id=${sanitizedTilte}">update</a>
            <form action="delete_process" method="post" onsubmit="Delete">
              <input type="hidden" name="id" value="${sanitizedTilte}">
              <input type="submit" value="delete">
            </form>`);
          response.writeHead(200);
          response.end(html);
        });
      });
}} else if(pathname === '/create'){
  fs.readdir('data',function(error, filelist){
          var title = 'Web - create';
          var list = template.list(filelist);
          var html = template.html(title, list, `
            <form action="/create_process"
            method="post">
            <p><input type="text" name = "title" placeholder="title"></p>
            <p>
              <textarea name="description" placeholder="description"></textarea>
              </p>
            <p>
              <input type="submit">
              </p>
            </form>
            `, '');
//npm senitize html (client가 웹서버에 오류를 들어오게 하는걸 막는 방법)
          response.writeHead(200);
          response.end(html);
  })
} else if(pathname === "/create_process"){

  var body ='';
  request.on('data',function(data){
    body = body + data; //= body += data;
  });
  request.on('end',function(){
    var post = qs.parse(body);
    var title = post.title;
    var description = post.description;

    fs.writeFile(`./data/${title}`, description, 'utf8', function(err){
      response.writeHead(302, {Location: `/?id=${title}`}); //200 = 성공 302 = 다른 곳으로 redirection
      response.end();
    });
    });
} else if(pathname === '/update'){
  fs.readdir('data',function(error, filelist){
    var filteredid = path.parse(`${id}`).base;
  fs.readFile(`./data/${filteredid}`, 'utf8', function(err, description){
       //var description = data;
         var title = id;
         var list = template.list(filelist);
         var html = template.html(title, list,
          `<form action="/update_process"
          method="post">
          <input type="hidden" name="id" value=${title}>
          <p><input type="text" name = "title" placeholder="title" value="${title}"></p>
          <p>
            <textarea name="description" placeholder="description">${description}</textarea>
            </p>
          <p>
            <input type="submit">
            </p>
          </form>`,
          `<a href="/create">create</a> <a href="/update?id=${title}">update</a>`);
         response.writeHead(200);
         response.end(html);
       });
     });
} else if (pathname === '/update_process'){
  var body ='';
  request.on('data',function(data){
    body = body + data; //= body += data;
  });
  request.on('end',function(){
    var post = qs.parse(body);
    var title = post.title;
    var description = post.description;
    var pid = post.id;

    fs.rename(`data/${pid}`, `data/${title}`, function(error){
      fs.writeFile(`./data/${title}`, description, 'utf8', function(err){
        response.writeHead(302, {Location: `/?id=${title}`}); //200 = 성공 302 = 다른 곳으로 redirection
        response.end();
    });
  });
});
} else if(pathname === "/delete_process"){
  var body ='';
  request.on('data',function(data){
    body = body + data; //= body += data;
  });
  request.on('end',function(){
    var post = qs.parse(body);
    var pid = post.id;
    var filteredid = path.parse(pid).base;

    fs.unlink(`data/${filteredid}`,function(error){
      response.writeHead(302, {Location: `/`});
      response.end();
    })
});
}
 else {
  response.writeHead(404);
  response.end('Not Found');
}
});

app.listen(3000);
```

