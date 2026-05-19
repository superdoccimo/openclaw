# Research To Artifact Execution Loop

Research agents are useful only when their findings can become durable
artifacts. A multi-agent OpenClaw deployment should not stop at "one agent
found useful material." It needs an explicit path from source discovery to
source pack, ticket, draft, review, and publication.

This pattern is especially important when one role collects research and
another role acts as a secretary, reviewer, or productizing agent.

## Problem

A common failure mode looks like this:

```text
research agent gathers sources
  -> files appear in a shared place
  -> assistant agent has a vague role prompt
  -> heartbeat says nothing urgent
  -> no NotebookLM source pack, repository draft, issue, or proposal appears
```

The misleading interpretation is that the assistant agent is lazy or broken.
Often the real problem is that no concrete output contract exists.

An assistant cannot reliably infer these choices from a broad role description:

- where new research appears
- how to detect changed research
- what output should be created first
- which repository should receive the work
- whether the repository is private or public
- which actions require human approval
- what counts as done

If those details are not written down, the system may have live gateways,
healthy heartbeats, and current dashboards while still producing no artifacts.

## Pattern

Use an explicit research-to-artifact loop:

```text
OpenClaw-Research
  -> sanitized source inbox or source pack
  -> change check against processed state
OpenClaw-Consult
  -> duty desk ticket
  -> concrete artifact plan
Hermes back-office
  -> scheduled review snapshot
  -> stale item and proposal review
Operator
  -> approval for publication, push, release, or external execution
```

The assistant role should pull from a defined inbox and produce a defined
artifact. Do not rely only on another agent remembering to send a chat message.

Good first outputs:

- NotebookLM source pack manifest
- private repository draft
- Markdown proposal
- issue draft
- duty desk ticket
- sanitized public field note
- latest review snapshot for the dashboard

## Write The Output Contract

The assistant role needs a small, direct contract.

Useful fields:

```text
input:
  source inbox location
  accepted source formats
  change detection method
  processed-state ledger

output:
  first artifact type
  destination
  private-by-default or public-by-default
  stable latest filename
  review status

approval:
  publish
  push
  release
  service restart
  credential or auth change
  external messaging change
```

This contract belongs in a runbook or role document. The heartbeat prompt should
reference it briefly, not copy the entire runbook.

## Change Detection

Do not require the assistant to SSH into the research host if the research
artifacts are already synchronized into a shared folder or drive.

A safer default is:

```text
shared source inbox
  -> list files
  -> compare with processed ledger
  -> open duty desk ticket for new or changed items
  -> generate artifact draft
  -> write latest review snapshot
```

Any sync tool can provide this layer. The important part is not the specific
tool; it is that the assistant has a read-only way to see whether new material
exists and a local ledger that records what has already been processed.

Avoid timestamp-only evidence. Dashboards and other agents should have a stable
`latest` artifact to read, even when timestamped historical files are also kept.

## NotebookLM Boundary

NotebookLM is a useful consumer for prepared source packs, but it should not be
the only place where the operational state exists.

Keep these as separate artifacts:

- source pack files
- upload manifest
- upload health or CLI adapter result
- human review notes
- generated summary or proposal
- publication decision

If a browser UI action is brittle, keep it operator-owned until the automation
is proven. The reusable value is the source pack and manifest, not a hidden
browser session that only works once.

## Private Repository Default

When research is being turned into software, use a private repository by
default until the operator has reviewed the redaction and publication boundary.

The assistant can still prepare useful work:

- create a private draft repository
- write the README and architecture note
- create issues from duty desk tickets
- prepare a public-safe field note in a separate docs repository
- leave the release or public visibility change for human approval

This is different from blocking all progress. It lets the agent produce
reviewable artifacts without silently publishing private context.

## Heartbeat Implications

Heartbeat should answer whether the loop is alive, not paste the full workflow.

Useful heartbeat checks:

```text
source inbox has unprocessed changes
duty desk has open research tickets
latest source-pack manifest is stale
latest Hermes review snapshot is stale
last artifact proposal is waiting for human review
publication decision is blocked
```

Use a moderate cadence for these checks. For many deployments, every 30 to 60
minutes is enough. A heavier loop should be moved into a scheduled review job
that writes local artifacts for the heartbeat and dashboard to read.

Also separate local health from outbound notification. A heartbeat command can
run successfully while no message is sent because the notification target is
unset, alerts are disabled, quiet hours are active, or there is no actionable
content. Inspect the heartbeat result reason before treating silence as success.

## Dashboard Implications

The dashboard should show artifact freshness, not only process liveness.

Useful fields:

- latest source inbox scan
- unprocessed source count
- latest source-pack manifest
- latest duty desk ticket
- latest Hermes review snapshot
- latest proposal draft
- oldest item waiting for review
- last publication or push approval

This makes "the assistant is idle" a measurable state:

```text
idle because there is no new source material
idle because the inbox scan is stale
idle because all work is waiting for approval
idle because no output contract exists
```

Each state has a different fix.

## Verification

A healthy rollout can be checked without publishing anything:

```text
add harmless source note to the research inbox
run or wait for the source scan
verify a duty desk ticket or draft appears
verify a stable latest artifact is written
verify the dashboard shows the new artifact
verify risky actions remain human-review
verify no secret, host, IP, token, channel ID, or private path appears
```

Useful command categories:

```text
OpenClaw status
heartbeat config
last heartbeat result with skip reason
shared inbox file listing
processed-state ledger
Hermes cron list
latest review artifact
dashboard API payload
git diff before publication
redaction scan before commit
```

The exact commands will differ by deployment. Public documentation should record
the evidence type and safety boundary, not the private command output.

## Practical Rule

Do not define an assistant role only as "secretary" or "developer."

Define the inbox, change detector, first artifact, destination, review state,
and approval boundary. Then the assistant can turn research into something the
operator can inspect, improve, and eventually publish.
