Welcome to the R4FY wiki!

## APIの機能
### セッション関連
- [`post` /api/v1/login ログイン](./login)
- [`delete` /api/v1/logout ログアウト](./logout)

### ユーザー関連
- [`post` /api/v1/admins 管理者アカウント作成](./admins)
- [`get` /api/v1/admins/me　管理者の自分自身の情報を取得する](./admins-me)
- [`patch` /api/v1/admins/name_info_change"　管理者情報（名前）を変更する](./admins-name_info_change)
- [`patch` /api/v1/admins/email_info_change　管理者情報（メール）を変更する](./admins-email_info_change)
- [`patch` /api/v1/admins/info_change　管理者情報（名前とメール）を変更する](./admins-info_change)
- [`post` /api/v1/guides ガイドアカウント作成](./guides)
- [`get` /api/v1/accounts アカウント一覧を取得](./accounts)
- [`delete` /api/v1/admins/[id] 管理者の削除](./admins-delete)
- [`delete` /api/v1/guides/[id] ガイドの削除](./guides-delete)
- [`put` /api/v1/guides/[token]/schedule ガイドスケジュールの反映](./guides_schedule-update)
- [`get` /api/v1/guides/[token] ガイド情報・ツアー情報の取得](./guides-index)

### ツアー関連
- [`get` /api/v1/tours ツアー一覧](./tours)
- [`post` /api/v1/tours ツアー予定作成](./touradds)
- [`get` /api/v1/tours/[id] ツアー詳細](./tourdetail)
- [`delete` /api/v1/tours/[id] ツアー中止](./delete-tours)
- [`post` /api/v1/tours/[id]/guides 担当者を決定](./tour-id-guides-post)
- [`delete` /api/v1/tours/[id]/guides 担当者をリセット](./tour-id-guides-delete)

## 画面の説明

## 処理について
- [日付関連](./日付関連)

## その他
- [API機能の説明：書き方のサンプル](./sample)