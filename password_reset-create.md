## `POST` `localhost:3000/api/v1/admins/:id/password/reset`

管理者パスワードを再発行するための機能です。

### リクエスト
なし

### レスポンス
#### 例
```json
{
    "status": "success",
    "data": {}
}
```


#### パラメータの説明
- status...管理者情報を変更したかどうかの状態
- data...変更したときに返すデータ

#### 備考
- パスワード再発行時に、URLを添付したメールを送信します