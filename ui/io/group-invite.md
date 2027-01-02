# グループに人を入れる (`group-invite`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#group-invite`

受け取る値 (`#group-invite?名前=値`): `group`

必須パーツ:

- `group-invite`: 一緒に予定を見る人を足します。

## 読む

### `users.list`

登録している人。管理者には全員、ほかの人には同じグループの人。段は `read`。使うパーツ: `group-invite`

今の口: `GET /api/auth/users/list`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `users[].email` | 文字 | 必ず |
| `users[].groups[].id` | 文字 | 必ず |
| `users[].id` | 文字 | 必ず |
| `users[].name` | 文字 | 必ず |

1 件も無い時: 「入れられる人が見つかりません。」、「まだ入っていません。」

断り:

- `No token provided`: ログインしてください。

ログインの元 (Cernere) が答えない時、name は user- で始まる仮の名前になる。

### `groups.show`

グループ 1 つの説明、メンバー、予定、使う機能。段は `read`。使うパーツ: `group-invite`

今の口: `GET /api/groups/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.group}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `group.name` | 文字 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `Group not found`: そのグループは見つかりません。ID を確かめてください。
- `Not a member of this group`: このグループに入っていません。
- `グループ情報の取得に失敗しました`: グループを読めませんでした。少し待って、もう一度試してください。

今の答えは、メンバーの name がいつも Unknown、email がいつも空になる。名前を Schedula の中に持たなくなったのに、ここだけが中の表から取っている。画面の口で、ログインの元 (Cernere) の名前に置き換える。

## 行う

### `groups.invite`

人をグループに入れる。段は `human`。行う前に確かめる。使うパーツ: `group-invite`

今の口: `POST /api/groups/:id/invite`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.group}` |
| `userId` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Group not found`: そのグループは見つかりません。ID を確かめてください。
- `グループリーダーまたは管理者のみ招待できます`: 人を入れられるのは、管理者と、グループのオーナーかリーダーです。
- `userId is required`: 入れる人を選んでください。
- `User not found`: その人は見つかりません。
- `既にグループのメンバーです`: もうこのグループに入っています。

相手の返事を待たずにメンバーになる。

## 移る先

`#group`
