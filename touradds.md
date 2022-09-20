## `POST` `localhost:3000/api/v1/tours`
ツアー予定を追加するための機能です。
### リクエスト
```json
{
    "name":"すすきの観光",
    "start_datetime":"2022-08-31T18:20:00",
    "end_datetime":"2022-08-31T20:30:00",
    "adult_num":"3",
    "child_num":"0",
    "guide_num":"1",
    "schedule_input_deadline":"2022-08-30T17:00:00",
    "remind_date":"2022-08-23",
    "memo":"焼肉"
}
```
- name ...ツアー名
- start_datetime ...ツアー開始日時
- end_datetime ...ツアー終了日時
- adult_num ...大人参加人数
- child_num ...子供参加人数
- guide_num ...ガイド人数
- schedule_input_deadline ...参加可否入力期限日時
- remind_date ...リマインド日付
- memo ...ツアーメモ
- send_mail ...ガイドに予定入力メールを送信するか

### レスポンス
```json
{
    "status": "success",
    "data": {
        "tour": {
            "id": 45,
            "name": "すすきの観光",
            "start_datetime": "2022-08-31T18:20:00.000Z",
            "end_datetime": "2022-08-31T20:30:00.000Z",
            "adult_num": 3,
            "child_num": 0,
            "guide_num": 1,
            "tour_state_code": 1,
            "schedule_input_deadline": "2022-08-30T17:00:00.000Z",
            "remind_date": "2022-08-23",
            "sent_remind": false,
            "memo": "焼肉",
            "created_at": "2022-09-08T07:03:12.590Z",
            "updated_at": "2022-09-08T07:03:12.590Z"
        }
    }
}
```
- status ...ツアー予定追加が成功したかどうかの状態
- data ...予定追加したときに返すデータ


### エラー
エラーのパラメータはありません。

### 備考
- schedule_input_deadline, remind_dateを空文字か未記入の状態で送信すると、9999-12-30として入力されます。