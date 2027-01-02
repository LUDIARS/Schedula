# ホーム (`home`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

今日の予定と、重なっている予定を見る所です。

開く所: `#home`、メニューにある

受け取る値 (`#home?名前=値`): `month`

必須パーツ:

- `today-schedule`: 今日どこにいるかを、先に知ります。
- `conflict-notice`: 同じ時間に 2 つ入っている所へ、早く気付きます。

## 読む

### `home.schedule`

自分、くり返し、グループ、Google の予定を、今日の分と 1 か月の日ごとの分にまとめた物。段は `read`。使うパーツ: `month-schedule`、`today-schedule`

**Schedula (Node) に、まだ口が無い。** 今は画面 (`frontend/src/pages/Dashboard.tsx`) が、予定、グループの数だけの詳細、週の決まり、Google を別々に読み、日に並べ直している。1 回で読める口は無い。 想定する口: `GET /api/home/schedule?month=`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `month` | 文字、7 文字まで | 任意 | `{$props.month}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `days[].date` | 文字 | 必ず |
| `days[].isToday` | 真偽 | 必ず |
| `days[].items[].groupName` | 文字 (空あり) | 無い時がある |
| `days[].items[].id` | 文字 | 必ず |
| `days[].items[].source` | `personal` `plan` `myplan` `group` `google` | 必ず |
| `days[].items[].time` | 文字 | 必ず |
| `days[].items[].title` | 文字 | 必ず |
| `month` | 文字 | 必ず |
| `months` | 並び | 必ず |
| `months[].label` | 文字 | 必ず |
| `months[].value` | 文字 | 必ず |
| `today.items[].groupName` | 文字 (空あり) | 無い時がある |
| `today.items[].id` | 文字 | 必ず |
| `today.items[].source` | `personal` `plan` `myplan` `group` `google` | 必ず |
| `today.items[].time` | 文字 | 必ず |
| `today.items[].title` | 文字 | 必ず |

1 件も無い時: 「今日の予定はありません。」、「この月の予定はありません。」

断り:

- `Authentication required`: ログインしてください。

days は、予定のある日だけを日の順に返す。1 回だけのグループの予定は、その日にだけ入れる (今の画面は毎週出している)。Google は、つながっている時だけ入れる。time は「9:30–10:30」か「終日」。months は「前の月」「今月」「次の月」の 3 つ。month が無ければ今月。

### `calendar.conflicts`

自分の予定とグループの予定が重なっている所。段は `read`。使うパーツ: `conflict-notice`

今の口: `GET /api/calendar/conflicts`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `conflicts` | 並び | 必ず |
| `conflicts[].day` | 整数 | 必ず |
| `conflicts[].items[].source` | 文字 | 必ず |
| `conflicts[].items[].title` | 文字 | 必ず |
| `conflicts[].period` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。

中で失敗した時も、空の並びが返る。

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

## 行う

### `calendar.disconnect-google`

Google カレンダーとのつなぎを外す。段は `human`。行う前に確かめる。使うパーツ: `google-state`

今の口: `POST /api/calendar/disconnect`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。

## 移る先

`#calendar`、`#conflicts`、`#groups`、`#hub-polls`、`#modules`、`#myplans`、`#profile`、`/calendar`
