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

