## `GET` `localhost:3000/api/v1/templates`
ツアーテンプレートの一覧表示を行う機能です
### リクエスト

リクエストのパラメータはありません

### レスポンス
```json
{
    "status": "success",
    "data": {
        "tours": [
            {
                "id": 1,
                "name": "知床観光",
                "start_datetime": null,
                "end_datetime": null,
                "guide_num": 1,
                "created_at": "2022-09-07T02:52:44.047Z",
                "updated_at": "2022-09-07T02:52:44.047Z"
            },
            {
                "id": 2,
                "name": "登別観光",
                "start_datetime": null,
                "end_datetime": null,
                "guide_num": 2,
                "created_at": "2022-09-07T02:52:44.064Z",
                "updated_at": "2022-09-07T02:52:44.064Z"
            },
            {
                "id": 3,
                "name": "クマ牧場観光",
                "start_datetime": null,
                "end_datetime": null,
                "guide_num": 3,
                "created_at": "2022-09-07T02:52:44.079Z",
                "updated_at": "2022-09-07T02:52:44.079Z"
            },
            {
                "id": 4,
                "name": "大通り公園観光",
                "start_datetime": null,
                "end_datetime": null,
                "guide_num": 4,
                "created_at": "2022-09-07T02:52:44.095Z",
                "updated_at": "2022-09-07T02:52:44.095Z"
            }
        ]
    }
}
```
- status ...アカウント削除が成功したかどうかの状態
- data ...アカウントを削除したときに返すデータ
- id ...ツアーテンプレートのID
- neme ...ツアー名
- start_datetime ...開始日
- end_datetime ...終了日
- guide_num ...ガイド人数
- created_at ...作成日
- updated_at ...更新日

### エラー
- error ...存在しないURLを入力
