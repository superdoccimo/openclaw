# 2026-05-17 dashboard と heartbeat の evidence parity

## 概要

- 研究担当の OpenClaw で、heartbeat の状態と AG-UI dashboard の見え方が食い違った。
- heartbeat は実際には共有メモ、state、research note を更新していたが、dashboard 側が同じ evidence を読んでいなかった。
- 修正方針は通知を増やすことではなく、dashboard と heartbeat が同じ durable evidence を見ることだった。

## 観測したこと

- heartbeat state には直近実行時刻が残っていた。
- durable note も増えていた。
- しかし dashboard の review 欄は古い命名規則だけを見ていたため、現在の共有メモや review memo が見えなかった。
- Toprank / content workflow は policy が存在していたが、draft / published / measurement log が空だったため、実務としては「設定済みだが成果物はまだない」と見る必要があった。
- AG-UI upstream は更新が続いており、dashboard は app 固有表示ではなく event / state / tool / log / memo を分けて見せる汎用面として扱うのがよかった。

## 誤解しやすかったこと

- dashboard が空に見えると、agent が動いていないように見える。
- 実際には、agent が見ているファイルと dashboard が見ているファイルが違うだけの場合がある。
- heartbeat の通知を増やすと解決しそうに見えるが、今回の本質は通知不足ではなく evidence surface のズレだった。

## 安全境界

```text
allowed:
  dashboard API の read-only 確認
  heartbeat state / shared memo / daily note の読み取り
  public-safe な field note 追加
  role-specific な dashboard 表示項目の追加

requires approval:
  action token / credential / tunnel / DNS / firewall 変更
  production publish
  destructive cleanup
  private host value の公開
```

## 次回見る場所

- `docs/en/13-ag-ui-dashboard-observability.md`
- `docs/en/22-multi-pc-knowledge-sync.md`

## 公開 docs へ昇格

- `docs/en/13-ag-ui-dashboard-observability.md` に heartbeat evidence parity として反映した。
