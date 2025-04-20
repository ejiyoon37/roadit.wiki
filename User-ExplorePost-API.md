# 🌍 User ExplorePost API

유저가 조회 가능한 Explore 게시물 목록 및 상세 조회 API입니다.

---

## 📋 게시글 목록 조회 Get All ExplorePosts

**URL**: `GET /api/explore`  
**Response**:
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "editorId": 1,
      "title": "게시물 제목",
      "content": "내용입니다.",
      "language": "KOR",
      "tag": "sample",
      "status": "ACTIVE",
      "createdAt": "2025-04-19T12:00:00",
      "updatedAt": "2025-04-19T12:10:00",
      "imageUrls": ["https://..."]
    }
  ],
  "error": null
}
```

---

## 🔍 세부 게시물 조회 Get ExplorePost by ID

**URL**: `GET /api/explore/{id}`  
**Response**:
```json
{
  "success": true,
  "data": {
    "id": 1,
    "editorId": 1,
    "title": "게시물 제목",
    "content": "내용입니다.",
    "language": "KOR",
    "tag": "sample",
    "status": "ACTIVE",
    "createdAt": "2025-04-19T12:00:00",
    "updatedAt": "2025-04-19T12:10:00",
    "imageUrls": ["https://..."]
  },
  "error": null
}
```