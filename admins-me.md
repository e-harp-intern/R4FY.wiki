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
        "admin": {
            "id": 1,
            "name": "管理者",
            "email": "admin@mail.local",
            "is_invalid": false,
            "created_at": "2022-09-07T02:52:42.781Z",
            "updated_at": "2022-09-09T07:59:00.542Z"
        }
    }
}
```
- status...管理者の名前の表示に成功したかどうかの状態
- data...管理者アカウントのデータ

### エラー
- 管理者がログインしていなければエラーとなる

