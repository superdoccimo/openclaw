# 2026-06-04 Headroomログ整理と heartbeat dashboard parity

## 概要

- Headroom のような context / log 圧縮レイヤーは、最初から OpenClaw plugin として本番経路へ入れるより、まず非pluginの資料整理レイヤーとして試す方が安全だった。
- 圧縮結果は真実の置き換えではなく、agent が最初に読む索引つき要約として扱う。
- 生ログを最終証拠、Protected evidence を落としてはいけない証拠、`raw_required` を生ログ確認フラグ、MMPR を判断の継続記録として分けると、読みやすさと安全性を両立しやすい。
- heartbeat に方針を書いたなら、AG-UI dashboard も同じ heartbeat 方針を見せる必要がある。state だけ見せても、agent がどんな判断条件で動くかは見えない。

## 観測したこと

- Headroom 単体の圧縮はログを読みやすくしたが、終了シグナル、secret 参照、heartbeat 関連のような重要行が落ちる可能性があった。
- 重要行を Protected evidence として生ログから復元し、普通の正常行は summary-only にすると、圧縮の価値を残しながら事故を隠しにくくなった。
- `warning` や `timeout` のような広い条件を全部 Protected evidence に入れると、圧縮ログが第二の生ログになる。広い条件は raw fallback のトリガーに留める方がよい。
- agent にルールを復唱させると、`raw_required: yes` の材料だけで「安全」「異常なし」「解決済み」と断定しない、という境界を確認できた。
- upstream update 時の自律性は、全変更を盲目的に取り込むことではなかった。差分を見て、隔離検証を通し、必要な部分だけ取り込むか保留する判断が自律だった。
- AG-UI dashboard は heartbeat state だけでなく、`HEARTBEAT.md` の該当 policy section も read-only に表示すると、operator と agent が同じ方針を見ているか確認しやすくなる。

## 誤解しやすかったこと

- OpenClaw plugin が用意されているなら、最初から plugin として入れるのが最善とは限らない。
- 圧縮ログが読みやすいことは、証拠として十分であることを意味しない。
- `raw_required: yes` は「問題あり」ではなく、「最終判断には生ログへ戻る」という合図。
- dashboard が 200 を返すことと、heartbeat の新しい判断方針が dashboard に見えていることは別。
- agent の自律性は、update を自動適用することではない。差分、リスク、検証結果を見て、取り込み・調整・保留を選ぶこと。

## 実際に壊れていた層

- Headroom や OpenClaw 本体ではなく、圧縮後に何を証拠として残すかという evidence contract。
- heartbeat の方針変更と dashboard の表示面がずれる heartbeat dashboard parity。
- update 後に helper や rule が stale になった時、agent が必要部分だけ直してよいかどうかの委任境界。

## sanitized evidence

- 2種類のローカル運用ログを使い、raw log、Headroom-only output、Protected evidence つき material を比較した。
- must-preserve、raw-trigger、summary-only の3分類で軽量 regression test を作った。
- agent は、圧縮ログを entry view、Protected evidence を復元証拠、生ログを final evidence、MMPR を continuity record として説明できた。
- heartbeat には、アップデート時に差分確認、隔離検証、必要部分だけ取り込み、危険なら保留する方針を書いた。
- dashboard API は heartbeat policy section を読み、UI は `HEARTBEAT.md` の該当セクションを Heartbeat card に表示する形にした。
- private path、raw production log、token、host、channel ID、実agent名は公開メモに入れない。

## 次に見る場所

- `docs/en/13-ag-ui-dashboard-observability.md`
- `docs/en/14-heartbeat-insight-policy.md`
- `docs/en/22-multi-pc-knowledge-sync.md`
- `docs/en/27-post-update-convergence-and-helper-self-repair.md`

## 昇格候補

- [ ] docs/en
- [ ] examples
