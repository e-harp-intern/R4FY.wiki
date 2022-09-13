## `POST` `localhost:3000/api/v1/templates`
ツアーテンプレートの作成を行う機能です。
### リクエスト
```json
{
    "name":"test",
    "start_datetime":"",
    "end_datetime": "",
    "guide_num": 1
}
```
### レスポンス
```json
{
    "status": "success",
    "data": {
        "id": 8,
        "name": "test",
        "start_datetime": null,
        "end_datetime": null,
        "guide_num": 1,
        "created_at": "2022-09-13T05:04:28.212Z",
        "updated_at": "2022-09-13T05:04:28.212Z"
    }
}
```
- status ...作成が成功したかどうかの状態
- data ...作成したときに返すデータ
- id ...ツアーテンプレートのID
- neme ...ツアー名
- start_datetime ...開始日
- end_datetime ...終了日
- guide_num ...ガイド人数
- created_at ...作成日
- updated_at ...更新日

### エラー
- error ...存在しないURLを入力