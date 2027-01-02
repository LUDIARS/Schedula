# グループに入れた授業 (`class-schedules`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#class-schedules`

必須パーツ:

- `class-schedule-list`: 入れ間違えた授業や、終わった学期の分を片付けます。

## 読む

### `class-schedules.list`

時間割からグループに入れた予定。段は `read`。使うパーツ: `class-schedule-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/group-schedules`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `groups` | 並び | 必ず |
| `groups[].name` | 文字 | 必ず |
| `labels` | 並び | 必ず |
| `labels[].count` | 整数 | 必ず |
| `labels[].label` | 文字 | 必ず |
| `schedules[].day` | 整数 | 必ず |
| `schedules[].duration` | 整数 | 必ず |
| `schedules[].groupName` | 文字 | 必ず |
| `schedules[].id` | 文字 | 必ず |
| `schedules[].label` | 文字 (空あり) | 必ず |
| `schedules[].period` | 整数 | 必ず |
| `schedules[].title` | 文字 | 必ず |

1 件も無い時: 「この条件の予定はありません。」、「札の付いた予定はありません。」

断り:

- `Forbidden`: この操作をする役割がありません。

labels と groups は、絞り込みの選択肢。今の口には無く、画面が数えている。 部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 行う

### `class-schedules.remove`

グループに入れた予定を 1 つ消す。段は `human`。行う前に確かめる。使うパーツ: `class-schedule-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `DELETE /api/school/m1/group-schedules/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `Schedule not found`: その予定は見つかりません。もう消されています。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `class-schedules.remove-label`

同じ札の付いた予定を、まとめて消す。段は `human`。行う前に確かめる。使うパーツ: `class-schedule-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `DELETE /api/school/m1/group-schedules/by-label/:label`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `label` | 文字 | 必須 | `{label}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `deletedCount` | 整数 | 必ず |

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 移る先

`#hub-school`
