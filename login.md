## `POST` `localhost:3000/api/v1/login`
ログインするための機能です。
### リクエスト
```json
{
    "email":"admin@mail.local",
    "password":"password"
}
```
- email ...ログインするアカウントのemail
- password ...ログインするアカウントのpassword

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...ログインが成功したかどうかの状態
- data ...ログインしたときに返すデータ


### エラー
- error ...存在しないemailとpasswordを入力
