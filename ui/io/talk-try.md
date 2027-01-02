# 文がタスクになるか試す (`talk-try`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#talk-try`

受け取る値 (`#talk-try?名前=値`): `group`

必須パーツ:

- `talk-try`: 読み取りを始める前に、どう読まれるかを確かめます。

## 行う

### `talk-try.read`

文を 1 つ読ませて、タスクになるかを試す。段は `write`。使うパーツ: `talk-try`

**Schedula (Node) に、まだ口が無い。** 会話からタスクを作る機能は、別のサービスへ移り、サーバの側は消した (`CLAUDE.md`)。画面 (`frontend/src/pages/MachinaPage.tsx`) と表だけが残っていて、口が無い。 想定する口: `POST /api/machina/analyze`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `text` | 文字、2000 文字まで | 必須 | 入力欄「読ませる文」 |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `analysis.assigneeHint` | 文字 (空あり) | 必ず |
| `analysis.confidence` | 数 | 必ず |
| `analysis.dueDateHint` | 文字 (空あり) | 必ず |
| `analysis.isCompletion` | 真偽 | 必ず |
| `analysis.priority` | `low` `medium` `high` `critical` | 必ず |
| `analysis.reasoning` | 文字 | 必ず |
| `analysis.shouldCreateTask` | 真偽 | 必ず |
| `analysis.title` | 文字 | 必ず |

断り:

- `Authentication required`: ログインしてください。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。作り直す前に、この画面をこのサービスに残すかを決める。

## 移る先

`#groups`、`#talk-channels`、`#talk-tasks`、`#talk-try`
