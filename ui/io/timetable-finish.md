# 時間割を予定にする (`timetable-finish`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#timetable-finish`

受け取る値 (`#timetable-finish?名前=値`): `term`

必須パーツ:

- `timetable-finish`: できた時間割を、みんなの予定に出します。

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

学期 1 つの時間割。置いた科目と、まだ置いていない科目。段は `read`。使うパーツ: `timetable-counts`、`timetable-finish`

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
| `placed` | 並び | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。
- `ターム が見つかりません`: その学期は見つかりません。

grid は 1 限から 11 限までの行で、曜日ごとに科目の名前を並べる。spots は、その科目を置ける所。講師が出られる時限と、学科と講師の重なりを見て、サーバが出す。同じ長さの科目と入れ替われる所も入れる。value は「曜日-時限」。

## 行う

### `timetable.decide`

学期の時間割を、自分のくり返しの予定にする。段は `human`。行う前に確かめる。使うパーツ: `timetable-finish`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `POST /api/school/m1/terms/:termId/decide`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `term` | 文字 | 必須 | `{$props.term}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `plansCreated` | 整数 | 必ず |
| `results[].departmentName` | 文字 | 必ず |
| `results[].plansCreated` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `Forbidden`: この操作をする役割がありません。
- `ターム が見つかりません`: その学期は見つかりません。
- `配置データがありません`: まだ何も置いていません。

同じ学期の名前で作ってあったくり返しは、消してから作り直す。部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `timetable.publish`

学期の時間割を、学科と同じ名前のグループの予定にする。段は `human`。行う前に確かめる。使うパーツ: `timetable-finish`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 その口も、画面が並べた置き方を全部受ける形なので、学期の番号だけで足りる口が要る。 想定する口: `POST /api/school/m1/confirm-placements`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `label` | 文字 | 任意 | 入力欄「付ける札」 |
| `term` | 文字 | 必須 | `{$props.term}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `groupsCreated` | 整数 | 必ず |
| `schedulesCreated` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `Forbidden`: この操作をする役割がありません。
- `配置データがありません`: まだ何も置いていません。

無いグループは作る。札が同じ予定は、消してから入れる。部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 移る先

`#hub-school`、`#timetable`、`#timetable-auto`、`#timetable-finish`
