## `POST` `localhost:3000/api/v1/admins`
管理者のアカウントを作成するための機能です。
### リクエスト
```json
{
    "name":"札幌太郎",
    "email":"tesuto01@mail.local"
}
```
- name ...作成するアカウントのname
- email ...作成するアカウントのemail

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...アカウント作成が成功したかどうかの状態
- data ...アカウントを作成したときに返すデータ


### エラー
- error ...すでにあるnameとemailを入力,バリデーションから外れたパラメータを入力