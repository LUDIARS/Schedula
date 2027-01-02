# 日程調整の一覧 (`votes`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#votes`

必須パーツ:

- `vote-list`: まだ答えていない日程調整を見つけます。

## 読む

### `votes.list`

ログインした人どうしの日程調整の一覧。段は `read`。使うパーツ: `vote-list`

今の口: `GET /api/voting/events`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `events[].candidates` | 並び | 必ず |
| `events[].createdAt` | ISO 8601 の時刻 | 必ず |
| `events[].deadline` | 文字 (空あり) | 必ず |
| `events[].id` | 文字 | 必ず |
| `events[].status` | `open` `closed` | 必ず |
| `events[].title` | 文字 | 必ず |

1 件も無い時: 「日程調整はありません。」

グループや人で分かれず、登録した全員の物が返る。 口を持つのは別の部品 (`@ludiars/schedula-module-voting`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/voting/routes.ts`) と、`tests/api/` と画面の型から写した。

## 移る先

`#hub-polls`、`#vote`、`#vote-new`
