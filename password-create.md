## `POST` `localhost:3000/api/v1/password/[:token]`

管理者パスワードを再設定するための機能です。

### リクエスト
```json
{
    "password":"password"
}
```

### レスポンス
#### 例
```json
{
    "status": "success",
    "data": {}
}
```


#### パラメータの説明
- status...パスワードを変更できたかどうかの状態
- data...変更したときに返すデータ

#### 備考
- パスワード再発行時に、URLを添付したメールを送信します