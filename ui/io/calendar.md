# 予定 (`calendar`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

1 週間の、決まった曜日と時限の予定です。

開く所: `#calendar`、メニューにある

必須パーツ:

- `event-list`: いつ何が入っているかを見て、要らない物を消します。
- `event-new`: 空いている時限に予定を入れます。

## 読む

### `calendar.events`

自分で入れた予定と、くり返しから作られた予定。段は `read`。使うパーツ: `event-list`

今の口: `GET /api/calendar/personal`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `events` | 並び | 必ず |
| `events[].day` | 整数 | 必ず |
| `events[].description` | 文字 (空あり) | 必ず |
| `events[].endTime` | 文字 (空あり) | 必ず |
| `events[].eventType` | 文字 | 必ず |
| `events[].id` | 文字 | 必ず |
| `events[].isPrivate` | 真偽 | 必ず |
| `events[].period` | 整数 | 必ず |
| `events[].planId` | 文字 (空あり) | 必ず |
| `events[].startTime` | 文字 (空あり) | 必ず |
| `events[].title` | 文字 | 必ず |

1 件も無い時: 「予定はありません。下の「予定を入れる」か、「くり返し」で入れてください。」

断り:

- `Authentication required`: ログインしてください。
- `予定の取得に失敗しました`: 予定を読めませんでした。少し待って、もう一度試してください。

day と period は 0 から数える (月曜が 0、9:30 からが 0)。

## 行う

### `calendar.remove-event`

予定を 1 つ消す。段は `human`。行う前に確かめる。使うパーツ: `event-list`

今の口: `DELETE /api/calendar/personal/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Event not found`: 見つかりません。もう消されています。

### `calendar.add-event`

予定を 1 つ入れる。段は `write`。使うパーツ: `event-new`

今の口: `POST /api/calendar/personal`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `title` | 文字 | 必須 | 入力欄「題名」 |
| `day` | `0` `1` `2` `3` `4` `5` `6` | 必須 | 入力欄「曜日」 |
| `period` | `0` `1` `2` `3` `4` `5` `6` `7` `8` `9` `10` | 必須 | 入力欄「時限」 |
| `eventType` | `personal` `event` | 必須 | 入力欄「種類」 |
| `isPrivate` | 真偽 | 必須 | 入力欄「自分だけに見えるようにする」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `title, day, period are required`: 題名、曜日、時限を入れてください。
- `day must be 0-6`: 曜日を選び直してください。
- `period must be 0-10`: 時限を選び直してください。
- `このスロットには既に予定があります`: その曜日と時限には、もう予定があります。

day と period は 0 から数える (月曜が 0、9:30 からが 0)。今の口は数で受けるが、画面の選ぶ欄は文字を返すので、画面の口が数に直して渡す。

## 移る先

`#calendar`、`#conflicts`、`#google-calendar`、`#plans`
