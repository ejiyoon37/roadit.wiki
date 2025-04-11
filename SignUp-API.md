# 👤 SignUp API (회원가입 API)

## 🔹 POST /api/auth/signup

사용자 회원가입을 수행합니다. 이메일 인증은 회원가입 이후에 진행합니다.

**URL**:  
```
http://localhost:8080/auth/signup
```
**Method**: POST

**Headers**:
```
Content-Type: application/json
```

**Body (JSON)**:
```json
{
  "email": "test@roadit.com",
  "loginId": "testuser",
  "password": "securePassword123!",
  "nickname": "테스트닉",
  "name": "홍길동",
  "nation": "1",
  "job": "1",
  "school": "1",
  "residencePeriod": 12,
  "willSettle": true,
  "provider": "ROADIT"
}
```

**Response**:

- ✅ 200 OK:
```json
{
    "success": true,
    "data": {
        "message": "회원가입이 완료되었습니다.",
        "userId": 3
    },
    "error": null
}
```

- ❌ 400 Bad Request:
```json
{
    "success": false,
    "data": null,
    "error": {
        "message": "이미 사용 중인 로그인 ID입니다.",
        "type": "DuplicateLoginIdException"
    }
}
```

