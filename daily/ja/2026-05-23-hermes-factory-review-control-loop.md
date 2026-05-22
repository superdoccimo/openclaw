# 2026-05-23 Hermes Factory review-control loop

## 概要

- Hermes は、OpenClaw の chat / notification / approval を奪うより、改善案を作る back-office として使う方が実運用に乗りやすい。
- ただし、Hermes が作った draft が AG-UI に出ず、人間の判断ログも残らないなら、強みは半分しか使えていない。
- 今回の知見は、OpenClaw の失敗や警告を redaction 済み event として Hermes factory に送り、draft を AG-UI で見て、人間が採用候補/要修正/却下を付ける形にすると、改善工場として閉じるということ。

## 観測したこと

- OpenClaw 側の wrapper や maintenance job が失敗した時点で、構造化 event を factory inbox に送る契約が必要だった。
- Hermes の出力は、skill draft、runbook draft、coding-agent request のような reviewable artifact にした方が安全だった。
- AG-UI は単なる表示ではなく、factory health、draft、review state、auth bridge、guard check をまとめる control plane になれる。
- 人間の判断は append-only decision log に残せば、重い workflow engine がなくても次の weekly review context に使える。
- Hermes の認証は独立管理にすると運用が割れる。OpenClaw を primary auth owner とし、Hermes factory は最小限の provider state を参照する方が現実的だった。

## 誤解しやすかったこと

- Hermes が動いていることと、Hermes の成果が運用で見えることは別。
- AG-UI に process status だけ出ていても、draft や review state が見えなければ改善工場としては未完成。
- 自動修正まで進めることが Hermes の強みではない。強みは、記憶、整理、提案、weekly context にある。
- auth failure は factory の失敗として独立して見せる必要がある。OpenClaw gateway が健康でも、Hermes factory が 401 で止まることはある。

## 実際に不足していた層

- emitter から factory inbox へ送る薄い wrapper。
- LLM に渡す前の redaction。
- replay fixture。
- factory profile と primary profile の分離。
- curator が Git 管理 draft を荒らさないための境界。
- AG-UI で draft と review state を見る面。
- weekly review context へ decision log を集約する面。

## sanitized evidence

- 実パス、実トークン、実アカウント、実ログは公開しない。
- 公開版では `OpenClaw job -> redacted event -> Hermes factory inbox -> draft -> AG-UI review -> weekly context` という判断構造だけを残す。
- refresh token や cookie を helper profile にコピーしないことを明記する。
- draft decision は `candidate`、`needs_changes`、`rejected`、`accepted`、`cleared` のような状態だけ公開すれば十分。

## 次に見る場所

- `docs/en/23-hermes-backoffice-gateway-boundary.md`
- `docs/en/13-ag-ui-dashboard-observability.md`
- `docs/en/26-hermes-factory-review-control-loop.md`

## 昇格候補

- [x] docs/en
- [ ] examples
