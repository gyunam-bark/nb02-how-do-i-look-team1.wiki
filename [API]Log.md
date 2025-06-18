## 설계
```mermaid
flowchart TD
    FRONT_END --> ENDPOINT
    ENDPOINT -->|'/logs'| ROUTER
    ROUTER --> CONTROLLER
    CONTROLLER <--> SERVICE
    SERVICE <--> DATABASE
    CONTROLLER -->|FAIL| GLOBAL_ERROR_HANDLER
    GLOBAL_ERROR_HANDLER --> FRONT_END
    CONTROLLER -->|SUCCESS| FRONT_END
```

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