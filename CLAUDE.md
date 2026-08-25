# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 会話におけるガイドライン
- 常に日本語で会話してください。

## プロジェクト概要

LansmartとSalesforceを連携するためのSalesforce DX projectです。Lansmartカスタムオブジェクトのデータ項目を管理し、双方向のデータ同期を実現します。

## 開発コマンド

### 必須チェック
IMPORTANT: コードを変更した後は、必ず以下のコマンドを実行してください：
```bash
npm run lint               # JavaScriptファイルのlintチェック（必須）
npm run prettier:verify    # コードフォーマットのチェック（必須）
npm run test               # 単体テストの実行（必須）
```

### 開発用コマンド
```bash
npm run test:unit          # 単体テストの実行
npm run test:unit:watch    # テストのwatch モード
npm run test:unit:debug    # テストのデバッグモード
npm run test:unit:coverage # テストカバレッジレポート
npm run prettier           # コードフォーマット実行
```

### Salesforce連携コマンド
```bash
sfdx auth:web:login -a <YourOrganization>                              # Salesforce本番環境へのログイン
sfdx auth:web:login -r https://test.salesforce.com -a <YourOrganization> # Salesforce Sandbox環境へのログイン
sfdx force:source:deploy -m "CustomObject,PermissionSet" -u <YourOrganization>  # カスタムオブジェクトとアクセス権限セットのデプロイ
```

## アーキテクチャ

### カスタムオブジェクト構造
プロジェクトには以下のLansmartカスタムオブジェクトが `force-app/main/default/objects/` に含まれています：

- **LansmartContract__c**: 契約・稼働条件の管理（契約詳細、日付、担当者、設定情報）
- **LansmartOrder__c**: 発注書情報（契約にリンク）
- **LansmartInvoice__c**: 請求書データ（支払い詳細、銀行情報、金額）
- **LansmartOrderConfirmation__c**: 発注確認書の追跡
- **LansmartPaymentItem__c**: 発注書の支払い明細項目
- **LansmartMonthlyCondition__c**: 時間レンジの月次条件（稼働条件にリンク）
- **LansmartWorkRecord__c**: 個別作業記録（日別。契約のWorkTimeInputTypeが`月合計`の場合は作成されない）
- **LansmartWorkReport__c**: 作業報告書サマリー
- **LansmartWorkResultItem__c**: 作業結果計算
- **LansmartExpenseItem__c**: 経費追跡
- **LansmartTransPortationItem__c**: 交通費
- **LansmartContractSyncRequest__c**: 同期リクエスト追跡
- **LansmartSyncError__c**: 同期処理のエラーログ

### 主要なリレーション
- OrderはContract経由で`LansmartContract__c`参照でリンク
- PaymentItemはOrder経由で`LansmartOrder__c`参照でリンク
- MonthlyConditionはPaymentItem経由で`LansmartPaymentItem__c`参照でリンク
- WorkRecordはWorkReport経由で`LansmartWorkReport__c`参照でリンク
- WorkReportはInvoice経由で`LansmartInvoice__c`参照でリンク
- SyncErrorはSyncRequest経由で`LansmartContractSyncRequest__c`参照でリンク

### アクセス権限
- **LansmartUser_c**: Lansmartカスタムオブジェクトにアクセスするユーザー用のアクセス権限セット

## データ同期

LansmartとSalesforce間の双方向同期を実装：
1. 契約同期
2. 請求書同期
3. LansmartSyncError__cオブジェクトによるエラー追跡
4. LansmartContractSyncRequest__cによる同期リクエスト管理

## 連携セットアップ

LansmartとSalesforce間のOAuth連携が必要で、LansmartシステムでAPIユーザーキーとアクセストークンを設定します。

### 連携手順
1. salesforceオプションを有効化（管理者）
2. LansmartAPIアクセス用のユーザーキーとアクセストークンを発行（管理者）
3. 企業オーナーでLansmartにログイン
4. 企業設定-外部連携からsalesforce連携モーダルを開く
5. salesforceとのOAuth連携を実行
6. Lansmart連携画面でユーザーキーとアクセストークンを設定
7. 契約同期/請求同期をそれぞれ実行

## テスト

sfdx-lwc-jestを使用してLightning Web Componentのテストを実行します。変更前に必ずテストを実行して互換性を確認してください。

## 開発プラクティス

### コード変更後の必須チェック
IMPORTANT: コードを変更した後は、必ず以下のコマンドを実行してください：
```bash
npm run prettier          # コードフォーマット実行（必須）
npm run lint              # lintチェック（必須）
npm run test              # テスト実行（必須）
```

### 変更履歴の管理
- READMEファイルに変更履歴を記録
- カスタムオブジェクトのスキーマ変更は必ず記録
- 必須フィールドの追加やユニーク制約の変更は重要な変更として記録

### セキュリティ
- 他の企業のデータにアクセスできないように、適切なデータ分離を実装
- センシティブ情報は決してログに出力しない
- APIキーやアクセストークンはコードにハードコーディングしない

## 技術スタック

- **Salesforce DX**: カスタムオブジェクト管理
- **sfdx-lwc-jest**: Lightning Web Componentテスト
- **ESLint**: JavaScriptコード品質チェック
- **Prettier**: コードフォーマット
- **Husky**: Git hookによるコード品質管理