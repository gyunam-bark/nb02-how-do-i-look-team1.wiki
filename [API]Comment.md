- 스타일 글 작성자가 큐레이션당 하나씩 달 수 있는 답글 기능을 구현합니다.
- 답글을 달 경우 스타일 글 등록시 사용했던 비밀번호를 참조합니다.

<br>

## 엔드포인트 


메서드 | 엔드포인트 | 설명
-- | -- | --
POST | /curations/:curationId/comments | 답글 등록
PUT | /comments/:commentId | 답글 수정
DELETE | /comments/:commentId | 답글 삭제

<br><br>

## 설명 및 사용 예시

### 데이터 접근 방식

![code 01](https://github.com/user-attachments/assets/bdd337cb-f668-4796-b41c-b78aebc56ba4)

- 기능간의 책임을 명확히 구분하고, 데이터 결합도를 낮추기 위해 **style** 비밀번호가 필요하더라도   
 **comment** 는 **curation** 을 통해서만 **style** 정보에 접근 할 수 있도록 합니다.

<br>

![image](https://github.com/user-attachments/assets/c896b8cf-d10e-4d89-80f4-1439bb9ef6bd)

- 반환값에 쓰일 닉네임을 가져올 때에도 **curation** 을 거칩니다.

<br>

### 요청 및 응답 

![image](https://github.com/user-attachments/assets/0c905fae-7630-46fe-89ba-1a033fabc10f)

- API 명세서에서 요구한 방식대로 처리합니다.

<br><br>


## 동작 방식

1. 요청이 들어오면 `curation-route.js` 또는 `comment-route.js` 에서 `CommentController` 의 해당 함수가 실행.

2. `req.body` 와 `req.params` 에서 필요한 필드를 추출 후, 요청에 맞는 `comment-service.js` 의 서비스 함수들을 호출.

3. 함수 내부에서 
   - 해당 큐레이션 또는 답글의 존재 여부 확인.
   - 비밀번호 일치 여부 검증.
   - 조건에 따라 생성 / 수정 / 삭제 처리 후 결과 반환.

4. `comment-controller.js` 에서 결과 데이터를 클라이언트에 **JSON** 형식으로 응답.

<br><br>

## 추후 개발시 보완점

현재 요구사항에서는 댓글 작성/수정/삭제 시 **password** 값만을 검증하고 있어 보안에 취약합니다.  
**인증 시스템(JWT 등)** 을 도입하여, 로그인한 사용자만 댓글을 작성하거나 수정/삭제할 수 있도록 개선해야 합니다.



