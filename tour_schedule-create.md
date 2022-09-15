## `POST` `localhost:3000/api/v1/tours/7/schedules/mail`
予定入力メールを再送する機能です。
### リクエスト
```json
{
    "guides":[9999,6]
}
```
- guides ...ガイドID

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...ツアー予定追加が成功したかどうかの状態
- data ...予定追加したときに返すデータ


### エラー
エラーのパラメータはありません。

### 備考
- 存在しないデータを指定した場合、スキップします