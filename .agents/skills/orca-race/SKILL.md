---
name: orca-race
description: >-
  同一プロンプトを複数Orcaエージェントへ並列投入する（orca-race、
  マルチモデル並列、claude+cursor、並列比較、best-of-n）
---

# orca-race

- 先に`orca skills get orchestration`を読む
- 各ワーカーは`--worktree new-child`（必ず新規ワークスペース）
- `--name`は必須
  - 接頭辞なしのケバブケースのみ（例: `orca-race-smoke-claude`）
  - `feat/`や`fix/`は付けない
    - OrcaのBranch Prefixが付けるため重複する
- 完了後は`worker-retain`
  - サイドバーで途中経過・結果を確認するため。`worker-release`しない
