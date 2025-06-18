## 설계

## 스키마
```js
model Log {
  logId      Int      @id @default(autoincrement())
  ip         String
  url        String
  method     String
  statusCode String
  message    String
  createdAt  DateTime @default(now())
}
```

## 시행착오