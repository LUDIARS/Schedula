# 日程調整に答える (`poll`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

配られた住所から開きます。ログインは要りません。

開く所: `#poll`

受け取る値 (`#poll?名前=値`): `poll`

必須パーツ:

- `poll-tally`: どの日に人が集まりそうかを見ます。
- `poll-answer`: 自分の都合を伝えます。

## 読む

### `polls.show`

日程調整 1 つの候補と、丸と三角とばつの数。段は `read`。使うパーツ: `poll-answer`、`poll-head`、`poll-tally`

今の口: `GET /api/public-poll/events/:publicId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `candidates` | 並び | 必ず |
| `candidates[].id` | 文字 | 必ず |
| `candidates[].label` | 文字 | 必ず |
| `candidates[].sortOrder` | 整数 | 必ず |
| `event.creatorName` | 文字 | 必ず |
| `event.deadline` | ISO 8601 の時刻 (空あり) | 必ず |
| `event.description` | 文字 | 必ず |
| `event.finalizedCandidateId` | 文字 (空あり) | 必ず |
| `event.finalizedEndTime` | ISO 8601 の時刻 (空あり) | 必ず |
| `event.finalizedStartTime` | ISO 8601 の時刻 (空あり) | 必ず |
| `event.status` | `open` `finalized` `closed` | 必ず |
| `event.title` | 文字 | 必ず |
| `tally[].candidateId` | 文字 | 必ず |
| `tally[].maybe` | 整数 | 必ず |
| `tally[].ng` | 整数 | 必ず |
| `tally[].ok` | 整数 | 必ず |
| `tally[].score` | 整数 | 必ず |

1 件も無い時: 「候補がありません。」

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。

開く鍵は、ページの住所 (?t=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。 見る人の一人ずつの答えは、候補の番号を名前にした組で返る。

### `polls.answers`

一人ずつの答えと、自分の前の答え。段は `read`。使うパーツ: `poll-answer`、`poll-people`

**Schedula (Node) に、まだ口が無い。** 口はあるが、一人の答えを、候補の番号を名前にした組で返す。名前が決まらないので、画面に並べられない。 想定する口: `GET /api/public-poll/events/:publicId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `mine` | 組 | 無い時がある |
| `mine.comment` | 文字 | 無い時がある |
| `mine.maybe` | 文字の並び | 無い時がある |
| `mine.name` | 文字 | 無い時がある |
| `mine.ok` | 文字の並び | 無い時がある |
| `participants` | 並び | 必ず |
| `participants[].answers[].answer` | `ok` `maybe` `ng` | 必ず |
| `participants[].answers[].candidateId` | 文字 | 必ず |
| `participants[].answers[].label` | 文字 | 必ず |
| `participants[].comment` | 文字 | 必ず |
| `participants[].id` | 文字 | 必ず |
| `participants[].name` | 文字 | 必ず |

1 件も無い時: 「まだだれも答えていません。」

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。

画面の口が、候補の順の並びに直して渡せば足りる。mine は、このブラウザから答えた人の分。今は答えを直す鍵をブラウザの中 (localStorage) に置いているが、画面の口が cookie (HttpOnly) で持つ。開く鍵は、ページの住所 (?t=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。

## 行う

### `polls.save-answer`

日程調整に答えるか、前の答えを直す。段は `write`。使うパーツ: `poll-answer`

**Schedula (Node) に、まだ口が無い。** 口はあるが、全部の候補の答えを組の並びで 1 度に受ける。候補の数だけの欄は、宣言で作れない。 想定する口: `POST /api/public-poll/events/:publicId/responses`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字、100 文字まで | 必須 | 入力欄「名前」 |
| `ok` | 文字の並び | 必須 | 入力欄「行ける日 (○)」 |
| `maybe` | 文字の並び | 必須 | 入力欄「分からない日 (△)」 |
| `comment` | 文字、1000 文字まで | 任意 | 入力欄「ひとこと」 |
| `poll` | 文字 | 必須 | `{$props.poll}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。
- `この日程調整は締め切られています`: 締め切られているので、答えられません。
- `name は必須です`: 名前を入れてください。
- `回答が見つかりません`: 前の答えが見つかりません。新しく答えてください。

ok は行ける候補、maybe は分からない候補。どちらにも無い候補は、ばつにする。両方にある候補は ok にする。前に答えたブラウザなら PUT、初めてなら POST を呼ぶ。開く鍵は、ページの住所 (?t=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。
