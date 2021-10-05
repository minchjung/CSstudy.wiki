### 환경변수 확인 및 임시 설정 
`export`   :환경변수 확인  
`export 변수명= 값`  : 환경변수 임시 적용 (해당 directory)   
`echo $변수명` : 해당 환경 변수의 값 조회  
### nodeJS- 환경변수 확인 
```js
console.log(process.env) // export 와 동일하게 환경변수 확인(객체 형태) 
```

### nodeJS - 환경변수 설정 
```js
npm init // or package.json 존재시
npm install dotenv // dotenv 모듈 설치 
```

```js
require("dotenv").config();
``` 
그 전에 `.env` 텍스트 편집기로 열어 변수명 = 값 설정 해주고    
dotenv 모듈을 활용해 linux OS 전체 환경변수 설정이 영구적으로 가능  

### .gitignore 
`.env` <-추가 필수  
### 환경변수 목록 example 
```js
DATABASE_PASSWORD = 
API KEY =   
MYSQL PASSWORD =  
```