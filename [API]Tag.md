## 설계

![TAG_DESIGN](https://github.com/user-attachments/assets/e94e9e5c-8741-4562-b1ff-8db0220a8e9d)

## 스키마
```js
model Tag {
  tagId Int    @id @default(autoincrement())
  name  String @unique

  styleTags StyleTag[]
}

model StyleTag {
  styleId Int
  tagId   Int

  tag   Tag   @relation(fields: [tagId], references: [tagId])
  style Style @relation(fields: [styleId], references: [styleId])

  @@id([styleId, tagId]) // 복합 PK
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