# 2026-05-29 Codex App Server と browser tooling の更新境界

## 概要

- 複数ホストで Codex CLI、Codex App Server、OpenClaw bundled Codex、Hermes browser tools、Playwright の実体を確認した。
- `codex update` が全ての Codex App Server を更新するわけではなかった。
- Hermes doctor の browser tooling 警告は、依存が未導入なのか、doctor を実行した PATH が違うだけなのかを分ける必要があった。
- Playwright は用途別に導入先が分かれるため、Crawl4AI 用と Hermes browser tools 用を同じものとして扱わない方がよい。

## 観測したこと

- global Codex CLI は最新でも、OpenClaw bundled app-server が別の package tree と embedded Codex binary で動いている場合がある。
- standalone Codex App Server と OpenClaw bundled Codex App Server が同じホスト上で同時に起動している場合がある。
- `pgrep` の process path を見ないと、どの app-server がどの更新経路に属するか判断できない。
- 非ログイン SSH の shell では Node.js が見えず、Hermes doctor が `Node.js not found` と出る場合がある。
- Hermes gateway service の `Environment=PATH=...` に合わせて doctor を実行すると、Node.js / agent-browser / Playwright Chromium の判定が変わる場合がある。
- Playwright の npm package が見えることと、必要な Chromium browser cache が入っていることは別の確認だった。

## 誤解しやすかったこと

- `codex --version` が最新なら、Codex App Server も最新だとは限らない。
- OpenClaw bundled `@openclaw/codex` が最新でも、その内部の `@openai/codex` binary が global CLI と同じとは限らない。
- Hermes doctor の `Node.js not found` は、常に未導入を意味するわけではない。実行環境の PATH 差分で起きることがある。
- Playwright は1つの共有資産ではない。Crawl4AI 側、Hermes browser tools 側、dashboard / adapter 側で導入先が違う。
- `npx playwright --version` だけでは browser engine 導入済みの証拠にならない。`~/.cache/ms-playwright` や doctor の結果も見る必要がある。

## 実際に壊れていた層

- Codex 本体ではなく、Codex App Server の更新経路の取り違え。
- Hermes 本体ではなく、doctor を実行する shell と gateway service の PATH 境界。
- Playwright package ではなく、Hermes が使う Chromium browser engine の有無。
- OpenClaw / Hermes update と、追加 browser tooling の週次確認が混ざっていた運用メモ。

## sanitized evidence

- host A では global Codex CLI は最新だったが、OpenClaw bundled app-server は別 package tree から起動していた。
- host B では standalone Codex App Server と OpenClaw bundled Codex App Server が同時に見えた。
- host C では service PATH に合わせると Hermes doctor の Node.js / agent-browser 判定が通ったが、Chromium browser engine は未導入だった。
- host D では service PATH に合わせると Node.js / agent-browser / Playwright Chromium が通った。
- private host name、SSH alias、absolute local path、raw process log、token、channel ID は載せない。

## 次に見る場所

- `docs/en/06-node-wrapper-alignment.md`
- `docs/en/18-browser-tooling-and-remote-coding-agents.md`
- `docs/en/22-multi-pc-knowledge-sync.md`
- `docs/en/27-post-update-convergence-and-helper-self-repair.md`

## 昇格候補

- [x] docs/en
- [ ] examples
