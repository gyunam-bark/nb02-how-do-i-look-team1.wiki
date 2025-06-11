## 설계

![TAG_DESIGN](https://github.com/user-attachments/assets/e94e9e5c-8741-4562-b1ff-8db0220a8e9d)

## 스키마
```js
model Tag {
  tagId Int    @id @default(autoincrement())
  name  String @unique

  styleTags StyleTag[]
}
```

## 코드
### tag-router.js
```js

```

### tag-controller.js
```js

```

### tag-service.js
```js

```

## 시행착오