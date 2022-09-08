## `PATCH` `localhost:3000/api/v1/admins/name_info_change`

管理者情報の名前とメールを変更するための機能です。

### リクエスト
#### 例
```json
{
    "id":1,
    "name":"admin1",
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
- status...管理者の名前とメールが変更されたかどうかの状態
- data...管理者の名前を変更したときに返すデータ