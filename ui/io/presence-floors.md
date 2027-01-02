# WiFi の名前と階の対応 (`presence-floors`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#presence-floors`

必須パーツ:

- `presence-floor-list`: WiFi の名前から、何階にいるかが分かるようにします。

## 読む

### `presence-floors.list`

WiFi の名前と、建物と階の対応。段は `read`。使うパーツ: `presence-floor-list`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `GET /api/cocoiru/floor-map`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `entries[].buildingLabel` | 文字 (空あり) | 必ず |
| `entries[].floorLabel` | 文字 | 必ず |
| `entries[].id` | 文字 | 必ず |
| `entries[].sortOrder` | 整数 | 必ず |
| `entries[].ssidPattern` | 文字 | 必ず |

1 件も無い時: 「対応はまだありません。」

断り:

- `Authentication required`: ログインしてください。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

## 行う

### `presence-floors.save`

WiFi の名前と階の対応を直す。段は `write`。使うパーツ: `presence-floor-list`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `PUT /api/cocoiru/floor-map`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `ssidPattern` | 文字、64 文字まで | 必須 | 入力欄「WiFi の名前」 |
| `floorLabel` | 文字、64 文字まで | 必須 | 入力欄「階」 |
| `buildingLabel` | 文字 (空あり) | 必須 | 入力欄「建物」 |
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Forbidden`: この操作をする役割がありません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

### `presence-floors.remove`

WiFi の名前と階の対応を外す。段は `write`。行う前に確かめる。使うパーツ: `presence-floor-list`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `PUT /api/cocoiru/floor-map`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Forbidden`: この操作をする役割がありません。

形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

### `presence-floors.add`

WiFi の名前と階の対応を足す。段は `write`。使うパーツ: `presence-floor-list`

**Schedula (Node) に、まだ口が無い。** 部品 (`@ludiars/schedula-module-cocoiru`) の名前は `package.json` にあるが、`src/app.ts` が登録していないので、口が無い。画面 (`frontend/src/pages/CocoiruPage.tsx`) だけが残っている。 想定する口: `PUT /api/cocoiru/floor-map`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `ssidPattern` | 文字、64 文字まで | 必須 | 入力欄「WiFi の名前」 |
| `floorLabel` | 文字、64 文字まで | 必須 | 入力欄「階」 |
| `buildingLabel` | 文字、64 文字まで | 任意 | 入力欄「建物」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Authentication required`: ログインしてください。
- `Forbidden`: この操作をする役割がありません。

今の画面は、全部の対応を 1 度に送って入れ替える。1 つずつ足す口にする。 形は、画面の型 (`frontend/src/lib/api-types.ts`) から写した。

## 移る先

`#presence`
