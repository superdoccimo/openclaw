# Hermes Review Auth Drift And Live Probes

Hermes weekly reviews can fail even when the visible status command still looks
healthy.

In a multi-agent deployment, Hermes is often a back-office reviewer while
OpenClaw owns the primary chat, approval, and provider identity. That split is
useful, but it creates a subtle failure class: the review scheduler may keep
running while the provider credential pool used by Hermes has drifted from the
credential state that OpenClaw or the operator recently refreshed.

## Failure Pattern

The symptom is usually quiet:

- the weekly review artifact is missing or stale
- the scheduler still exists
- a status command says the provider is logged in
- a doctor command reports unrelated warnings
- the dashboard shows process health, but not review freshness

The root cause may still be an invalidated or stale provider credential inside
the review path.

This is especially easy to miss after an operator has refreshed credentials in
one tool but another local profile continues to use an older credential pool.

## Misleading Signals

Do not treat these as enough evidence by themselves:

- `status` says the provider is logged in
- `doctor` reports only optional missing tools
- the cron job is active
- the main OpenClaw gateway is healthy
- the browser automation tool is unavailable

These signals are useful, but they are not proof that the scheduled review can
make a live model call and write the current review artifact.

## Better Checks

Use checks that prove the actual review path.

Recommended sequence:

1. Check the scheduler's last run status and next run time.
2. Check whether the expected review artifact was written for the current
   period.
3. Run a minimal live provider probe through the same Hermes provider profile.
4. Check the review job's recent output or logs for authentication failures.
5. Check whether any auth bridge or sync helper reports unchanged, refreshed,
   or skipped state without printing secrets.

A successful live probe is stronger than a local status line. A fresh review
artifact is stronger than an active cron entry.

## Optional Browser Warnings

Hermes doctor may warn that Playwright Chromium or browser tools are not
installed.

That warning matters only if the review workflow requires browser automation.
It should not be confused with the weekly text review path unless the job
actually depends on browser tools.

Classify doctor warnings:

| Warning class | Meaning |
| --- | --- |
| Provider auth not usable | Can block reviews and model calls |
| Missing browser runtime | Blocks browser tools, not plain text reviews |
| Missing optional API keys | Blocks those providers or tools only |
| Missing direct chat token | May be fine if OpenClaw owns chat delivery |

The important question is not "does doctor print warnings?" The important
question is "which warning blocks the review path in use?"

## Safe Remediation Boundary

If OpenClaw is the primary auth owner, Hermes should not become a second
untracked credential authority.

A safe remediation pattern is:

- keep provider credential values out of public notes and chat
- synchronize or refresh the Hermes provider state from the approved owner
  through a controlled local helper
- print only status classes, such as `unchanged`, `refreshed`, or `skipped`
- add the sync check before the scheduled review context is assembled
- verify with a live probe and a manual scheduled-review run
- record the incident as a redacted factory event for weekly review

Do not publish refresh tokens, cookies, auth files, command output containing
credential-bearing arguments, or private helper source.

## Review Factory Event

This failure class is a good candidate for the Hermes factory event loop.

The event should describe only the shape of the incident:

```json
{
  "source_type": "heartbeat",
  "severity": "warn",
  "action_required": false,
  "summary": "Hermes weekly review stopped after the review provider credential pool drifted from the primary OpenClaw/Codex auth state.",
  "proposed_action": "Draft a runbook for checking live review auth before weekly review runs.",
  "allowed_auto_actions": ["runbook", "weekly_append", "move_done"],
  "forbidden_actions": ["credential_access", "restart", "publish", "delete"]
}
```

The event is not a command to edit credentials. It is a reviewable memory item
that can become a draft runbook, a coding-agent request, or weekly context.

## Completion Criteria

Treat the recovery as complete only when these are true:

- the live provider probe succeeds
- the scheduled review job reports a successful run
- the expected review artifact is fresh
- the auth bridge helper is idempotent on a second run
- no credential values were printed into logs, chat, docs, or factory events
- optional doctor warnings are classified as blocking or non-blocking
- the finding is captured as a daily note or factory event

This turns a quiet missed review into a reusable operational pattern.

## Anti-Patterns

Avoid these shortcuts:

- trusting `status` without a live model probe
- treating all doctor warnings as blockers
- treating optional browser-tool warnings as review failures
- copying credential values into a second tool profile without an ownership
  model
- publishing private auth paths, raw logs, or helper code
- letting the review scheduler fail silently because the main OpenClaw gateway
  is healthy
