# 🔐 Reset Password API (비밀번호 초기화)

---

### 🔹 POST `/api/auth/reset-password`

로그인 ID와 이메일을 입력받아 검증 후, 새로운 임시 비밀번호를 이메일로 전송합니다.

#### ✅ URL:
```
http://localhost:8080/api/auth/reset-password
```

#### ✅ Method:
```
POST
```

#### ✅ Request Body:
```json
{
  "loginId": "yourLoginId",
  "email": "yourEmail@example.com"
}
```

| Field    | Type   | Required | Description               |
|----------|--------|----------|---------------------------|
| loginId  | String | ✅       | 사용자 로그인 ID         |
| email    | String | ✅       | 사용자 이메일 주소        |

---

### 🔁 Response

#### 🔸 성공 (200 OK)
```json
{
  "success": true,
  "data": {
    "message": "임시 비밀번호가 이메일로 전송되었습니다. 이메일을 확인해 주세요."
  },
  "error": null
}
```

#### 🔸 실패 (400 Bad Request)
```json
{
  "success": false,
  "data": null,
  "error": {
    "message": "입력하신 정보와 일치하는 계정을 찾을 수 없습니다.",
    "type": "IllegalArgumentException"
  }
}
```
