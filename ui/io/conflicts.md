# 重なっている予定 (`conflicts`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#conflicts`

必須パーツ:

- `conflict-list`: どちらを動かすかを決めるために、重なりを全部見ます。

## 読む

### `calendar.conflicts`

自分の予定とグループの予定が重なっている所。段は `read`。使うパーツ: `conflict-list`

今の口: `GET /api/calendar/conflicts`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `conflicts[].day` | 整数 | 必ず |
| `conflicts[].items` | 並び | 必ず |
| `conflicts[].items[].source` | 文字 | 必ず |
| `conflicts[].items[].title` | 文字 | 必ず |
| `conflicts[].items[].type` | `personal` `group` | 必ず |
| `conflicts[].period` | 整数 | 必ず |

1 件も無い時: 「重なっている予定はありません。」

断り:

- `Authentication required`: ログインしてください。

中で失敗した時も、空の並びが返る。

## 移る先

`#calendar`、`#conflicts`、`#google-calendar`、`#groups`、`#plans`
