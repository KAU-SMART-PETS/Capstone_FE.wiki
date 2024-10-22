
# JSON Server를 통한 테스팅 관련 사항

`json-server`는 쉽게 말해 더미 데이터로 서버 흉내내는 도구임. 

더미 데이터를 이용해 클라이언트의 API 요청을 테스트할 때 매우 유용.

서버 안돌려도(또는 이슈 생겨서 안될때도), 이거 쓰면 1차적으로는 프론트 api 모양새 잡힘.

## 1. 더미 데이터 제작
JSON Server는 단순한 JSON 파일을 DB처럼 씀.

예 : 아래와 같은 구조로 `db.json` 파일을 만들면 JSON Server가 이를 데이터베이스로 활용.

```json
{
  "posts": [
    { "id": 1, "title": "Hello World", "author": "John" },
    { "id": 2, "title": "Learning JSON Server", "author": "Jane" }
  ],
  "comments": [
    { "id": 1, "postId": 1, "body": "Great post!" },
    { "id": 2, "postId": 2, "body": "Very informative!" }
  ]
}
```

## 2. JSON Server 설치 및 실행

### 1) 설치
`json-server`를 설치

```bash
npm install -g json-server
```

### 2) 실행
더미 데이터 파일(`db.json`)을 준비한 후, 다음 명령어로 서버를 실행할 수 있음.

> package.json에 비슷하게 명령어 세팅했고, `utils/constants/config.ts` 내부에 url 관련 해놨으니 참고바람.

> 우린 3000 포트 말고 8080 포트로 두 파일에 고쳐놔야할 듯

```bash
json-server --watch db.json --port 3000
```

➡️ `db.json` 파일을 감시하고 변경 사항이 있을 때 자동으로 업데이트

## 3. REST API 요청 예시

JSON Server는 기본적으로 프론트-서버 통신 정석적으로 제공. (REST API)

- **GET 요청** (모든 게시물 조회)
```bash
GET http://localhost:3000/posts
```

- **POST 요청** (게시물 추가)
```bash
POST http://localhost:3000/posts
Content-Type: application/json
Body: { "title": "New Post", "author": "Alice" }
```

## 4. JSON Server의 --routes 옵션

JSON Server는 라우팅을 커스터마이징할 수 있는 `--routes` 옵션을 제공

### routes.json 예시 (`/api/routes/` 위치)

```json
{
  "/api/": "/",
  "/blog/:resource/:id/show": "/:resource/:id"
}
```

이 설정을 사용하면 `/api/posts`를 호출할 때 실제로는 `/posts` 경로를 사용하게 됨

## 5. 사용 시 주의사항 및 제한사항

### 기본적인 데이터 조작만 가능

JSON Server는 CRUD 작업 테스트만 가능. (추가-삭제-업뎃-조회 4개만)

### CORS 이슈

1. JSON Server에서 CORS 문제가 발생할 수 있음. 이를 해결하려면 `--no-cors` 옵션을 사용.

  ```bash
  json-server --watch db.json --port 3000 --no-cors
  ```

2. 리액트 네이티브에서 CORS 문제가 발생할 경우 `localhost` 말고 내 IP 주소로 접근해야함


## 리액트 네이티브에서 JSON Server 사용 예시 (TypeScript)

```ts
// src/api.ts
import axios from 'axios';
const API_URL = 'http://localhost:3000';
export const fetchPosts = async () => {
  const response = await axios.get(`${API_URL}/posts`);
  return response.data;
};
```

## 참고할만한 자료 (더 추가예정)

- Postman 프로그램에서 json-server 사용

  https://velog.io/@easyxxu/json-server-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0

  https://velog.io/@shyunju7/json-server%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EC%9E%90

- Curl을 통한 json-server 테스트 (구조 설명, 예제)

  https://www.heropy.dev/p/zZdlXx
