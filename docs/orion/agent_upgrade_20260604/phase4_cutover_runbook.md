# Phase 4 - Post-Vacation Live Cutover Runbook (DO NOT EXECUTE DURING VACATION)

Date written: 2026-06-04
Branch: `codex/agent-upgrade-phase4-cutover-runbook-20260604`
Canary checkout used for proof: `/home/orion/.hermes/hermes-agent-canary-upgrade-20260604`
Canary runtime used for proof: `/home/orion/.hermes-canary-runtime-upgrade-20260604`
Verified upstream code commit: `bd12b3c2321b591d6c924ee9b62b52667a314dd0`

This is a runbook only. Do not execute live cutover before Allaert returns.

## Ground Rules

- Do not run `doctor --fix` during the cutover.
- Do not change paper-trading services or trader repos.
- Do not change dashboard bind mode as part of this cutover. Current live override runs dashboard on `127.0.0.1:9119` with `-p daily`.
- Stop if the target code contains non-doc changes beyond the verified canary commit. Re-run the canary phases instead of cutting over unverified code.
- Migrate both active agent configs:
  - Default config: `/home/orion/.hermes/config.yaml` was v23 during audit.
  - Daily profile config: `/home/orion/.hermes/profiles/daily/config.yaml` was v24 during Phase 4 read-only check and is used by `hermes-dashboard.service`.

## Services In Scope

Read-only unit inspection on 2026-06-04 showed:

```text
hermes-gateway.service   active/running   WorkingDirectory=/home/orion/.hermes/hermes-agent
hermes-dashboard.service active/running   ExecStart=/home/orion/.hermes/hermes-agent/venv/bin/python3 /home/orion/.hermes/hermes-agent/hermes -p daily dashboard --host 127.0.0.1 --port 9119 --no-open
```

Only these two services are in scope for agent cutover.

## Phase PR Stack

- Phase 1 fresh canary baseline: https://github.com/Brecht-H/hermes-agent/pull/6
- Phase 2 config migration proof: https://github.com/Brecht-H/hermes-agent/pull/7
- Phase 3 feature verification: https://github.com/Brecht-H/hermes-agent/pull/8
- Phase 4 runbook: this branch/PR

Admin-merge these first, or explicitly pin the live target to the verified canary code commit above.

## 0. Operator Setup

Run as `orion` unless a command explicitly needs `sudo systemctl`.

```bash
set -euo pipefail

LIVE_HOME=/home/orion/.hermes
LIVE_REPO=/home/orion/.hermes/hermes-agent
BACKUP_ROOT=/home/orion/hermes-plan/agent_cutover_backups
TS=$(date -u +%Y%m%dT%H%M%SZ)
BACKUP=$BACKUP_ROOT/$TS
AUDITED_UPSTREAM_SHA=bd12b3c2321b591d6c924ee9b62b52667a314dd0
TARGET_REF=origin/main

mkdir -p "$BACKUP"
CUTOVER_STARTED=$(date -u --iso-8601=seconds)
```

## 1. Preflight And Backup

Capture live state before changing anything.

```bash
cd "$LIVE_REPO"

git status --short --branch | tee "$BACKUP/git-status.before.txt"
git rev-parse HEAD | tee "$BACKUP/git-head.before.txt"
git remote -v | tee "$BACKUP/git-remotes.before.txt"

systemctl is-active hermes-gateway.service | tee "$BACKUP/gateway.active.before.txt"
systemctl is-active hermes-dashboard.service | tee "$BACKUP/dashboard.active.before.txt"

python3 - <<'PY' | tee "$BACKUP/config-versions.before.txt"
from pathlib import Path
import yaml
paths = [
    Path('/home/orion/.hermes/config.yaml'),
    Path('/home/orion/.hermes/profiles/daily/config.yaml'),
]
for p in paths:
    data = yaml.safe_load(p.read_text()) or {}
    print(f'{p}: _config_version={data.get("_config_version")!r}')
PY

cp -a "$LIVE_HOME/config.yaml" "$BACKUP/config.default.before.yaml"
cp -a "$LIVE_HOME/profiles/daily/config.yaml" "$BACKUP/config.daily.before.yaml"
[ -f "$LIVE_HOME/.env" ] && cp -a "$LIVE_HOME/.env" "$BACKUP/env.before" || true

# Whole-runtime copy for forensic rollback reference. This intentionally does
# not use --delete during restore; restore individual files unless catastrophic.
rsync -aH "$LIVE_HOME/" "$BACKUP/hermes-home.snapshot/"

# Preserve current venv exactly before dependency changes.
cp -a "$LIVE_REPO/venv" "$BACKUP/venv.before"
```

Abort if either active service was not healthy before the cutover; do not hide a pre-existing failure inside the upgrade.

## 2. Target-Ref Gate

Fetch but do not merge until the target has been checked against canary proof.

```bash
cd "$LIVE_REPO"
git fetch --prune origin upstream
TARGET_SHA=$(git rev-parse "$TARGET_REF^{commit}")
echo "$TARGET_SHA" | tee "$BACKUP/target-sha.txt"

# The audited upstream code must be an ancestor of the selected target.
git merge-base --is-ancestor "$AUDITED_UPSTREAM_SHA" "$TARGET_SHA"

# Only docs/orion/agent_upgrade_20260604 may differ beyond the audited code.
NON_DOC_DELTA=$(git diff --name-only "$AUDITED_UPSTREAM_SHA..$TARGET_SHA" -- . ':(exclude)docs/orion/agent_upgrade_20260604' || true)
if [ -n "$NON_DOC_DELTA" ]; then
  echo "Target contains unverified non-doc changes after audited canary commit:" >&2
  echo "$NON_DOC_DELTA" >&2
  echo "STOP: refresh canary and rerun Phase 2/3 before live cutover." >&2
  exit 1
fi
```

If this gate fails, stop. Do not cut over to code newer than the verified canary.

## 3. Downtime Window Begins

Stop only the live agent gateway/dashboard services.

```bash
sudo systemctl stop hermes-dashboard.service
sudo systemctl stop hermes-gateway.service

systemctl is-active hermes-dashboard.service || true
systemctl is-active hermes-gateway.service || true
```

## 4. Swap Live Checkout

Fast-forward only. Do not hard-reset over local changes.

```bash
cd "$LIVE_REPO"

if [ -n "$(git status --porcelain --untracked-files=no)" ]; then
  echo "Tracked live repo changes exist. STOP and inspect $BACKUP/git-status.before.txt" >&2
  exit 1
fi

git checkout main
git merge --ff-only "$TARGET_SHA"
git rev-parse HEAD | tee "$BACKUP/git-head.after-merge.txt"
```

If `git merge --ff-only` fails, stop and decide manually. Do not use `git reset --hard` unless the rollback path has explicitly been chosen.

## 5. Rebuild Live Venv

Create a clean venv in the service's expected `venv/` path. The previous venv is already copied to `$BACKUP/venv.before`.

```bash
cd "$LIVE_REPO"
rm -rf venv
python3 -m venv venv
venv/bin/python3 -m pip install --upgrade pip setuptools wheel
venv/bin/python3 -m pip install -e '.[dev,web,mcp,messaging]'  # dev provides ruff for the cutover gate
venv/bin/python3 "$LIVE_REPO/hermes" --version | tee "$BACKUP/hermes-version.after-venv.txt"
```

## 6. Compile And Lint Gate

Use the same narrow code paths proven in canary.

```bash
cd "$LIVE_REPO"
HERMES_HOME="$LIVE_HOME" HOME=/home/orion \
venv/bin/python3 -m py_compile \
  hermes_cli/model_switch.py \
  hermes_cli/config.py \
  hermes_cli/web_server.py \
  hermes_cli/curator.py \
  gateway/run.py \
  gateway/stream_events.py \
  gateway/stream_consumer.py

venv/bin/ruff check \
  hermes_cli/model_switch.py \
  hermes_cli/config.py \
  hermes_cli/web_server.py \
  hermes_cli/curator.py \
  gateway/run.py \
  gateway/stream_events.py \
  gateway/stream_consumer.py
```

If this fails, rollback before starting services.

## 7. Migrate Configs

Migrate both the default runtime config and the `daily` profile config.

```bash
cd "$LIVE_REPO"

HERMES_HOME="$LIVE_HOME" HOME=/home/orion \
venv/bin/python3 "$LIVE_REPO/hermes" config migrate | tee "$BACKUP/config-migrate.default.log"

HERMES_HOME="$LIVE_HOME" HOME=/home/orion \
venv/bin/python3 "$LIVE_REPO/hermes" -p daily config migrate | tee "$BACKUP/config-migrate.daily.log"

python3 - <<'PY' | tee "$BACKUP/config-versions.after.txt"
from pathlib import Path
import yaml
paths = [
    Path('/home/orion/.hermes/config.yaml'),
    Path('/home/orion/.hermes/profiles/daily/config.yaml'),
]
for p in paths:
    data = yaml.safe_load(p.read_text()) or {}
    print(f'{p}: _config_version={data.get("_config_version")!r}')
    assert data.get('_config_version') == 26, p
PY

diff -u "$BACKUP/config.default.before.yaml" "$LIVE_HOME/config.yaml" > "$BACKUP/config.default.diff" || true
diff -u "$BACKUP/config.daily.before.yaml" "$LIVE_HOME/profiles/daily/config.yaml" > "$BACKUP/config.daily.diff" || true
```

Expected from canary:

- Default v23 -> v26 succeeded.
- Daily profile v24 -> v26 succeeded in canary with `model_catalog.ttl_hours=1` and `dashboard.basic_auth` materialized.
- Migration may print many optional missing API keys. That is informational unless it emits explicit warnings/errors.

## 8. Start Gateway First

```bash
sudo systemctl start hermes-gateway.service
sleep 10
systemctl is-active --quiet hermes-gateway.service
systemctl is-failed hermes-gateway.service | tee "$BACKUP/gateway.failed.after-start.txt"
journalctl -u hermes-gateway.service --since "$CUTOVER_STARTED" --no-pager -n 160 | tee "$BACKUP/gateway.journal.after-start.txt"

HERMES_HOME="$LIVE_HOME" HOME=/home/orion \
venv/bin/python3 "$LIVE_REPO/hermes" status | tee "$BACKUP/hermes-status.after-gateway.txt"
```

Rollback immediately if:

- `systemctl is-active` is not active.
- The journal shows import errors, config parse errors, auth/env crashes, or repeated restart attempts.
- `hermes status` cannot run from the live venv.

## 9. Start Dashboard Second

```bash
sudo systemctl start hermes-dashboard.service
sleep 10
systemctl is-active --quiet hermes-dashboard.service
systemctl is-failed hermes-dashboard.service | tee "$BACKUP/dashboard.failed.after-start.txt"
journalctl -u hermes-dashboard.service --since "$CUTOVER_STARTED" --no-pager -n 160 | tee "$BACKUP/dashboard.journal.after-start.txt"

curl -fsS http://127.0.0.1:9119/api/status | python3 -m json.tool | tee "$BACKUP/dashboard-api-status.after-start.json"
```

Rollback immediately if:

- Dashboard is not active.
- `/api/status` is unavailable from loopback.
- The journal shows auth middleware crashes, missing web dependencies, config parse errors, or repeated restart attempts.

## 10. Post-Cutover Watch

For 15 minutes:

```bash
watch -n 30 'systemctl is-active hermes-gateway.service hermes-dashboard.service; systemctl is-failed hermes-gateway.service hermes-dashboard.service'
```

Then capture final state:

```bash
systemctl status hermes-gateway.service hermes-dashboard.service --no-pager | tee "$BACKUP/systemctl-status.final.txt"
journalctl -u hermes-gateway.service --since "$CUTOVER_STARTED" --no-pager -n 240 | tee "$BACKUP/gateway.journal.final.txt"
journalctl -u hermes-dashboard.service --since "$CUTOVER_STARTED" --no-pager -n 240 | tee "$BACKUP/dashboard.journal.final.txt"
```

## Rollback

Use this rollback if any gate fails after downtime begins.

```bash
set -euo pipefail
LIVE_HOME=/home/orion/.hermes
LIVE_REPO=/home/orion/.hermes/hermes-agent
# Set BACKUP to the timestamped backup dir created in step 0.
: "${BACKUP:?set BACKUP=/home/orion/hermes-plan/agent_cutover_backups/<timestamp>}"

sudo systemctl stop hermes-dashboard.service || true
sudo systemctl stop hermes-gateway.service || true

cd "$LIVE_REPO"
PREV_HEAD=$(cat "$BACKUP/git-head.before.txt")
git checkout main
git reset --hard "$PREV_HEAD"

rm -rf "$LIVE_REPO/venv"
cp -a "$BACKUP/venv.before" "$LIVE_REPO/venv"

cp -a "$BACKUP/config.default.before.yaml" "$LIVE_HOME/config.yaml"
cp -a "$BACKUP/config.daily.before.yaml" "$LIVE_HOME/profiles/daily/config.yaml"
[ -f "$BACKUP/env.before" ] && cp -a "$BACKUP/env.before" "$LIVE_HOME/.env" || true

sudo systemctl start hermes-gateway.service
sleep 10
systemctl is-active --quiet hermes-gateway.service

sudo systemctl start hermes-dashboard.service
sleep 10
systemctl is-active --quiet hermes-dashboard.service

journalctl -u hermes-gateway.service -n 120 --no-pager
journalctl -u hermes-dashboard.service -n 120 --no-pager
```

`git reset --hard` appears only in rollback after the explicit backup has been selected. It must not be used as a normal forward cutover step.

## Canary Proof Attached To This Runbook

Additional Phase 4 canary-only profile probe:

```text
Copied /home/orion/.hermes/profiles/daily/config.yaml into
/home/orion/.hermes-canary-runtime-upgrade-20260604/profiles/daily/config.yaml,
then ran:

HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604 \
HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home \
.venv/bin/hermes -p daily config migrate

Result:
Config version: 24 -> 26
_config_version=26
model_catalog.ttl_hours=1
dashboard.basic_auth exists=True
```

No live config was migrated during this probe.
