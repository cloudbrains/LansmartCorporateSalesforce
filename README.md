# LansmratCorporateSalesforce

LansmartとSalesforceを連携するためのSalesforce DX projectです。

## 仕様

Lansmartカスタムオブジェクトのデータ項目（構造）について
https://www.notion.so/Lansmart-8a1df45569b24247960ec540ea37f5da#5e8805c46af946078b31abd50788a76b

## 準備

Salesforce clientをインストールしてください。

https://developer.salesforce.com/ja/tools/salesforcecli

Salesforce

## カスタムオブジェクトをデプロイする

デプロイしたいSalesforceにログインする

```sh
sfdx auth:web:login -a <YourOrganization>
```

デプロイしたいSalesforceにログインする（Sandboxの場合）

```sh
sfdx auth:web:login -r https://test.salesforce.com -a <YourOrganization>
```

CustomObjectをデプロイする

```sh
sf project deploy start \
  --metadata CustomObject \
  --metadata PermissionSet \
  --target-org <YourOrganization>
```

権限セット`Lansmartユーザー`をカスタムオブジェクトへアクセスするユーザーに割り当てる

# Lansmartとの連携手順

0. salesforceオプションを有効にします（管理者）
1. LansmartAPIへアクセスするためのユーザーキーとアクセストークンを払い出します（管理者）
2. 管理者から1を受け取ります
3. 企業オーナーでLansmarへログインします
4. 企業設定-外部連携からsalesforce連携モーダルを開きます
5. salesforceとのOAuth連携を行います
6. Lansmartの連携画面でユーザーキーとアクセストークンを設定します
7. 契約同期/請求同期それぞれ行います

# 修正履歴

2024-04-03

- LansmartSyncErrorにLansmartContractSyncRequestへの参照が追加されました
- LansmartInvoiceにIsBankAccountChangedが追加されました
- LansmartWorkResultItemにIsAddedが追加されました
- LansmartContract/DeliveryFormatがrequiredになりました
- LansmartInvoice/RegNumberがoptionalになりました
- LansmartInvoice/LansmartIDがuniqueになりました
- LansmartInvoiceからLansmartOrderIDが削除されました
- LansmartWorkResultItemからLansmartIDが削除されました

2024-05-01

- LansmartExpenseItemにSubTotalが追加されました
- LansmartExpenseItemのDateがrequiredになりました
- LansmartExpenseItemのSupplierNameがrequiredになりました
- LansmartTransportationItemのDateがrequiredになりました

2024-05-23

- LansmartContractにClientConfirmationClientEmailが追加されました
- LansmartContractにClientConfirmationCelientContractorNameが追加されました
- LansmartContractにClientConfirmationClientCompanyNameが追加されました
- LansmartContractにClientConfirmationIsAutoSendが追加されました
- LansmartPaymentItemのTimeRoundingPolicyに15分切り捨てが追加されました
- LansmartInvoiceにClientConfirmationStatusが追加されました

2024-08-22

- LansmartOrderのNoteがLongTextAreaに変更されました

2024-09-18

- LansmartOrdeConfirmationが追加されました
- LansmartContractのWorkDescriptionがLongTextAreaに変更されました

2024-10-23

- LansmartOrderにMonthCountが追加されました

2024-11-25

- LansmartContractにBasicContractDocumentNameが追加されました
- LansmartOrderにShouldHideOptionDetailNoteが追加されました

2025-07-08

- LansmartContractにClientConfirmationHideDetailedTime/ClientConfirmationIncludeExpense/ClientConfirmationIncludeTransportationが追加されました
- LansmartMonthlyCondition\_\_cカスタムオブジェクトが追加されました（時間レンジの月次条件）

2025-07-23

- LansmartContractにEarlyCancelNoteが追加されました
- LansmartPaymentItemにBasePrice/BaseThresholdMin/BaseThresholdMaxが追加されました

2026-02-26

- LansmartContractにIsWorkingTimeOnlyが追加されました（業務報告で稼働合計時間のみ入力する）
- LansmartMonthlyConditionにExternalIDが追加されました
- LansmartWorkResultItemにExternalMonthlyConditionIDが追加されました（月次条件外部ID）

2026-03-26

- LansmartInvoiceのNoteがLongTextAreaに変更されました
