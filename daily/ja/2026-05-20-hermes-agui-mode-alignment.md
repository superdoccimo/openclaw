# 2026-05-20 Hermes / AG-UI の mode alignment

## 概要

- deep research 系の資料は、将来構想と現在の実装状態が混ざりやすい。
- 今回は Hermes 自体が壊れていたというより、Hermes の現在の役割、heartbeat の前提、AG-UI の表示が少しずれていた。
- 修正の中心は、AG-UI 側に `local-review` のような mode を見せ、運用メモと生成された review artifact を分けて扱うことだった。

## 観測したこと

- OpenClaw は可視チャット、heartbeat、通知の主入口として見るのが自然だった。
- Hermes は今の構成では local cron の週次レビュー係として動いていた。
- Hermes の messaging 未設定や kanban dispatch 無効は、この構成ではただちに障害ではなかった。
- `HERMES_REVIEW.md` は運用メモで、`weekly-review-YYYY-MM-DD.md` は生成物として分ける必要があった。
- AG-UI が Markdown の mtime だけで最新 review を拾うと、最近編集した runbook を review artifact と誤認しやすかった。

## 誤解しやすかったこと

- deep research の理想構成を、今すでに入っている production 構成として読んでしまうこと。
- Hermes gateway が動いていることと、Hermes が chat gateway を担当していることを同一視してしまうこと。
- optional な kanban や messaging が未設定なだけで、local review mode まで赤く見せてしまうこと。
- 人間が「ここは local weekly review だ」と知っていても、AG-UI や heartbeat に書かれていなければ、agent も人間も次回また誤判定すること。

## 実際に壊れていた層

- Hermes のプロセスそのものではなく、現在の役割を dashboard に表す層。
- 運用メモと生成 artifact の選別ロジック。
- 将来構想、現行構成、表示ラベルの同期。

## sanitized evidence

- local review scheduler は存在する。
- dashboard API は、Hermes を `local-review` mode として見せるのがよい。
- `HERMES_REVIEW.md` は operational memo、`research/weekly-review-*.md` は review artifact として扱う。
- token、host、channel ID、raw log、private path は公開メモに入れない。

## 次に見る場所

- `docs/en/13-ag-ui-dashboard-observability.md`
- `docs/en/23-hermes-backoffice-gateway-boundary.md`
- `docs/en/24-research-to-artifact-execution-loop.md`

## 昇格候補

- [x] docs/en
- [ ] examples
