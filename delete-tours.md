## `DELETE` `localhost:3000/api/v1/tours/:id`
ツアー中止をするための機能です。
### リクエスト

リクエストのパラメータはありません

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...ツアー中止が成功したかどうかの状態
- data ...ツアーを中止したときに返すデータ


### エラー
- error ...存在しないURLを入力
