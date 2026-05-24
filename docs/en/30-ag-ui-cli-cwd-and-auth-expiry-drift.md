# AG-UI CLI Working Directory And Auth Expiry Drift

An AG-UI dashboard can show several unrelated red cards at once when the
problem is not OpenClaw auth, Hermes, or the Codex bridge themselves.

One high-value failure pattern is a dashboard service whose current working
directory was removed or replaced while the process kept running. If the
dashboard starts CLIs without an explicit `cwd`, child process creation can fail
before the target CLI gets to run.

## Failure Shape

Typical dashboard errors:

```text
[openclaw] Could not start the CLI.
[openclaw] Reason: ENOENT: process.cwd failed with error no such file or directory,
the current working directory was likely removed without changing the working directory, uv_cwd
```

The same incident may also make Hermes, gateway, scheduler, npm, or Codex
bridge cards look broken because they are all launched from the same server
process.

This does not prove that auth, Hermes configuration, or the gateway is corrupt.
It proves that the dashboard's command runner could not establish a valid
working directory.

## Read-Only Checks

Start by checking the dashboard service boundary, not the auth store.

```bash
systemctl --user cat ag-ui.service
systemctl --user show ag-ui.service -p ActiveState -p SubState -p MainPID -p Environment
journalctl --user -u ag-ui.service -n 100 --no-pager
```

Then check whether the dashboard API still reports CLI-start failures after a
service restart. If the dashboard requires an action token, include it in the
local API request rather than debugging collectors through a 401 response.

Useful fields to inspect:

- OpenClaw gateway status and health errors
- OpenClaw auth `error` and `issues`
- Hermes cron or boundary errors
- Codex bridge package or npm dist-tag errors
- any literal `process.cwd`, `uv_cwd`, or `ENOENT` text

## Repair Pattern

Make command execution independent of the dashboard process's inherited cwd.

For application code, pass a stable `cwd` to every child process call:

```text
cwd: AGUI_COMMAND_CWD or HOME
```

For the user service, make the same expectation visible in the environment:

```ini
Environment=AGUI_COMMAND_CWD=/home/operator
WorkingDirectory=/home/operator/ag-ui-app
```

Then reload and restart the dashboard service:

```bash
systemctl --user daemon-reload
systemctl --user restart ag-ui.service
```

The stable cwd should be a durable directory such as the operator home, not a
temporary build output directory.

## OpenClaw Auth Expiry Drift

A second, related dashboard failure can appear after an OpenClaw status JSON
shape change.

The operational auth file may still contain expiry timestamps, while
`openclaw models status --json` reports OAuth profiles as display-oriented
`static` token profiles without `expiresAt` or `remainingMs`.

If a dashboard reads only the display JSON, the auth card can lose expiry
visibility even though the underlying auth profile still has an expiry.

The robust pattern is:

- read `openclaw models status --json` for model, provider, and route state
- use `auth.runtimeAuthRoutes[].authProvider` as the operational auth provider
- read the local `auth-profiles.json` as a fallback for `expires` or `expiresAt`
- normalize timestamp formats as milliseconds, seconds, or ISO strings
- redact profile identifiers before display
- never display token, refresh token, credential, channel, or account secrets

This matters because a model provider and an auth provider can differ. For
example, a model provider may be `openai` while the operational auth provider is
`openai-codex`.

## Auth Order Still Matters

Having one valid OAuth profile is not enough.

The production route can still use an expired profile if the auth order points
to stale `default` state:

```bash
openclaw models auth order get --provider openai-codex
```

If the order points to an expired profile and another valid profile exists, set
the order explicitly:

```bash
openclaw models auth order set --provider openai-codex openai-codex:<account>
```

Back up the auth state before changing it, and verify the order afterwards. If
the gateway itself was holding old auth state, restart the gateway and verify
the channel response path as described in
[Auth Profile And Gateway Restart](03-auth-profile-and-gateway-restart.md).

## Verification

The incident is resolved when the dashboard API and UI agree on these points:

- no `process.cwd`, `uv_cwd`, or CLI-start error remains
- OpenClaw gateway health is OK
- OpenClaw auth `error` is null and operational auth issues are empty
- the in-use auth provider is the runtime auth provider, not just the model
  provider
- the in-use profile has visible redacted expiry or static status
- Hermes cron and boundary cards have no command-runner error
- Codex bridge status has no command-runner or npm lookup error

Do not call the recovery complete merely because the service restarted. The
useful evidence is that each dashboard collector can run from a stable cwd and
that the production auth profile is the one actually in use.
