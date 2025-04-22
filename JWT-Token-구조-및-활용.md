# 🛡️ JWT Token 구조 및 활용

Roadit 프로젝트에서는 인증 및 세션 관리를 위해 JWT(JSON Web Token)을 사용합니다. 이 문서에서는 Access Token과 Refresh Token의 구조 및 포함된 정보를 설명합니다.

---

## 🔐 JWT 구성 요소

모든 JWT는 3번째 구성으로 구성됩니다:

```
HEADER.PAYLOAD.SIGNATURE
```

이 중 사용자 정보는 `PAYLOAD` 부분에 담긴다. 이 정보는 **Base64 인코딩**된 형태로 JWT의 Payload 부분에 포함됩니다.

* 참고 : https://jwt.io - Base64 Encoding,Decoding 확인해보는 사이트

---

## 🔑 Access Token

- **발급 메서드**: `JwtUtil.generateAccessToken(Users user)`
- **만료 기간**: `15분` (900,000ms) — `application.yml` 기준
- **용도**: 사용자 인증 및 권한 확인에 사용

### 포함 정보 (`PAYLOAD`)

| Claim Key | 설명                | 타입     |
| --------- | ----------------- | ------ |
| `sub`     | 사용자 ID            | String |
| `email`   | 사용자 이메일 주소        | String |
| `iat`     | 발급 시간 (timestamp) | Long   |
| `exp`     | 만료 시간 (timestamp) | Long   |

예시:

```json
{
  "sub": "24",
  "email": "test@example.com",
  "iat": 1713141283,
  "exp": 1713142183
}
```

---

## 🔁 Refresh Token

- **발급 메서드**: `JwtUtil.generateRefreshToken(Users user)`
- **만료 기간**: 30일(2592000000ms) — `— application.yml` 기준
  - 테스트 기간 동안 30일로 진행하고 추후 7일로 변경 예정
- **용도**: Access Token이 만료되었을 때를 위해 사용

### 포함 정보 (`PAYLOAD`)

| Claim Key | 설명                | 타입     |
| --------- | ----------------- | ------ |
| `sub`     | 사용자 ID            | String |
| `iat`     | 발급 시간 (timestamp) | Long   |
| `exp`     | 만료 시간 (timestamp) | Long   |

예시:

```json
{
  "sub": "24",
  "iat": 1713141283,
  "exp": 1713746083
}
```

---

## 🧫 사용자 정보 (`Users.java`)

토큰 생성 시 사용되는 `Users` 객체의 주요 필드:

```java
private Long id;         // → sub
private String email;    // → Access Token에만 포트리
```

---

## ⚠️ 보안 참고

- **Refresh Token**은 DB(`UserRefreshTokens`) 테이블에 저장되며, `active` 필드를 통해 로그아웃 여부를 추적합니다 (true/false).
- **비밀번호 등 무양가 정보는 JWT의 Payload 부분에 포함하지 않습니다.**

---

필요에 따라 사용자 role, nickname 등을 추가적으로 `claim`에 포함할 수 있습니다. 

---

필요할 경우 `jwt.secret`, `jwt.access-token-expiration` 등의 설정은 `application.yml`에서 관리됩니다.

