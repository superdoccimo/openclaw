# 2026-05-25 サービス移行と heartbeat の正本境界

## 概要

- ある ingest 系サービスを旧バックエンドからローカルホストへ移した。
- 移行そのものより、OpenClaw が「旧サービスが消えた状態」を障害として扱わないようにする説明が重要だった。
- heartbeat には、現在の正本、意図して片付けた旧入口、まだ旧ホストに残る別サービスを分けて書く必要がある。
- 似た名前のサービスがある場合、片方だけ移したことを明記しないと、agent は復旧対象や SSH 確認先を取り違えやすい。

## 観測したこと

- 旧 backend directory、systemd unit、listening port、firewall allow、public reverse proxy route を順番に消すと、監視からは「service missing」「port closed」「public URL unavailable」と見える。
- これは移行完了後の正しい状態でも、旧ホスト側の agent には異常差分として見えやすい。
- ローカル heartbeat だけを直しても、旧ホスト側の agent が別の記憶や古い runbook を読む可能性がある。
- そのため、技術的な削除と同時に「これは障害ではなく、予定された後片付け」という短い告知文が必要だった。

## 誤解しやすかったこと

- `inactive` や `unit missing` は常に障害とは限らない。移行後なら正常な場合がある。
- public reverse proxy が到達不能になることも、公開入口を閉じたなら成功状態になる。
- 似た名前のサービスは、一方だけが移行済みで、もう一方は旧ホスト確認のまま残ることがある。
- heartbeat に「見に行かない」とだけ書くと命令に見える。agent 向けには「ここだけ見れば大丈夫」「必要な時だけ旧ホストで見てもらえると助かる」のような道案内の方が合う。

## 実際に壊れていた層

- アプリ本体ではなく、運用上の正本境界。
- reverse proxy や firewall だけではなく、OpenClaw が解釈する監視契約。
- 移行先 agent と移行元 agent の間で共有される migration note。
- service name が似ている時の用語境界。

## sanitized evidence

- `service-a` はローカルホスト上の unit と localhost API が正本になった。
- 旧バックエンド側の `service-a` directory、unit、public port、reverse proxy route は意図して削除された。
- `service-b` は名前が近いが別サービスで、旧バックエンド上の SSH 確認が残った。
- 旧公開 URL が失敗する、旧 unit が missing になる、旧 port が閉じている、という状態は `service-a` については復旧対象ではない。
- 実ホスト名、IP、ドメイン、private path、raw log は公開メモに入れない。

## 次に見る場所

- `docs/en/02-heartbeat-and-safety.md`
- `docs/en/08-remote-access-tunnels.md`
- `docs/en/10-maintenance-workflow.md`
- `docs/en/14-heartbeat-insight-policy.md`
- `docs/en/22-multi-pc-knowledge-sync.md`

## 昇格候補

- [ ] docs/en
- [ ] examples
