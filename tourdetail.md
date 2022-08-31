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
            "id": 2,
            "name": "大通公園観光",
            "start_datetime": "2020-07-26T13:00:00.000Z",
            "end_datetime": "2020-07-26T15:00:00.000Z",
            "adalt_num": 8,
            "child_num": 4,
            "guide_num": 2,
            "tour_state_code": 2,
            "schedule_input_deadline": "2020-06-20T21:00:00.000Z",
            "remind_date": "2020-07-25",
            "sent_remind": true,
            "memo": "",
            "created_at": "2022-08-31T05:41:32.672Z",
            "updated_at": "2022-08-31T05:41:32.672Z"
        },
        "guideschedule": [
            {
                "id": 1,
                "tour_id": 2,
                "guide_id": 1,
                "answered": true,
                "possible": true,
                "created_at": "2022-08-31T05:41:33.122Z",
                "updated_at": "2022-08-31T05:41:33.122Z"
            },
            {
                "id": 2,
                "tour_id": 2,
                "guide_id": 2,
                "answered": true,
                "possible": true,
                "created_at": "2022-08-31T05:41:33.142Z",
                "updated_at": "2022-08-31T05:41:33.142Z"
            },
            {
                "id": 3,
                "tour_id": 2,
                "guide_id": 3,
                "answered": true,
                "possible": true,
                "created_at": "2022-08-31T05:41:33.161Z",
                "updated_at": "2022-08-31T05:41:33.161Z"
            },
            {
                "id": 4,
                "tour_id": 2,
                "guide_id": 4,
                "answered": true,
                "possible": true,
                "created_at": "2022-08-31T05:41:33.180Z",
                "updated_at": "2022-08-31T05:41:33.180Z"
            }
        ],
        "tourguide": [
            {
                "id": 2,
                "tour_id": 2,
                "guide_id": 2,
                "achievements_entered": true,
                "attend": true,
                "memo": "",
                "created_at": "2022-08-31T05:41:33.245Z",
                "updated_at": "2022-08-31T05:41:33.245Z"
            },
            {
                "id": 5,
                "tour_id": 2,
                "guide_id": 4,
                "achievements_entered": true,
                "attend": true,
                "memo": "",
                "created_at": "2022-08-31T05:41:33.296Z",
                "updated_at": "2022-08-31T05:41:33.296Z"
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
