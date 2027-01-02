# 学期 (`terms`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#terms`

必須パーツ:

- `term-list`: 時間割を作る期間を決めます。
- `term-new`: 次の学期を用意します。

## 読む

### `terms.list`

学期の一覧。段は `read`。使うパーツ: `term-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/terms`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `terms[].endDate` | 文字 | 必ず |
| `terms[].id` | 文字 | 必ず |
| `terms[].name` | 文字 | 必ず |
| `terms[].startDate` | 文字 | 必ず |

1 件も無い時: 「学期はまだありません。」

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 行う

### `terms.add`

学期を足す。段は `write`。使うパーツ: `term-new`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `POST /api/school/m1/terms`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `startDate` | 文字 | 必須 | 入力欄「始まる日」 |
| `endDate` | 文字 | 必須 | 入力欄「終わる日」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `name is required`: 名前を入れてください。
- `startDate and endDate are required`: 始まる日と終わる日を入れてください。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `terms.save`

学期の名前と期間を直す。段は `write`。使うパーツ: `term-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `PUT /api/school/m1/terms/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `startDate` | 文字 | 必須 | 入力欄「始まる日」 |
| `endDate` | 文字 | 必須 | 入力欄「終わる日」 |
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `No fields to update`: 変わった所がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `terms.remove`

学期と、その時間割の置き方を消す。段は `human`。行う前に確かめる。使うパーツ: `term-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `DELETE /api/school/m1/terms/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 移る先

`#hub-school`
