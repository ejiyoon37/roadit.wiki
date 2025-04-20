# 🖼️ Image Upload API

## 🔹 POST /api/images/upload

S3 버킷에 이미지를 업로드하고, 업로드된 이미지의 URL을 반환합니다.

---

**URL**:
```
http://localhost:8080/api/images/upload
```

**Method**: `POST`

**Headers**:
```
Content-Type: multipart/form-data
```

**Body (Form-Data)**:
| Key  | Value (Type)    | Description                |
|------|------------------|----------------------------|
| file | (binary)         | 업로드할 이미지 파일       |
| dir  | images (default) | 저장 디렉토리명 (선택적)   |

---

### ✅ Success Response - 200 OK
```json
{
  "success": true,
  "data": "https://<bucket-name>.s3.ap-northeast-2.amazonaws.com/images/20240420_152435_uuid.jpg",
  "error": null
}
```

---

### ❌ Error Response - 500 Internal Server Error
```json
{
  "success": false,
  "data": null,
  "error": {
    "message": "파일 업로드 실패: <에러 메시지>",
    "type": "UploadError"
  }
}
```