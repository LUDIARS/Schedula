# 日程調整 1 つ (`vote`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#vote`

受け取る値 (`#vote?名前=値`): `vote`

必須パーツ:

- `vote-answers`: 自分の都合を答え、みんなが行ける日を見つけます。
- `vote-head`: 締め切りを確かめ、作った人が締め切ります。

## 読む

### `votes.show`

日程調整 1 つの候補と答え。段は `read`。使うパーツ: `vote-answers`、`vote-head`

今の口: `GET /api/voting/events/:eventId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.vote}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `event.deadline` | 文字 (空あり) | 必ず |
| `event.description` | 文字 | 必ず |
| `event.status` | `open` `closed` | 必ず |
| `event.title` | 文字 | 必ず |

断り:

- `Event not found`: 見つかりません。もう消されています。

口を持つのは別の部品 (`@ludiars/schedula-module-voting`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/voting/routes.ts`) と、`tests/api/` と画面の型から写した。

### `votes.tally`

候補ごとの丸と三角とばつの数と、だれがどう答えたか。段は `read`。使うパーツ: `vote-answers`、`vote-head`

**Schedula (Node) に、まだ口が無い。** 口はあるが、数も答えも、候補と人の番号を名前にした組で返す。名前が決まらないので、画面に並べられない。 想定する口: `GET /api/voting/events/:eventId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.vote}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `candidates` | 並び | 必ず |
| `candidates[].answers[].answer` | `ok` `maybe` `ng` | 必ず |
| `candidates[].answers[].isAutoReply` | 真偽 | 必ず |
| `candidates[].answers[].name` | 文字 | 必ず |
| `candidates[].answers[].userId` | 文字 | 必ず |
| `candidates[].id` | 文字 | 必ず |
| `candidates[].label` | 文字 | 必ず |
| `candidates[].maybe` | 整数 | 必ず |
| `candidates[].mine` | `ok` `maybe` `ng` (空あり) | 無い時がある |
| `candidates[].ng` | 整数 | 必ず |
| `candidates[].ok` | 整数 | 必ず |
| `isMine` | 真偽 | 必ず |

1 件も無い時: 「候補がありません。」、「まだだれも答えていません。」

断り:

- `Event not found`: 見つかりません。もう消されています。

画面の口が、候補の順の並びに直して渡せば足りる。mine は自分の答え、isMine は自分が作ったかどうか。

## 行う

### `votes.close`

日程調整を締め切る。段は `human`。行う前に確かめる。使うパーツ: `vote-head`

今の口: `PUT /api/voting/events/:eventId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.vote}` |
| `status` | `closed` | 必須 | `closed` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Event not found`: 見つかりません。もう消されています。
- `Only the creator can update this event`: 締め切れるのは、作った人だけです。

締め切ると、答えた人は変えられなくなる。 口を持つのは別の部品 (`@ludiars/schedula-module-voting`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/voting/routes.ts`) と、`tests/api/` と画面の型から写した。

### `votes.remove`

日程調整を、答えごと消す。段は `human`。行う前に確かめる。使うパーツ: `vote-head`

今の口: `DELETE /api/voting/events/:eventId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.vote}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Event not found`: 見つかりません。もう消されています。
- `Only the creator can delete this event`: 消せるのは、作った人だけです。

口を持つのは別の部品 (`@ludiars/schedula-module-voting`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/voting/routes.ts`) と、`tests/api/` と画面の型から写した。

### `votes.auto-answer`

自分の予定を見て、全部の候補に自動で答える。段は `write`。行う前に確かめる。使うパーツ: `vote-answers`

今の口: `POST /api/voting/events/:eventId/auto-reply`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.vote}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `message` | 文字 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `Event not found`: 見つかりません。もう消されています。
- `Event is closed`: 締め切られているので、答えられません。

「月 1限」のように、曜日と時限か時刻が読める候補だけに答える。自分で答えた物も書き直す。 口を持つのは別の部品 (`@ludiars/schedula-module-voting`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/voting/routes.ts`) と、`tests/api/` と画面の型から写した。

### `votes.answer`

候補に丸、三角、ばつで答える。段は `write`。使うパーツ: `vote-answers`

今の口: `POST /api/voting/events/:eventId/votes`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{$props.vote}` |
| `votes` | 並び | 必須 | `[{"candidateId":"{id}","answer":"ok"}]`、`[{"candidateId":"{id}","answer":"maybe"}]`、`[{"candidateId":"{id}","answer":"ng"}]` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Event not found`: 見つかりません。もう消されています。
- `Event is closed`: 締め切られているので、答えられません。
- `Voting deadline has passed`: 答えの締め切りを過ぎています。

1 つの候補だけでも送れる。もう答えた候補は書き直す。 口を持つのは別の部品 (`@ludiars/schedula-module-voting`) で、ソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/voting/routes.ts`) と、`tests/api/` と画面の型から写した。

## 移る先

`#votes`
