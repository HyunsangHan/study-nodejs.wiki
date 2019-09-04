### nodejs 다운로드
nodejs.org에서 LTS버전 다운로드하면 됨

### 쿼리데이터 불러오기
var queryData = url.parse(request.url, true).query;
이런 식으로 쿼리데이터를 불러올 수 있음
이후 queryData.id라든지 queryData.name 이런 식으로 URL을 통해 넘어온 파라미터값을 활용할 수 있게 됨

### 디렉토리의 파일명들 읽기

const fs = require(‘fs’); // 파일시스템의 약자

fs.readdir(디렉토리경로, (error, 파일목록이담길array) => {
  console.log(파일목록이담길array); // 디렉토리 경로 내의 파일목록이 array형태로 담겨 출력됨
})

### 파일의 내용 읽기
const fs = require(‘fs’);
fs.reqddir(파일경로, ‘utf8’, (err, 파일내용이담길변수) => {
  console.log(파일내용이담길변수); // 해당 파일의 내용이 변수에 담겨 출력됨
})

### argument와 parameter의 차이
Argument : myFun(4, 2) 에서 4와 2
Parameter : myFun(first, second) 에서 first 와 second

### synchronous와 asynchronous (동기와 비동기), 그리고 callback
readFileSync와 readFile은 같은 역할이지만 각각 동기와 비동기 방식임.
readFileSync 리턴값을 가지며, readFile 콜백함수가 인자로 추가로 있음.( 리턴값대신 콜백함수 활용)

아래 예시를 보자. 둘은 완전히 같은 논리이지만 결과가 다르게 출력된다.

const fs = require(‘fs’);

// readFileSync
console.log(‘A’);
const result = fs.readFileSync(’syntax/sample.txt’, ‘utf8’);
console.log(result);
console.log(‘C’);

ABC

// readFile
console.log(‘A’);
fs.readFile(’syntax/sample.txt’, ‘utf8’, (err, result) => {
console.log(result);
});
console.log(‘C’);

ACB

### 값으로서의 함수
완전히 똑같다.

function a() {
console.log(‘A’);
}
a();

var a = function () { // 익명함수
console.log(‘A’);
}
a();

콜백함수 인자로 넣는다는게 곧 값으로서의 함수를 인자로 넣어준다는 의미임

### PM2
PM2를 설치하면, 서버를 껐다 킬 필요 없이 알아서 켜주는 편리한 기능을 제공해줌.
설치 npm install pm2 -g
실행 pm2 start main.js
에러 등 로그 남기도록 하기 pm2 log
