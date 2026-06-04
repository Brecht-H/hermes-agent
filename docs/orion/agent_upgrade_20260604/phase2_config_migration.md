# Phase 2 — Config Migration Canary Evidence (2026-06-04)

## Inputs
- Canary checkout: `/home/orion/.hermes/hermes-agent-canary-upgrade-20260604`
- Isolated runtime: `/home/orion/.hermes-canary-runtime-upgrade-20260604`
- Pre-migration copy: `/home/orion/.hermes-canary-runtime-upgrade-20260604/migration_backups/config.pre_phase2_v23.yaml`
- Post-migration copy: `/home/orion/.hermes-canary-runtime-upgrade-20260604/migration_backups/config.post_phase2_migrated.yaml`

## Migration Result

```json
{
  "after": [
    26,
    26
  ],
  "before": [
    23,
    26
  ],
  "result": {
    "config_added": [
      "model_catalog.ttl_hours 24\u21921"
    ],
    "env_added": [],
    "warnings": []
  }
}
```

Note: current upstream `DEFAULT_CONFIG` is `_config_version: 26`. The original request expected v25 based on the older live code snapshot; the fresh canary is newer and migrates the copied config from v23 to v26.

## Exact Structural Diff

This is a structural diff of key paths. It intentionally excludes unchanged values from the copied live config so API keys or local secrets are not duplicated in git.

### Changed Keys

| Key | Old | New | Enables |
| --- | --- | --- | --- |
| `_config_version` | `23` | `26` | Marks the copied config as migrated to the current upstream schema. |
| `model_catalog.ttl_hours` | `24` | `1` | Refreshes model-picker catalog hourly instead of daily, reducing stale model routing. |

### Added Keys

| Key | Value | Enables |
| --- | --- | --- |
| `agent.clarify_timeout` | `600` | Adds a current upstream default expected by v26 config validation/runtime. |
| `agent.environment_hint` | `""` | Adds a current upstream default expected by v26 config validation/runtime. |
| `agent.environment_probe` | `true` | Adds a current upstream default expected by v26 config validation/runtime. |
| `agent.task_completion_guidance` | `true` | Adds a current upstream default expected by v26 config validation/runtime. |
| `approvals.destructive_slash_confirm` | `true` | Adds a current upstream default expected by v26 config validation/runtime. |
| `auxiliary.kanban_decomposer` | `{"api_key": "", "base_url": "", "extra_body": {}, "model": "", "provider": "auto", "timeout": 180}` | Adds auxiliary model slots for background/decomposition tasks. |
| `auxiliary.profile_describer` | `{"api_key": "", "base_url": "", "extra_body": {}, "model": "", "provider": "auto", "timeout": 60}` | Adds auxiliary model slots for background/decomposition tasks. |
| `auxiliary.triage_specifier` | `{"api_key": "", "base_url": "", "extra_body": {}, "model": "", "provider": "auto", "timeout": 120}` | Adds auxiliary model slots for background/decomposition tasks. |
| `browser.camofox.adopt_existing_tab` | `false` | Adds browser/camofox runtime isolation and loopback handling defaults. |
| `browser.camofox.loopback_host_alias` | `host.docker.internal` | Adds browser/camofox runtime isolation and loopback handling defaults. |
| `browser.camofox.rewrite_loopback_urls` | `false` | Adds browser/camofox runtime isolation and loopback handling defaults. |
| `browser.camofox.session_key` | `""` | Adds browser/camofox runtime isolation and loopback handling defaults. |
| `browser.camofox.user_id` | `""` | Adds browser/camofox runtime isolation and loopback handling defaults. |
| `browser.engine` | `auto` | Adds browser/camofox runtime isolation and loopback handling defaults. |
| `checkpoints.max_file_size_mb` | `10` | Adds checkpoint size limits. |
| `checkpoints.max_total_size_mb` | `500` | Adds checkpoint size limits. |
| `compression.abort_on_summary_failure` | `false` | Adds current compression safety defaults. |
| `compression.protect_first_n` | `3` | Adds current compression safety defaults. |
| `curator.backup` | `{"enabled": true, "keep": 5}` | Controls curator backup retention before pruning/archival changes. |
| `curator.prune_builtins` | `true` | Enables built-in skill pruning control for the curator. |
| `dashboard.basic_auth` | `{"password": "", "password_hash": "", "secret": "", "session_ttl_seconds": 0, "username": ""}` | Adds dashboard BasicAuth configuration surface; blank values mean auth remains unset until configured. |
| `dashboard.oauth` | `{"client_id": "", "portal_url": ""}` | Adds dashboard runtime/public/OAuth/token-display settings expected by current dashboard code. |
| `dashboard.public_url` | `""` | Adds dashboard runtime/public/OAuth/token-display settings expected by current dashboard code. |
| `dashboard.show_token_analytics` | `false` | Adds dashboard runtime/public/OAuth/token-display settings expected by current dashboard code. |
| `delegation.api_mode` | `""` | Adds a current upstream default expected by v26 config validation/runtime. |
| `discord.allow_any_attachment` | `false` | Adds messaging platform authorization/streaming defaults. |
| `discord.dm_role_auth_guild` | `""` | Adds messaging platform authorization/streaming defaults. |
| `discord.history_backfill` | `true` | Adds messaging platform authorization/streaming defaults. |
| `discord.history_backfill_limit` | `50` | Adds messaging platform authorization/streaming defaults. |
| `discord.max_attachment_bytes` | `33554432` | Adds messaging platform authorization/streaming defaults. |
| `discord.thread_require_mention` | `false` | Adds messaging platform authorization/streaming defaults. |
| `display.copy_shortcut` | `auto` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.file_mutation_verifier` | `true` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.interface` | `cli` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.language` | `en` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.persistent_output` | `true` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.persistent_output_max_lines` | `200` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.platforms.discord` | `{"streaming": false}` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.platforms.telegram.streaming` | `true` | Adds structured/transport streaming defaults used by messaging and CLI surfaces. |
| `display.resume_exchanges` | `10` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.resume_max_assistant_chars` | `200` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.resume_max_assistant_lines` | `3` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.resume_max_user_chars` | `300` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.resume_skip_tool_only` | `true` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.timestamps` | `false` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.tui_agents_nudge` | `true` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `display.turn_completion_explainer` | `true` | Adds current CLI/TUI/messaging display and transcript-resume defaults. |
| `gateway` | `{"media_delivery_allow_dirs": [], "strict": false, "trust_recent_files": true, "trust_recent_files_seconds": 600}` | Adds gateway media trust/strictness settings expected by current gateway code. |
| `kanban.auto_decompose` | `true` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.auto_decompose_per_tick` | `3` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.default_assignee` | `""` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.dispatch_stale_timeout_seconds` | `14400` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.failure_limit` | `2` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.max_in_progress_per_profile` | `null` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.orchestrator_profile` | `""` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.worker_log_backup_count` | `1` | Adds multi-profile kanban orchestration/worker defaults. |
| `kanban.worker_log_rotate_bytes` | `2097152` | Adds multi-profile kanban orchestration/worker defaults. |
| `lsp` | `{"enabled": true, "install_strategy": "auto", "servers": {}, "wait_mode": "document", "wait_timeout": 5.0}` | Adds a current upstream default expected by v26 config validation/runtime. |
| `matrix` | `{"allowed_rooms": "", "free_response_rooms": "", "require_mention": true}` | Adds a current upstream default expected by v26 config validation/runtime. |
| `mattermost.allowed_channels` | `""` | Adds messaging platform authorization/streaming defaults. |
| `mattermost.free_response_channels` | `""` | Adds messaging platform authorization/streaming defaults. |
| `mattermost.require_mention` | `true` | Adds messaging platform authorization/streaming defaults. |
| `openrouter` | `{"min_coding_score": 0.65, "response_cache": true, "response_cache_ttl": 300}` | Adds a current upstream default expected by v26 config validation/runtime. |
| `paste_collapse_char_threshold` | `2000` | Adds current provider/search/web helper defaults. |
| `paste_collapse_threshold` | `5` | Adds current provider/search/web helper defaults. |
| `paste_collapse_threshold_fallback` | `5` | Adds current provider/search/web helper defaults. |
| `secrets` | `{"bitwarden": {"access_token_env": "BWS_ACCESS_TOKEN", "auto_install": true, "cache_ttl_seconds": 300, "enabled": false, "override_existing": true, "project_id": "", "server_url": ""}}` | Adds a current upstream default expected by v26 config validation/runtime. |
| `security.acked_advisories` | `[]` | Adds security advisory/lazy-install/secret-manager defaults. |
| `security.allow_lazy_installs` | `true` | Adds security advisory/lazy-install/secret-manager defaults. |
| `sessions.write_json_snapshots` | `false` | Adds a current upstream default expected by v26 config validation/runtime. |
| `slack.allowed_channels` | `""` | Adds messaging platform authorization/streaming defaults. |
| `slack.free_response_channels` | `""` | Adds messaging platform authorization/streaming defaults. |
| `slack.require_mention` | `true` | Adds messaging platform authorization/streaming defaults. |
| `streaming` | `{"buffer_threshold": 24, "cursor": " \u2589", "edit_interval": 0.8, "enabled": false, "fresh_final_after_seconds": 60.0, "transport": "auto"}` | Adds structured/transport streaming defaults used by messaging and CLI surfaces. |
| `stt.elevenlabs` | `{"diarize": false, "language_code": "", "model_id": "scribe_v2", "tag_audio_events": false}` | Adds speech-to-text provider defaults. |
| `telegram.allowed_chats` | `""` | Adds messaging platform authorization/streaming defaults. |
| `terminal.docker_extra_args` | `[]` | Adds terminal backend container argument defaults. |
| `tools` | `{"tool_search": {"enabled": "auto", "max_search_limit": 20, "search_default_limit": 5, "threshold_pct": 10}}` | Adds a current upstream default expected by v26 config validation/runtime. |
| `web` | `{"backend": "", "extract_backend": "", "search_backend": ""}` | Adds a current upstream default expected by v26 config validation/runtime. |
| `x_search` | `{"model": "grok-4.20-reasoning", "retries": 2, "timeout_seconds": 180}` | Adds a current upstream default expected by v26 config validation/runtime. |

### Removed Keys

None.

## Boot Verification
- Canary CLI boot/status with migrated config: `hermes status` completed and showed project `/home/orion/.hermes/hermes-agent-canary-upgrade-20260604`, Python 3.12.3, copied config provider/model, and no `.env` file in the canary runtime.
- Canary gateway foreground smoke: process stayed alive for the smoke window and printed `Hermes Gateway Starting...`; command line was `/home/orion/.hermes/hermes-agent-canary-upgrade-20260604/.venv/bin/python .venv/bin/hermes gateway run --no-supervise --quiet`.
- Canary gateway environment proof from `/proc/<pid>/environ`: `HERMES_HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604` and `HOME=/home/orion/.hermes-canary-runtime-upgrade-20260604/home`.
- The canary gateway process was terminated by PID after the smoke. No live gateway/dashboard/agent service was restarted.

## Rollback
Canary rollback only:

```bash
cp -p /home/orion/.hermes-canary-runtime-upgrade-20260604/migration_backups/config.pre_phase2_v23.yaml \
  /home/orion/.hermes-canary-runtime-upgrade-20260604/config.yaml
```

Live rollback is not applicable in Phase 2 because the live config was never modified.
