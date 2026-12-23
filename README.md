# PowerPlatform-PowerAutomate-DataverseWebAPI-FetchXMLSamples

---

Power Automate クラウドフローで FetchXML を使用して Dataverse テーブルのレコードを取得するサンプル

フロー `FetchXMLSamples` を実行すると、すべてのサンプルを順に実行し、取得した件数が期待どおりかどうかを一覧にします。

## サンプルの探し方

フローのスコープの名前と、対応する説明の一覧です。スコープの中の `(スコープ名)_FetchXML` がクエリ、`(スコープ名)_行を一覧にする` が実行するアクションです。

| やりたいこと | フローのスコープ | 説明 |
|---|---|---|
| FetchXML を使わずに取得する | `FetchXMLなし` | - |
| 行数を制限する | `行数の制限` | [基本的なクエリ](docs/basic-queries.md) |
| ページに分けて取得する | `ページング` | [ページング Cookie](docs/paging-cookie.md) |
| 重複を除く | `重複値を除外` | [重複除外](docs/basic-queries.md#重複除外) |
| 取得する列を指定する | `列の制限` | [基本的なクエリ](docs/basic-queries.md) |
| 列に別名を付ける | `列の別名` | [基本的なクエリ](docs/basic-queries.md) |
| 参照先のテーブルの列も取得する | `テーブルの結合（多対一）` | [多対一](docs/basic-queries.md#多対一) |
| 参照元のテーブルの列も取得する | `テーブルの結合（一対多）` | [一対多](docs/basic-queries.md#一対多) |
| 並べ替える | `行の並べ替え` | [基本的なクエリ](docs/basic-queries.md) |
| 条件で絞り込む | `行のフィルター` | [FetchXML の演算子](docs/operators.md#fetchxmlの演算子) |
| 平均や合計を求める | `データの集計` | [集計](docs/basic-queries.md#集計) |
| 選択肢の値で絞り込む | `条件演算子（選択肢）` | [条件演算子](docs/operators.md#条件演算子) |
| 日時で絞り込む | `条件演算子（日時）` | [条件演算子](docs/operators.md#条件演算子) |

そのほかの説明は、次のファイルにあります。

| ファイル | 内容 |
|---|---|
| [docs/table-names.md](docs/table-names.md) | スキーマ名、論理名などの違い |
| [docs/count.md](docs/count.md) | レコード数を数える方法 |
| [docs/associate.md](docs/associate.md) | OData クエリで行を関連付ける方法 |
| [docs/operators.md](docs/operators.md) | FetchXML と OData クエリの演算子と関数 |
| [docs/tools.md](docs/tools.md) | 利用したツール |

`src/query` と `src/result` には、同じ内容を SQL、FetchXML、OData クエリで書いた例と、その結果があります。

## パッケージ

| ファイル | 内容 |
|---|---|
| `Solutions/FetchXMLSamples_1_1_0_0.zip` | ソリューション `FetchXMLSamples` (アンマネージド)。サンプルのテーブル `ya_member` を含む。通常はこちらを使う |
| `Solutions/src/` | 上のソリューションのソース。`pac solution pack` でパッケージに戻せる |
| `Solutions/FetchXMLSamples_1_0_0_0.zip` | 以前のバージョン。一部のサンプルは HTTP with Microsoft Entra ID で Dataverse Web API を呼び出す |

## 導入の手順

1. インポート先の環境に、Microsoft Dataverse の接続を作ります。
2. `Solutions/FetchXMLSamples_1_1_0_0.zip` をインポートし、接続参照に接続を割り当てます。
3. テーブル `ya_member` に行を追加します。行がなくても実行できますが、すべてのサンプルが 0 件になります。
4. フロー `FetchXMLSamples` を実行します。

Microsoft Dataverse は Premium コネクタです。

## 結果の見方

実行の詳細で、アクション `合否の一覧` の出力を確認します。

| 項目 | 内容 |
|---|---|
| `見本` | スコープの名前 |
| `結果` | 取得した行数。`データの集計` は、集計の対象になった行数。サンプルが失敗したときは -1 |
| `期待値` | テーブルの全行から、FetchXML を使わずに数えた行数 |
| `合否` | 結果と期待値が同じときは「合格」 |

「不合格」のサンプルがあると、フローは失敗で終わり、エラーにサンプルの名前が入ります。

- 期待値は、テーブルの行数が 5,000 以下のときに使えます。
- 日付の条件の期待値は、日本時間で計算します。
- 実行中にテーブルの行を追加または削除すると、「不合格」になることがあります。

## 「行を一覧にする」で使うときの注意

- 重複を除くときに `distinct="true"` を使うと、主キーの値がないため失敗します。集計の `groupby` を使います。
- `groupby` だけを指定しても失敗します。`count` などの集計の列を一緒に指定します。

## 1.0.0.0 からの変更

- サンプルごとの合否の一覧を追加しました。
- すべてのサンプルを Dataverse コネクタで実行するようにしました。HTTP with Microsoft Entra ID の接続と、フローに書かれていた環境の URL は不要です。
- 名前の末尾が `_bak` のアクションを削除しました。`重複値を除外` のものは、`distinct="true"` が失敗することの記録でした。
- README を、内容ごとのファイルに分けました。

---

Copyright (c) 2024 YA-androidapp(https://github.com/yzkn) All rights reserved.
