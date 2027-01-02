# 科目 (`courses`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#courses`

必須パーツ:

- `course-list`: どの学科に、どの科目があるかを見ます。
- `course-new`: 時間割に置く科目を足します。

## 読む

### `departments.list`

学科の一覧。段は `read`。使うパーツ: `course-list`、`course-new`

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

### `instructors.list`

講師の一覧。段は `read`。使うパーツ: `course-new`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/instructors`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `instructors` | 並び | 必ず |
| `instructors[].id` | 文字 | 必ず |
| `instructors[].name` | 文字 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `terms.list`

学期の一覧。段は `read`。使うパーツ: `course-new`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/terms`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `terms` | 並び | 必ず |
| `terms[].id` | 文字 | 必ず |
| `terms[].name` | 文字 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `courses.list`

科目の一覧。段は `read`。使うパーツ: `course-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/curricula`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `courses[].departmentId` | 文字 | 必ず |
| `courses[].departmentNames` | 文字の並び | 必ず |
| `courses[].id` | 文字 | 必ず |
| `courses[].instructorName` | 文字 (空あり) | 無い時がある |
| `courses[].name` | 文字 | 必ず |
| `courses[].periods` | 整数 | 必ず |
| `courses[].termName` | 文字 (空あり) | 無い時がある |

1 件も無い時: 「科目はまだありません。」

断り:

- `Forbidden`: この操作をする役割がありません。

今の口は curricula の名前で返し、学科、講師、学期は番号だけ。画面の口が名前を足す。 部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 行う

### `courses.add`

科目を足す。段は `write`。使うパーツ: `course-new`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `POST /api/school/m1/departments/:departmentId/curricula`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「科目の名前」 |
| `departmentId` | 文字 | 必須 | 入力欄「おもな学科」 |
| `departmentIds` | 文字の並び | 任意 | 入力欄「一緒に受ける学科」 |
| `instructorId` | 文字 (空あり) | 任意 | 入力欄「講師」 |
| `periods` | 整数 | 必須 | 入力欄「続けるコマ数」 |
| `termId` | 文字 (空あり) | 任意 | 入力欄「学期」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `name is required`: 名前を入れてください。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 移る先

`#course`、`#hub-school`
