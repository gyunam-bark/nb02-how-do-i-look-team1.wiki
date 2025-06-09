## Style API 설계 개요

- 주요 역할:
  스타일 등록, 수정, 삭제, 조회, 검색, 태그 연결 등 주요 기능을 담당하는 API

- 적용 대상:
  프론트엔드 스타일 등록/갤러리, 상세페이지, 랭킹, 검색 등

- 핵심 설계:

    - Style 등록/수정 시 tags는 name 배열만 전달받고, 서버에서 find-or-create로 태그 연결

    - Style-Tag 다대다 연결 테이블 관리(StyleTag)

    - 카테고리/이미지 등 연관 데이터도 동시 처리

    - 비밀번호 기반 수정/삭제 제한

    - 조회수, 큐레이팅수 등 랭킹 기능 지원

<html>
<body>
<!--StartFragment--><html><head></head><body>
메서드 | 엔드포인트 | 설명
-- | -- | --
POST | /styles | 스타일 등록
GET | /styles | 스타일 목록 조회
GET | /styles/:styleId | 스타일 상세 조회
PUT | /styles/:styleId | 스타일 수정
DELETE | /styles/:styleId | 스타일 삭제

</body></html><!--EndFragment-->
</body>
</html>