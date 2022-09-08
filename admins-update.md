## `PATCH` `localhost:3000/api/v1/admins/update`

管理者情報（名前やメール）を変更するための機能です。

### リクエスト
#### 例（名前だけの場合）
```json
{
    "id":1,
    "name":"アドミン1"
}
```

#### 例（メールだけの場合）
```json
{
    "id":1,
    "email":"admin1@mail.com"
}
```

#### 例（名前とメールの場合）
```json
{
    "id":1,
    "name":"アドミン1",
    "email":"admin1@mail.com"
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
- status...管理者情報（名前やメール）を変更したかどうかの状態
- data...名前やメールを変更したときに返すデータ