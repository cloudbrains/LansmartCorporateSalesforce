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

2026-08-24

- LansmartContractにWorkTimeInputTypeが追加されました（業務報告書の稼働時間の入力形式: `開始終了休憩` / `1日合計` / `月合計`）
  - `月合計`は準委任契約でのみ設定できます
  - 未設定の場合は従来どおりIsWorkingTimeOnlyに従います（`する` = `1日合計`、`しない` = `開始終了休憩`）。両方設定されている場合はWorkTimeInputTypeが優先されます
  - WorkTimeInputTypeが`月合計`の契約では、業務報告に日別の稼働記録が存在しないため、LansmartWorkReportは同期されますがLansmartWorkRecordは作成されません（費目ごとの月合計はLansmartWorkResultItemのAmount/TotalAmountで確認できます）
- 控除閾値/超過閾値が小数点以下1桁まで入力できるようになりました（Lansmart側のDECIMAL(10,1)化への追従）
  - LansmartMonthlyConditionのThresholdMin/ThresholdMax
  - LansmartPaymentItemのFirstMonthThresholdMin/FirstMonthThresholdMax/SecondMonthThresholdMin/SecondMonthThresholdMax/BaseThresholdMin/BaseThresholdMax
- Lansmart側で支払サイト（MonthAfterSight）/ 支払予定日（PaymentDate）/ 締め日（CutOffDate）が発注書から契約へ移動しました
  - 後方互換性のため、カスタムオブジェクト上はLansmartOrderの項目のままとし、スキーマ変更は行いません
  - 同期時は契約に紐づく発注書のうち有効期間開始日が最新のものの値をLansmartの契約に反映します（1契約内で発注書ごとに値を変えることはできなくなります）
  - Lansmartの契約で新たに必須となった月次処理（monthly_closing_type）は`invoice`（請求書）固定で同期します

2026-09-01

- LansmartInvoiceのPhoneNumberがoptionalになりました（Lansmart側で電話番号が空のまま保存できるため、必須だと請求書が同期できない）

2026-10-07

- 以下のText項目の長さが100から255に拡張されました（Lansmart側は191〜255文字まで保存できるため、100文字を超えると請求書が同期できない）
  - LansmartExpenseItemのName
  - LansmartWorkResultItemのName/ExternalPaymentItemID/ExternalMonthlyConditionID
  - LansmartTransPortationItemのLineName

2026-12-03

- LansmartOrderConfirmationのRejectCommentがLongTextArea（最大32,768文字）に変更されました（Lansmart側の差し戻しコメントに文字数制限がなく、255文字を超えると発注書が同期できない）

2026-12-14

- LansmartWorkResultItemのPriceDiffがoptionalになりました（時間レンジオプションの無い費目では値が無く、必須だと請求書が同期できない）
- LansmartOrderに事後明示（役務提供開始日・納品日より後に発注書を送付すること）の項目が追加されました。3項目ともoptionalです
  - ActualOrderDate（実際の発注日）: 役務提供開始日（請負は納品日）以前の日付
  - RetroactiveOrderReasonCategory（事後明示の理由）: `発注明示の漏れ・遅れ` / `社内承認の遅れ` / `緊急対応・突発業務の発生` / `取引先都合による遅延` / `その他`
  - RetroactiveOrderReasonDetail（事後明示の理由の詳細）: 理由が`その他`のときだけ入力できます（1000文字まで）
  - 事後明示に当たる発注書でだけ使われます。事後明示でない発注書では、入力しても反映されません
  - ActualOrderDateとRetroactiveOrderReasonCategoryは両方入力するか、両方空にします。片方だけの場合や、ActualOrderDateが役務提供開始日・納品日より後の場合は同期エラーになります
  - 3項目とも空のまま同期した場合は、従来どおり送付されます（実際の発注日・理由はLansmartの画面からあとで入力します）

2026-12-29

- LansmartInvoiceのHolderNameがoptionalになりました（Lansmart側で必須なのは口座名義カナだけで、口座名義は空のまま保存できるため、必須だと請求書が同期できない）
- 以下のText項目の長さが100から255に拡張されました（Lansmart側の案件名は200文字まで入力でき、件名にも使われるため、100文字を超えると発注書や請求書が同期できない）
  - LansmartOrderConfirmationのSubject
  - LansmartInvoiceのTitle
  - LansmartWorkReportのProjectName
