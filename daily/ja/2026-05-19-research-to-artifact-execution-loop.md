# 2026-05-19 research から artifact への導線

## 概要

- 研究担当が資料を集めても、秘書・相談担当側に具体的な入力元と成果物定義がないと作業は進まない。
- 「heartbeat が動いている」「gateway が生きている」「dashboard が表示される」ことと、「成果物が作られている」ことは別。
- assistant role には、source inbox、差分確認、ticket 化、NotebookLM source pack、private repo draft、proposal、public-safe note のどれを最初に作るかを明記する必要がある。

## 観測したこと

- 共有 folder や drive に研究成果が同期されているなら、研究担当 host へ SSH しなくても assistant 側は差分確認できる。
- assistant が暇になる原因は、能力不足ではなく、未処理 input をどこから見るかが定義されていないことが多い。
- vague な role prompt だけでは、private repository を作るのか、NotebookLM に入れる source pack を作るのか、public docs に昇格するのかが決まらない。
- Hermes は chat gateway を増やすより、local review snapshot、stale item check、proposal review のような back-office に置くと導線が安定する。
- dashboard は process liveness だけでなく、latest source pack、latest review snapshot、未処理件数、approval 待ち件数を見る必要がある。

## 誤解しやすかったこと

- heartbeat が沈黙していることは、必ずしも「問題なし」ではない。
- notification target、quiet hours、alerts disabled、actionable content なし、などで通知が出ない場合がある。
- role に「秘書」「すごい開発者」と書くだけでは、どの artifact を作るべきかまでは伝わらない。
- NotebookLM は source pack の消費先として有用だが、運用状態の唯一の保管場所にしてはいけない。
- private repo draft を作ることと、公開することは別の approval 境界として扱う。

## 実際に壊れていた層

- agent process ではなく、research から artifact への output contract。
- chat notification ではなく、未処理 source を pull する intake。
- browser UI automation ではなく、source pack / manifest / review snapshot の artifact 化。

## sanitized evidence

実値は載せない。構造だけ残す。

```text
source inbox:
  shared folder or drive
  read-only scan
  processed-state ledger

assistant output:
  duty desk ticket
  source-pack manifest
  private draft repository
  proposal markdown
  latest review snapshot

dashboard:
  unprocessed source count
  latest artifact timestamp
  oldest approval wait
  Hermes review freshness

approval required:
  publish
  push
  release
  service restart
  credential or auth change
  messaging gateway change
```

## 次に見る場所

- source inbox の最新差分
- processed-state ledger
- duty desk ticket の open / human-review 件数
- latest source-pack manifest
- latest Hermes review snapshot
- dashboard API の artifact freshness
- heartbeat last result の skip reason
- commit 前の redaction scan

## 昇格候補

- [x] docs/en
- [ ] examples

## 公開 docs へ昇格

- `docs/en/24-research-to-artifact-execution-loop.md` として stable docs に昇格した。
