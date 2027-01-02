# 会話から作ったタスク (`talk-tasks`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#talk-tasks`

受け取る値 (`#talk-tasks?名前=値`): `group`

必須パーツ:

- `talk-task-list`: 会話の中で頼まれた事を、忘れずに片付けます。

## 読む

### `talk-tasks.list`

会話から作ったタスク。段は `read`。使うパーツ: `talk-task-list`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `GET /api/machina/groups/:groupId/tasks`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |
| `status` | 文字 | 任意 | `{$state.status}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `tasks[].assigneeName` | 文字 (空あり) | 必ず |
| `tasks[].dueDate` | 文字 (空あり) | 必ず |
| `tasks[].id` | 文字 | 必ず |
| `tasks[].priority` | `low` `medium` `high` `critical` | 必ず |
| `tasks[].source` | `auto` `command` `manual` | 必ず |
| `tasks[].status` | `pending` `in_progress` `done` `cancelled` | 必ず |
| `tasks[].title` | 文字 | 必ず |

1 件も無い時: 「タスクはありません。」

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

## 行う

### `talk-tasks.set-status`

タスクの進み具合を変える。段は `write`。使うパーツ: `talk-task-list`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `PUT /api/machina/groups/:groupId/tasks/:taskId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |
| `id` | 文字 | 必須 | `{id}` |
| `status` | `pending` `in_progress` `done` `cancelled` | 必須 | `in_progress`、`done` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。
- `Task not found`: そのタスクは見つかりません。もう消されています。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

### `talk-tasks.add`

タスクを手で足す。段は `write`。使うパーツ: `talk-task-new`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `POST /api/machina/groups/:groupId/tasks`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `title` | 文字、200 文字まで | 必須 | 入力欄「題名」 |
| `description` | 文字、2000 文字まで | 任意 | 入力欄「説明」 |
| `priority` | `low` `medium` `high` `critical` | 必須 | 入力欄「大事さ」 |
| `dueDate` | 文字 | 任意 | 入力欄「締め切り」 |
| `group` | 文字 | 必須 | `{$props.group}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

## 移る先

`#groups`、`#talk-channels`、`#talk-task`、`#talk-tasks`、`#talk-try`
