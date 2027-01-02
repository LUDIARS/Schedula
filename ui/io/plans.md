# くり返しの予定 (`plans`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

決まった曜日と時限に、毎週の予定を入れる決まりです。

開く所: `#plans`

必須パーツ:

- `plan-list`: 毎週の予定が、どの決まりから来ているかを見ます。
- `plan-new`: 1 つずつ入れずに、毎週の予定をまとめて作ります。

## 読む

### `calendar.plans`

くり返しの決まり。段は `read`。使うパーツ: `plan-list`

今の口: `GET /api/calendar/plans`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `plans[].days` | 整数の並び | 必ず |
| `plans[].description` | 文字 (空あり) | 必ず |
| `plans[].duration` | 整数 | 必ず |
| `plans[].eventType` | 文字 | 必ず |
| `plans[].id` | 文字 | 必ず |
| `plans[].isActive` | 真偽 | 必ず |
| `plans[].name` | 文字 | 必ず |
| `plans[].startPeriod` | 整数 | 必ず |

1 件も無い時: 「くり返しはありません。作ると、選んだ曜日と時限に予定が入ります。」

断り:

- `Authentication required`: ログインしてください。

## 行う

### `calendar.switch-plan`

くり返しを使うか、止める。段は `write`。行う前に確かめる。使うパーツ: `plan-list`

今の口: `PUT /api/calendar/plans/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |
| `isActive` | 真偽 | 必須 | `false`、`true` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `generatedEvents` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `Plan not found`: そのくり返しは見つかりません。もう消されています。

止めると、ここから作られた予定が消える。使うに戻すと作り直す。

### `calendar.remove-plan`

くり返しと、そこから作られた予定を消す。段は `human`。行う前に確かめる。使うパーツ: `plan-list`

今の口: `DELETE /api/calendar/plans/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Plan not found`: そのくり返しは見つかりません。もう消されています。

### `calendar.add-plan`

くり返しを作り、予定を入れる。段は `write`。使うパーツ: `plan-new`

今の口: `POST /api/calendar/plans`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `days` | 文字の並び | 必須 | 入力欄「曜日」 |
| `startPeriod` | `0` `1` `2` `3` `4` `5` `6` `7` `8` `9` `10` | 必須 | 入力欄「始まる時限」 |
| `duration` | `1` `2` `3` `4` | 必須 | 入力欄「長さ」 |
| `eventType` | `personal` `event` | 必須 | 入力欄「種類」 |
| `isPrivate` | 真偽 | 必須 | 入力欄「自分だけに見えるようにする」 |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `generatedEvents` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `name, days, startPeriod are required`: 名前、曜日、始まる時限を入れてください。
- `days must contain values 0-6`: 曜日を選び直してください。
- `startPeriod must be 0-10`: 始まる時限を選び直してください。

今の口は days、startPeriod、duration を数で受ける。画面の選ぶ欄は文字を返すので、画面の口が数に直して渡す。もう予定がある所は飛ばす。

## 移る先

`#calendar`、`#conflicts`、`#google-calendar`、`#plans`
