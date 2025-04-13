## 🔐 Roadit Login API (로드잇 자체 로그인)

🔹 **POST** `/api/login/roadit`

사용자가 로그인 ID와 비밀번호를 입력하면, 서버에서 인증을 수행하고 JWT 토큰을 발급합니다.

---

### ✅ URL

```
http://localhost:8080/api/login/roadit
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
  "loginId": "yourLoginId",
  "password": "yourPassword"
}
```

| Field     | Type   | Required | Description        |
|-----------|--------|----------|--------------------|
| loginId   | String | ✅        | 사용자 로그인 ID    |
| password  | String | ✅        | 사용자 비밀번호     |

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

| Field        | Type   | Description        |
|--------------|--------|--------------------|
| accessToken  | String | JWT Access Token   |
| refreshToken | String | JWT Refresh Token  |

---

#### 🔸 실패 (400 Bad Request)

```json
{
  "success": false,
  "data": null,
  "error": {
    "message": "비밀번호가 일치하지 않습니다.",
    "type": "INVALID_CREDENTIALS"
  }
}
```

| Field   | Type   | Description              |
|---------|--------|--------------------------|
| message | String | 에러 상세 메시지           |
| type    | String | 에러 코드 또는 예외 식별자  |

---

