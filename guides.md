## `POST` `localhost:3000/api/v1/guides`
ガイドのアカウントを作成するための機能です。
### リクエスト
```json
{
    "name":"札幌太郎",
    "email":"tesuto01@mail.local"
    "memo":""
}
```
- email ...作成するガイドアカウントのemail
- password ...作成するガイドアカウントのpassword
- memo ...作成するガイドアカウントのメモ

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...ガイドアカウント作成が成功したかどうかの状態
- data ...ガイドアカウントを作成したときに返すデータ


### エラー
- error ...存在しないemailとpasswordを入力
