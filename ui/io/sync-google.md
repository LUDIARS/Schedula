# 予定を Google へ送る (`sync-google`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#sync-google`

必須パーツ:

- `google-sync`: 送れる状態かを確かめて、まとめて送ります。
- `google-sync-logs`: 失敗した物が無いかを見ます。

## 読む

### `google-sync.state`

Google カレンダーへ送る準備ができているか。段は `read`。使うパーツ: `google-sync`

今の口: `GET /api/integrations/google-calendar/status`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `connected` | 真偽 | 必ず |
| `hasWriteScope` | 真偽 | 必ず |
| `syncEnabled` | 真偽 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `User not found`: その人は見つかりません。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/google-calendar-sync.ts`) と、`tests/api/` と画面の型から写した。

### `calendar.events`

自分で入れた予定と、くり返しから作られた予定。段は `read`。使うパーツ: `google-sync`

今の口: `GET /api/calendar/personal`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `events` | 並び | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `予定の取得に失敗しました`: 予定を読めませんでした。少し待って、もう一度試してください。

day と period は 0 から数える (月曜が 0、9:30 からが 0)。

### `google-sync.logs`

Google カレンダーへ送った記録。段は `read`。使うパーツ: `google-sync-logs`

今の口: `GET /api/integrations/google-calendar/logs`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `logs[].action` | 文字 | 必ず |
| `logs[].createdAt` | ISO 8601 の時刻 | 必ず |
| `logs[].errorMessage` | 文字 (空あり) | 必ず |
| `logs[].id` | 文字 | 必ず |
| `logs[].status` | `success` `error` | 必ず |

1 件も無い時: 「まだ送っていません。」

断り:

- `Authentication required`: ログインしてください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/google-calendar-sync.ts`) と、`tests/api/` と画面の型から写した。

## 行う

### `google-sync.start`

予定を Google カレンダーへ送れるようにする。段は `human`。行う前に確かめる。使うパーツ: `google-sync`

今の口: `POST /api/integrations/google-calendar/enable`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `書き込み権限が不足しています。Google Calendar連携を再設定してください。`: Google に書き込む許しがありません。一度外して、つなぎ直してください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/google-calendar-sync.ts`) と、`tests/api/` と画面の型から写した。

### `google-sync.stop`

Google カレンダーへ送るのを止める。段は `write`。使うパーツ: `google-sync`

今の口: `POST /api/integrations/google-calendar/disable`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/google-calendar-sync.ts`) と、`tests/api/` と画面の型から写した。

### `google-sync.send-all`

自分の予定を全部 Google カレンダーへ送る。段は `human`。行う前に確かめる。使うパーツ: `google-sync`

今の口: `POST /api/integrations/google-calendar/push-all`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `created` | 整数 | 必ず |
| `errors` | 整数 | 必ず |
| `total` | 整数 | 必ず |
| `updated` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `Google認証が必要です`: Google の許しが切れています。つなぎ直してください。
- `書き込み権限が不足しています`: Google に書き込む許しがありません。一度外して、つなぎ直してください。

もう送った予定は書き直す。くり返しにはならず、次に来るその曜日の 1 回だけが入る。 口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/google-calendar-sync.ts`) と、`tests/api/` と画面の型から写した。

## 移る先

`#google-calendar`、`#hub-more`
