# 2026-06-29 Market Calendar Before Close Comments

## 概要

- 定期実行 agent が「毎日動く」ことと、「毎日成果物を出す」ことは別です。
- 市場コメント、日次売買レビュー、引け後サマリーのような成果物は、先に「その日に市場の引けが存在したか」を確認します。
- fresh なデータベース行や更新済み payload があるだけでは、取引日だった証拠になりません。

## 観測したこと

- 18:00 の timer が毎日起きる構成は、日次の判断入口としては自然です。
- しかし writer が `fresh data exists -> write close comment` だけで動くと、週末や市場休業日にも「引け後コメント」を作れてしまいます。
- これは通知頻度の問題ではなく、成果物を出す前提条件の欠落です。

## 誤解しやすかったこと

- `cron` / `systemd timer` を平日だけにすれば解決、とは限りません。
- 毎日実行しても、最初に calendar gate を通し、休場日は `skipped` と理由だけを state に残せばよいです。
- 「DBが更新された」「ファイルの mtime が新しい」「payload の日付が今日」だけでは、市場イベントが発生したことを保証しません。
- agent の自律性は、自由作文だけではありません。成果物を出してよい条件を自分で疑うことも自律性です。

## 実際に壊れていた層

- 壊れていたのは文章生成ではなく、前提判定です。
- 入力 freshness は見ていたが、domain calendar は見ていませんでした。
- その結果、存在しない market close に対して close-session comment を作る余地がありました。

## 推奨する構造

1. Timer は毎日のままでよい。
2. 実行直後に domain calendar を見る。
3. 休場日なら成果物を書かず、state に `status=skipped` と `reason` を残す。
4. 営業日だけ freshness check と comment generation に進む。
5. 手動 backfill が必要な場合だけ、明示フラグで calendar gate を越える。

擬似コード:

```python
is_open, reason = market_calendar.close_session_exists(today)

if not is_open and not args.ignore_market_calendar:
    write_state(status="skipped", reason=reason)
    return 0

bundle = find_fresh_data(today)
if not bundle:
    write_state(status="waiting_or_missing_data")
    return 1

write_close_comment(bundle)
write_state(status="ok", market_date=today)
```

## sanitized evidence

- A daily close-comment writer can pass freshness checks on a weekend if upstream data is regenerated.
- Existing weekend output files are useful evidence; do not delete them automatically during the fix.
- The repaired behavior should be observable as `skipped`, not as a failed service.

## 次に見る場所

- Timer cadence: does it represent a wake-up check or a publication promise?
- Calendar gate: exchange holidays, weekends, early-close days, and year-end closure.
- Freshness gate: data date, payload timestamp, source mtime, and minimum useful rows.
- State semantics: `ok`, `skipped`, `waiting`, and `failed` should mean different things.
- Manual override: backfills need an explicit operator flag, not implicit bypass.

## 昇格候補

- [ ] docs/en
- [ ] examples

英語版へ昇格するなら、`docs/en/` では "Calendar gates for domain events" として、市場以外にも決算、学校、配送、監視窓、営業時間レポートへ一般化できます。
