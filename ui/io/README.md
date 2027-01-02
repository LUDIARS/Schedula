# シーンごとの IN/OUT

<!-- node ui/tools/build.mjs が作る。手で直さない -->

シーンが、どの操作に何を渡し、答えのどの欄を使うか。宣言と操作の形から作る。同じ名前の `.json` は機械が読む物、`.md` は人が読む物で、中身は同じ。

| シーン | 題 | 読む | 行う | まだ口が無い物 |
|---|---|---|---|---|
| [`activity`](activity.md) | 操作の記録 | 1 | 0 |  |
| [`api-guide`](api-guide.md) | 外のアプリから使える口 | 1 | 0 |  |
| [`api-keys`](api-keys.md) | 外のアプリに出した鍵 | 1 | 2 |  |
| [`calendar`](calendar.md) | 予定 | 1 | 2 |  |
| [`class-schedules`](class-schedules.md) | グループに入れた授業 | 1 | 2 | 3 |
| [`conflicts`](conflicts.md) | 重なっている予定 | 1 | 0 |  |
| [`course`](course.md) | 科目 1 つ | 4 | 2 | 6 |
| [`courses`](courses.md) | 科目 | 4 | 1 | 5 |
| [`database`](database.md) | データベースの表 | 1 | 0 | 1 |
| [`database-table`](database-table.md) | 表 1 つの中身 | 1 | 0 | 1 |
| [`departments`](departments.md) | 学科 | 1 | 3 | 4 |
| [`google-calendar`](google-calendar.md) | Google カレンダー | 2 | 1 |  |
| [`group`](group.md) | グループ 1 つ | 2 | 6 |  |
| [`group-invite`](group-invite.md) | グループに人を入れる | 2 | 1 |  |
| [`groups`](groups.md) | グループ | 1 | 1 |  |
| [`help`](help.md) | ヘルプ | 0 | 0 |  |
| [`home`](home.md) | ホーム | 3 | 1 | 1 |
| [`hub-admin`](hub-admin.md) | 管理 | 0 | 0 |  |
| [`hub-more`](hub-more.md) | ほかの機能 | 0 | 0 |  |
| [`hub-polls`](hub-polls.md) | 日程調整 | 0 | 0 |  |
| [`hub-school`](hub-school.md) | 学校の時間割 | 0 | 0 |  |
| [`instructor-hours`](instructor-hours.md) | 講師が出られる時限 | 1 | 2 | 3 |
| [`instructors`](instructors.md) | 講師 | 1 | 3 | 4 |
| [`modules`](modules.md) | メニューに出す画面 | 1 | 2 | 3 |
| [`myplan`](myplan.md) | 週の決まり 1 つ | 1 | 4 | 2 |
| [`myplans`](myplans.md) | 週の決まり | 1 | 2 |  |
| [`notice-settings`](notice-settings.md) | 通知の受け取り方 | 1 | 1 | 1 |
| [`notice-template`](notice-template.md) | ひな型 1 つ | 1 | 2 |  |
| [`notice-templates`](notice-templates.md) | 通知の文のひな型 | 1 | 1 |  |
| [`notices`](notices.md) | 通知 | 1 | 2 |  |
| [`plans`](plans.md) | くり返しの予定 | 1 | 3 |  |
| [`poll`](poll.md) | 日程調整に答える | 2 | 1 | 2 |
| [`poll-manage`](poll-manage.md) | 日程調整を管理する | 2 | 5 | 2 |
| [`poll-new`](poll-new.md) | 住所を配る日程調整を作る | 0 | 1 | 1 |
| [`presence`](presence.md) | いまの居場所 | 2 | 4 | 6 |
| [`presence-floors`](presence-floors.md) | WiFi の名前と階の対応 | 1 | 3 | 4 |
| [`profile`](profile.md) | プロフィール | 2 | 2 |  |
| [`rooms`](rooms.md) | 教室 | 1 | 3 | 4 |
| [`secrets`](secrets.md) | 鍵の名前 | 2 | 2 |  |
| [`settings`](settings.md) | 設定 | 1 | 2 | 2 |
| [`sync-google`](sync-google.md) | 予定を Google へ送る | 3 | 3 |  |
| [`sync-notion`](sync-notion.md) | 予定を Notion へ送る | 4 | 4 |  |
| [`talk-channels`](talk-channels.md) | 会話を読み取るチャンネル | 1 | 3 | 4 |
| [`talk-task`](talk-task.md) | 会話から作ったタスク 1 つ | 1 | 2 | 3 |
| [`talk-tasks`](talk-tasks.md) | 会話から作ったタスク | 1 | 2 | 3 |
| [`talk-try`](talk-try.md) | 文がタスクになるか試す | 0 | 1 | 1 |
| [`terms`](terms.md) | 学期 | 1 | 3 | 4 |
| [`timetable`](timetable.md) | 時間割を見て置く | 2 | 2 | 4 |
| [`timetable-auto`](timetable-auto.md) | 時間割を自動で置く | 3 | 4 | 7 |
| [`timetable-finish`](timetable-finish.md) | 時間割を予定にする | 2 | 2 | 4 |
| [`users`](users.md) | 登録している人 | 2 | 0 |  |
| [`vote`](vote.md) | 日程調整 1 つ | 2 | 4 | 1 |
| [`vote-new`](vote-new.md) | 日程調整を作る | 0 | 1 | 1 |
| [`votes`](votes.md) | 日程調整の一覧 | 1 | 0 |  |
| [`webhooks`](webhooks.md) | 通知を送る先 | 1 | 1 |  |
