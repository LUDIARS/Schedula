# 会話から作ったタスク 1 つ (`talk-task`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#talk-task`

受け取る値 (`#talk-task?名前=値`): `group`、`task`

必須パーツ:

- `talk-task-view`: もとの文を読んで、何を頼まれたかを確かめます。

## 読む

### `talk-tasks.show`

タスク 1 つと、変わった記録。段は `read`。使うパーツ: `talk-task-view`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `GET /api/machina/groups/:groupId/tasks/:taskId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |
| `id` | 文字 | 必須 | `{$props.task}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `logs[].action` | 文字 | 必ず |
| `logs[].createdAt` | ISO 8601 の時刻 | 必ず |
| `logs[].id` | 文字 | 必ず |
| `logs[].performedBy` | 文字 | 必ず |
| `logs[].reason` | 文字 (空あり) | 必ず |
| `task.assigneeName` | 文字 (空あり) | 必ず |
| `task.confidence` | 整数 | 必ず |
| `task.description` | 文字 (空あり) | 必ず |
| `task.dueDate` | 文字 (空あり) | 必ず |
| `task.isCriticalPath` | 真偽 | 必ず |
| `task.pmTaskId` | 文字 (空あり) | 必ず |
| `task.priority` | `low` `medium` `high` `critical` | 必ず |
| `task.relayedToPm` | 真偽 | 必ず |
| `task.source` | `auto` `command` `manual` | 必ず |
| `task.sourcePlatform` | 文字 (空あり) | 必ず |
| `task.sourceText` | 文字 (空あり) | 必ず |
| `task.status` | `pending` `in_progress` `done` `cancelled` | 必ず |
| `task.title` | 文字 | 必ず |

1 件も無い時: 「まだ変わっていません。」

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。
- `Task not found`: そのタスクは見つかりません。もう消されています。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

## 行う

### `talk-tasks.set-status`

タスクの進み具合を変える。段は `write`。使うパーツ: `talk-task-view`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `PUT /api/machina/groups/:groupId/tasks/:taskId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |
| `id` | 文字 | 必須 | `{$props.task}` |
| `status` | `pending` `in_progress` `done` `cancelled` | 必須 | `pending`、`in_progress`、`done`、`cancelled` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。
- `Task not found`: そのタスクは見つかりません。もう消されています。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

### `talk-tasks.remove`

タスクを消す。段は `human`。行う前に確かめる。使うパーツ: `talk-task-view`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `DELETE /api/machina/groups/:groupId/tasks/:taskId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `group` | 文字 | 必須 | `{$props.group}` |
| `id` | 文字 | 必須 | `{$props.task}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Not a member`: このグループに入っていません。
- `Task not found`: そのタスクは見つかりません。もう消されています。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

## 移る先

`#talk-tasks`
