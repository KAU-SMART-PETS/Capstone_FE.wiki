> 웹 애플리케이션 서버, 웹 서버, REST API, Axios 등

## 1. 웹 애플리케이션 서버와 웹 서버의 역할

- **웹 애플리케이션 서버**: 어떤 프로그램을 돌리는 컴퓨터. (DB사용, 통신기능도 있음)
  
  - 데이터를 처리하는 AI 서버
  - 데이터를 처리하는 스프링 서버
  - 요청이나 프로그램 결과물 이런거 주고받을 수 있음 (그래서 서버임)

- **웹 서버**: "통신"만 담당 

  - 프론트-웹앱서버 사이 중간다리 역할


DB 조작이나 다른 프로그램을 돌리는 등등 항상 뭔가 하고 있음. 

근데 프론트가 데이터 줘! 데이터 받아! 이러면 달려와서 해줌. (부지런하다!)

> 쉽게 설명하면 아래와 같음

- 웹서버 = 배달부
- 웹앱서버 = 배달되는 식당 (자체배달도 가능은 함)
- 프론트 = 꼬르륵거리면서 음식기다리는 나

## 2. 통신 구조 (간단한 예)

> 편의 상 쉽게 이해하도록 씀

1. 프론트가 데이터 달라고 웹서버 부름
2. 웹 서버가 웹 앱서버한테 물어봄 (=데이터 전달)
3. 웹앱서버가 웹서버한테 결과물 줌. 이걸 프론트한테 주래.
4. 웹 서버가 하란대로 프론트한테 전달함.

이들 간의 통신에는 **API**가 필요함.

*(약간 고딩들끼리 콕콕 찌르면서 쪽지 전달하는거 생각난다...)*

## 3. REST API와 Axios 사용법

### REST API란?

- 프론트-서버 간 통신 규칙
- HTTP 메서드(GET, POST, PUT, DELETE 등)를 사용해 데이터를 주고받음.

  - **GET**: 데이터 조회
  - **POST**: 데이터 생성
  - **PUT**: 데이터 업데이트
  - **DELETE**: 데이터 삭제

### Axios란?

- 리액트 네이티브에서 REST API와 통신을 쉽게 처리하는 라이브러리. 비동기 요청을 관리하기 좋음.

### Axios 기본 사용법

```javascript
import axios from 'axios';

// GET 요청
axios.get('https://example.com/api/data')
  .then(response => console.log(response.data))
  .catch(error => console.error('Error fetching data:', error));

// POST 요청
axios.post('https://example.com/api/data', {
  name: 'AI request',
  value: 'Sample data'
})
  .then(response => console.log(response.data))
  .catch(error => console.error('Error posting data:', error));
```

## 추가적으로 알아야 할 프론트엔드 지식

### 1. 비동기 통신 (async/await)

API 호출 시 네트워크 지연이 발생할 수 있으므로 비동기적으로 처리함
이때 `async/await` 문법을 사용하면 코드 가독성이 높아진다.

➡️ 손님 하나로 줄세우면 불편 (앞쪽 애가 많이 주문 시 뒤에 애들 욕함)

➡️ 직원 여럿 열심히 굴려서 일 빨리 처리함 
  - 접수 받는 동시에 한쪽에선 요리도 하고 이거저거 다 함
    = 손님 전부가 행복.

## 2. CORS (Cross-Origin Resource Sharing)

서버와 클라이언트가 서로 다른 도메인에서 통신할 때 발생하는 보안 문제! (악명 높음)

**백엔드에서 CORS 설정을 허용하지 않으면 클라이언트의 요청이 차단됨**

*(세븐일레븐 무료입장권이 없어서 입장 못하는 사람처럼...)*


## 3. 환경 변수 관리

API URL, 비밀 키 등 중요한 정보는 코드에 하드코딩하지 않고 `.env` 파일로 관리해야 함.

```env
REACT_APP_API_URL=https://example.com/api
```

