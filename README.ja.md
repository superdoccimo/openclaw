# openclaw 日本語概要

このリポジトリは、複数の OpenClaw を長期運用するための非公式フィールドノートです。

OpenClaw 本体のインストール手順ではありません。gateway、heartbeat、auth profile、AG-UI dashboard、systemd、SSH 監視、Hermes / OH 連携、browser tool、安全な自律修正、cross-agent consultation、daily-log / research log など、実運用で壊れやすい部分を整理します。

複数PCから同じ repo に知見を書く場合は、ローカル clone で `fetch` して差分を見てから追記する運用を重視します。PC固有の `.codex/skills` はそのまま公開せず、判断構造だけを docs / daily note に抽象化します。

正式な本体ドキュメントは英語です。

- 英語の入口: [README.md](README.md)
- 英語の安定docs: [docs/en/](docs/en/)
- 日本語の概要: [docs/ja/](docs/ja/)
- 日々の日本語メモ: [daily/ja/](daily/ja/)

## 公式 docs との関係

OpenClaw 本体の仕様、install、command syntax、正式な config は公式 docs を正とします。

このリポジトリは、公式 docs の代替ではありません。
複数 OpenClaw を実際に動かした時に起きる、auth、gateway、AG-UI dashboard、heartbeat、systemd、Node wrapper、remote access、redaction などの切り分け知見を残す場所です。
Hermes に browser tool を足せる場合でも、それが Hermes 本体に同梱されているのか、npm package や Camofox のような browser provider として追加されたものなのか、PATH や Node wrapper がどこを向いているのかを分けて確認します。Codex も同様に、global CLI、standalone app-server、OpenClaw bundled app-server の更新経路を分けて扱います。
RustDesk、VNC、noVNC のような remote desktop は人間がログイン状態を作る入口であり、browser provider は agent が evidence を取る入口です。この2つを同じ権限として扱わないことも大事です。
Hermes や review queue から coding agent へつなぐ場合も、いきなり production を変更するのではなく、sanitized request から Markdown proposal を作るだけの proposal-only lab として扱うと安全に知見を増やせます。
NotebookLM のような厳格な Google 系 UI は、browser automation で全部触ろうとするより、source pack を作って CLI adapter で投入し、生成 button や最終判断は人間が担当する方が安定します。
他 agent からの未解決相談は、会話だけで流さず duty desk ticket bridge に落とすと、risk、status、handoff、human-review の境界を残せます。heartbeat には長い手順を書かず、短い参照だけを置く方が安全です。
Hermes は OpenClaw と同じ chat gateway を奪い合うのではなく、まず review、memory、kanban、proposal、weekly review material を作る back-office として使うと境界が明確になります。OpenClaw が通知・chat を担当し、Hermes が local artifact を作り、dashboard がそれを見せる形なら、外部通知を増やさずに連携の価値を確認できます。
この時、手元の shell に chat token が残っていると Hermes の手動 status だけが configured に見えることがあります。config file、user service environment、ambient shell environment を分けて見ると、OpenClaw と Hermes が本当に同じ gateway を奪い合っているのか、診断環境だけの false positive なのかを切り分けられます。
研究担当が集めた資料は、assistant 側に source inbox、差分確認、ticket 化、最初の成果物、private / public 境界が定義されていないと止まります。共有 folder や drive に同期された資料を、NotebookLM source pack、private repo draft、proposal、public-safe note へ変換する research-to-artifact loop として書いておくと、agent が「何を作れば完了か」を判断しやすくなります。
自律 agent に許可済み script を実行させるだけでは、ただの固定作業者になりやすいです。信頼して任せるなら、named helper を安全境界の内側で改善してよいこと、private repo を設計と思考の場所として使ってよいことも明文化します。agent が routine work をするだけでなく、routine work を安全でレビューしやすい形へ設計し直せることが重要です。
Hermes は改善案を隠れて自動適用する係にするより、OpenClaw の失敗や警告を redaction 済み event として受け取り、skill / runbook / coding-agent request の draft を作り、AG-UI で人間が採用候補・要修正・却下を付ける review-control loop にした方が実運用で強いです。process が動いていることではなく、draft と判断ログと weekly context が見えることを完成条件にします。
大幅 update 後は、update command と doctor だけで完了と見ない方が安全です。SecretRef、plugin pin、allowlist、gateway restart、heartbeat の短文化、peer repair、Hermes の doctor / gateway / cron を post-update convergence として分け、最後に no-op dry-run を確認します。helper が仕様変更で stale になった場合は、信頼済み agent が同じ安全境界の内側で helper を小さく修正してよいことも heartbeat に明記します。
Headroom のような圧縮レイヤーを入れる時も同じです。圧縮ログを真実の置き換えにせず、生ログを最終証拠、Protected evidence を落とせない証拠、`raw_required` を生ログ確認フラグとして扱い、その方針を heartbeat と AG-UI dashboard の両方で見えるようにします。
Hermes の weekly review が出ない時は、`status` の logged-in 表示だけでは足りません。cron の last run、review artifact の鮮度、同じ provider profile での live probe、auth bridge helper の idempotent な状態報告を合わせて確認します。`doctor` の Playwright Chromium 警告は browser tool 用であり、plain text の weekly review 停止原因とは分けて扱います。
AG-UI dashboard の複数カードが同時に赤くなる時は、OpenClaw、Hermes、Codex bridge が全部壊れたと見る前に、dashboard server の cwd と子プロセス起動境界を確認します。`process.cwd failed` / `uv_cwd` は CLI 起動前の失敗であり、auth store 破損とは限りません。また、OpenClaw の表示用 status JSON から expiry が落ちる場合は、local auth profile の `expires` / `expiresAt` fallback と `runtimeAuthRoutes[].authProvider`、auth order の実運用 profile を分けて見る必要があります。

公開版で残すべきなのは、private script や実値ではなく、判断構造です。
watch error も同じで、通知や dashboard 表示だけで終わらせず、heartbeat が一次切り分けへ進める形を残します。
`events.json` の error も、過去履歴と未解決アラートを分けて扱います。復旧済みの古い error を dashboard の赤表示として残し続けると、正常な復旧が失敗に見えてしまいます。
remote coding agent は便利ですが、接続先ホスト上で shell command を実行できるため、`shutdown` / `reboot` / `poweroff` / `halt` のような host-control command は通常の修正作業とは別の安全境界として扱います。
「どの層を疑うか」「何を evidence とするか」「どこから rollback できるか」「何を公開してはいけないか」を残すだけでも十分価値があります。

## 方針

完全な日英二重管理はしません。

英語を canonical docs とし、日本語は入口、要約、日々の運用メモを中心にします。安定した知見だけ、必要に応じて日本語側にも要約します。

## 公開名

個人用の OpenClaw 名は公開版では使いません。

| 公開名 | 役割 |
| --- | --- |
| `OpenClaw-Control` | 管制塔、生活運用、相互監視、dashboard |
| `OpenClaw-A` | domain-specific agent |
| `OpenClaw-Security` | security monitoring agent |
| `OpenClaw-Research` | OSS 調査、仕様変更追跡 |
| `OpenClaw-Consult` | 技術横断の相談、browser 証拠、safe handoff |
| `Operator` | 人間の運用者 |
