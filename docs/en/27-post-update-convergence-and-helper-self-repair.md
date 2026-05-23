# Post-Update Convergence And Helper Self-Repair

A successful update command is not the same thing as an operationally converged
OpenClaw deployment.

After a large OpenClaw or Hermes update, the system still needs a short
post-update convergence pass. That pass checks whether configuration, secrets,
plugins, allowlists, gateway state, heartbeat policy, and Hermes back-office
health all agree with the new runtime.

## Why Update Success Is Not Enough

An update command usually refreshes binaries, packages, or dependencies.

A doctor command usually reports visible inconsistencies.

Neither one guarantees that the whole multi-agent operating surface has
converged. In a long-lived deployment, drift often remains in adjacent layers:

- plaintext secrets left from older config shapes
- provider API keys still present beside SecretRef-based config
- plugins allowed but not pinned
- chat or direct-message allowlists missing after provider changes
- reverse-proxy or multi-user warnings that need classification
- gateway changes waiting for restart
- heartbeat files that grew too large for reliable injection
- Hermes review, cron, gateway, or profile state drifting independently

Treat these as a distinct phase: post-update convergence.

## Two Helper Layers

Keep normal update helpers separate from post-update repair helpers.

The normal update helper owns version movement:

- run the supported OpenClaw update path
- run the supported Hermes update path
- run doctor commands
- report package, binary, service, and profile health

The repair helper owns known local drift after the update:

- migrate legacy config fields to the current shape
- remove real-looking plaintext secrets from public config files
- require SecretRef or equivalent secret indirection
- pin allowed plugins
- repair chat allowlists when policy is explicit
- restart affected gateways after config writes
- verify that a second dry-run is a no-op

This separation keeps the repair helper from becoming an unofficial installer
or package manager.

## Role-Scoped Topology

In a multi-PC deployment, avoid giving every agent authority over every other
agent.

A safer shape is role scoped:

| Role | Responsibility |
| --- | --- |
| `OpenClaw-Control` | monitors and repairs peer agents |
| updater peer | updates and repairs `OpenClaw-Control` |
| peer agents | run their own local health checks and report evidence |
| Operator | approves boundary expansion, token rotation, and destructive work |

Repair helpers should accept an explicit role argument and derive their target
set from that role.

Good role behavior:

- a control role can repair peer agents, but not itself through the same path
- an updater role can repair the control node, but not all peers by accident
- unknown roles fail closed
- target expansion requires a reviewed change

## Heartbeat Must Stay Short

Long heartbeat files can fail in a subtle way: the heartbeat appears to run,
but the injected policy was truncated before the important part.

The execution heartbeat should stay short and point to separate runbooks for
background detail.

Recommended split:

- `HEARTBEAT.md`: short execution policy, notification rules, final-token rule,
  and the current safe helper boundary
- runbook file: long operational reasoning, examples, research notes, and
  troubleshooting history
- reference files: deep research, old heartbeat backups, and detailed field
  notes

The heartbeat should not rely on `heartbeat last` alone. Operators and agents
should also check execution logs, skip reasons, policy-injection warnings, and
whether the final token was produced under the intended conditions.

## Helper Self-Repair Permission

A repair helper will eventually become stale.

If the heartbeat says only "run this helper," a trusted agent may keep running a
tool that no longer matches the current OpenClaw or Hermes behavior. The
heartbeat should also say when the agent may improve the helper.

Safe self-repair permission looks like this:

```text
If the named helper no longer matches current doctor, audit, or status output,
the trusted agent may patch the helper inside the same safety boundary. Keep the
target scope unchanged, make the smallest useful change, run syntax checks and
dry-run first, apply only when the plan is clear, restart affected services when
needed, and finish with a no-op dry-run.
```

This is not permission to broaden authority.

The agent should stop at a proposal when the change would:

- add new target hosts or roles
- rotate or copy secrets
- edit reverse-proxy, DNS, firewall, or external exposure policy
- delete logs, sessions, volumes, or databases
- change chat allowlists without an explicit operator rule
- publish private scripts or raw production evidence

## Completion Criteria

Post-update convergence is complete only when evidence lines up across layers.

Useful completion checks:

- config validation passes
- secret audit has no plaintext or unresolved secret references
- security audit has no critical findings, and warnings are classified
- doctor warnings are either resolved or documented as known false positives
- gateway or service restart happened after config writes
- Hermes doctor, gateway, cron, and review paths are checked separately
- final repair dry-run reports no planned writes
- heartbeat is short enough to avoid truncation and still references the full
  runbook

For peer repair, the final no-op dry-run matters. It proves that the helper is
not repeatedly fighting regenerated config or misclassifying expected state as
drift.

## Handling Regenerated Config

Some systems regenerate placeholder or derived config on restart.

Do not treat every regenerated field as a security failure. Classify it:

- real-looking secrets in public config should be removed or moved to secret
  storage
- placeholders or short generated identifiers may be expected state
- shadowed references should be explained, not hidden
- doctor warnings should be compared with secret-audit and runtime evidence

The goal is convergence, not endless rewriting.

## Hermes Boundary

Hermes should be included in the post-update operating loop, but not merged into
the OpenClaw peer-repair helper.

Keep the boundaries clear:

- OpenClaw repair helper: OpenClaw config, secrets, plugins, allowlists,
  gateway restart, and peer dry-runs
- Hermes update helper: Hermes update check, doctor, gateway status, cron list,
  review artifact health, and profile diagnostics
- heartbeat policy: permission for trusted agents to patch either helper when
  the patch stays within the helper's existing scope

This prevents a single repair script from becoming responsible for every
system in the deployment.

## Redaction Rule

Public notes should preserve the operating pattern, not the private
environment.

Do not publish:

- tokens, refresh tokens, API keys, cookies, credentials, or private keys
- real host names, SSH aliases, IPs, domains, account names, or email addresses
- Discord, Telegram, LINE, or provider IDs
- raw production logs
- private helper source code

Publish:

- the failure class
- the layer that drifted
- the helper boundary
- the verification sequence
- the completion criteria
- the decision about what remains approval-first

## Practical Rule

After a large update, ask three separate questions:

```text
Is the software updated?
Is the operating state converged?
Can the trusted agent repair the helper if this pattern changes again?
```

Only the second and third questions turn a one-time manual recovery into a
repeatable multi-agent operation.
