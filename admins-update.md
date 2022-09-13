## `PATCH` `localhost:3000/api/v1/admins/:id`

管理者情報（名前やメール、パスワード）を変更するための機能です。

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

#### 例（パスワードだけの場合）
```json
{
    "password": "password"
}
```

#### 例（すべて変更の場合）
```json
{
    "name":"アドミン1",
    "email":"admin@mail.local",
    "password": "password"
}
```

#### パラメータの説明
- name...管理者名
- email...メール
- passwaord...パスワード

### レスポンス
#### 例
```json
{
    "status": "success",
    "data": {}
}
```

#### 例
```json
{
    "status": "error",
    "data": {
        "status": 403
    }
}
```

#### パラメータの説明
- status...管理者情報（名前やメール）を変更したかどうかの状態
- data...名前やメールを変更したときに返すデータ

#### 備考
- statusの403は自身の管理者情報ではなく、他人の管理者情報を指定すると発生します