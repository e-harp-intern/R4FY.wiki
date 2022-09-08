## `GET` `localhost:3000/api/v1/guides/tzW6XfapMSbp9W9LnZYNNA/schedules`
トークンを利用して、ガイド情報・ツアー情報・入力済の参加可否情報を取得する機能です
### リクエスト

リクエストのパラメータはありません

### レスポンス
```json
{
    "status": "success",
    "data": {
        "guide": {
            "id": 3,
            "name": "藤本みゆ",
            "email": "hujimoto@mail.local",
            "memo": "",
            "is_invalid": false,
            "created_at": "2022-09-07T02:52:42.047Z",
            "updated_at": "2022-09-07T02:52:42.047Z"
        },
        "tour": {
            "id": 7,
            "name": "あ",
            "start_datetime": "2022-09-07T15:48:00.000Z",
            "end_datetime": "2022-09-08T14:48:00.000Z",
            "adult_num": 1,
            "child_num": 1,
            "guide_num": 1,
            "tour_state_code": 1,
            "schedule_input_deadline": "2022-09-07T15:48:00.000Z",
            "remind_date": "2022-09-07",
            "sent_remind": false,
            "memo": "",
            "created_at": "2022-09-07T05:48:41.257Z",
            "updated_at": "2022-09-07T05:48:41.257Z"
        },
        "answered": false,
        "possible": false
    }
}
```
- status ...アカウント削除が成功したかどうかの状態
- data ...アカウントを削除したときに返すデータ


### エラー
- error ...存在しないURLを入力
