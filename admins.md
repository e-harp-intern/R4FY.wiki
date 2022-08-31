## `POST` `localhost:3000/api/v1/admins`
管理者のアカウントを作成するための機能です。
### リクエスト
```json
{
    "name":"札幌太郎",
    "email":"tesuto01@mail.local"
}
```
- name ...作成する管理者アカウントのname
- email ...作成する管理者アカウントのemail

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...管理者アカウント作成が成功したかどうかの状態
- data ...管理者アカウントを作成したときに返すデータ


### エラー
- error ...すでにあるnameとemailを入力,バリデーションから外れたパラメータを入力

### 補足
管理者アカウント作成時、パスワードは自動生成とする。