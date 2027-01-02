# 日程調整を管理する (`poll-manage`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

作った人だけが開けます。

開く所: `#poll-manage`。Schedula 自身の画面でだけ開ける

受け取る値 (`#poll-manage?名前=値`): `poll`

必須パーツ:

- `poll-decide`: 人の集まる日を選んで、日程を決めます。
- `poll-settings`: 締め切りと知らせ方を直し、要らなくなれば消します。

## 読む

### `polls.manage`

作った人が見る、日程調整 1 つの全部。段は `read`。使うパーツ: `poll-decide`、`poll-manage-head`、`poll-settings`

今の口: `GET /api/public-poll/events/:publicId/admin`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `candidates[].id` | 文字 | 必ず |
| `candidates[].label` | 文字 | 必ず |
| `candidates[].sortOrder` | 整数 | 必ず |
| `event.autoFinalize` | 真偽 | 必ず |
| `event.creatorName` | 文字 | 必ず |
| `event.deadline` | ISO 8601 の時刻 (空あり) | 必ず |
| `event.description` | 文字 | 必ず |
| `event.discordConfigured` | 真偽 | 必ず |
| `event.discordWebhookMasked` | 文字 (空あり) | 必ず |
| `event.finalizedCandidateId` | 文字 (空あり) | 必ず |
| `event.finalizedEndTime` | ISO 8601 の時刻 (空あり) | 必ず |
| `event.finalizedStartTime` | ISO 8601 の時刻 (空あり) | 必ず |
| `event.reminderOffsets` | 整数の並び | 必ず |
| `event.status` | `open` `finalized` `closed` | 必ず |
| `event.title` | 文字 | 必ず |
| `event.viewUrl` | 文字 | 必ず |
| `participants` | 並び | 必ず |
| `tally[].candidateId` | 文字 | 必ず |
| `tally[].maybe` | 整数 | 必ず |
| `tally[].ng` | 整数 | 必ず |
| `tally[].ok` | 整数 | 必ず |
| `tally[].score` | 整数 | 必ず |

1 件も無い時: 「候補がありません。」

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。

管理の鍵は、ページの住所 (?k=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。

### `polls.answers`

一人ずつの答えと、自分の前の答え。段は `read`。使うパーツ: `poll-people`

**Schedula (Node) に、まだ口が無い。** 口はあるが、一人の答えを、候補の番号を名前にした組で返す。名前が決まらないので、画面に並べられない。 想定する口: `GET /api/public-poll/events/:publicId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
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

### `polls.reopen`

決めた日程を取り消し、答えを受け付ける。段は `human`。行う前に確かめる。使うパーツ: `poll-manage-head`

今の口: `POST /api/public-poll/events/:publicId/reopen`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。

管理の鍵は、ページの住所 (?k=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。 Discord への知らせは出ない。

### `polls.decide`

候補を 1 つ選んで、日程を決める。段は `human`。行う前に確かめる。使うパーツ: `poll-decide`

今の口: `POST /api/public-poll/events/:publicId/finalize`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |
| `candidateId` | 文字 | 必須 | `{id}` |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `discordSent` | 真偽 | 必ず |

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。
- `すでに確定済みです`: もう日が決まっています。
- `candidateId は必須です`: 決める日を選んでください。
- `候補が見つかりません`: その候補は見つかりません。読み直してください。

管理の鍵は、ページの住所 (?k=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。

### `polls.save`

日程調整の題名、締め切り、知らせ方を直す。段は `human`。行う前に確かめる。使うパーツ: `poll-settings`

**Schedula (Node) に、まだ口が無い。** 口はあるが、前もっての知らせを数の並びで受ける。宣言の選ぶ欄は文字を返す。 想定する口: `PUT /api/public-poll/events/:publicId/settings`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `title` | 文字、200 文字まで | 必須 | 入力欄「題名」 |
| `description` | 文字、2000 文字まで | 必須 | 入力欄「説明」 |
| `deadline` | 文字 (空あり) | 必須 | 入力欄「答えの締め切り」 |
| `autoFinalize` | 真偽 | 必須 | 入力欄「締め切りの時に自動で決める」 |
| `reminders` | 文字の並び | 必須 | 入力欄「決まった日の前に知らせる時」 |
| `poll` | 文字 | 必須 | `{$props.poll}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。
- `deadline が不正です`: 締め切りの日時が正しくありません。
- `不正なリクエストです`: 送った中身を読めませんでした。もう一度試してください。

画面の口が、reminders を数に直し、reminderOffsets として渡せば足りる。管理の鍵は、ページの住所 (?k=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。

### `polls.clear-discord`

Discord への知らせをやめる。段は `human`。行う前に確かめる。使うパーツ: `poll-settings`

今の口: `PUT /api/public-poll/events/:publicId/settings`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |
| `discordWebhookUrl` | 文字 (空あり) | 必須 | `null` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。
- `不正なリクエストです`: 送った中身を読めませんでした。もう一度試してください。

管理の鍵は、ページの住所 (?k=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。 discordWebhookUrl に null を送ると、送り先が消える。

### `polls.remove`

日程調整を、答えごと消す。段は `human`。行う前に確かめる。使うパーツ: `poll-settings`

今の口: `DELETE /api/public-poll/events/:publicId`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `poll` | 文字 | 必須 | `{$props.poll}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `見つかりません`: この日程調整は開けません。消されたか、住所が途中で切れています。

管理の鍵は、ページの住所 (?k=) にある。宣言の値には入れず、画面の口が、ページを開いた時に受けて持つ。

## 移る先

`#poll-new`
