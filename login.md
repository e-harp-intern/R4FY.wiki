## `POST` `localhost:3000/api/v1/login`
ログインするための機能です。
### リクエスト
#### 例
```json
{
    "email":"admin@mail.local",
    "password":"password"
}
```
#### パラメータの説明
- email ...ログインするアカウントのemail
- password ...ログインするアカウントのpassword

### レスポンス
#### 例
```json
{
    "status": "success",
    "data": {}
}
```
#### パラメータの説明
- status ...ログインが成功したかどうかの状態
- data ...ログインしたときに返すデータ


### エラー
- error ...存在しないemailとpasswordを入力
