# 2026-05-21 信頼ベースの自律と helper の進化

## 概要

- 自律 agent に「許可済み script を実行してよい」と書くだけでは、agent を作業者にしてしまう。
- 本当に信用して任せるなら、agent が結果を見て、helper や運用フローそのものを安全に改善してよい範囲を書く必要がある。
- reverse proxy の Docker maintenance helper は、単なる更新コマンドではなく、agent が考えて育てられる道具として扱う方がよい。
- private repository は、未完成の設計や差別化案を守りながら agent が考えるための安全な場所になる。

## 観測したこと

- OS 更新担当と security 担当の責務が分かれている環境では、Docker / reverse proxy / certificate / image refresh の境界が曖昧になりやすい。
- 既存 maintenance helper は動くとしても、`down`、広い prune、ログ削除、image 削除のような操作が混ざると、自律実行には強すぎる。
- helper を安全側に寄せるだけではまだ足りない。agent がその helper を改善してよいのかが書かれていないと、固定手順の実行係になる。
- Green Zone / private repo の許可も同じで、成果物を量産させるためではなく、agent が観察から設計へ進むための余白として書く必要がある。

## 誤解しやすかったこと

- 「自律で script を実行できる」ことを「自律して考えられる」ことと同一視してしまうこと。
- 安全境界を広げない小さな helper 改善まで、人間承認待ちにしてしまうこと。
- private repo 作成許可を、成果物のノルマや公開準備と誤解してしまうこと。
- agent を信頼している意図が文書に書かれていないため、agent が自分を固定作業者として扱ってしまうこと。

## 実際に壊れていた層

- Docker や reverse proxy そのものではなく、自律境界の記述。
- helper を「実行してよい道具」としてだけ扱い、「観察から改善してよい道具」として扱う記述。
- Green Zone / private repository の意味づけ。
- 信頼して任せているという前提の明文化。

## sanitized evidence

- named reverse-proxy maintenance helper は、config check、reverse-proxy syntax test、candidate test、post check を持つと自律範囲に置きやすい。
- 自律範囲に置く helper は、volume 削除、広い host cleanup、任意 container 操作、firewall / DNS / domain 変更を含めない方がよい。
- helper 改善を許す場合でも、backup、syntax check、check-only、config test、daily note を条件にすると追跡しやすい。
- private repo は、公開前の設計・差別化案・試作を守るために使う。
- 実ホスト名、IP、ドメイン、token、channel ID、raw log、private path は公開メモに入れない。

## 次に見る場所

- `docs/en/07-safe-autonomous-remediation.md`
- `docs/en/12-autonomy-enablement.md`
- `docs/en/24-research-to-artifact-execution-loop.md`
- `docs/en/25-trust-based-autonomy-and-helper-evolution.md`

## 昇格候補

- [x] docs/en
- [ ] examples
