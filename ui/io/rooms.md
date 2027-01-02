# 教室 (`rooms`)

<!-- node ui/tools/build.mjs が作る。手で直さない -->

開く所: `#rooms`

必須パーツ:

- `room-list`: 授業に使える教室をそろえます。
- `room-new`: 新しい教室を足します。

## 読む

### `rooms.list`

教室の一覧。段は `read`。使うパーツ: `room-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `GET /api/school/m1/rooms`

渡す物は無い。

| 受け取って使う欄 | 型 | 必ずあるか |
|---|---|---|
| `rooms[].capacity` | 整数 | 必ず |
| `rooms[].id` | 文字 | 必ず |
| `rooms[].name` | 文字 | 必ず |
| `rooms[].type` | `classroom` `lab` `hall` `other` | 必ず |

1 件も無い時: 「教室はまだありません。」

断り:

- `Forbidden`: この操作をする役割がありません。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 行う

### `rooms.add`

教室を足す。段は `write`。使うパーツ: `room-new`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `POST /api/school/m1/rooms`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `capacity` | 整数 | 必須 | 入力欄「入れる人数」 |
| `type` | `classroom` `lab` `hall` `other` | 必須 | 入力欄「種類」 |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `name is required`: 名前を入れてください。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `rooms.save`

教室を直す。段は `write`。使うパーツ: `room-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `PUT /api/school/m1/rooms/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `name` | 文字 | 必須 | 入力欄「名前」 |
| `capacity` | 整数 | 必須 | 入力欄「入れる人数」 |
| `type` | `classroom` `lab` `hall` `other` | 必須 | 入力欄「種類」 |
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `Room not found`: その教室は見つかりません。もう消されています。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

### `rooms.remove`

教室を消す。段は `human`。行う前に確かめる。使うパーツ: `room-list`

**Schedula (Node) に、まだ口が無い。** 今の画面が呼ぶ `/api/m1` は、もうこのサービスに無い。学校の部品 (`@ludiars/schedula-module-school`) に移り、道が `/api/school/m1` に変わった (`src/app.ts`)。 想定する口: `DELETE /api/school/m1/rooms/:id`

| 渡す物 | 型 | 必須 | 中身 |
|---|---|---|---|
| `id` | 文字 | 必須 | `{id}` |

答えの中身は使わない。行えたかどうかだけを見る。

断り:

- `Forbidden`: この操作をする役割がありません。
- `Authentication required`: ログインしてください。
- `Room not found`: その教室は見つかりません。もう消されています。

部品のソースはこのリポに無い。形は、部品に分ける前のソース (コミット 5b4a1f8 の前の `modules/schedule/routes.ts`) から写した。管理者だけが使える。

## 移る先

`#hub-school`
