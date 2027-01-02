# 時間割を自動で置く (`timetable-auto`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#timetable-auto`

受け取る値 (`#timetable-auto?名前=値`): `term`

必須パーツ:

- `timetable-fill`: 手で置ききれない科目を、まとめて置きます。

## 読む

### `terms.list`

学期の一覧。段は `read`。使うパーツ: `term-pick`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/terms`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `terms` | 並び | 必ず |
| `terms[].endDate` | 文字 | 必ず |
| `terms[].id` | 文字 | 必ず |
| `terms[].name` | 文字 | 必ず |
| `terms[].startDate` | 文字 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `timetable.show`

学期 1 つの時間割。置いた科目と、まだ置いていない科目。段は `read`。使うパーツ: `timetable-counts`、`timetable-fill`、`timetable-grid`

**Schedula (Node) に、まだ口が無い。** 置く計算を、今は画面 (`frontend/src/pages/DataManagementPage.tsx`) がしている。サーバの側に、1 つずつ置く口は無い。今の口は、学期の全部の置き方を 1 度に受けて入れ替える (`/api/m1/terms/:termId/placements`。これも `/api/school/m1` に移り、今の画面からは届かない)。 想定する口: `GET /api/school/timetable/:termId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `term` | 文字 | 必須 | `{$props.term}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `counts.courses` | 整数 | 必ず |
| `counts.departments` | 整数 | 必ず |
| `counts.instructors` | 整数 | 必ず |
| `counts.placed` | 整数 | 必ず |
| `counts.unplaced` | 整数 | 必ず |
| `counts.unplacedPeriods` | 整数 | 必ず |
| `grid[].fri` | 文字の並び | 必ず |
| `grid[].mon` | 文字の並び | 必ず |
| `grid[].period` | 文字 | 必ず |
| `grid[].sat` | 文字の並び | 必ず |
| `grid[].sun` | 文字の並び | 必ず |
| `grid[].thu` | 文字の並び | 必ず |
| `grid[].tue` | 文字の並び | 必ず |
| `grid[].wed` | 文字の並び | 必ず |

1 件も無い時: 「まだ何も置いていません。」

断り:

- `Forbidden`: この操作をする役割がありません。
- `ターム が見つかりません`: その学期は見つかりません。

grid は 1 限から 11 限までの行で、曜日ごとに科目の名前を並べる。spots は、その科目を置ける所。講師が出られる時限と、学科と講師の重なりを見て、サーバが出す。同じ長さの科目と入れ替われる所も入れる。value は「曜日-時限」。

### `departments.list`

学科の一覧。段は `read`。使うパーツ: `timetable-fill`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/departments`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `departments` | 並び | 必ず |
| `departments[].id` | 文字 | 必ず |
| `departments[].name` | 文字 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 行う

### `timetable.fill`

まだ置いていない科目を、自動で置いてみる。段は `write`。使うパーツ: `timetable-fill`

**Schedula (Node) に、まだ口が無い。** 置く計算を、今は画面 (`frontend/src/pages/DataManagementPage.tsx`) がしている。サーバの側に、1 つずつ置く口は無い。今の口は、学期の全部の置き方を 1 度に受けて入れ替える (`/api/m1/terms/:termId/placements`。これも `/api/school/m1` に移り、今の画面からは届かない)。 想定する口: `POST /api/school/timetable/:termId/fill`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `strategy` | `spread` `compact` | 必須 | 入力欄「置き方」 |
| `term` | 文字 | 必須 | `{$props.term}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `complete` | 真偽 | 必ず |
| `failed` | 文字の並び | 必ず |
| `placed` | 整数 | 必ず |
| `tryId` | 文字 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。

順を変えて 10000 回まで試す。全部置けたら、そのまま時間割に入れて complete を true にする。置けない科目があれば入れずに返し、timetable.use で入れる。

### `timetable.use`

自動で置いてみた結果を、時間割に入れる。段は `write`。使うパーツ: `timetable-fill`

**Schedula (Node) に、まだ口が無い。** 置く計算を、今は画面 (`frontend/src/pages/DataManagementPage.tsx`) がしている。サーバの側に、1 つずつ置く口は無い。今の口は、学期の全部の置き方を 1 度に受けて入れ替える (`/api/m1/terms/:termId/placements`。これも `/api/school/m1` に移り、今の画面からは届かない)。 想定する口: `POST /api/school/timetable/:termId/use`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `term` | 文字 | 必須 | `{$props.term}` |
| `tryId` | 文字 | 必須 | `{$result.tryId}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `その結果はもうありません`: その結果は古くなりました。もう一度始めてください。

### `timetable.rebuild`

学科 1 つの科目を外して、置き直す。段は `write`。行う前に確かめる。使うパーツ: `timetable-fill`

**Schedula (Node) に、まだ口が無い。** 置く計算を、今は画面 (`frontend/src/pages/DataManagementPage.tsx`) がしている。サーバの側に、1 つずつ置く口は無い。今の口は、学期の全部の置き方を 1 度に受けて入れ替える (`/api/m1/terms/:termId/placements`。これも `/api/school/m1` に移り、今の画面からは届かない)。 想定する口: `POST /api/school/timetable/:termId/rebuild`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `department` | 文字 | 必須 | 入力欄「学科」 |
| `strategy` | `spread` `compact` | 必須 | 入力欄「置き方」 |
| `term` | 文字 | 必須 | `{$props.term}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `failed` | 文字の並び | 必ず |
| `placed` | 整数 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。
- `学科を選択してください`: 学科を選んでください。

### `timetable.clear`

学期の時間割を空にする。段は `human`。行う前に確かめる。使うパーツ: `timetable-fill`

**Schedula (Node) に、まだ口が無い。** 置く計算を、今は画面 (`frontend/src/pages/DataManagementPage.tsx`) がしている。サーバの側に、1 つずつ置く口は無い。今の口は、学期の全部の置き方を 1 度に受けて入れ替える (`/api/m1/terms/:termId/placements`。これも `/api/school/m1` に移り、今の画面からは届かない)。 想定する口: `DELETE /api/school/timetable/:termId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `term` | 文字 | 必須 | `{$props.term}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。

## 移る先

`#hub-school`、`#timetable`、`#timetable-auto`、`#timetable-finish`
