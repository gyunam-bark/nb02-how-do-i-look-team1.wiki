수정 전 : 사용자가 이미지를 업로드하면 서버에 파일을 저장하고, 해당 경로를 DB에 등록한 후 경로를 반환합니다. <br>
수정 후 : 사용자가 이미지를 업로드하면 Firebase Storage에 저장하고, 해당 이미지의 public URL을 DB에 등록한 후 반환합니다.

### 엔드포인트
* URL : /image/uploads
* Method : POST
* Request Type : multipart/form-data
* Request Filed Name : file

<br>

### 요청 형식 (Request)
* FormData에 이미지 파일을 file 필드로 첨부합니다. 
![image](https://github.com/user-attachments/assets/ad6938b1-c903-4f94-a43f-c6b093b5ff1e)

<br>

### 응답 형식 (Response)
* (수정 전) 성공 시 (200 OK)
![image](https://github.com/user-attachments/assets/2aa929a3-3728-4948-b5d6-63efb468bd59) <br>

* (수정 후) 성공 시 (200 OK)
![image](https://github.com/user-attachments/assets/3b73fcc6-2d75-4c11-a2a2-aa0cdba48933) <br>


* 실패 시 (400 bad request)
![image](https://github.com/user-attachments/assets/488f2bd6-c4ff-4151-8b06-15971fda1ff4) <br>

* 실패 시 (500 server error)
![image](https://github.com/user-attachments/assets/3937fc8d-c2af-48cc-854a-9cb6e311d637) <br>

### 내부 동작 흐름 (Firebase Storage 적용)
**1. image-route.js** <br>
라우터에서 이미지 업로드 요청을 처리합니다. <br>
`router.post('/upload', upload.single('file'), imageUpload);`
* upload.single('file') : multer 미들웨어로 파일을 처리
* `imageUpload`: `ImageUploadController` 클래스의 upload 메서드 호출

<br>

**2. image-controller.js**<br>
실제 업로드 로직을 담당하는 컨트롤러 입니다. <br>
 `const file = req.file;`
* 파일 유무 확인
* 파일 이름에서 특수문자 제거 및 timestamp 추가 (`safe_filename+timestamp.ext`)
* 임시 저장된 파일을 Firebase Storage로 업로드 <br>
![image](https://github.com/user-attachments/assets/694c2485-ac13-461a-a182-957b8c2e6adf) <br>

* 업로드 후 로컬 임시 파일 삭제 <br>
![image](https://github.com/user-attachments/assets/aec14b2e-3d89-4585-b192-30b9155034a9) <br>

* Firebase에 업로드된 파일에 대해 Signed URL (공개 URL) 생성 : <br>
![image](https://github.com/user-attachments/assets/104a1276-54c8-4d29-a022-bdb7f1708457) <br>

* DB에 저장된 후 최종적으로 이미지 URL 반환

<br>

**3. image-service.js**<br>
DB 연동을 담당하는 서비스 계층 입니다. <br>
`db.image.create({`
  `data: { imageUrl },`
`});`

* Prisma ORM을 이용해 이미지 URL을 DB에 저장

<br>


**4. firebase-admin.js** <br>
Firebase Admin SDK를 초기화하고 `Storage Bucket` 인스턴스를 생성합니다. <br>
* 환경 변수 FIREBASE_CONFIG 를 JSON으로 파싱하여 서비스 계정 키 로드
* 줄 바꿈이 `\\n`으로 되어 있는 경우 복원 처리 포함
* 생성된 bucket 객체를 통해 Firebase Storage에 직접 접근 및 조작 가능
![image](https://github.com/user-attachments/assets/a3b8df8a-35b8-49f9-ae3b-e4615c70a631)


### 디렉토리 구조 <br>
![image](https://github.com/user-attachments/assets/d4d95663-8d4e-4acc-9a64-eb417d6683ed)

<br>

### 참고사항
* 파일 이름은 중복 방지를 위해 파일이름+timestamp 형식으로 저장됩니다.
* Firebase에서 제공하는 public URL은 브라우저에서 바로 접근 가능합니다. 
* Firebase 프로젝트와 서비스 계정 키가 필요합니다. 