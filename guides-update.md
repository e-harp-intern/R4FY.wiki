## `PATCH` `localhost:3000/api/v1/schedules/0bMecnfiBWhXspeEdlf3Qw`
DBにガイドスケジュール(true/false)を反映するための機能です
### リクエスト
```json
{
    "possible":true
}
```

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...アカウント削除が成功したかどうかの状態
- data ...アカウントを削除したときに返すデータ


### エラー
- error ...存在しないURLを入力
- data ...エラーの理由などを送信