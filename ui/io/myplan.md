# 週の決まり 1 つ (`myplan`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#myplan`

受け取る値 (`#myplan?名前=値`): `plan`

必須パーツ:

- `myplan-week`: 何曜の何時に何をするかを決めます。
- `myplan-edit`: 名前と、使う期間を直します。

## 読む

### `myplans.list`

自分の週の決まり。段は `read`。使うパーツ: `myplan-edit`、`myplan-week`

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

1 件も無い時: 「この週の決まりは見つかりません。」

断り:

- `Authentication required`: ログインしてください。

weeklySchedule は、曜日の番号 (月曜が 0) を名前にした組。 口を持つのは別の部品 (`@ludiars/schedula-module-myplan`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/myplan/routes.ts`) と、`tests/api/` と画面の型から写した。

## 行う

### `myplans.remove-slot`

週の決まりから、1 つの時間を外す。段は `write`。行う前に確かめる。使うパーツ: `myplan-week`

**Schedula (Node) に、まだ口が無い。** 今の口は、週の全部を 1 つの組で受ける。 想定する口: `DELETE /api/myplans/:id/slots`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.plan}` |
| `day` | `0` `1` `2` `3` `4` `5` `6` | 必須 | `0`、`1`、`2`、`3`、`4`、`5`、`6` |
| `startTime` | 文字、5 文字まで | 必須 | `{startTime}` |
| `title` | 文字、200 文字まで | 必須 | `{title}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `MyPlan not found`: その週の決まりは見つかりません。もう消されています。

曜日、始まる時刻、題名が同じ物を 1 つ外す。時間に番号が付けば、番号で受ける。

### `myplans.add-slot`

週の決まりに、1 つの時間を足す。段は `write`。使うパーツ: `myplan-week`

**Schedula (Node) に、まだ口が無い。** 今の口は、週の全部を 1 つの組で受ける。画面が組み立てて送ると、別の所で直した分を消す。 想定する口: `POST /api/myplans/:id/slots`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `title` | 文字、200 文字まで | 必須 | 入力欄「題名」 |
| `day` | `0` `1` `2` `3` `4` `5` `6` | 必須 | 入力欄「曜日」 |
| `startTime` | 文字、5 文字まで | 必須 | 入力欄「始まる時刻」 |
| `endTime` | 文字、5 文字まで | 必須 | 入力欄「終わる時刻」 |
| `id` | 文字 | 必須 | `{$props.plan}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `MyPlan not found`: その週の決まりは見つかりません。もう消されています。
- `タイトルを入力してください`: 題名を入れてください。
- `終了時刻は開始時刻より後にしてください`: 終わる時刻は、始まる時刻より後にしてください。

時刻は 9:30 の形。足した後に、予定を作り直す。断りの文は、今の画面が自分で出している物と同じにする。

### `myplans.update`

週の決まりの名前と期間を直す。段は `write`。使うパーツ: `myplan-edit`

今の口: `PUT /api/myplans/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `patternType` | `basic` `special` | 必須 | 入力欄「種類」 |
| `validFrom` | 文字 | 任意 | 入力欄「始まる日」 |
| `validUntil` | 文字 | 任意 | 入力欄「終わる日」 |
| `id` | 文字 | 必須 | `{$props.plan}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `MyPlan not found`: その週の決まりは見つかりません。もう消されています。

直すと、ここから作られた予定を作り直す。 口を持つのは別の部品 (`@ludiars/schedula-module-myplan`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/myplan/routes.ts`) と、`tests/api/` と画面の型から写した。

### `myplans.remove`

週の決まりと、そこから作られた予定を消す。段は `human`。行う前に確かめる。使うパーツ: `myplan-edit`

今の口: `DELETE /api/myplans/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.plan}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `MyPlan not found`: その週の決まりは見つかりません。もう消されています。

口を持つのは別の部品 (`@ludiars/schedula-module-myplan`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/myplan/routes.ts`) と、`tests/api/` と画面の型から写した。

## 移る先

`#myplans`
