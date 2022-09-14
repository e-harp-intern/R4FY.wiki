## `PATCH` `localhost:3000/api/v1/tours/8`
ツアー情報を更新するための機能です。特定の部分だけ更新することもできます。
### リクエスト
```json
{
    "name": "a",
    "guide_num": 2
}
```
- name ...ツアー名
- adult_num ...大人参加人数
- child_num ...子供参加人数
- guide_num ...ガイド人数
- schedule_input_deadline ...参加可否入力期限日時
- remind_date ...リマインド日付

### レスポンス
```json
{
    "status": "success",
    "data": {
        "name": "a",
        "adult_num": 1,
        "child_num": 1,
        "guide_num": 2,
        "id": 8,
        "start_datetime": "2022-09-08T14:20:00.000Z",
        "end_datetime": "2022-09-08T17:20:00.000Z",
        "tour_state_code": 1,
        "schedule_input_deadline": "2022-09-07T14:20:00.000Z",
        "remind_date": "2022-09-13",
        "sent_remind": false,
        "memo": "",
        "created_at": "2022-09-08T05:20:33.521Z",
        "updated_at": "2022-09-14T06:10:45.546Z"
    }
}
```
- status ...ツアー予定追加が成功したかどうかの状態
- data ...予定追加したときに返すデータ


### エラー
エラーのパラメータはありません。