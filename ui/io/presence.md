# いまの居場所 (`presence`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

「いまここにいる」を、見せたい時だけグループの人に見せます。

開く所: `#presence`

必須パーツ:

- `presence-list`: だれがどこにいるかを見て、会いに行きます。
- `presence-switch`: 見せるかどうかを、自分で決めます。

## 読む

### `presence.list`

同じグループの人の、いまの居場所。段は `read`。使うパーツ: `presence-list`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `GET /api/cocoiru/reports`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `reports` | 並び | 必ず |
| `reports[].buildingLabel` | 文字 (空あり) | 必ず |
| `reports[].comment` | 文字 | 必ず |
| `reports[].expiresAt` | ISO 8601 の時刻 | 必ず |
| `reports[].floorLabel` | 文字 (空あり) | 必ず |
| `reports[].id` | 文字 | 必ず |
| `reports[].isMine` | 真偽 | 必ず |
| `reports[].source` | `manual` `wifi` `gps` `schedule` | 必ず |
| `reports[].startedAt` | ISO 8601 の時刻 | 必ず |
| `reports[].userName` | 文字 | 無い時がある |

1 件も無い時: 「いまは、だれも出していません。」

断り:

- `Authentication required`: ログインしてください。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

### `presence.choice`

居場所を見せるかどうかの、自分の決まり。段は `read`。使うパーツ: `presence-post`、`presence-switch`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `GET /api/cocoiru/opt-in`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `defaultMinutes` | 整数 | 必ず |
| `optIn` | 真偽 | 必ず |

断り:

- `Authentication required`: ログインしてください。

今の画面は秒で受けている。 形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

## 行う

### `presence.withdraw`

出した居場所を取り下げる。段は `write`。使うパーツ: `presence-list`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `DELETE /api/cocoiru/reports/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

### `presence.switch`

居場所を見せるか、やめる。段は `human`。行う前に確かめる。使うパーツ: `presence-switch`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `PUT /api/cocoiru/opt-in`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `optIn` | 真偽 | 必須 | `true`、`false` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。

やめると、いま出している居場所も全部消える。 形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

### `presence.save-minutes`

ふだん何分見せるかを決める。段は `write`。使うパーツ: `presence-switch`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `PUT /api/cocoiru/opt-in`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `defaultMinutes` | 整数 | 必須 | 入力欄「ふだん見せる長さ (分)」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。

1 から 720。 形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

### `presence.post`

自分の居場所を、グループの人に見せる。段は `human`。行う前に確かめる。使うパーツ: `presence-post`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `POST /api/cocoiru/reports`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `source` | `manual` `wifi` | 必須 | 入力欄「決め方」 |
| `ssid` | 文字、64 文字まで | 任意 | 入力欄「WiFi の名前」 |
| `buildingLabel` | 文字、64 文字まで | 任意 | 入力欄「建物」 |
| `floorLabel` | 文字、64 文字まで | 任意 | 入力欄「階」 |
| `comment` | 文字、280 文字まで | 任意 | 入力欄「ひとこと」 |
| `minutes` | 整数 | 必須 | 入力欄「見せる長さ (分)」 |

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `expiresAt` | ISO 8601 の時刻 | 必ず |

断り:

- `Authentication required`: ログインしてください。
- `先に公開を ON にしてください`: 先に、居場所を見せるようにしてください。
- `SSID を入力してください`: WiFi の名前を入れてください。
- `フロアを入力してください`: 階を入れてください。

分は 1 から 720。いまの位置 (GPS) で出す分は、ブラウザから緯度と経度を取る部品が要るので、まだ入れていない。 形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

## 移る先

`#hub-more`、`#presence-floors`
