---
name: orca-race
description: >-
  同一プロンプトを複数Orcaエージェントへ並列投入する。orca-race、
  マルチモデル並列、codex+claude、並列比較、best-of-nのときに使う。
---

# orca-race

- 先に`orca skills get orchestration`を読む
- CLIは`orca`
- `--json`推奨

## プリセット（編集する）

| key     | workers                                                                 |
| ------- | ----------------------------------------------------------------------- |
| cc      | claude/--model opus/--effort high ; codex/--model gpt-5.5/--effort high |
| default | =cc                                                                     |

- ユーザー文面 = `$TASK`
- 未知キーは確認
- ファイル変更あり → `new-top-level`
- なければ`current`

## 実行

```bash
orca status --json
orca orchestration run-create --objective "race:$KEY" --json
# ワーカーごと:
orca orchestration task-create --spec "$TASK" --json
orca orchestration worker-start --task <id> --worktree <wt> [--name <slug>] \
  --agent <a> [--model <m>] [--effort <e>] [--setup run] --json
# その後:
orca orchestration check --wait --types worker_done,escalation,question --timeout-ms 900000 --json
# worker_doneごとにworker-release（保持指示があればretain）。全員完了まで待つ
```

- 1ワーカー=1タスク
- startを全部してからwait
- 結果を要約
- マージは指示があるときだけ
