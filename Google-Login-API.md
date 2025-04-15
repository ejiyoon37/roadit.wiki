## 🔐 Google Login API

Google OAuth를 이용한 사용자 로그인 처리 및 신규 사용자일 경우 자동 회원가입을 수행합니다.

---

### 🔹 POST `/api/login/google`

Google access token을 받아 사용자 정보를 파싱하고, 기존 사용자는 로그인 처리, 신규 사용자는 회원가입 후 로그인 처리합니다.

---

### ✅ URL

```
POST http://localhost:8080/api/login/google
```

---

### ✅ Headers

| Key          | Value              |
|--------------|--------------------|
| Content-Type | application/json   |

---

### ✅ Request Body

```json
{
  "accessToken": "your_google_access_token"
}
```

| Field       | Type   | Required | Description                    |
|-------------|--------|----------|--------------------------------|
| accessToken | String | ✅       | Google OAuth access token      |

---

### 🔁 Response

#### 🔸 성공 (200 OK)

```json
{
  "success": true,
  "data": {
    "accessToken": "generated_access_token",
    "refreshToken": "generated_refresh_token",
    "userId": 1
  },
  "error": null
}
```

| Field        | Type   | Description                        |
|--------------|--------|------------------------------------|
| accessToken  | String | 서버에서 발급한 JWT Access Token   |
| refreshToken | String | 서버에서 발급한 JWT Refresh Token  |
| userId       | Long   | 로그인된 사용자 ID                 |

---

#### 🔸 실패 (400 Bad Request) - 유효하지 않은 토큰

```json
{
  "success": false,
  "data": null,
  "error": {
    "message": "Google token error: Invalid Credentials",
    "type": "IllegalArgumentException"
  }
}
```

| Field   | Description                             |
|---------|-----------------------------------------|
| message | 오류에 대한 설명                         |
| type    | 예제 타입 (`IllegalArgumentException`)   |


---
💡 테스트용 Google OAuth Access Token 발급 방법
1.	Google OAuth Playground 접속
	•	URL: https://developers.google.com/oauthplayground
	•	브라우저에서 접속하면 실시간으로 토큰을 발급받고 테스트할 수 있음
2.	OAuth 스코프 설정
	•	왼쪽에서 아래 스코프를 선택:

https://www.googleapis.com/auth/userinfo.email , https://www.googleapis.com/auth/userinfo.profile

	•	✅ 체크 후 “Authorize APIs” 클릭
3.	Google 계정 로그인 후 승인
4.	Authorization Code → Access Token 발급
	•	“Exchange authorization code for tokens” 클릭
5.	Access token 복사해서 테스트
	•	발급된 access token을 Postman에 붙여서 /api/login/google 요청 테스트 가능

⚠️ 주의: Google OAuth access token은 일반적으로 1시간 이내로 만료됨. 만료되면 다시 발급 받아야 함.

