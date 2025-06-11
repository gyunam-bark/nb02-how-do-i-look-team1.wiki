## 설계
![DTO_DESIGN](https://github.com/user-attachments/assets/e08ca78e-2646-4686-a4d0-04b914681eae)

## 스키마 제한사항 상수 목록
### 숫자 범위 상수

| 이름 | 값 | 설명 |
|------|-----|------------------------|
| ID_MIN | 1 | ID 최소값 |
| PAGE_MIN | 1 | 페이지 최소값 |
| PAGE_SIZE_MIN | 0 | 페이지 사이즈 최소값 |
| KEYWORD_MIN | 1 | 키워드 최소 길이 |
| KEYWORD_MAX | 32 | 키워드 최대 길이 |
| NICKNAME_MIN | 1 | 닉네임 최소 길이 |
| NICKNAME_MAX | 32 | 닉네임 최대 길이 |
| TAG_MIN | 1 | 태그 최소 길이 |
| TAG_MAX | 16 | 태그 최대 길이 |
| TITLE_MIN | 1 | 제목 최소 길이 |
| TITLE_MAX | 64 | 제목 최대 길이 |
| CONTENT_MIN | 1 | 본문 최소 길이 |
| CONTENT_MAX | 256 | 본문 최대 길이 |
| PASSWORD_MIN | 4 | 비밀번호 최소 길이 |
| PASSWORD_MAX | 16 | 비밀번호 최대 길이 |
| NAME_MIN | 1 | 상품명 최소 길이 |
| NAME_MAX | 64 | 상품명 최대 길이 |
| BRAND_MIN | 1 | 브랜드명 최소 길이 |
| BRAND_MAX | 64 | 브랜드명 최대 길이 |
| PRICE_MIN | 0 | 가격 최소값 |
| IMAGE_URL_MIN | 1 | 이미지 URL 최소 길이 |
| IMAGE_URL_MAX | 2048 | 이미지 URL 최대 길이 |
| TRENDY_MIN | 0 | 트렌디 점수 최소값 |
| PERSONALITY_MIN | 0 | 개성 점수 최소값 |
| PRACTICALITY_MIN | 0 | 실용성 점수 최소값 |
| COST_EFFECTIVENESS_MIN | 0 | 가성비 점수 최소값 |

### SORT_BY_ENUMS

| 키 | 값 |
|----|----------------|
| LATEST | latest |
| MOST_VIEWED | mostViewed |
| MOST_CURATED | mostCurated |

### SEARCH_BY_STYLE_ENUMS

| 키 | 값 |
|------|----------|
| NICKNAME | nickname |
| TITLE | title |
| CONTENT | content |
| TAG | tag |

### SEARCH_BY_CURATION_ENUMS

| 키 | 값 |
|------|----------|
| NICKNAME | nickname |
| CONTENT | content |

### RANK_BY_ENUMS

| 키 | 값 |
|----------------------|-----------------------|
| TOTAL | total |
| TRENDY | trendy |
| PERSONALITY | personality |
| PRACTICALITY | practicality |
| COST_EFFECTIVENESS | costEffectiveness |

## 스키마 구조체

## 시행착오

## 미들웨어