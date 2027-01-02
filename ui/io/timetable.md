# 時間割を見て置く (`timetable`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#timetable`

受け取る値 (`#timetable?名前=値`): `term`

必須パーツ:

- `timetable-grid`: 1 週間の授業の並びを見ます。
- `timetable-unplaced`: まだ置いていない科目を、置ける所へ置きます。
- `timetable-placed`: 置いた科目を動かし、入れ替えます。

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

学期 1 つの時間割。置いた科目と、まだ置いていない科目。段は `read`。使うパーツ: `timetable-counts`、`timetable-grid`、`timetable-placed`、`timetable-unplaced`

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
| `placed[].day` | 整数 | 必ず |
| `placed[].departments` | 文字の並び | 必ず |
| `placed[].id` | 文字 | 必ず |
| `placed[].instructor` | 文字 (空あり) | 無い時がある |
| `placed[].name` | 文字 | 必ず |
| `placed[].periods` | 整数 | 必ず |
| `placed[].spots` | 並び | 必ず |
| `placed[].spots[].label` | 文字 | 必ず |
| `placed[].spots[].value` | 文字 | 必ず |
| `placed[].startPeriod` | 整数 | 必ず |
| `unplaced[].departments` | 文字の並び | 必ず |
| `unplaced[].id` | 文字 | 必ず |
| `unplaced[].instructor` | 文字 (空あり) | 無い時がある |
| `unplaced[].name` | 文字 | 必ず |
| `unplaced[].periods` | 整数 | 必ず |
| `unplaced[].spots` | 並び | 必ず |
| `unplaced[].spots[].label` | 文字 | 必ず |
| `unplaced[].spots[].value` | 文字 | 必ず |

1 件も無い時: 「まだ何も置いていません。」、「全部置きました。」

断り:

- `Forbidden`: この操作をする役割がありません。
- `ターム が見つかりません`: その学期は見つかりません。

grid は 1 限から 11 限までの行で、曜日ごとに科目の名前を並べる。spots は、その科目を置ける所。講師が出られる時限と、学科と講師の重なりを見て、サーバが出す。同じ長さの科目と入れ替われる所も入れる。value は「曜日-時限」。

## 行う

### `timetable.place`

科目を置くか、動かす。相手がいれば入れ替える。段は `write`。使うパーツ: `timetable-placed`、`timetable-unplaced`

**Schedula (Node) に、まだ口が無い。** 置く計算を、今は画面 (`frontend/src/pages/DataManagementPage.tsx`) がしている。サーバの側に、1 つずつ置く口は無い。今の口は、学期の全部の置き方を 1 度に受けて入れ替える (`/api/m1/terms/:termId/placements`。これも `/api/school/m1` に移り、今の画面からは届かない)。 想定する口: `PUT /api/school/timetable/:termId/courses/:courseId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `spot` | 文字 | 必須 | 入力欄「置く所」、入力欄「動かす先」 |
| `term` | 文字 | 必須 | `{$props.term}` |
| `course` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `その所には置けません`: そこには置けません。講師の出られる時限か、ほかの科目とぶつかっています。
- `異なるブロックサイズ同士の入れ替えはできません`: コマ数の違う科目とは入れ替えられません。

spot は、timetable.show の spots の value。

### `timetable.remove`

科目を時間割から外す。段は `write`。使うパーツ: `timetable-placed`

**Schedula (Node) に、まだ口が無い。** 置く計算を、今は画面 (`frontend/src/pages/DataManagementPage.tsx`) がしている。サーバの側に、1 つずつ置く口は無い。今の口は、学期の全部の置き方を 1 度に受けて入れ替える (`/api/m1/terms/:termId/placements`。これも `/api/school/m1` に移り、今の画面からは届かない)。 想定する口: `DELETE /api/school/timetable/:termId/courses/:courseId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `term` | 文字 | 必須 | `{$props.term}` |
| `course` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。

## 移る先

`#hub-school`、`#timetable`、`#timetable-auto`、`#timetable-finish`
