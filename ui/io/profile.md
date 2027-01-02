# プロフィール (`profile`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#profile`

必須パーツ:

- `profile-base`: ほかの人に見える名前と紹介を直します。
- `profile-roles`: グループごとに、自分が何の係かを伝えます。

## 読む

### `profile.show`

自分のプロフィールと、グループごとの役割。段は `read`。使うパーツ: `profile-base`、`profile-roles`

今の口: `GET /api/profile/me`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `profile.bio` | 文字 | 必ず |
| `profile.displayName` | 文字 | 必ず |
| `profile.email` | 文字 | 必ず |
| `profile.name` | 文字 | 必ず |
| `projectRoles[].groupId` | 文字 | 必ず |
| `projectRoles[].id` | 文字 | 必ず |
| `projectRoles[].roleName` | 文字 | 必ず |

1 件も無い時: 「役割はまだ書いていません。」

断り:

- `Unauthorized`: ログインしてください。
- `Cernere WS is not connected`: ログインの元の Cernere につながりません。少し待って、もう一度試してください。

プロフィールは Cernere の答えを渡す。Cernere が断った時は、その文がそのまま返る。

### `groups.mine`

自分が入っているグループ。段は `read`。使うパーツ: `profile-roles`

今の口: `GET /api/groups/my`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `groups[].id` | 文字 | 必ず |
| `groups[].name` | 文字 | 必ず |

1 件も無い時: 「グループに入っていません。」

断り:

- `Authentication required`: ログインしてください。

## 行う

### `profile.save`

表示名と紹介を保存する。段は `write`。使うパーツ: `profile-base`

今の口: `PUT /api/profile/me`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `displayName` | 文字 (空あり) | 任意 | 入力欄「表示名」 |
| `bio` | 文字 | 任意 | 入力欄「紹介」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Unauthorized`: ログインしてください。
- `Cernere WS is not connected`: ログインの元の Cernere につながりません。少し待って、もう一度試してください。

### `profile.save-roles`

1 つのグループでの自分の役割を書き直す。段は `write`。行う前に確かめる。使うパーツ: `profile-roles`

今の口: `PUT /api/profile/me/roles/:groupId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `roles` | 文字 | 必須 | 入力欄「役割」 |
| `groupId` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Unauthorized`: ログインしてください。
- `このグループのメンバーではありません`: このグループに入っていません。

今の口の roles は文字の並び。画面の口が、コンマで区切った 1 つの文を並びに分けて渡す (今の画面と同じ分け方)。空の文は、役割を全部外す。
