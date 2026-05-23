# 2026-05-23 post-update convergence and helper self-repair

## 概要

OpenClaw / Hermes を大幅更新した後は、update command と doctor だけで
「運用に戻った」と判定しない方がよい。

実運用では、更新後に config、SecretRef、plugin pin、allowlist、gateway
restart、heartbeat、Hermes の back-office health が少しずつずれる。これを
まとめて見る段階を post-update convergence として分けると、複数PC運用でも
復旧判断が安定する。

## 観測したこと

- official update や package update は、binary や依存関係を新しくする。
- doctor は、現在の状態に警告や不整合があるかを教える。
- それでも、secret の平文残り、plugin の未 pin、Discord / LINE / DM
  allowlist、reverse proxy / multi-user warning、gateway restart 待ち、
  heartbeat の長文化は別途収束させる必要がある。
- 一度 apply して restart しただけでは不十分で、最後に dry-run が no-op に
  なることを completion condition にした方がよい。
- OpenClaw 側の peer repair と Hermes 側の update / doctor / gateway /
  cron 確認は、同じ問題として混ぜない方が安全。

## Heartbeat サイズ問題

長い `HEARTBEAT.md` は、注入時のサイズ制限にかかると後半が失われる。

その場合、agent は重要な禁止事項、相談条件、自己修復条件、通知条件を読めて
いないのに、heartbeat が通ったように見えることがある。

運用上は次の形が安定する。

- `HEARTBEAT.md` は短い実行版にする。
- 長い背景、研究、runbook は別ファイルへ分離する。
- `HEARTBEAT_OK` は、通知・相談・変更・記録が不要な時だけ最終行単独で返す。
- `heartbeat last` だけで判断せず、実行ログ、skip 理由、注入サイズの警告も
  見る。

## Helper を固定しすぎない

今回の重要な知見は、修復 helper を「実行してよい」と書くだけでは足りない
ことだった。

OpenClaw や Hermes の仕様が変わると、以前の helper は stale になる。信頼済み
agent に運用を任せるなら、同じ安全境界の内側で helper 自体を直してよいことを
heartbeat に明記する必要がある。

安全な書き方は次のようなもの。

- helper の対象範囲は広げない。
- secret、実ID、実host名、raw log は出さない。
- 小さく patch する。
- syntax check / lint / dry-run を通す。
- apply 後に restart が必要なら restart する。
- 最後に no-op dry-run を確認する。
- 境界を広げる変更は proposal で止める。

## Role 分離

複数 agent が相互に直す場合、全員が全員を直せる形にすると責務が曖昧になる。

より安全なのは、役割を固定すること。

- control node は peer agents を修復する。
- updater peer は control node だけを更新・修復する。
- helper には role flag を持たせ、対象を role ごとに限定する。
- 完了条件は、対象ごとの validate、audit、doctor 分類、restart、no-op dry-run。

この形なら、人間が5台すべてに同じ手順を手で適用しなくても、どの agent が
どこまで面倒を見るかを説明できる。

## Hermes の扱い

Hermes は OpenClaw の peer repair helper に押し込まない方がよい。

OpenClaw の設定収束は OpenClaw の helper、Hermes の update / doctor /
gateway / cron / review artifact は Hermes 用の stack update helper に分ける。
ただし heartbeat には、Hermes helper が stale になった場合も同じ安全境界で
修正してよいことを明記する。

## 公開時の redaction

公開 repository に残す価値があるのは、private script や実値ではなく判断構造。

公開しないもの:

- token、secret、cookie、refresh token
- 実host名、SSH alias、IP、domain、email
- Discord / LINE / Telegram の ID
- raw production log
- private script の全文

公開してよいもの:

- update 後に何を見落としやすいか
- どの helper がどの責務を持つか
- 何をもって完了と見るか
- stale helper をどう安全に直すか
- heartbeat を短く保つ理由

## 昇格先

この daily note の再利用可能な部分は
`docs/en/27-post-update-convergence-and-helper-self-repair.md` に昇格した。
