## 🔐 Google Login API (구글 로그인)

🔹 **POST** `/api/login/google`

클라이언트에서 받은 Google OAuth Access Token을 서버에 전달하면, 사용자 정보를 조회해서 기존 유저는 로그인, 새로운 유저는 자동 회원가입 후 JWT 토큰을 발급합니다.

---

### ✅ URL

```
http://localhost:8080/api/login/google
```

---

### ✅ Method

```
POST
```

---

### ✅ Request Body

```json
{
  "accessToken": "google-oauth-access-token"
}
```

| Field       | Type   | Required | Description                     |
|-------------|--------|----------|---------------------------------|
| accessToken | String | ✅        | Google OAuth Access Token       |

---

### 🔁 Response

#### 🔸 성공 (200 OK)

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "error": null
}
```

---

#### 🔸 실패 (400 Bad Request)

```json
{
  "success": false,
  "data": null,
  "error": {
    "message": "구구 응답 파싱 실패",
    "type": "GoogleResponseParseException"
  }
}
```

| Field   | Type   | Description              |
|---------|--------|--------------------------|
| message | String | 에러 상세 메시지           |
| type    | String | 에러 코드 또는 예외 식별자  |