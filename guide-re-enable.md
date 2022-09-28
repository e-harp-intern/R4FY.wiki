## `POST` `localhost:3000/api/v1/guides/:id/re_enable`
削除されたガイドアカウントを復活させるAPIです。
### リクエスト

```json
    "localhost:3000/api/v1/guides/:id/re-enable":"localhost:3000/api/v1/guides/2/re-enable"
```

### レスポンス
```json
{
    "status": "success",
    "data": {}
}
```
- status ...URLが存在しているかの状態
- date ...アカウント復活したときに返すデータ

### エラー
- error ...URLに存在しないidを入力
