## `GET` `localhost:3000/api/v1/tours/:id/templates`
指定されたIDのツアーテンプレートの表示を行う機能です
### リクエスト

リクエストのパラメータはありません

### レスポンス
```json
{
    "status": "success",
    "data": {
        "id": 1,
        "name": "知床観光",
        "start_datetime": null,
        "end_datetime": null,
        "guide_num": 1,
        "created_at": "2022-09-07T02:52:44.047Z",
        "updated_at": "2022-09-07T02:52:44.047Z"
    }
}
```
- status ...アカウント削除が成功したかどうかの状態
- data ...アカウントを削除したときに返すデータ


### エラー
- error ...存在しないURLを入力
