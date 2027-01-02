# 講師が出られる時限 (`instructor-hours`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#instructor-hours`

受け取る値 (`#instructor-hours?名前=値`): `instructor`

必須パーツ:

- `instructor-hours`: 時間割を作る時に、置いてよい所を決めます。

## 読む

### `instructor-hours.show`

講師 1 人が授業に出られる曜日と時限。段は `read`。使うパーツ: `instructor-hours`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/instructors/:id/availability`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.instructor}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `count` | 整数 | 必ず |
| `days[].day` | `0` `1` `2` `3` `4` `5` `6` | 必ず |
| `days[].periods` | 文字の並び | 必ず |
| `name` | 文字 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。

days は月曜から日曜までの 7 つを必ず返す。今の口は、出られる曜日だけを返し、名前と数は付かない。 部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 行う

### `instructor-hours.fill`

講師が出られる時限を、1 週間の全部で出られる、または出られないにする。段は `write`。行う前に確かめる。使うパーツ: `instructor-hours`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `PUT /api/school/m1/instructors/:id/availability`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.instructor}` |
| `open` | 真偽 | 必須 | `true`、`false` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `instructor-hours.save-day`

講師が出られる時限を、1 つの曜日の分だけ決める。段は `write`。使うパーツ: `instructor-hours`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `PUT /api/school/m1/instructors/:id/availability`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `periods` | 文字の並び | 必須 | 入力欄「出られる時限」 |
| `id` | 文字 | 必須 | `{$props.instructor}` |
| `day` | `0` `1` `2` `3` `4` `5` `6` | 必須 | `{day}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。

今の口は、1 週間の全部を 1 度に受けて入れ替える。画面の口が、ほかの曜日の分を足して渡す。 部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 移る先

`#instructors`
