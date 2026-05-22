# Hermes Factory Review-Control Loop

Hermes becomes much more useful in an OpenClaw deployment when it is treated as
an improvement factory with a visible review loop, not as another hidden
autonomous executor.

The practical pattern is:

```text
OpenClaw job, heartbeat, or maintenance wrapper
  -> normalized and redacted event
  -> Hermes factory inbox
  -> draft skill, runbook, or coding-agent request
  -> AG-UI evidence and review state
  -> Operator marks candidate, needs changes, rejected, or accepted
  -> weekly context preserves decisions and unresolved work
```

This lets Hermes use its strengths: memory, summarization, pattern recognition,
proposal writing, and weekly review preparation. OpenClaw remains the operating
surface for chat, notification, approval, and execution.

## Problem

Hermes can generate useful improvements while still being operationally useless
if the output is invisible.

Common partial states:

- failures are logged, but nothing emits them into a reviewable inbox
- Hermes writes drafts, but the dashboard cannot see them
- review artifacts exist, but there is no human decision state
- authentication fails in the back-office profile, but the operator only sees a
  stale dashboard
- generated skills or runbooks are mixed with Git-managed files and become hard
  to review
- raw logs are passed into the LLM path before redaction

The result is an agent that appears clever during a manual session but does not
produce a reliable operating loop.

## Recommended Boundary

Use Hermes as a back-office improvement worker:

| Layer | Responsibility |
| --- | --- |
| OpenClaw | chat, notifications, approval, command execution, primary auth owner |
| Emitters and wrappers | convert failures and warnings into normalized events |
| Hermes factory | analyze events and draft improvement artifacts |
| AG-UI dashboard | show factory health, drafts, guard checks, and review state |
| Operator | accept, reject, request changes, and decide what becomes production |

The important rule is that Hermes may draft operational changes, but it should
not silently apply them to production.

## Event Intake Contract

An improvement factory needs an explicit intake format.

Each event should carry enough structure for triage:

- stable event id
- source system
- source component or job name
- summary
- severity or priority
- risk class
- observed timestamp
- redacted evidence
- allowed output types, such as runbook draft, skill draft, or coding-agent
  request

Emitters can be thin wrappers around existing jobs. A systemd oneshot, cron
task, heartbeat script, or maintenance command can run normally on success and
only emit a factory event on failure or repeated warning.

This is better than asking Hermes to scrape arbitrary logs. The wrapper knows
the command boundary, exit status, stderr sample, and safe metadata. The
factory receives a stable event rather than a private terminal transcript.

## Redaction Before LLM Processing

Redaction belongs before the event reaches Hermes.

Do not rely on the model or review prompt to ignore secrets. Normalize first,
then redact, then enqueue.

Redact or replace:

- tokens, refresh tokens, API keys, cookies, and authorization headers
- private domains, email addresses, SSH aliases, and account identifiers
- raw process arguments when they may contain credentials
- full log lines that include private URLs or credential-bearing headers

The public artifact should preserve the shape of the failure, not the private
values that made the failure easy to diagnose once.

## Replay Fixtures

The factory should have a replay path before it is trusted in production.

Keep a small set of sanitized historical events:

- auth invalidated
- gateway timeout
- stale dashboard evidence
- maintenance command failure
- redaction candidate in raw evidence

Manual replay proves that normalization, redaction, inbox routing, draft
generation, dashboard display, and review recording are connected. Without
fixtures, the first real incident becomes the integration test.

## Profile And Credential Ownership

Do not create two independent credential truths unless there is a deliberate
reason.

If OpenClaw owns the production provider identity, a Hermes factory profile can
derive the minimal usable provider state from that owner or from a controlled
service credential. Avoid copying long-lived refresh tokens or cookies into the
factory profile.

The dashboard should expose credential-ownership health without printing
credential values:

- primary auth owner exists
- factory profile can call the provider
- bridge or sync last succeeded
- last failure class, such as invalidated token or missing profile

This prevents a back-office 401 from looking like a broken improvement engine.

## Curator, Drafts, And Git

Hermes-style memory or curator features are useful, but they should not freely
rewrite Git-managed draft paths.

Separate these paths:

- generated draft skills
- generated runbooks
- generated coding-agent requests
- weekly review context
- stable published docs

Generated drafts should remain reviewable artifacts until a human or trusted
publish workflow promotes them. Disable curator cleanup for Git-managed draft
directories, or make the curator read-only for those paths.

This keeps the factory from solving a memory hygiene problem by creating a Git
review problem.

## AG-UI As The Control Plane

The dashboard should not only say "Hermes is running." It should show whether
the factory is doing useful, reviewable work.

Useful fields:

- factory inbox counts by state
- recent new, done, and error events
- last processor check
- stale processor warning
- auth bridge health
- redaction and profile separation guard checks
- draft bundle count
- draft kind, such as skill, runbook, or coding-agent request
- review state count
- latest weekly context artifact

Dashboard actions should append decisions rather than directly editing the
generated artifact:

```text
candidate
needs_changes
rejected
accepted
cleared
```

An append-only decision log is enough for the first useful version:

```json
{"draftId":"example","status":"candidate","decidedAt":"<timestamp>","source":"ag-ui"}
```

The valuable part is not a complex workflow engine. The valuable part is that a
human decision becomes durable evidence and can be included in the next weekly
review context.

## Weekly Review Context

Hermes becomes stronger when it can review its own pipeline.

A weekly context file should summarize:

- processed factory events
- unresolved inbox errors
- stale or repeated failure classes
- generated draft counts
- human review decisions
- rejected or needs-changes drafts
- candidate items waiting for promotion

This turns one-off proposals into a memory loop. The operator can ask "what did
the factory learn this week?" without reading every raw event.

## Completion Criteria

Consider the integration operational only when these checks pass:

- a replay event reaches the inbox and produces a visible draft
- the dashboard shows the draft without shell access
- a human can mark the draft candidate, needs changes, or rejected
- the decision is written to an append-only log
- the weekly context includes recent events and decisions
- redaction runs before Hermes reads evidence
- factory auth failure is visible as its own health signal
- generated drafts are separate from stable docs
- curator cannot rewrite protected draft or publication paths
- no production command is executed solely because Hermes proposed it

Until those are true, Hermes may be installed, but its operational advantage is
not fully connected.

## Anti-Patterns

Avoid these shortcuts:

- letting Hermes and OpenClaw own the same chat gateway identity
- using raw production logs as factory input
- treating generated Markdown as automatically accepted maintenance policy
- hiding factory failures because the main OpenClaw gateway is healthy
- making the dashboard show only process status instead of reviewable evidence
- allowing memory cleanup to rewrite Git-managed drafts
- copying refresh tokens into a helper profile just to avoid a visible auth
  bridge

The strongest pattern is conservative: Hermes proposes and remembers; OpenClaw
notifies and executes; AG-UI shows the work; the operator decides what becomes
real.
