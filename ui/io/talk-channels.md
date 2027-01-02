# 会話を読み取るチャンネル (`talk-channels`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#talk-channels`

受け取る値 (`#talk-channels?名前=値`): `group`

必須パーツ:

- `talk-channel-list`: どの会話からタスクを作るかを決めます。

## 読む

### `talk-channels.list`

会話を読み取るチャンネル。段は `read`。使うパーツ: `talk-channel-list`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `GET /api/machina/groups/:groupId/monitors`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `monitors[].channelId` | 文字 | 必ず |
| `monitors[].channelName` | 文字 | 必ず |
| `monitors[].id` | 文字 | 必ず |
| `monitors[].isActive` | 真偽 | 必ず |
| `monitors[].platform` | `slack` `discord` | 必ず |

1 件も無い時: 「読み取るチャンネルはありません。」

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

## 行う

### `talk-channels.switch`

会話の読み取りを始めるか、止める。段は `human`。行う前に確かめる。使うパーツ: `talk-channel-list`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `PUT /api/machina/groups/:groupId/monitors/:monitorId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |
| `id` | 文字 | 必須 | `{id}` |
| `isActive` | 真偽 | 必須 | `false`、`true` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

### `talk-channels.remove`

チャンネルを外す。段は `human`。行う前に確かめる。使うパーツ: `talk-channel-list`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `DELETE /api/machina/groups/:groupId/monitors/:monitorId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

### `talk-channels.add`

チャンネルの会話を読み取り始める。段は `human`。行う前に確かめる。使うパーツ: `talk-channel-list`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `POST /api/machina/groups/:groupId/monitors`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `platform` | `slack` `discord` | 必須 | 入力欄「どこの」 |
| `channelId` | 文字、100 文字まで | 必須 | 入力欄「チャンネルの ID」 |
| `channelName` | 文字、100 文字まで | 必須 | 入力欄「チャンネルの名前」 |
| `group` | 文字 | 必須 | `{$props.group}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

## 移る先

`#groups`、`#talk-channels`、`#talk-tasks`、`#talk-try`
