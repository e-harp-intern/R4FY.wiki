## `POST` `localhost:3000/api/v1/tours/1/achievements/1`
ガイドの実績を登録するための機能です。
### リクエスト
```json
{
    "achievements_entered" : true,
    "attend": false,
    "memo": "konnn"
}
```

### レスポンス
```json
{
    "status": "success",
    "data": {
        "achievements_entered": true,
        "id": 1,
        "tour_id": 1,
        "guide_id": 1,
        "attend": false,
        "memo": "konnn",
        "created_at": "2022-09-07T02:52:43.957Z",
        "updated_at": "2022-09-09T04:57:49.400Z"
    }
}
```
- status ...ガイドアカウント作成が成功したかどうかの状態
- data ...ガイドアカウントを作成したときに返すデータ
- achievements_entered ...実績の状態
- id ...ガイドスケジュールのID
- tour_id ...ツアーID
- guide_id ...ガイドID
- attend ...出席状況
- memo ...メモ
- created_at ...作成日
- updated_at ...更新日


### エラー
- error ...存在しないemailとpasswordを入力
