## `GET` `localhost:3000/api/v1/tours`
全てのデータを日付の降順で取得するための機能です。
### リクエスト
例）`localhost:3000/api/v1/tours?limit=1&word=観光&start_date=0001-01-01&end_date=2022-09-07&tour_state=256`
- `limit` ...取得件数を指定します。（デフォルトは100）
- `word` ...タイトルの文章を指定します。（部分一致）
- `start_date` ...もっとも古い日付を指定します。（デフォルトは先月です）
- `end_date` ...もっとも新しい日付を指定します。（デフォルトは`9999-12-30`です）
- `tour_state` ...ツアー状態コードを指定します。複数指定することはできません。（デフォルトは実績記入済み・中止を除くすべてです。）

※すべて非必須パラメータです。  
※何もパラメータを指定しないと、来月までのツアーの予定を最大で100件取得します。

### レスポンス
```json
{
    "status": "success",
    "data": [
        {
            "id": 4,
            "name": "藻岩山観光",
            "start_datetime": "2020-08-13T20:00:00.000Z",
            "end_datetime": "2020-07-28T22:00:00.000Z",
            "adalt_num": 12,
            "child_num": 2,
            "guide_num": 1,
            "tour_state_code": 8,
            "schedule_input_deadline": "2020-06-20T21:00:00.000Z",
            "remind_date": "2020-08-12",
            "sent_remind": true,
            "memo": "台風のため中止",
            "created_at": "2022-08-29T07:15:57.082Z",
            "updated_at": "2022-08-29T07:15:57.082Z"
        },
        {
            "id": 3,
            "name": "藻岩山観光",
            "start_datetime": "2020-07-28T20:00:00.000Z",
            "end_datetime": "2020-07-28T22:00:00.000Z",
            "adalt_num": 7,
            "child_num": 0,
            "guide_num": 1,
            "tour_state_code": 4,
            "schedule_input_deadline": "2020-06-20T21:00:00.000Z",
            "remind_date": "2020-07-27",
            "sent_remind": true,
            "memo": "",
            "created_at": "2022-08-29T07:15:57.050Z",
            "updated_at": "2022-08-29T07:15:57.050Z"
        },
        {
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
            "created_at": "2022-08-29T07:15:57.032Z",
            "updated_at": "2022-08-29T07:15:57.032Z"
        },
        {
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
    ]
}
```
- status ...ログインが成功したかどうかの状態
- data ...ツアーを日付で降順に並べたデータ


### エラー
エラーのパラメータはありません。
