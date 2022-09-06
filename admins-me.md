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
        "password_digest": "$2a$12$7xwSpR.xH89FO6GBxJstV.VWqbC3xshjufcwSgNYyL2jxu6jol1xG",
        "is_invalid": false,
        "created_at": "2022-09-06T01:06:17.767Z",
        "updated_at": "2022-09-06T01:06:17.767Z"
    }
}
```
- status...管理者の名前の表示に成功したかどうかの状態
- data...管理者アカウントのデータ

### エラー
- 管理者がログインしていなければエラーとなる

