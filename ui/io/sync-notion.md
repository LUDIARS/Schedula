# 予定を Notion へ送る (`sync-notion`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#sync-notion`

必須パーツ:

- `notion-sync`: つながっているかを確かめて、まとめて送ります。
- `notion-target`: どのデータベースに入れるかを決めます。

## 読む

### `notion.state`

Notion とつながっているか。段は `read`。使うパーツ: `notion-sync`、`notion-target`

今の口: `GET /api/integrations/notion/status`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `connected` | 真偽 | 必ず |
| `databaseId` | 文字 (空あり) | 必ず |

断り:

- `Authentication required`: ログインしてください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/notion.ts`) と、`tests/api/` と画面の型から写した。

### `calendar.events`

自分で入れた予定と、くり返しから作られた予定。段は `read`。使うパーツ: `notion-sync`

今の口: `GET /api/calendar/personal`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `events` | 並び | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `予定の取得に失敗しました`: 予定を読めませんでした。少し待って、もう一度試してください。

day と period は 0 から数える (月曜が 0、9:30 からが 0)。

### `notion.databases`

送り先に選べる Notion のデータベース。段は `read`。使うパーツ: `notion-target`

今の口: `GET /api/integrations/notion/databases`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `databases[].id` | 文字 | 必ず |
| `databases[].title` | 文字 | 必ず |

1 件も無い時: 「選べるデータベースがありません。Notion の側で、つなぎ先に見せてください。」

断り:

- `Authentication required`: ログインしてください。
- `Notion未連携`: Notion とつながっていません。
- `Notion APIエラー`: Notion が答えません。少し待って、もう一度試してください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/notion.ts`) と、`tests/api/` と画面の型から写した。

### `notion.logs`

Notion へ送った記録。段は `read`。使うパーツ: `notion-logs`

今の口: `GET /api/integrations/notion/sync/logs`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `logs[].action` | 文字 | 必ず |
| `logs[].createdAt` | ISO 8601 の時刻 | 必ず |
| `logs[].errorMessage` | 文字 (空あり) | 必ず |
| `logs[].id` | 文字 | 必ず |
| `logs[].status` | `success` `error` | 必ず |

1 件も無い時: 「まだ送っていません。」

断り:

- `Authentication required`: ログインしてください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/notion.ts`) と、`tests/api/` と画面の型から写した。

## 行う

### `notion.send-all`

自分の予定を全部 Notion へ送る。段は `human`。行う前に確かめる。使うパーツ: `notion-sync`

今の口: `POST /api/integrations/notion/sync/push-all`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `created` | 整数 | 必ず |
| `errors` | 整数 | 必ず |
| `total` | 整数 | 必ず |
| `updated` | 整数 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `Notion DBが未設定です`: 送り先のデータベースを、先に決めてください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/notion.ts`) と、`tests/api/` と画面の型から写した。

### `notion.disconnect`

Notion とのつなぎを外す。段は `human`。行う前に確かめる。使うパーツ: `notion-sync`

今の口: `POST /api/integrations/notion/disconnect`

渡す物は無い。

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。

預けた鍵が消える。 口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/notion.ts`) と、`tests/api/` と画面の型から写した。

### `notion.choose`

送り先の Notion のデータベースを決める。段は `write`。使うパーツ: `notion-target`

今の口: `PUT /api/integrations/notion/database`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `databaseId` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `databaseId is required`: 送り先を選んでください。
- `Notion未連携`: Notion とつながっていません。
- `指定されたNotionデータベースが見つかりません`: その送り先は見つかりません。Notion の側で、つなぎ先に見せてください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/notion.ts`) と、`tests/api/` と画面の型から写した。

### `notion.make`

予定を入れるデータベースを Notion に作る。段は `human`。行う前に確かめる。使うパーツ: `notion-target`

今の口: `POST /api/integrations/notion/database/create`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `parentPageId` | 文字 | 必須 | 入力欄「作る場所のページの ID」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Notion未連携`: Notion とつながっていません。
- `parentPageId (作成先のNotionページID) が必要です`: 作る場所のページの ID を入れてください。
- `Notion DB作成エラー`: Notion に作れませんでした。ページの ID と、つなぎ先に見せているかを確かめてください。

口を持つのは別の部品 (`@ludiars/schedula-module-integrations`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/integrations/notion.ts`) と、`tests/api/` と画面の型から写した。

## 移る先

`#hub-more`、`/integrations`
