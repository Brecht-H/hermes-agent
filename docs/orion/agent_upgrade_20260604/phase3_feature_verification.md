# Phase 3 - Per-Domain Canary Feature Verification (2026-06-04)

Branch: `codex/agent-upgrade-phase3-feature-verification-20260604`
Canary checkout: `/home/orion/.hermes/hermes-agent-canary-upgrade-20260604`
Canary runtime: `/home/orion/.hermes-canary-runtime-upgrade-20260604`
Upstream commit: `bd12b3c2321b591d6c924ee9b62b52667a314dd0`

All commands below were run with:

```bash
HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604
HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home
```

No live agent, gateway, dashboard, or live runtime was restarted or modified.

## Verification Matrix

| Domain | Works in canary? | Evidence | Notes |
| --- | --- | --- | --- |
| Tool gateway / managed tools | Yes | `pytest -q tests/tools/test_managed_tool_gateway.py tests/tools/test_terminal_requirements.py` -> `15 passed in 0.26s` | Covers managed tool gateway wiring and terminal requirement checks. |
| Model picker / OpenAI-to-OpenRouter routing guard | Yes | `switch_model(raw_input="gpt-5", explicit_provider="openai", OPENROUTER_API_KEY=, OPENAI_API_KEY=)` returns `success=False`, `target_provider=openrouter`, and a credential-specific alias error. Code guard: `hermes_cli/model_switch.py:703-743`. Test coverage: `tests/gateway/test_telegram_model_picker.py`. | This prevents a user asking for `--provider openai` from silently landing on unauthenticated OpenRouter. |
| MCP `${ENV}` resolution | Yes | `pytest -q tests/hermes_cli/test_mcp_config.py tests/hermes_cli/test_mcp_tools_config.py tests/cli/test_cli_mcp_config_watch.py tests/gateway/test_mcp_reload_refreshes_cached_agents.py` -> `65 passed in 1.42s`. Runtime gateway config expansion is present at `gateway/run.py:875-898`; config interpolation helper is at `hermes_cli/config.py:4791-4807`. | Confirms both config parsing and gateway reload paths resolve env templates. |
| Intelligence / curator built-in pruning | Yes | `pytest -q tests/hermes_cli/test_curator_archive_prune.py` included in the 71-test batch and passed. Canary CLI: `hermes curator status` returned `curator: ENABLED`, interval `every 7d`, stale after `30d`, archive after `90d`. Defaults include `curator.prune_builtins: true` and backups at `hermes_cli/config.py:1760-1786`. | CLI status reads only the canary runtime because `HERMES_HOME` is set. No prune/archive mutation was executed. |
| Messaging structured stream events + Telegram draft parity | Yes | `pytest -q tests/gateway/test_stream_events.py tests/gateway/test_stream_consumer_draft.py` included in the 71-test batch and passed. Structured event contract lives in `gateway/stream_events.py:1-80`. Draft transport resolution/fallback is in `gateway/stream_consumer.py:886-963`. | Tests cover event parsing, draft-capable DM routing, group fallback, draft failure fallback, distinct draft ids, and final real message send. |
| Dashboard BasicAuth | Yes | `pytest -q tests/hermes_cli/test_dashboard_auth_password_login.py` included in the 71-test batch and passed. Config default and env overrides are present at `hermes_cli/config.py:1486-1510`; auth gate is installed at `hermes_cli/web_server.py:312-315`. | This is test-verified through FastAPI `TestClient`; no live dashboard process was restarted. |

## Test Commands

```bash
cd /home/orion/.hermes/hermes-agent-canary-upgrade-20260604

HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604 HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home .venv/bin/python -m pytest -q   tests/gateway/test_runtime_config_env_expansion.py   tests/gateway/test_telegram_model_picker.py   tests/gateway/test_stream_events.py   tests/gateway/test_stream_consumer_draft.py   tests/hermes_cli/test_dashboard_auth_password_login.py   tests/hermes_cli/test_curator_archive_prune.py
# 71 passed, 1 warning in 1.86s

HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604 HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home .venv/bin/python -m pytest -q   tests/hermes_cli/test_mcp_config.py   tests/hermes_cli/test_mcp_tools_config.py   tests/cli/test_cli_mcp_config_watch.py   tests/gateway/test_mcp_reload_refreshes_cached_agents.py
# 65 passed in 1.42s

HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604 HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home .venv/bin/python -m pytest -q   tests/tools/test_managed_tool_gateway.py   tests/tools/test_terminal_requirements.py
# 15 passed in 0.26s
```

## Targeted Runtime Probes

Model picker probe:

```bash
HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604 HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home OPENROUTER_API_KEY= OPENAI_API_KEY= .venv/bin/python - <<'PY'
from hermes_cli.model_switch import switch_model
res = switch_model(
    raw_input='gpt-5',
    current_provider='custom',
    current_model='qwen3.6-27b',
    current_base_url='http://localhost:8000/v1',
    current_api_key='',
    explicit_provider='openai',
    user_providers={},
    custom_providers=[],
)
print('success=', res.success)
print('target_provider=', res.target_provider)
print('error_message=', res.error_message)
PY
```

Output:

```text
success= False
target_provider= openrouter
error_message= Provider 'openai' is an alias that routes through OpenRouter, which has no credentials configured.
```

Curator status probe:

```bash
HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604 HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home .venv/bin/hermes curator status
```

Key output:

```text
curator: ENABLED
  runs:           0
  interval:       every 7d
  stale after:    30d unused
  archive after:  90d unused
```

## Residual Risk

- Dashboard BasicAuth was verified through the upstream FastAPI test harness, not by starting a second dashboard service. This avoids any chance of colliding with the live loopback dashboard.
- `hermes status` can observe live systemd services because systemd is host-global. That observation is not a canary service start and should not be treated as live mutation.
- Phase 3 did not execute real messaging-platform traffic or real MCP servers. It verifies the local config/runtime code paths and focused upstream tests only.
