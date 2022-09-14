`GET` `localhost:3000/api/v1/guides/[guide_id]`
## リクエスト
- `guide_id` ...URLで指定

## レスポンス
- `guide` ...ガイド詳細情報
- `achievement` ...実績情報（詳しくはツアーへガイド実績一覧を参照）
### 例
```json
{
    "status": "success",
    "data": {
        "guide": {
            "id": 2,
            "name": "佐藤たか",
            "email": "satou@mail.local",
            "memo": "",
            "is_invalid": false,
            "created_at": "2022-09-08T01:04:57.971Z",
            "updated_at": "2022-09-08T01:04:57.971Z"
        },
        "achievement": {
            "guide_id": "2",
            "last_tour": null,
            "participation_tours": [],
            "participation_num": 0,
            "assign_tours": [
                {
                    "id": 23,
                    "name": "テスト",
                    "start_datetime": "2022-09-15 10:19:00",
                    "end_datetime": "2022-09-17 10:19:00",
                    "adult_num": 6,
                    "child_num": 6,
                    "guide_num": 6,
                    "tour_state_code": 2,
                    "schedule_input_deadline": "2022-09-22 10:19:00",
                    "remind_date": "2022-09-24",
                    "sent_remind": 0,
                    "memo": "",
                    "created_at": "2022-09-14T01:19:43.738Z",
                    "updated_at": "2022-09-14T01:20:20.261Z"
                }
            ]
        }
    }
}
```