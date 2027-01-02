# 講師 (`instructors`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#instructors`

必須パーツ:

- `instructor-list`: 授業を受け持つ人をそろえます。
- `instructor-new`: 新しい講師を足します。

## 読む

### `instructors.list`

講師の一覧。段は `read`。使うパーツ: `instructor-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/instructors`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `instructors[].id` | 文字 | 必ず |
| `instructors[].name` | 文字 | 必ず |

1 件も無い時: 「講師はまだありません。」

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 行う

### `instructors.add`

講師を足す。段は `write`。使うパーツ: `instructor-new`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `POST /api/school/m1/instructors`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「講師の名前」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `name is required`: 名前を入れてください。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `instructors.rename`

講師の名前を直す。段は `write`。使うパーツ: `instructor-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `PUT /api/school/m1/instructors/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `name is required`: 名前を入れてください。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `instructors.remove`

講師を消す。段は `human`。行う前に確かめる。使うパーツ: `instructor-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `DELETE /api/school/m1/instructors/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 移る先

`#hub-school`、`#instructor-hours`
