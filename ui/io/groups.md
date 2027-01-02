# グループ (`groups`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

自分が入っているグループの一覧です。

開く所: `#groups`、メニューにある

必須パーツ:

- `group-list-mine`: 開くグループを選びます。
- `group-join`: 教わった ID で、グループに入ります。

## 読む

### `groups.mine`

自分が入っているグループ。段は `read`。使うパーツ: `group-list-mine`

今の口: `GET /api/groups/my`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `groups[].description` | 文字 (空あり) | 必ず |
| `groups[].id` | 文字 | 必ず |
| `groups[].memberCount` | 整数 | 必ず |
| `groups[].name` | 文字 | 必ず |
| `groups[].role` | `owner` `leader` `member` | 必ず |

1 件も無い時: 「グループに入っていません。ID で入るか、管理者に作ってもらってください。」

断り:

- `Authentication required`: ログインしてください。

## 行う

### `groups.join`

ID でグループに入る。段は `write`。使うパーツ: `group-join`

今の口: `POST /api/groups/:id/join`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | 入力欄「グループの ID」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Group not found`: そのグループは見つかりません。ID を確かめてください。
- `Already a member`: もうこのグループに入っています。

## 移る先

`#group`
