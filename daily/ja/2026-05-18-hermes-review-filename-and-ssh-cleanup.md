# 2026-05-18 Hermes review filename と ssh 作業場整理

## 概要

- Hermes の weekly review cron は動いていたが、保存先ファイル名が古い日付に固定されていた。
- AG-UI dashboard は最新 mtime の review を拾っていたため、実行は新しいのにファイル名だけ古い状態になった。
- `/home/operator/ssh` のような作業場には、一時コピー、編集済みファイル、clone、backup、鍵が混在するため、片付けにも境界が必要だった。

## 観測したこと

- OpenClaw が chat / notification の主入口で、Hermes 側の messaging token は未設定だった。
- Hermes gateway と cron は host-level check では running だった。
- 問題は gateway 競合ではなく、cron prompt 内の固定出力先だった。
- review の本文には新しい実行時刻があり、ファイル名だけが古かった。
- Kanban は方針上は台帳だったが、実設定が自動 dispatch 側に寄っている場合がある。
- 作業場には clean clone、dirty clone、node_modules、反映済み一時ファイル、復旧用 backup、SSH key が混ざっていた。

## 誤解しやすかったこと

- `weekly-review-古い日付.md` が最新 mtime だと、review が古いのか新しいのか分かりにくい。
- Hermes gateway が動いていることと、review artifact が正しい名前で出ることは別。
- dashboard が review を拾っていても、artifact naming がずれていると運用判断が歪む。
- 作業場の容量が大きい時、clone を丸ごと消してよさそうに見えるが、dirty repo には未反映の知見が残っていることがある。

## 修正パターン

```text
Hermes cron prompt:
  fixed filename を直接書かない

Hermes cron script:
  RUN_DATE を実行時に生成する
  TARGET_FILE=weekly-review-RUN_DATE.md を出す

Hermes prompt:
  TARGET_FILE に保存する
  古い固定日付ファイルへ保存しない

Dashboard:
  latest review filename
  latest review mtime
  review heading date
  execution timestamp
  を一緒に見る
```

## ssh 作業場 cleanup の安全境界

```text
safe to remove:
  reflected temp copies
  .edit / .next files
  clean disposable clones
  node_modules in a dirty repo, if package files remain

keep:
  SSH keys and config
  dirty git worktrees
  recent rollback backups
  notes not yet copied into the durable workspace
  docs repo with uncommitted knowledge

check first:
  git status -sb
  git diff --name-status
  du -xhd1
```

## 次回見る場所

- `docs/en/13-ag-ui-dashboard-observability.md`
- `docs/en/23-hermes-backoffice-gateway-boundary.md`
- `docs/en/22-multi-pc-knowledge-sync.md`

## 公開 docs へ昇格

- review artifact filename drift は `docs/en/13-ag-ui-dashboard-observability.md` に追記した。
- ssh 作業場 cleanup 境界は、もう一度起きたら maintenance workflow 側へ昇格する。
