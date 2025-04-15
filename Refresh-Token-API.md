### 🔐 Refresh Token API (액세스 토큰 재발급)

🔹 **POST** `/api/auth/refresh`  
클라이언트가 유효한 **Refresh Token**을 전달하면, 새로운 **Access Token**과 **Refresh Token**을 발급합니다.

---

#### ✅ URL:
```
POST http://localhost:8080/api/auth/refresh
```

---

#### ✅ Request Body:
```json
{
  "refreshToken": "your_refresh_token_here"
}
```

| Field        | Type   | Required | Description                     |
|--------------|--------|----------|---------------------------------|
| refreshToken | String | ✅       | 기존에 발급받은 Refresh Token  |

---

#### 🔁 Response

##### 🔸 성공 (200 OK)
```json
{
  "success": true,
  "data": {
    "accessToken": "new_access_token",
    "refreshToken": "new_refresh_token",
    "userId": 1
  },
  "error": null
}
```

##### 🔸 실패 (400 Bad Request)
```json
{
  "success": false,
  "data": null,
  "error": {
    "message": "Invalid refresh token",
    "type": "IllegalArgumentException"
  }
}
```

---
