## `PATCH` `localhost:3000/api/v1/admins/:id`

管理者情報（名前やメール）を変更するための機能です。

### リクエスト
#### 例（名前だけの場合）
```json
{
    "name":"アドミン1"
}
```

#### 例（メールだけの場合）
```json
{
    "email":"admin@mail.local"
}
```

#### 例（名前とメールの場合）
```json
{
    "name":"アドミン1",
    "email":"admin@mail.local"
}
```

#### パラメータの説明
- name...管理者名
- email...メール

### レスポンス
#### 例
```json
{
    "status": "success",
    "data": {}
}
```

#### パラメータの説明
- status...管理者情報（名前やメール）を変更したかどうかの状態
- data...名前やメールを変更したときに返すデータ