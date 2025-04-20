# 🔧 Admin ExplorePost API (관리자 게시물 등록, 수정, 삭제)

관리자가 Explore 게시물을 등록, 수정, 삭제할 수 있는 API입니다.

---

## 🆕 게시물 생성 Create ExplorePost

**URL**: `POST /api/admin/explore`  
**Headers**: `Content-Type: application/json`

**Request Body**:
```json
{
  "editorId": 1,
  "title": "새 게시물 제목",
  "content": "게시물 내용입니다.",
  "language": "KOR",
  "tag": "example-tag",
  "status": "ACTIVE",
  "imageUrls": [
    "https://roadit.s3.ap-northeast-2.amazonaws.com/images/sample1.png"
  ]
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "message": "Explore 게시물이 등록되었습니다.",
    "postId": 1
  },
  "error": null
}
```

---

## ✏️ 게시물 수정 Patch ExplorePost

**URL**: `PATCH /api/admin/explore/{id}`  
**Headers**: `Content-Type: application/json`

**Request Body** (일부 필드만 포함 가능):
```json
{
  "title": "수정된 제목",
  "content": "수정된 내용",
  "language": "KOR",
  "tag": "updated-tag",
  "status": "ACTIVE",
  "imageUrls": ["https://..."]
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "message": "Explore 게시물이 일부 수정되었습니다."
  },
  "error": null
}
```

---

## 🗑️ 게시물 삭제 Delete ExplorePost

**URL**: `DELETE /api/admin/explore/{id}`  
**Response**:
```json
{
  "success": true,
  "data": {
    "message": "Explore 게시물이 삭제되었습니다."
  },
  "error": null
}
```