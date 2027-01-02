# 週の決まり (`myplans`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

1 週間の過ごし方を決めると、予定が自動で入ります。

開く所: `#myplans`、メニューにある

必須パーツ:

- `myplan-list`: いま使っている週の決まりと、その中身を見ます。
- `myplan-new`: ふだんの週や、試験の前だけの週を作ります。

## 読む

### `myplans.list`

自分の週の決まり。段は `read`。使うパーツ: `myplan-list`

今の口: `GET /api/myplans`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `plans[].id` | 文字 | 必ず |
| `plans[].isActive` | 真偽 | 必ず |
| `plans[].name` | 文字 | 必ず |
| `plans[].patternType` | `basic` `special` | 必ず |
| `plans[].validFrom` | 文字 (空あり) | 必ず |
| `plans[].validUntil` | 文字 (空あり) | 必ず |
| `plans[].weeklySchedule.0` | 並び | 無い時がある |
| `plans[].weeklySchedule.0[].endTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.0[].startTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.0[].title` | 文字 | 無い時がある |
| `plans[].weeklySchedule.1` | 並び | 無い時がある |
| `plans[].weeklySchedule.1[].endTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.1[].startTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.1[].title` | 文字 | 無い時がある |
| `plans[].weeklySchedule.2` | 並び | 無い時がある |
| `plans[].weeklySchedule.2[].endTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.2[].startTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.2[].title` | 文字 | 無い時がある |
| `plans[].weeklySchedule.3` | 並び | 無い時がある |
| `plans[].weeklySchedule.3[].endTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.3[].startTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.3[].title` | 文字 | 無い時がある |
| `plans[].weeklySchedule.4` | 並び | 無い時がある |
| `plans[].weeklySchedule.4[].endTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.4[].startTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.4[].title` | 文字 | 無い時がある |
| `plans[].weeklySchedule.5` | 並び | 無い時がある |
| `plans[].weeklySchedule.5[].endTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.5[].startTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.5[].title` | 文字 | 無い時がある |
| `plans[].weeklySchedule.6` | 並び | 無い時がある |
| `plans[].weeklySchedule.6[].endTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.6[].startTime` | 文字 | 無い時がある |
| `plans[].weeklySchedule.6[].title` | 文字 | 無い時がある |

1 件も無い時: 「週の決まりはありません。「作る」から始めてください。」

断り:

- `Authentication required`: ログインしてください。

weeklySchedule は、曜日の番号 (月曜が 0) を名前にした組。 口を持つのは別の部品 (`@ludiars/schedula-module-myplan`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/myplan/routes.ts`) と、`tests/api/` と画面の型から写した。

## 行う

### `myplans.switch`

週の決まりを使うか、止める。段は `write`。行う前に確かめる。使うパーツ: `myplan-list`

今の口: `PUT /api/myplans/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |
| `isActive` | 真偽 | 必須 | `false`、`true` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `generatedEvents` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `MyPlan not found`: その週の決まりは見つかりません。もう消されています。

止めると、ここから作られた予定が消える。 口を持つのは別の部品 (`@ludiars/schedula-module-myplan`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/myplan/routes.ts`) と、`tests/api/` と画面の型から写した。

### `myplans.create`

週の決まりを作る。段は `write`。使うパーツ: `myplan-new`

今の口: `POST /api/myplans`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `patternType` | `basic` `special` | 必須 | 入力欄「種類」 |
| `validFrom` | 文字 | 任意 | 入力欄「始まる日」 |
| `validUntil` | 文字 | 任意 | 入力欄「終わる日」 |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `plan.id` | 文字 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `name is required`: 名前を入れてください。

口を持つのは別の部品 (`@ludiars/schedula-module-myplan`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/myplan/routes.ts`) と、`tests/api/` と画面の型から写した。

## 移る先

`#myplan`
