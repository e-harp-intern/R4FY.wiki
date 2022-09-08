## `PATCH` `localhost:3000/api/v1/admins/email_info_change`

管理者情報のメールを変更するための機能です。

### リクエスト
#### 例
```json
{
    "id":1,
    "email":"admin1@mail.local"
}
```

### レスポンス
#### 例
```json
{
    "status": "success",
    "data": {}
}
```
- status...管理者のメールが変更されたかどうかの状態
- data...管理者のメールを変更したときに返すデータ