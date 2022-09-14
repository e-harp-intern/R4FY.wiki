## `GET` `localhost:3000/api/v1/accounts`
全てのアカウント一覧（管理者＆ガイド）を取得するための機能です。
## リクエスト
例）`localhost:3000/api/v1/acounts?name=テスト&email=test@`
- `name` ...検索したい名前を入力（フルネームでも、一部検索でも可能）
- `email` ...検索したいメールアドレスを入力（全部でも一部でも可能）  
- `include_invalid` ...論理削除済みを含むか含まないかのフラグです（デフォルトは含みません）。

※すべて非必須パラメータです。  
※どちらもデフォルトはなしになっているいため、パラメータをなしにすると全件引っ掛かります。
### レスポンス
```json
{
    "status": "success",
    "data": {
        "admins": [
            {
                "id": 1,
                "name": "管理者",
                "email": "admin@mail.local",
                "password_digest": "$2a$12$F.62hOMNcFP9gVq1wYSD6.UuzlYw1Z3O0rkc1sfP0unZfgsuXGTAG",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.435Z",
                "updated_at": "2022-09-06T01:33:31.435Z"
            },
            {
                "id": 2,
                "name": "テスト１",
                "email": "test1@mail.local",
                "password_digest": "$2a$12$yQEow7lkseXv/RXdD5gUfe6KbV7bFt3VKUPcc43zg0GESqZnH6ep6",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.619Z",
                "updated_at": "2022-09-06T01:33:31.619Z"
            },
            {
                "id": 3,
                "name": "テスト２",
                "email": "test2@mail.local",
                "password_digest": "$2a$12$/ANMdZ9oTYEeXy2JYNLzo..nRARbZxIDxpKbDNXJza/BMVb8onJOO",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.801Z",
                "updated_at": "2022-09-06T01:33:31.801Z"
            },
            {
                "id": 4,
                "name": "テスト３",
                "email": "test3@mail.local",
                "password_digest": "$2a$12$PaVyrZY1IIBDul.pjdJFxONWbJMQRWQtj4fJxtTLf.HuM/vnBNwNa",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.991Z",
                "updated_at": "2022-09-06T01:33:31.991Z"
            }
        ],
        "guides": [
            {
                "id": 2,
                "name": "佐藤たか",
                "email": "satou@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:30.945Z",
                "updated_at": "2022-09-06T01:33:30.945Z"
            },
            {
                "id": 3,
                "name": "藤本みゆ",
                "email": "hujimoto@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:30.964Z",
                "updated_at": "2022-09-06T01:33:30.964Z"
            },
            {
                "id": 4,
                "name": "前田竜輝",
                "email": "maeda@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:30.983Z",
                "updated_at": "2022-09-06T01:33:30.983Z"
            },
            {
                "id": 5,
                "name": "札幌太郎",
                "email": "sapporo05315@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.002Z",
                "updated_at": "2022-09-06T01:33:31.002Z"
            },
            {
                "id": 6,
                "name": "藻岩太郎",
                "email": "moiwa2001tarou@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.021Z",
                "updated_at": "2022-09-06T01:33:31.021Z"
            },
            {
                "id": 7,
                "name": "大通り太郎",
                "email": "1112oodori@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.040Z",
                "updated_at": "2022-09-06T01:33:31.040Z"
            },
            {
                "id": 8,
                "name": "函館太郎",
                "email": "hakodate.ika@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.059Z",
                "updated_at": "2022-09-06T01:33:31.059Z"
            },
            {
                "id": 9,
                "name": "倶知安太郎",
                "email": "kuttyan_sea@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.078Z",
                "updated_at": "2022-09-06T01:33:31.078Z"
            },
            {
                "id": 10,
                "name": "室蘭太郎",
                "email": "muroran1992@mail.local",
                "memo": "",
                "is_invalid": false,
                "created_at": "2022-09-06T01:33:31.097Z",
                "updated_at": "2022-09-06T01:33:31.097Z"
            }
        ]
    }
}
```

- status ...ログインが成功したかどうかの状態
- data ...アカウント一覧をのデータ

### エラー
エラーのパラメータはありません。