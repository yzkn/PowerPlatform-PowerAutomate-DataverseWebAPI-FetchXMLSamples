# レコード数のカウント

## RetrieveTotalRecordCount関数

5000件を超えるテーブルの合計行数の、過去24時間以内のスナップショットを取得する場合。

※実稼働環境かサンドボックス環境でないとカウントされていないらしい

```
https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/RetrieveTotalRecordCount(EntityNames=['account'])
```

```json
{
    "@odata.context": "https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/$metadata#Microsoft.Dynamics.CRM.RetrieveTotalRecordCountResponse",
    "EntityRecordCountCollection": {
        "Count": 1,
        "IsReadOnly": false,
        "Keys": [
            "account"
        ],
        "Values": [
            10
        ]
    }
}
```

<br><br><br><br>

## ODataクエリでカウント

<br><br><br>

### テーブルにあるレコードが5000件未満の場合

```
https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/accounts?$select=accountid&$count=true
```

```json
{
    "@odata.context": "https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/$metadata#accounts(accountid)",
    "@odata.count": 10,
    "value": [
        {
            "@odata.etag": "W/\"3608658\"",
            "accountid": "2c974e2f-fcaa-ef11-b8e8-002248f17214"
        },
        （中略）
        {
            "@odata.etag": "W/\"3608649\"",
            "accountid": "3e974e2f-fcaa-ef11-b8e8-002248f17214"
        }
    ]
}
```

コレクションの数を表す数値だけを取得する場合。

```
https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/accounts/$count
```

```
10
```

<br><br><br>

### テーブルにあるレコードが5000件超の場合

```
GET https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/ya_customers?$select=ya_customerid&$count=true
```

```json
{
    "@odata.context": "https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/$metadata#ya_customers(ya_customerid)",
    "@odata.count": 5000,
    "value": [
        {
            "@odata.etag": "W/\"3578333\"",
            "ya_customerid": "ec872f6c-bda0-ef11-8a69-000d3acf17ba"
        },
        （中略）
        {
            "@odata.etag": "W/\"3330103\"",
            "ya_customerid": "c7c5cdc5-56a1-ef11-8a69-000d3acf17ba"
        }
    ],
    "@odata.nextLink": "https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/ya_customers?$select=ya_customerid&$count=true&$skiptoken=%3Ccookie%20pagenumber=%222%22%20pagingcookie=%22%253ccookie%2520page%253d%25221%2522%253e%253cya_customerid%2520last%253d%2522%257bC7C5CDC5-56A1-EF11-8A69-000D3ACF17BA%257d%2522%2520first%253d%2522%257bEC872F6C-BDA0-EF11-8A69-000D3ACF17BA%257d%2522%2520%252f%253e%253c%252fcookie%253e%22%20istracking=%22False%22%20/%3E"
}
```

カウント値が5000で、ちょうど5000なのか、5000より大きいかを知りたい場合は、Preferリクエストヘッダーを追加する。

```
https://orgfa5b0cd9.crm7.dynamics.com/api/data/v9.2/accounts?$select=accountid&$count=true
Prefer: odata.include-annotations="Microsoft.Dynamics.CRM.totalrecordcount,Microsoft.Dynamics.CRM.totalrecordcountlimitexceeded"
```

```json
{
    "@odata.count": 5000,
    "@Microsoft.Dynamics.CRM.totalrecordcount": 5000,
    "@Microsoft.Dynamics.CRM.totalrecordcountlimitexceeded": true,
    （中略）
}
```

<br><br><br><br>

## FetchXMLでカウント

[ページングCookie](paging-cookie.md#fetchxmlでページングcookieを利用して大量データを読み込む)を利用して、5000件超のレコードをカウントする。

- [CountAllRecordsWithPagingCookiesInHttpAction](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-CountRecords/blob/main/Flows/CountAllRecordsWithPagingCookiesInHttpAction_20241121035408.zip)

ページングCookieによるページングを利用せずに、page属性とcount属性によるページングを利用した場合には、レコード数の上限は50000件（5000件／ページ　×　10ページ）となる。

---

[README に戻る](../README.md)
