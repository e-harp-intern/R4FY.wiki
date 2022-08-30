## `POST` `localhost:3000/api/v1/login`
これは何をするため。の機能です。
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
- status ...ログインに成功した場合sucessをレスポンス
- data ...


### エラー
- error ...存在しないemailとpasswordを入力
