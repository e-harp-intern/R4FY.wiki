## `POST` `localhost:3000/api/v1/tours/:id/guides`
担当者を決定するための機能です。

### リクエスト
```json
{
  "guides": [2, 4]
}
```
- id ...ツアーIDです。URL側で指定します。
- guides ...必ず配列で担当ガイドのIDを指定します。

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...成功・失敗を表します。
- data ...空です。


### エラー
- error ...トランザクションエラー、バリデーションエラーの可能性があります。
