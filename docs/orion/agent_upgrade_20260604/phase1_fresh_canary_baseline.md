# Phase 1 — Fresh Canary Baseline (2026-06-04)

## Canary Checkout
- Path: `/home/orion/.hermes/hermes-agent-canary-upgrade-20260604`
- Branch: `codex/agent-upgrade-phase1-20260604`
- Upstream source: `https://github.com/NousResearch/hermes-agent.git`
- Fork remote for PRs: `https://github.com/Brecht-H/hermes-agent.git`
- Commit: `bd12b3c2321b591d6c924ee9b62b52667a314dd0`
- Describe: `v2026.5.29-692-gbd12b3c23`

## Isolated Runtime
- `HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604`
- Copied config: `/home/orion/.hermes-canary-runtime-upgrade-20260604/config.yaml`
- Copied config version: `23`
- Canary venv: `/home/orion/.hermes/hermes-agent-canary-upgrade-20260604/.venv`

## Baseline Verification
Command:

```bash
cd /home/orion/.hermes/hermes-agent-canary-upgrade-20260604
HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604 .venv/bin/hermes --version
```

Output:

```text
Hermes Agent v0.15.1 (2026.5.29)
Project: /home/orion/.hermes/hermes-agent-canary-upgrade-20260604
Python: 3.12.3
OpenAI SDK: 2.24.0
Update available: 5 commits behind — run 'hermes update'
```

Upstream fetch check immediately after this output showed `HEAD...upstream/main` as `0 0`, so the update notice is not evidence that this canary checkout is behind `upstream/main`.

## Live Runtime Isolation Evidence
The live config was hashed before and after the canary version command.

```text
live_config_sha_before=fd189cd65788d6786aa608efcbcf85b7e27b26ef58d2673c395001bd268491bf
live_config_sha_after=fd189cd65788d6786aa608efcbcf85b7e27b26ef58d2673c395001bd268491bf
live_config_mtime_before=1779078765
live_config_mtime_after=1779078765
```

No live agent, gateway, dashboard, or live runtime file was restarted or modified.

## How To Run Isolated Canary Commands
Always set `HERMES_HOME` explicitly and use the canary venv binary:

```bash
cd /home/orion/.hermes/hermes-agent-canary-upgrade-20260604
HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604   .venv/bin/hermes <command>
```
