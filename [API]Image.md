사용자가 이미지를 업로드하면 서버에 파일을 저장하고, 해당 경로를 DB에 등록한 후 이미지 URL을 반환합니다. 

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
* 성공 시 (200 OK)
![image](https://github.com/user-attachments/assets/2aa929a3-3728-4948-b5d6-63efb468bd59) <br>

* 실패 시 (400 bad request)
![image](https://github.com/user-attachments/assets/488f2bd6-c4ff-4151-8b06-15971fda1ff4) <br>

* 실패 시 (500 server error)
![image](https://github.com/user-attachments/assets/3937fc8d-c2af-48cc-854a-9cb6e311d637) <br>

### 내부 동작 흐름
**1. image-route.js** <br>
라우터에서 이미지 업로드 요청을 처리합니다. <br>
`router.post('/upload', upload.single('file'), imageUpload);`
* upload.single('file') : multer 미들웨어로 파일을 처리
* `imageUpload`: `ImageUploadController` 클래스의 upload 메서드 호출

<br>

**2. image-controller.js**<br>
실제 업로드 로직을 담당하는 컨트롤러 입니다. <br>
 `const file = req.file;`
*파일 유무 확인
* 파일 이름에서 특수문자 제거 및 timestamp 추가 (`safe_filename+timestamp.ext`)
* 임시 저장된 파일을 업로드 디렉토리로 이동
* 최종 URL 생성하고 서비스 계층으로 전달

`const uploaded = await this.imageService.createImage({ imageUrl });`
* 이미지 URL을 DB에 저장

<br>

**3. image-service.js**<br>
DB 연동을 담당하는 서비스 계층 입니다. <br>
`db.image.create({`
  `data: { imageUrl },`
`});`

* Prisma ORM을 이용해 이미지 URL을 DB에 저장

<br>

### 디렉토리 구조 <br>
![image](https://github.com/user-attachments/assets/051c27c4-4866-4339-9efd-f60e6d9dd42e)

<br>

### 참고사항
* 파일 이름은 중복 방지를 위해 파일이름+timestamp 형식으로 저장됩니다.
* 저장 경로는 서버주소/images/upload/image.jpg 로 설정되어야 브라우저에서 접근 가능합니다.
* 이미지 URL은 DB에 저장되며, 추후 게시글이나 스타일 등과의 연결을 위해 사용될 수 있습니다. 