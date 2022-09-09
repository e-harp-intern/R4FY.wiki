## `GET` `localhost:3000/api/v1/admins/me`

現在ログインしている管理者の名前を表示するための機能です。

### リクエスト
リクエストのパラメータはありません。

### レスポンス
#### 例
```json
{
    "status": "success",
    "data": {
        "id": 1,
        "name": "管理者",
        "email": "admin@mail.local",
        "password_digest": "$2a$12$8eWWxUTwq5ncB1m9DoJq5uOZiC7Xz6GTmds3rluF413g44qttbuBy",
        "is_invalid": false,
        "created_at": "2022-09-07T05:24:47.112Z",
        "updated_at": "2022-09-07T05:24:47.112Z"
    }
}
```
- status...管理者の名前の表示に成功したかどうかの状態
- data...管理者アカウントのデータ

### エラー
- 管理者がログインしていなければエラーとなる

