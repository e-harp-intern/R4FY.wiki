## `PACTH` `localhost:3000/api/v1/tours/2/guides/1/schedules`
ガイドの実績を登録するための機能です。
### リクエスト
```json
{
    "possible": false
}
```

### レスポンス
```json
{
    "status": "success",
    "data": {
        "possible": false,
        "id": 1,
        "tour_id": 2,
        "guide_id": 1,
        "answered": true,
        "created_at": "2022-09-07T02:52:43.705Z",
        "updated_at": "2022-09-12T05:27:58.171Z"
    }
}
```
- status ...ガイドアカウント作成が成功したかどうかの状態
- data ...ガイドアカウントを作成したときに返すデータ
- possible ...参加可否情報
- id ...ガイドスケジュールのID
- tour_id ...ツアーID
- guide_id ...ガイドID
- created_at ...作成日
- updated_at ...更新日


### エラー
- error ...存在しないemailとpasswordを入力
