# 2026-05-24 AG-UI cwd と Codex auth expiry drift

## 概要

- AG-UI dashboard の複数カードが同時に赤くなる事故は、OpenClaw / Hermes / Codex bridge が全部壊れたとは限らない。
- dashboard server が削除済み cwd を持ったまま CLI を子プロセス起動すると、`uv_cwd` で CLI 起動前に落ちる。
- OpenClaw の表示用 JSON から expiry が落ちた場合、dashboard は実 auth profile を fallback として読む必要がある。

## 観測したこと

- `OpenClaw Auth / Profile` に `process.cwd failed` / `uv_cwd` 系の CLI 起動エラーが出た。
- Hermes 運用台、OpenClaw Gateway、Codex bridge も同時にエラー表示になった。
- dashboard service は動いていたが、CLI 実行時の cwd が安定していなかった。
- `openclaw models status --json` は OAuth profile を `static` token のように返し、期限表示に必要な `expiresAt` / `remainingMs` が出ない場合がある。
- 一方で `auth-profiles.json` には `expires` が残っていた。
- model provider は `openai`、実運用 auth provider は `openai-codex` のように分かれることがある。
- 有効な profile が存在しても、auth order が期限切れの `default` を指すと実運用 profile にならない。

## 誤解しやすかったこと

- dashboard の複数カードが赤いことは、複数コンポーネントが同時に壊れた証拠ではない。
- `process.cwd failed` は auth store 破損ではなく、子プロセス起動境界の問題として見る。
- `openclaw models status --json` に期限が出ないことは、期限情報が実体から消えたことと同じではない。
- valid profile があることと、その profile が auth order で使われていることは別。

## 実際に壊れていた層

- AG-UI の CLI runner が cwd を明示しておらず、稼働中 process の cwd に依存していた。
- AG-UI の auth 表示が OpenClaw の表示用 JSON だけに依存していた。
- OpenClaw auth order が期限切れ profile を指しており、有効 profile が in-use になっていなかった。

## sanitized evidence

```text
[openclaw] Could not start the CLI.
[openclaw] Reason: ENOENT: process.cwd failed with error no such file or directory,
the current working directory was likely removed without changing the working directory, uv_cwd
```

```text
model provider: openai
runtime auth provider: openai-codex
auth order before: openai-codex:default
auth order after: openai-codex:<account>
```

実値、account、token、refresh token、path の詳細、dashboard action token は公開しない。

## 次に見る場所

- `systemctl --user cat ag-ui.service`
- `systemctl --user show ag-ui.service -p Environment -p MainPID`
- `journalctl --user -u ag-ui.service -n 100 --no-pager`
- dashboard API の `openClawAuth.error` / `openClawAuth.issues`
- dashboard API の Hermes / Codex bridge / gateway error
- `openclaw models status --json`
- `openclaw models auth order get --provider openai-codex`
- local auth profile の redaction 済み `expires` / `expiresAt`

## 復旧パターン

- AG-UI の child process 実行に stable cwd を渡す。
- user service に `AGUI_COMMAND_CWD=/home/operator` のような durable cwd を明示する。
- service を reload / restart して、古い稼働 process を残さない。
- dashboard は `runtimeAuthRoutes[].authProvider` を実運用 auth provider として見る。
- 表示用 JSON に期限がない場合、local auth profile の `expires` / `expiresAt` を fallback として読む。
- auth order が期限切れ profile を指す場合、有効な production profile へ明示的に切り替える。

## 昇格候補

- [x] docs/en
- [ ] examples
