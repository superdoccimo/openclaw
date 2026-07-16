# 2026-05-28 Hermes review auth drift

## 概要

- Hermes の weekly review が出ない時、`status` だけを見ると古い認証状態に騙されることがある。
- 今回の学びは、OpenClaw 側で更新された認証と Hermes の review path が使う provider state がずれると、scheduler は存在していても review artifact が止まるということ。
- `doctor` に出る Playwright Chromium 未導入の警告は、browser tool が隠れるという意味で、plain text の weekly review そのものの blocker ではなかった。

## 観測したこと

- scheduler は active でも、最後の実行が認証系で失敗している場合がある。
- `status` の logged-in 表示は、実際の model call が通る証拠としては弱い。
- 最小の live probe と cron の last run、review artifact の更新時刻を合わせて見る方が確実だった。
- OpenClaw を primary auth owner とし、Hermes 側は review 実行前に approved owner から状態同期する形が安全だった。
- 復旧後は redacted event として Hermes factory に投入すると、draft runbook と weekly context に残せた。

## 誤解しやすかったこと

- `hermes status` が正常なら review も出る、とは限らない。
- `hermes doctor` の警告は全部同じ重さではない。provider auth の警告と browser runtime の警告は分けて読む。
- Playwright Chromium 未導入は browser automation 用の警告で、weekly text review の停止原因ではなかった。
- cron が active であることと、その cron が live provider call に成功することは別。

## 実際に壊れていた層

- Hermes review path が使う provider credential pool。
- OpenClaw / Codex 側の新しい認証状態と、Hermes 側の保存状態の同期境界。
- review が出ない時に `status` だけを見てしまう診断順序。

## sanitized evidence

- 実 token、refresh token、cookie、auth file の中身は載せない。
- 実アカウント名、実パス、raw log は公開しない。
- 公開版では「どの層が drift したか」「どの evidence が強かったか」「どこまで自動同期してよいか」だけを残す。
- helper が出してよいのは `unchanged` / `refreshed` / `skipped` のような状態だけ。

## 次に見る場所

- `docs/en/23-hermes-backoffice-gateway-boundary.md`
- `docs/en/26-hermes-factory-review-control-loop.md`
- `docs/en/27-post-update-convergence-and-helper-self-repair.md`
- `docs/en/28-hermes-review-auth-drift-and-live-probes.md`

## 昇格候補

- [x] docs/en
- [ ] examples
