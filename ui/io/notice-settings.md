# 通知の受け取り方 (`notice-settings`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#notice-settings`

必須パーツ:

- `notice-setting-list`: どこへ、いつ知らせが来るかを確かめます。
- `notice-setting-form`: 要らない知らせと、夜中の知らせを止めます。

## 読む

### `notice-settings.show`

通知の届け方ごとの決まり。段は `read`。使うパーツ: `notice-setting-list`

今の口: `GET /api/m5/notifications/preferences`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `preferences[].channel` | `in_app` `email` `push` | 必ず |
| `preferences[].enabledEvents` | 文字の並び | 必ず |
| `preferences[].quietHoursEnd` | 文字 | 必ず |
| `preferences[].quietHoursStart` | 文字 | 必ず |
| `preferences[].reminder.before` | 真偽 | 必ず |
| `preferences[].reminder.beforeMinutes` | 整数 | 必ず |
| `preferences[].reminder.dayBefore` | 真偽 | 必ず |
| `preferences[].reminder.dayBeforeTime` | 文字 | 必ず |
| `preferences[].reminder.morningOf` | 真偽 | 必ず |
| `preferences[].reminder.morningOfTime` | 文字 | 必ず |

1 件も無い時: 「まだ何も決めていません。」

断り:

- `X-User-Id header required`: ログインしてください。

まだ決めていない届け方は、並びに入らない。

## 行う

### `notice-settings.save`

届け方 1 つの、知らせる事と時刻を決める。段は `write`。使うパーツ: `notice-setting-form`

**Schedula (Node) に、まだ口が無い。** 口はあるが、前もっての知らせを 1 段奥の組 (reminder) で受ける。今の画面は「保存」を押しても、どこにも送っていない。 想定する口: `PUT /api/m5/notifications/preferences`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `channel` | `in_app` `email` `push` | 必須 | 入力欄「届け方」 |
| `enabledEvents` | 文字の並び | 必須 | 入力欄「知らせる事」 |
| `dayBefore` | 真偽 | 必須 | 入力欄「前の日に知らせる」 |
| `dayBeforeTime` | 文字、5 文字まで | 必須 | 入力欄「前の日の時刻」 |
| `morningOf` | 真偽 | 必須 | 入力欄「その日の朝に知らせる」 |
| `morningOfTime` | 文字、5 文字まで | 必須 | 入力欄「その日の時刻」 |
| `before` | 真偽 | 必須 | 入力欄「始まる前に知らせる」 |
| `beforeMinutes` | 整数 | 必須 | 入力欄「何分前か」 |
| `quietHoursStart` | 文字、5 文字まで | 必須 | 入力欄「知らせない時間の始まり」 |
| `quietHoursEnd` | 文字、5 文字まで | 必須 | 入力欄「知らせない時間の終わり」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `X-User-Id header required`: ログインしてください。

画面の口が、reminder の組に直して渡せば足りる。時刻は 18:00 の形、分は 5 から 60。今の Schedula は通知を自分では送らないので、この決まりを読む相手も決める。

## 移る先

`#notice-settings`、`#notice-templates`、`#notices`、`#webhooks`
