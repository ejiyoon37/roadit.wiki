# 📧 Email Verification API (이메일 인증 API)

## 🔹 POST /api/email/send-code

`email` 파라미터로 6자리 인증번호를 전송합니다.

**URL**:  
```
http://localhost:8080/api/auth/send-code?email=youremail@abc.com
```

**Method**: `POST`

**Params**:

| Key   | Value (예시)           |
|-------|------------------------|
| `email `| youremail@abc.com      |

**Response**:

- ✅ 200 OK:
```json
{
    "success": true,
    "data": {
        "message": "인증번호가 전송되었습니다."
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
        "message": "인증번호 전송에 실패했습니다.",
        "type": "RuntimeException"
    }
}
```

---

## 🔹 POST /api/email/verify-code

`email` 과 함께 입력된 `code`가 일치하는지 확인합니다.

**URL**:  
```
http://localhost:8080/api/auth/verify-code?email=youremail@abc.com&code=F0BF61
```

**Method**: `POST`

**Params**:

| Key   | Value (예시)           |
|-------|------------------------|
| `email `| youremail@abc.com      |
| `code ` | F0BF61                 |

**Response**:

- ✅ 200 OK:
```json
{
    "success": true,
    "data": {
        "message": "인증이 완료되었습니다."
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
        "message": "인증번호가 일치하지 않습니다.",
        "type": "InvalidVerificationCode"
    }
}
```


### 📤 이메일 전송 예시 (Java / Spring Boot)
![123124124](https://github.com/user-attachments/assets/415048a9-43a7-4600-acc1-b55958d440db)