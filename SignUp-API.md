# 👤 Signup API (회원가입 API)

## 🔹 POST /auth/signup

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
  "message": "회원가입이 완료되었습니다.",
  "userId": 1
}
```

- ❌ 400 Bad Request:
```json
{
  "error": "HttpMessageNotReadableException",
  "message": "Cannot deserialize value of type ..."
}
```

- ❌ 400 Bad Request:
```json
{
  "email": "유효한 이메일 주소를 입력해주세요",
  "nickname": "닉네임은 필수입니다"
}
// 필드별 메시지가 "필드명": "에러 메시지" 형태로 반환됩니다.
```



- ❌ 500 INTERNAL_SERVER_ERROR:
```json
{
  "error": "DuplicateEmailException",
  "message": "이미 사용 중인 이메일입니다."
}
```

- ❌ 500 INTERNAL_SERVER_ERROR:
```json
{
  "error": "DuplicateNicknameException",
  "message": "이미 사용 중인 닉네임입니다."
}
```

