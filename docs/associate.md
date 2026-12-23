# 行の関連付け

<br><br><br><br>

## ODataクエリで関連付け

| タイプ | 説明                                        | 設定先                                                                                           |
| ------ | ------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 一対多 | 1 つのレコードに多数のレコードを関連付ける  | account レコードの contact_customer_accountsコレクション値ナビゲーション プロパティ              |
| 多対一 | 多数のレコードを 1 つのレコードに関連付ける | contact レコードの parentcustomerid_account 単一値ナビゲーション プロパティ                      |
| 多対多 | 多数のレコードを多数のレコードに関連付ける  | systemuser / role レコードの systemuserroles_association コレクション値ナビゲーション プロパティ |

<br><br><br>

### 単一値ナビゲーションプロパティ

<br><br>

#### 関連付け

<br>

##### PATCH

```
PATCH https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/contacts(40974e2f-fcaa-ef11-b8e8-002248f17214) HTTP/1.1
If-Match: *
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json

{
  "parentcustomerid_account@odata.bind": "accounts(2c974e2f-fcaa-ef11-b8e8-002248f17214)"
}
```

<br>

##### PUT

```
PUT https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/contacts(40974e2f-fcaa-ef11-b8e8-002248f17214)/parentcustomerid_account/$ref HTTP/1.1
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json

{
  "@odata.id": "https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/accounts(2c974e2f-fcaa-ef11-b8e8-002248f17214)"
}
```

※ `@odata.id` の値には、絶対URLを使用する

<br><br>

#### 関連付け解除

<br>

##### PATCH

```
PATCH https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/contacts(40974e2f-fcaa-ef11-b8e8-002248f17214) HTTP/1.1
If-Match: *
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json

{
  "parentcustomerid_account@odata.bind": null
}
```

以下のように、@odata.bind注釈を含めなくても良い。

```
{
  "parentcustomerid_account": null
}
```

<br>

##### DELETE

```
DELETE https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/contacts(40974e2f-fcaa-ef11-b8e8-002248f17214)/parentcustomerid_account/$ref HTTP/1.1
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json
```

<br><br><br>

### コレクション値ナビゲーションプロパティ

<br><br>

#### レコードをコレクションに追加

<br>

##### 一対多

```
POST https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/accounts(2c974e2f-fcaa-ef11-b8e8-002248f17214)/contact_customer_accounts/$ref HTTP/1.1
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json

{
  "@odata.id": "https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/contacts(40974e2f-fcaa-ef11-b8e8-002248f17214)"
}
```

<br>

##### 多対多

```
POST https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/systemusers(c0429b81-5380-ef11-ac20-000d3a40bd7b)/systemuserroles_association/$ref HTTP/1.1
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json

{
  "@odata.id": "https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/roles(b9b08637-acf6-e711-a95a-000d3a11f5ee)"
}
```

<br><br>

#### レコードをコレクションから削除

```
DELETE https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/accounts(2c974e2f-fcaa-ef11-b8e8-002248f17214)/contact_customer_accounts(40974e2f-fcaa-ef11-b8e8-002248f17214)/$ref HTTP/1.1
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json
```

```
DELETE https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/accounts(2c974e2f-fcaa-ef11-b8e8-002248f17214)/contact_customer_accounts/$ref?$id=https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/contacts(40974e2f-fcaa-ef11-b8e8-002248f17214) HTTP/1.1
OData-MaxVersion: 4.0
OData-Version: 4.0
If-None-Match: null
Accept: application/json
```

---

[README に戻る](../README.md)
