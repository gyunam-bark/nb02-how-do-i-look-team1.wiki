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

```shell
{
  "nickname": "나현",
  "title": "여름 데일리룩",
  "content": "올여름 시원하게 입고 싶어서 이렇게 입었어요!",
  "password": "pw1234",
  "categories": {
    "top": {
      "name": "반팔티",
      "brand": "유니클로",
      "price": 19900
    },
    "bottom": {
      "name": "숏팬츠",
      "brand": "지오다노",
      "price": 15900
    },
    "shoes": {
      "name": "런닝화",
      "brand": "나이키",
      "price": 99000
    }
  },
  "tags": ["캐주얼", "여름", "미니멀"],
  "imageUrls": [
    "https://cdn.example.com/styles/ny01.jpg",
    "https://cdn.example.com/styles/ny02.jpg"
  ]
}
```
- 동작 방식
    - 태그는 name 배열로 받으면 서버에서 각 name별로 find-or-create 후 연결한다.
    
### 2. 스타일 목록 조회

- GET /styles
- 응답 예시
```shell
"total": 4,
    "styles": [
        {
            "styleId": 6,
            "nickname": "나현",
            "title": "여름 데일리룩",
            "content": "올여름 시원하게 입고 싶어서 이렇게 입었어요!",
            "password": "pw1234",
            "curationCount": 0,
            "viewCount": 0,
            "createdAt": "2025-06-11T01:16:58.387Z",
            "updatedAt": "2025-06-11T01:16:58.387Z",
            "categories": {
                "top": {
                    "name": "반팔티",
                    "brand": "유니클로",
                    "price": "19900"
                },
                "bottom": {
                    "name": "숏팬츠",
                    "brand": "지오다노",
                    "price": "15900"
                },
                "shoes": {
                    "name": "런닝화",
                    "brand": "나이키",
                    "price": "99000"
                }
            },
            "styleTags": [
                {
                    "styleId": 6,
                    "tagId": 3,
                    "tag": {
                        "tagId": 3,
                        "name": "미니멀"
                    }
                },
                {
                    "styleId": 6,
                    "tagId": 2,
                    "tag": {
                        "tagId": 2,
                        "name": "여름"
                    }
                },
                {
                    "styleId": 6,
                    "tagId": 1,
                    "tag": {
                        "tagId": 1,
                        "name": "캐주얼"
                    }
                }
            ],
            "styleImages": [],
            "_count": {
                "curations": 0
            }
        },
```
- 특징
    - 인기/최신/큐레이팅순 정렬 지원한다.
    - 키워드 검색 지원한다.

### 3. 스타일 상세 조회

- GET /styles/:styleId
- 응답 예시

```shell
{
    "styleId": 6,
    "nickname": "나현",
    "title": "수정된 여름 데일리룩",
    "content": "시원한 코디에서 밝은 컬러로 바꿨어요!",
    "password": "pw1234",
    "curationCount": 0,
    "viewCount": 2,
    "createdAt": "2025-06-11T01:16:58.387Z",
    "updatedAt": "2025-06-11T01:27:12.456Z",
    "categories": {
        "top": {
            "name": "민소매 티셔츠",
            "brand": "H&M",
            "price": "15000"
        },
        "bottom": {
            "name": "반바지",
            "brand": "topten",
            "price": "26500"
        },
        "shoes": {
            "name": "샌들",
            "brand": "버켄스탁",
            "price": "120000"
        }
    },
    "styleTags": [
        {
            "styleId": 6,
            "tagId": 7,
            "tag": {
                "tagId": 7,
                "name": "컬러풀"
            }
        },
        {
            "styleId": 6,
            "tagId": 2,
            "tag": {
                "tagId": 2,
                "name": "여름"
            }
        },
        {
            "styleId": 6,
            "tagId": 1,
            "tag": {
                "tagId": 1,
                "name": "캐주얼"
            }
        }
    ],
    "styleImages": [],
    "curations": [],
    "comments": []
}
```
- 특징
    - 상세조회시 조회수 1 증가한다.
    
### 4. 스타일 수정

- PUT /styles/:styleId
- Body 예시

```shell
{
  "nickname": "나현",
  "title": "수정된 여름 데일리룩",
  "content": "시원한 코디에서 밝은 컬러로 바꿨어요!",
  "password": "pw1234",
  "categories": {
    "top": {
      "name": "민소매 티셔츠",
      "brand": "H&M",
      "price": 15000
    },
    "bottom": {
      "name": "반바지",
      "brand": "topten",
      "price": 26500
    },
    "shoes": {
      "name": "샌들",
      "brand": "버켄스탁",
      "price": 120000
    }
  },
  "tags": ["캐주얼", "여름", "컬러풀"],
  "imageUrls": [
    "https://cdn.example.com/styles/ny01.jpg",
    "https://cdn.example.com/styles/ny02.jpg"
  ]
}
```
- 동작 방식
    - tags는 name 배열 그대로 보내면 서버가 find-or-create로 태그 연결 전체 갱신한다.

### 5. 스타일 삭제

- DELETE /styles/:styleId
- Body 예시

```shell
{
  "password": "pw1234"
}
```
- 특징
    - 등록 시 입력한 비밀번호와 일치해야 삭제 가능하다.




    

