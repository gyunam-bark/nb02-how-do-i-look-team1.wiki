## Style API 설계 개요

- 주요 역할:
  스타일 등록, 수정, 삭제, 조회, 검색, 태그 연결 등 주요 기능을 담당하는 API

- 적용 대상:
  프론트엔드 스타일 등록/갤러리, 상세페이지, 랭킹, 검색 등

- 핵심 설계:

    - Style 등록/수정 시 tags는 name 배열만 전달받고, 서버에서 find-or-create로 태그 연결한다.

    - Style-Tag 다대다 연결 테이블 관리(StyleTag)

    - 카테고리/이미지 등 연관 데이터도 동시 처리한다.

    - 비밀번호 기반 수정/삭제 제한한다.

    - 조회수, 큐레이팅수 등 랭킹 기능 지원한다.


## 엔드포인트 명세서

메서드 | 엔드포인트 | 설명
-- | -- | --
POST | /styles | 스타일 등록
GET | /styles | 스타일 목록 조회
GET | /styles/:styleId | 스타일 상세 조회
PUT | /styles/:styleId | 스타일 수정
DELETE | /styles/:styleId | 스타일 삭제

### 1. 스타일 등록

- POST /styles
- 예시

```
{
  "nickname": "나현",
  "title": "여름 데일리룩",
  "content": "시원하게 입는게 최고!",
  "password": "pw1234",
  "categories": [
    { "type": "TOP", "name": "반팔티", "brand": "유니클로", "price": 19900 }
  ],
  "tags": ["캐주얼", "여름", "미니멀"],
  "images": [
    { "url": "https://example.com/style.jpg" }
  ]
}
```
- 동작 방식
    - 태그는 name 배열로 받으면 서버에서 각 name별로 find-or-create 후 연결한다.
    
### 2. 스타일 목록 조회

- GET /styles
- 응답 예시
```
{
  "total": 27,
  "styles": [
    {
      "styleId": 1,
      "nickname": "나현",
      "title": "여름 데일리룩",
      "content": "...",
      "categories": [...],
      "tags": [
        { "tagId": 1, "name": "캐주얼" },
        { "tagId": 2, "name": "여름" }
      ],
      "images": [...],
      "curationCount": 4,
      "viewCount": 157,
      "createdAt": "2025-06-09T00:00:00.000Z"
    }
  ]
}
```
- 특징
    - 인기/최신/큐레이팅순 정렬 지원한다.
    - 키워드 검색 지원한다.

### 3. 스타일 상세 조회

- GET /styles/:styleId
- 응답 예시

```
{
  "styleId": 1,
  "nickname": "나현",
  "title": "여름 데일리룩",
  "content": "...",
  "categories": [...],
  "tags": [
    { "tagId": 1, "name": "캐주얼" },
    { "tagId": 2, "name": "여름" }
  ],
  "images": [...],
  "curationCount": 4,
  "viewCount": 158,
  "createdAt": "2025-06-09T00:00:00.000Z",
  "curations": [...],    // 해당 스타일에 달린 큐레이팅
  "comments": [...]      // 해당 스타일에 달린 댓글
}
```
- 특징
    - 상세조회시 조회수 1 증가한다.
    
### 4. 스타일 수정

- PUT /styles/:styleId
- Body 예시

```
{
  "password": "pw1234",
  "title": "수정된 제목",
  "content": "수정된 내용",
  "categories": [ ... ],
  "tags": ["캐주얼", "여름"], // name 배열
  "images": [ ... ]
}
```
- 동작 방식
    - tags는 name 배열 그대로 보내면 서버가 find-or-create로 태그 연결 전체 갱신한다.

### 5. 스타일 삭제

- DELETE /styles/:styleId
- Body 예시

```
{
  "password": "pw1234"
}
```
- 특징
    - 등록 시 입력한 비밀번호와 일치해야 삭제 가능하다.




    

