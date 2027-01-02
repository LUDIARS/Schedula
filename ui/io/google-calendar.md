# Google カレンダー (`google-calendar`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#google-calendar`

必須パーツ:

- `google-state`: つながっているかと、どのアカウントかを確かめます。
- `google-event-list`: Google に入っている予定を、ここでも見ます。

## 読む

### `calendar.google-state`

Google カレンダーとつながっているか。段は `read`。使うパーツ: `google-state`

今の口: `GET /api/calendar/status`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `connected` | 真偽 | 必ず |
| `email` | 文字 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `User not found`: その人は見つかりません。

### `calendar.google-events`

Google カレンダーの、これから 7 日の予定。段は `read`。使うパーツ: `google-event-list`

今の口: `GET /api/calendar/events`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `events[].end` | 文字 | 必ず |
| `events[].id` | 文字 | 必ず |
| `events[].start` | 文字 | 必ず |
| `events[].title` | 文字 | 必ず |

1 件も無い時: 「これから 7 日の予定はありません。」

断り:

- `Authentication required`: ログインしてください。
- `User not found`: その人は見つかりません。
- `Google Calendar not connected`: Google カレンダーとつながっていません。
- `Failed to refresh Google token. Please re-authenticate.`: Google の許しが切れています。つなぎ直してください。
- `Failed to fetch calendar events`: Google から予定を読めませんでした。少し待って、もう一度試してください。

start と end は、終日の予定では日付だけになる。期間は timeMin と timeMax で変えられる。

## 行う

### `calendar.disconnect-google`

Google カレンダーとのつなぎを外す。段は `human`。行う前に確かめる。使うパーツ: `google-state`

今の口: `POST /api/calendar/disconnect`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。

## 移る先

`#calendar`、`#conflicts`、`#google-calendar`、`#plans`、`#sync-google`、`/calendar`
