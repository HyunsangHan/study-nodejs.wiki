# node.js
### 참고사항
- 이 노트는 나의 편의에 맞게 필요 부분만 적은 것이므로 자세한 내용보다는 핵심 위주임
- Opentutorials의 생활코딩(egoing님)의 무료강좌 `WEB2 - Node.js`를 보고 필기한 내용임
https://opentutorials.org/course/3332
- 아주 기초적인 내용을 다루므로 선행지식은 불필요하다고 생각됨
- ES5 문법과 ES6 문법이 필기에 공존할 수 있음을 참고

---
## node.js 다운로드
nodejs.org에서 LTS버전 다운로드하면 됨

## 쿼리데이터 불러오기
```js
const queryData = url.parse(request.url, true).query;
```
이런 식으로 쿼리데이터를 불러올 수 있음  
이후 queryData.id라든지 queryData.name 이런 식으로 URL을 통해 넘어온 파라미터값을 활용할 수 있게 됨

## 디렉토리의 파일명들 읽기
```js
const fs = require('fs'); // 파일시스템의 약자

fs.readdir(디렉토리경로, (error, 파일목록이담길array) => {
  console.log(파일목록이담길array); // 디렉토리 경로 내의 파일목록이 array형태로 담겨 출력됨
})
```

## 파일의 내용 읽기
```js
const fs = require('fs');

fs.reqddir(파일경로, 'utf8', (err, 파일내용이담길변수) => {
  console.log(파일내용이담길변수); // 해당 파일의 내용이 변수에 담겨 출력됨
})
```
## argument와 parameter의 차이
- argument : myFun(4, 2) 에서 4와 2
- parameter : myFun(first, second){ } 에서 first 와 second

## synchronous와 asynchronous (동기와 비동기), 그리고 callback
- readFileSync와 readFile은 같은 역할이지만 각각 동기와 비동기 방식임.
- readFileSync 리턴값을 가지며, readFile 콜백함수가 인자로 추가로 있음.( 리턴값대신 콜백함수 활용)

아래 예시를 보자. 둘은 완전히 같은 논리이지만 결과가 다르게 출력된다.
```js
const fs = require('fs');

// readFileSync
console.log('A');
const result = fs.readFileSync('syntax/sample.txt', 'utf8');
console.log(result);
console.log('C');
// 출력결과 : A B C
```
```js
// readFile
console.log('A');
fs.readFile('syntax/sample.txt', 'utf8', (err, result) => {
  console.log(result);
});
console.log('C');

// 출력결과 : A C B
```
비동기 방식을 잘 활용하는 게 node.js에서는 맞다고 본다.  

## 값으로서의 함수
함수도 값이라고 볼 수 있다. 아래 예시를 보자. 이 둘은 완전히 똑같다.

```js
function a() {
  console.log('A');
}

a();
```

```js
const a = function () { // 익명함수!
  console.log('A');
}

a();
```

콜백함수의 인자로 넣는다는게, 곧 값으로서의 함수를 인자로 넣어준다는 의미임

## PM2
PM2를 설치하면, 서버를 껐다 킬 필요 없이 알아서 켜주는 편리한 기능을 제공해줌.  
- 설치 `npm install pm2 -g`  
- 실행 `pm2 start 파일명`
- 즉각반영되도록 실행 `pm2 start 파일명 --watch`
- 정지 `pm2 stop 파일명`
- 모니터링 `pm2 monit`
- 실행 리스트 보기 `pm2 list`
- 에러 등 로그 남기도록 하기 `pm2 log`  

## 기본적인 응답
```js
response.writeHead(200); // HTTP 200 OK
response.end("success"); // success라는 글자를 화면에 그림
```

## POST로 받은 data를 console로 출력하기
```js
let body = ''; // data를 담을 body
request.on('data', data => { //post로 받은 데이터는 request 안에 있을 것임. data를 받을 떄 이 콜백함수를 실행하겠다는 뜻 
  body = body + data; // data를 받는대로 body에 누적함
});
request.on('end', () => { // data전송이 끝나면 이 콜백함수를 실행하겠다는 뜻
  const post = qs.parse(body); // 받아둔 body를 parse해서 post라는 값에 넣음
  const title = post.title; // parse해온 값 중 title
  const description = post.description // parse해온 값 중 description
  console.log(title + " " + description)
});
```

## POST로 받은 data를 파일에 작성하기
참고로, 위 코드와 이어진다. `console.log(title + " " + description)`대신 들어간다고 보면 된다.
```js
fs.writeFile(`data/${title}`, description, 'utf8', (err) => { // 차례대로 -> 저장경로/파일명, 저장내용, ..., ...
  response.writeHead(200);
  response.end("success");
});
```

## Redirect
위와 같이 POST로 데이터를 성공적으로 전송했다고 끝난 게 아니다.  
제출을 하고나면 해당 url에 남아있게 된다.(마치 GET방식으로 접근한냥)  
따라서 유의미한 화면으로 Redirect해주는 것이 필요하다. 아래와 같이.
```js
response.writeHead(302, {Location: `/?id=${title}`}); // 302는 리다이렉트하겠다는 뜻. /?id=${title}로.
```
