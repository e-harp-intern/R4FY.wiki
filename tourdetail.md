## `GET` `localhost:3000/api/v1/tours/detail/:id`
ツアー詳細取得するための機能です。
### リクエスト

```json
    "localhost:3000/api/v1/tours/detail/:id":"localhost:3000/api/v1/tours/detail/1"
```
- localhost:3000/api/v1/tours/detail/:id ...ツアー詳細を表示するURL(:idを変えることで対応したツアーの詳細を閲覧）

### レスポンス
```json
{
    "status": "success",
    "data": {
        "tour": {
            "id": 1,
            "name": "時計台観光",
            "start_datetime": "2020-06-26T17:00:00.000Z",
            "end_datetime": "2020-06-26T18:00:00.000Z",
            "adult_num": 10,
            "child_num": 1,
            "guide_num": 1,
            "tour_state_code": 1,
            "schedule_input_deadline": "2020-06-20T21:00:00.000Z",
            "remind_date": "2020-06-25",
            "sent_remind": true,
            "memo": "",
            "created_at": "2022-09-02T00:12:50.137Z",
            "updated_at": "2022-09-02T00:12:50.137Z"
        },
        "guide_schedules": [],
        "tour_guides": [
            {
                "id": 1,
                "tour_id": 1,
                "guide_id": 1,
                "achievements_entered": true,
                "attend": true,
                "memo": "",
                "created_at": "2022-09-02T00:12:50.721Z",
                "updated_at": "2022-09-02T00:12:50.721Z",
                "guide": {
                    "id": 1,
                    "name": "田中としき",
                    "email": "tanaka@mail.local",
                    "memo": "東京に行きました",
                    "is_invalid": true,
                    "created_at": "2022-09-02T00:12:49.939Z",
                    "updated_at": "2022-09-02T00:12:49.939Z"
                }
            }
        ]
    }
}
```
- status ...URLが存在しているかの状態
- date ...下記の3データを表示する
- tour ...ツアー詳細データ
- guideschedule ...ガイド一覧
- tourguide ...現在担当中であるガイド一覧


### エラー
- error ...URLに存在しないidを入力
