## `GET` `localhost:3000/api/v1/tours/detail/:id`
ツアー詳細取得するための機能です。
### リクエスト

```json
{
    "localhost:3000/api/v1/tours/detail/:id":"localhost:3000/api/v1/tours/detail/1",
}
```
- localhost:3000/api/v1/tours/detail/:id ...ツアー詳細を表示するURL(:idを変えることで対応したツアーの詳細を閲覧）

### レスポンス
```json
{
    "status": "success",
    "data": {
        "id": 1,
        "name": "時計台観光",
        "start_datetime": "2020-06-26T17:00:00.000Z",
        "end_datetime": "2020-06-26T18:00:00.000Z",
        "adalt_num": 10,
        "child_num": 1,
        "guide_num": 1,
        "tour_state_code": 1,
        "schedule_input_deadline": "2020-06-20T21:00:00.000Z",
        "remind_date": "2020-06-25",
        "sent_remind": true,
        "memo": "",
        "created_at": "2022-08-29T07:15:57.014Z",
        "updated_at": "2022-08-29T07:15:57.014Z"
    }
}
```
- status ...URLが存在しているかの状態
- data ...ツアー詳細データ


### エラー
- error ...URLに存在しないidを入力
