# FetchXMLでページングCookieを利用して大量データを読み込む

- [CountAllRecordsWithPagingCookiesInHttpAction](https://github.com/yzkn/PowerPlatform-PowerAutomate-DataverseWebAPI-CountRecords/blob/main/Flows/CountAllRecordsWithPagingCookiesInHttpAction_20241121035408.zip)

- トリガー
  - 手動でフローをトリガーします
  - パラメーター
    - スキーマ名 : スキーマ名を指定してください（例：ya_Member）

- アクション
  - 変数を初期化する
    - アイテム数 : 整数 : 0
    - MoreRecords : ブール値 : false
    - ページングCookie : 文字列 : （空文字列）
    - ページ番号 : 整数 : 1
  - スコープ : [スコープ](../src/action/scope_793c6d53-0597-4f42-8184-e601f264fb7c.json)をクラシックデザイナーにコピペ

---

[README に戻る](../README.md)
