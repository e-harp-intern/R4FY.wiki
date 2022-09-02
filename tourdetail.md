## `GET` `localhost:3000/api/v1/tours/detail/:id`
ツアー詳細取得するための機能です。
### リクエスト

```json
    "localhost:3000/api/v1/tours/detail/:id":"localhost:3000/api/v1/tours/detail/2"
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
            "adult_num": 8,
            "child_num": 4,
            "guide_num": 2,
            "tour_state_code": 2,
            "schedule_input_deadline": "2020-06-20T21:00:00.000Z",
            "remind_date": "2020-07-25",
            "sent_remind": true,
            "memo": "",
            "created_at": "2022-09-02T00:12:50.153Z",
            "updated_at": "2022-09-02T00:12:50.153Z"
        },
        "guide_schedules": [
            {
                "id": 1,
                "tour_id": 2,
                "guide_id": 1,
                "answered": true,
                "possible": true,
                "created_at": "2022-09-02T00:12:50.606Z",
                "updated_at": "2022-09-02T00:12:50.606Z",
                "guide": {
                    "id": 1,
                    "name": "田中としき",
                    "email": "tanaka@mail.local",
                    "memo": "東京に行きました",
                    "is_invalid": true,
                    "created_at": "2022-09-02T00:12:49.939Z",
                    "updated_at": "2022-09-02T00:12:49.939Z"
                }
            },
            {
                "id": 2,
                "tour_id": 2,
                "guide_id": 2,
                "answered": true,
                "possible": true,
                "created_at": "2022-09-02T00:12:50.626Z",
                "updated_at": "2022-09-02T00:12:50.626Z",
                "guide": {
                    "id": 2,
                    "name": "佐藤たか",
                    "email": "satou@mail.local",
                    "memo": "",
                    "is_invalid": false,
                    "created_at": "2022-09-02T00:12:49.959Z",
                    "updated_at": "2022-09-02T00:12:49.959Z"
                }
            },
            {
                "id": 3,
                "tour_id": 2,
                "guide_id": 3,
                "answered": true,
                "possible": true,
                "created_at": "2022-09-02T00:12:50.647Z",
                "updated_at": "2022-09-02T00:12:50.647Z",
                "guide": {
                    "id": 3,
                    "name": "藤本みゆ",
                    "email": "hujimoto@mail.local",
                    "memo": "",
                    "is_invalid": false,
                    "created_at": "2022-09-02T00:12:49.976Z",
                    "updated_at": "2022-09-02T00:12:49.976Z"
                }
            },
            {
                "id": 4,
                "tour_id": 2,
                "guide_id": 4,
                "answered": true,
                "possible": true,
                "created_at": "2022-09-02T00:12:50.668Z",
                "updated_at": "2022-09-02T00:12:50.668Z",
                "guide": {
                    "id": 4,
                    "name": "前田竜輝",
                    "email": "maeda@mail.local",
                    "memo": "",
                    "is_invalid": false,
                    "created_at": "2022-09-02T00:12:49.994Z",
                    "updated_at": "2022-09-02T00:12:49.994Z"
                }
            }
        ],
        "tour_guides": [
            {
                "id": 2,
                "tour_id": 2,
                "guide_id": 2,
                "achievements_entered": true,
                "attend": true,
                "memo": "",
                "created_at": "2022-09-02T00:12:50.742Z",
                "updated_at": "2022-09-02T00:12:50.742Z",
                "guide": {
                    "id": 2,
                    "name": "佐藤たか",
                    "email": "satou@mail.local",
                    "memo": "",
                    "is_invalid": false,
                    "created_at": "2022-09-02T00:12:49.959Z",
                    "updated_at": "2022-09-02T00:12:49.959Z"
                }
            },
            {
                "id": 5,
                "tour_id": 2,
                "guide_id": 4,
                "achievements_entered": true,
                "attend": true,
                "memo": "",
                "created_at": "2022-09-02T00:12:50.811Z",
                "updated_at": "2022-09-02T00:12:50.811Z",
                "guide": {
                    "id": 4,
                    "name": "前田竜輝",
                    "email": "maeda@mail.local",
                    "memo": "",
                    "is_invalid": false,
                    "created_at": "2022-09-02T00:12:49.994Z",
                    "updated_at": "2022-09-02T00:12:49.994Z"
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
