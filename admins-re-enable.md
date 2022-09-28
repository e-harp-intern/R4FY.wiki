## `POST` `localhost:3000/api/v1/admins/:id/re_enable`
削除された管理者アカウントを復活させるAPIです。
### リクエスト

```json
    "localhost:3000/api/v1/admins/:id/re-enable":"localhost:3000/api/v1/admins/2/re-enable"
```

### レスポンス
```json
{
    "status": "success",## `POST` `localhost:3000/api/v1/admins/:id/re_enable`
削除された管理者アカウントを復活させるAPIです。
### リクエスト

```json
    "localhost:3000/api/v1/admins/:id/re-enable":"localhost:3000/api/v1/admins/2/re-enable"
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

    "data": {}
}
```
- status ...URLが存在しているかの状態
- date ...アカウント復活したときに返すデータ

### エラー
- error ...URLに存在しないidを入力
