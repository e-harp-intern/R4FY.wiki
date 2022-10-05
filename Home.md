Welcome to the R4FY wiki!

# APIの機能
## セッション関連
- [`post` /api/v1/login ログイン](./login)
- [`delete` /api/v1/logout ログアウト](./logout)

## アカウント関連
### アカウント全般
- [`get` /api/v1/accounts アカウント一覧を取得](./accounts)

### 管理者
- [`post` /api/v1/admins 管理者アカウント作成](./admins)
- [`delete` /api/v1/admins/[id] 管理者の削除](./admins-delete)
- [`get` /api/v1/admins/me　管理者の自分自身の情報を取得する](./admins-me)
- [`get` /api/v1/admins/[id]　指定されたIDの管理者の情報を取得する](./admins-index)
- [`patch` /api/v1/admins/[id]　管理者情報（名前、メール、パスワード）を変更する](./admins-update)
- [`post` /api/v1/admins/[id]/re_enable 管理者アカウント復活](./admins-re-enable)

### 管理者パスワード関連
- [`post` /api/v1/password/reset 管理者パスワード再設定メールの送信](./password_reset-create)
- [`post` /api/v1/password/[:token] 管理者パスワード変更](./password-create)

### ガイド
- [`post` /api/v1/guides ガイドアカウント作成](./guides)
- [`delete` /api/v1/guides/[id] ガイドの削除](./guides-delete)
- [`patch` /api/v1/guides/[id]　ガイド情報（名前、メール、メモ）を変更する](./guides-updates)
- [`get` /api/v1/guides/[id]　ガイドの詳細情報を確認する](./guides-get)
- [`post` /api/v1/guides/[id]/re_enable ガイドアカウント復活](./guide-re-enable)

## スケジュール関連
- [`get` /api/v1/schedules/[token] ガイド情報・ツアー情報の取得](./guides-index)
- [`patch` /api/v1/schedules/[token] ガイドスケジュールの反映](./guides-update)

## ツアー関連
### ツアー全般
- [`get` /api/v1/tours ツアー一覧](./tours)
- [`post` /api/v1/tours ツアー予定作成](./touradds)
- [`get` /api/v1/tours/[id] ツアー詳細](./tourdetail)
- [`delete` /api/v1/tours/[id] ツアー中止](./delete-tours)
- [`patch` /api/v1/tours/[id] ツアー情報更新](./tour-update)
- [`post` /api/v1/tours/[tour_id]/schedules/mail 予定入力メールの再送](./tour_schedule-create)
- [`post` /api/v1/tours/[tour_id]/schedules/guides/[guide_id] ツアー予定入力にガイドを新しく追加](./tour_schedules-create)
- [`post` /api/v1/tours/[id]/complete ツアー完了](./tour-complete)

### ツアー担当者実績
- [`get` /api/v1/tours/[tour_id]/achievements 実績をツアー単位で一括取得](./tour-achievements)
- ~~[`post` /api/v1/tours/[tour_id]/achievements/[guide_id] 実績の登録](./achievements-create)~~

### ツアー担当者関連
- [`post` /api/v1/tours/[id]/guides 担当者を決定](./tour-id-guides-post)
- ~~[`delete` /api/v1/tours/[id]/guides 担当者をリセット](./tour-id-guides-delete)~~
- 【非推奨】[`patch` /api/v1/tours/[tour_id]/guides/[guide_id]/schedules ガイドの参加可否情報を変更](./tours-update)

## ツアーテンプレート関連
- [`get` /api/v1/templates/[id] ツアーテンプレートの表示](./template-index)
- [`get` /api/v1/templates ツアーテンプレートの一覧表示](./templates-index)
- [`post` /api/v1/templates ツアーテンプレート作成](./templates-create)

# 画面の説明
## 全般
- [色対応表](./css-color)

## 処理について
- [日付関連](./日付関連)
