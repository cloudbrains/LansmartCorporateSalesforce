# LansmratCorporateSalesforce

LansmartとSalesforceを連携するためのSalesforce DX projectです。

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
sfdx force:source:deploy -m "CustomObject,PermissionSet" -u <YourOrganization>
```

権限セット`Lansmartユーザー`をカスタムオブジェクトへアクセスするユーザーに割り当てる
