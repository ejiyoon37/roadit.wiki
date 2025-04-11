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


---
---

# 🔐 Change Password API (비밀번호 변경)

---

### 🔹 POST `/api/auth/change-password`

사용자가 본인의 로그인 ID와 현재 비밀번호, 새 비밀번호를 입력하여 비밀번호를 변경합니다.

#### ✅ URL:
```
http://localhost:8080/api/auth/change-password
```

#### ✅ Method:
```
POST
```

#### ✅ Request Body:
```json
{
  "loginId": "yourLoginId",
  "currentPassword": "yourCurrentPassword",
  "newPassword": "yourNewPassword"
}
```

| Field           | Type   | Required | Description              |
|----------------|--------|----------|--------------------------|
| loginId        | String | ✅       | 사용자 로그인 ID        |
| currentPassword| String | ✅       | 현재 비밀번호            |
| newPassword    | String | ✅       | 새 비밀번호              |

---

### 🔁 Response

#### 🔸 성공 (200 OK)
```json
{
  "success": true,
  "data": {
    "message": "비밀번호가 변경되었습니다."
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
    "message": "현재 비밀번호가 일치하지 않습니다.",
    "type": "IllegalArgumentException"
  }
}
```


