## `GET` `localhost:3000/api/v1/tours/[tour_id]/achievements`

ガイドの実績をツアー単位で取得します

### リクエスト
#### パラメータ
- tour_id ...取得する実績一覧のツアーID。

#### 例
- [http://localhost:3000/api/v1/tours/12/achievements](http://localhost:3000/api/v1/tours/12/achievements)

### レスポンス
#### パラメータ
- `achievements` ...配列の実績一覧です。
  - `guide_id` ...実績データのガイドIDです。
  - `last_tour` ...最後に参加したツアー情報です（詳細はER図を参照）。
  - `participation_tours` ...過去5回（最大）の参加ツアー情報です（詳細はER図を参照）。
  - `participation_num` ...過去3か月に参加したツアーの回数です。
  - `assign_tours` ...今日以降の担当が割り当てられているツアー情報すべてです（詳細はER図を参照）。

#### 例
```json
{
    "status": "success",
    "data": {
        "achievements": [
            {
                "guide_id": 2,
                "last_tour": {
                    "id": 2,
                    "name": "大通公園観光",
                    "start_datetime": "2020-07-26 13:00:00",
                    "end_datetime": "2020-07-26 15:00:00",
                    "adult_num": 8,
                    "child_num": 4,
                    "guide_num": 2,
                    "tour_state_code": 2,
                    "schedule_input_deadline": "2020-06-20 21:00:00",
                    "remind_date": "2020-07-25",
                    "sent_remind": 1,
                    "memo": "",
                    "created_at": "2022-09-02T12:07:05.896Z",
                    "updated_at": "2022-09-02T12:07:05.896Z"
                },
                "participation_tours": [
                    {
                        "id": 2,
                        "name": "大通公園観光",
                        "start_datetime": "2020-07-26 13:00:00",
                        "end_datetime": "2020-07-26 15:00:00",
                        "adult_num": 8,
                        "child_num": 4,
                        "guide_num": 2,
                        "tour_state_code": 2,
                        "schedule_input_deadline": "2020-06-20 21:00:00",
                        "remind_date": "2020-07-25",
                        "sent_remind": 1,
                        "memo": "",
                        "created_at": "2022-09-02T12:07:05.896Z",
                        "updated_at": "2022-09-02T12:07:05.896Z"
                    }
                ],
                "participation_num": 0,
                "assign_tours": []
            },
            {
                "guide_id": 3,
                "last_tour": {
                    "id": 3,
                    "name": "藻岩山観光",
                    "start_datetime": "2020-07-28 20:00:00",
                    "end_datetime": "2020-07-28 22:00:00",
                    "adult_num": 7,
                    "child_num": 0,
                    "guide_num": 1,
                    "tour_state_code": 4,
                    "schedule_input_deadline": "2020-06-20 21:00:00",
                    "remind_date": "2020-07-27",
                    "sent_remind": 1,
                    "memo": "",
                    "created_at": "2022-09-02T12:07:05.910Z",
                    "updated_at": "2022-09-02T12:07:05.910Z"
                },
                "participation_tours": [
                    {
                        "id": 3,
                        "name": "藻岩山観光",
                        "start_datetime": "2020-07-28 20:00:00",
                        "end_datetime": "2020-07-28 22:00:00",
                        "adult_num": 7,
                        "child_num": 0,
                        "guide_num": 1,
                        "tour_state_code": 4,
                        "schedule_input_deadline": "2020-06-20 21:00:00",
                        "remind_date": "2020-07-27",
                        "sent_remind": 1,
                        "memo": "",
                        "created_at": "2022-09-02T12:07:05.910Z",
                        "updated_at": "2022-09-02T12:07:05.910Z"
                    }
                ],
                "participation_num": 0,
                "assign_tours": []
            },
            {
                "guide_id": 4,
                "last_tour": {
                    "id": 4,
                    "name": "藻岩山観光",
                    "start_datetime": "2020-08-13 20:00:00",
                    "end_datetime": "2020-07-28 22:00:00",
                    "adult_num": 12,
                    "child_num": 2,
                    "guide_num": 1,
                    "tour_state_code": 8,
                    "schedule_input_deadline": "2020-06-20 21:00:00",
                    "remind_date": "2020-08-12",
                    "sent_remind": 1,
                    "memo": "台風のため中止",
                    "created_at": "2022-09-02T12:07:05.925Z",
                    "updated_at": "2022-09-02T12:07:05.925Z"
                },
                "participation_tours": [
                    {
                        "id": 4,
                        "name": "藻岩山観光",
                        "start_datetime": "2020-08-13 20:00:00",
                        "end_datetime": "2020-07-28 22:00:00",
                        "adult_num": 12,
                        "child_num": 2,
                        "guide_num": 1,
                        "tour_state_code": 8,
                        "schedule_input_deadline": "2020-06-20 21:00:00",
                        "remind_date": "2020-08-12",
                        "sent_remind": 1,
                        "memo": "台風のため中止",
                        "created_at": "2022-09-02T12:07:05.925Z",
                        "updated_at": "2022-09-02T12:07:05.925Z"
                    },
                    {
                        "id": 2,
                        "name": "大通公園観光",
                        "start_datetime": "2020-07-26 13:00:00",
                        "end_datetime": "2020-07-26 15:00:00",
                        "adult_num": 8,
                        "child_num": 4,
                        "guide_num": 2,
                        "tour_state_code": 2,
                        "schedule_input_deadline": "2020-06-20 21:00:00",
                        "remind_date": "2020-07-25",
                        "sent_remind": 1,
                        "memo": "",
                        "created_at": "2022-09-02T12:07:05.896Z",
                        "updated_at": "2022-09-02T12:07:05.896Z"
                    }
                ],
                "participation_num": 0,
                "assign_tours": []
            },
            {
                "guide_id": 5,
                "last_tour": {
                    "id": 12,
                    "name": "実績テスト",
                    "start_datetime": "2022-09-12 10:00:00",
                    "end_datetime": "2022-09-12 12:00:00",
                    "adult_num": 15,
                    "child_num": 2,
                    "guide_num": 2,
                    "tour_state_code": 8,
                    "schedule_input_deadline": "2022-09-10 10:00:00",
                    "remind_date": "2022-09-11",
                    "sent_remind": 0,
                    "memo": "実績のテストです",
                    "created_at": "2022-09-11T02:00:18.682Z",
                    "updated_at": "2022-09-11T02:02:30.055Z"
                },
                "participation_tours": [
                    {
                        "id": 12,
                        "name": "実績テスト",
                        "start_datetime": "2022-09-12 10:00:00",
                        "end_datetime": "2022-09-12 12:00:00",
                        "adult_num": 15,
                        "child_num": 2,
                        "guide_num": 2,
                        "tour_state_code": 8,
                        "schedule_input_deadline": "2022-09-10 10:00:00",
                        "remind_date": "2022-09-11",
                        "sent_remind": 0,
                        "memo": "実績のテストです",
                        "created_at": "2022-09-11T02:00:18.682Z",
                        "updated_at": "2022-09-11T02:02:30.055Z"
                    }
                ],
                "participation_num": 0,
                "assign_tours": [
                    {
                        "id": 13,
                        "name": "実績テスト２",
                        "start_datetime": "2022-09-30 12:10:00",
                        "end_datetime": "2022-09-30 15:10:00",
                        "adult_num": 12,
                        "child_num": 0,
                        "guide_num": 1,
                        "tour_state_code": 2,
                        "schedule_input_deadline": "2022-09-22 12:10:00",
                        "remind_date": "2022-09-28",
                        "sent_remind": 0,
                        "memo": "テスト２",
                        "created_at": "2022-09-11T03:11:00.685Z",
                        "updated_at": "2022-09-11T03:11:51.808Z"
                    }
                ]
            },
            {
                "guide_id": 6,
                "last_tour": null,
                "participation_tours": [],
                "participation_num": 0,
                "assign_tours": []
            },
            {
                "guide_id": 7,
                "last_tour": null,
                "participation_tours": [],
                "participation_num": 0,
                "assign_tours": []
            },
            {
                "guide_id": 8,
                "last_tour": null,
                "participation_tours": [],
                "participation_num": 0,
                "assign_tours": []
            },
            {
                "guide_id": 9,
                "last_tour": {
                    "id": 12,
                    "name": "実績テスト",
                    "start_datetime": "2022-09-12 10:00:00",
                    "end_datetime": "2022-09-12 12:00:00",
                    "adult_num": 15,
                    "child_num": 2,
                    "guide_num": 2,
                    "tour_state_code": 8,
                    "schedule_input_deadline": "2022-09-10 10:00:00",
                    "remind_date": "2022-09-11",
                    "sent_remind": 0,
                    "memo": "実績のテストです",
                    "created_at": "2022-09-11T02:00:18.682Z",
                    "updated_at": "2022-09-11T02:02:30.055Z"
                },
                "participation_tours": [
                    {
                        "id": 12,
                        "name": "実績テスト",
                        "start_datetime": "2022-09-12 10:00:00",
                        "end_datetime": "2022-09-12 12:00:00",
                        "adult_num": 15,
                        "child_num": 2,
                        "guide_num": 2,
                        "tour_state_code": 8,
                        "schedule_input_deadline": "2022-09-10 10:00:00",
                        "remind_date": "2022-09-11",
                        "sent_remind": 0,
                        "memo": "実績のテストです",
                        "created_at": "2022-09-11T02:00:18.682Z",
                        "updated_at": "2022-09-11T02:02:30.055Z"
                    }
                ],
                "participation_num": 0,
                "assign_tours": []
            },
            {
                "guide_id": 10,
                "last_tour": null,
                "participation_tours": [],
                "participation_num": 0,
                "assign_tours": []
            }
        ]
    }
}
```
