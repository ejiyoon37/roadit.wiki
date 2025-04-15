
## 🚪 Logout API

### 🔹 POST `/api/auth/logout`

기기의 refresh token을 삭제하여 로그아웃을 수행합니다.

---

### ✅ URL

```
POST http://localhost:8080/api/auth/logout
```

### ✅ Request Body
```json
{
  "userId": 1,
  "deviceInfo": "web"
}
```

| Field       | Type   | Required | Description                    |
|-------------|--------|----------|--------------------------------|
| userId      | Long   | ✅        | 로그아웃할 사용자 ID             |
| deviceInfo  | String | ✅        | 사용한 디바이스 정보 (예: web)   |

---

### 🔁 Response

#### 🔸 성공 (200 OK)
```json
{
  "success": true,
  "data": "정상적으로 로그아웃되었습니다.",
  "error": null
}
```

#### 🔸 실패 (400 Bad Request)
```json
{
  "success": false,
  "data": null,
  "error": {
    "message": "해당 사용자를 찾을 수 없습니다.",
    "type": "IllegalArgumentException"
  }
}
```