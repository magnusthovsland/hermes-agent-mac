# OpenClaw gateway runtime/auth troubleshooting

Use this reference when an OpenClaw instance is reachable but messages do not produce real agent replies, especially after a version update, `doctor --fix`, plugin refresh, or legacy `openai-codex/*` migration.

## Symptoms seen

- Gateway and dashboard are up (`/health` returns OK, port is listening), and Telegram/channel probes say `works`.
- The bot may acknowledge or send an error, but the agent does not complete.
- Logs show one of these classes of failure:
  - Runtime/model mismatch, e.g. `Requested agent harness "codex" does not support openai/gpt-5.5`.
  - Auth migration/regression, e.g. `No API key found for provider "openai"` even though the configured model uses the Codex harness.

## Fast triage sequence

1. Verify process and HTTP health:
   - `openclaw gateway status --deep`
   - `curl http://127.0.0.1:<port>/health`
2. Verify channel transport separately from agent execution:
   - `openclaw channels status --probe` (check installed help before adding `--deep`; 2026.9.33 rejects it).
   - Treat `running/connected/works` as proof that Telegram/polling is not the main blocker.
3. Inspect model/runtime/auth state:
   - `openclaw models status --agent <id>` for each affected agent.
   - Check the configured default model and any per-model `agentRuntime` overrides in `~/.openclaw/openclaw.json`.
4. Reproduce with a tiny non-delivered agent turn before declaring success:
   - `openclaw agent --agent <id> --session-key agent:<id>:healthcheck-$(date +%s) --message 'Reply only OK_HEALTHCHECK.' --timeout 240 --json`
   - Success should show `status: ok`, expected provider/model, and a final text payload.
5. Only after the healthcheck passes, re-check channel status and ask the user to test their normal chat path if needed.

## Repair pattern

Preferred repair order:

1. Backup config/state before mutations.
2. Run OpenClaw's own repair/update path first:
   - `openclaw doctor --fix`
   - `openclaw plugins update codex` or `openclaw plugins update --all`
   - `openclaw update --yes` when the user explicitly asked for update or version drift is likely relevant.
   - `openclaw update repair --yes` after a package update if plugin/state convergence warnings remain.
   - `openclaw gateway restart`
3. Re-run the healthcheck. Do not stop at gateway/channel success; a model-auth failure can still block replies.

## Repeating macOS updater jobs

If the gateway repeatedly receives SIGTERM and an upgrade script reappears, inspect `launchctl list` and `launchctl print gui/$(id -u)/<exact-job-label>`. A submitted one-shot updater with `keepalive` will rerun even after exit 0; its `runs` counter proves the loop. Stop only that confirmed updater with `launchctl bootout gui/$(id -u)/<exact-job-label>`, verify it is absent, then restart the gateway. Do not merely keep restarting the gateway or wait indefinitely for a repeating updater.

## Preserve subscription authentication; do not switch billing modes

For Magnus, OpenClaw agents and cron must use ChatGPT/Codex subscription OAuth, never OpenAI API-key billing. A missing-provider-auth error is not permission to import a discovered API key. Determine intended auth mode before repair; a successful model call does not validate a billing-mode change. Compare Hermes `providers.openai-codex.auth_mode` with OpenClaw auth metadata without printing secrets. `You have no credits remaining` with OpenClaw `apikey` while Hermes uses `chatgpt` indicates different billing paths, not exhaustion of the ChatGPT subscription.

When explicitly authorized to reuse Hermes login, OpenClaw 2026.7.35 OAuth store credentials use `type: oauth`, `provider: openai`, `access`, `refresh`, `expires` (JWT exp in milliseconds), and `accountId` (JWT https://api.openai.com/auth.chatgpt_account_id). Stop the gateway, back up configuration and agent SQLite stores with mode 0600, remove unintended OpenAI API-key profiles/config priority and agent-local codex-home/auth.json API-key state, and install the OAuth profile with explicit priority. Verify each affected agent with a non-delivered real turn, read back auth type and absence of API profiles, then verify one cron run and its delivery history. Token copies are not a permanent shared refresh mechanism; beware rotating-refresh-token divergence and prefer supported independent OAuth sessions if reauthentication becomes necessary. Never modify Hermes tokens while repairing OpenClaw.

## Native Codex API key missing from OpenClaw auth (API billing explicitly intended only)

`models status` can report synthetic Codex auth as usable while real turns fail before harness execution with `No API key found for provider openai`. Inspect credential metadata only: the agent's `codex-home/auth.json` may already contain a valid API key while OpenClaw SQLite has only unrelated provider profiles. Do not assume OAuth or force a new login. Validate the existing key against its intended provider without logging it (e.g. OpenAI GET /v1/models). Back up config and the SQLite store using SQLite backup, then restore that same existing key through `openclaw models auth paste-api-key --provider openai --profile-id <descriptive-id>`. This command accepts secret input over stdin; pass it using a subprocess input buffer, never argv, shell interpolation, or tool output. Capture/redact output defensively. Verify a real turn returns the configured model and `agentHarnessId: codex`; test sibling agents to verify main-profile inheritance rather than copying keys needlessly. A successful gateway/channel probe or synthetic-auth status alone is not proof of model access.

## Auth migration and `doctor --fix` pitfall

During legacy `openai-codex/*` to `openai/*` migrations, the config/session routes may be repaired while the per-agent auth store no longer contains a usable OpenAI profile. `models status` can look partially healthy because a profile exists in one layer, while `Runtime auth` still reports missing.

`openclaw doctor --fix` may classify an agent-local OAuth profile as a stale shadow, remove it, and report that the agent will inherit main auth. Do not assume this inheritance works at runtime: a subsequent agent turn can still fail with `No API key found for provider "openai"` against that agent's `openclaw-agent.sqlite`.

Safer resolution:

- Before `doctor --fix`, back up `~/.openclaw/openclaw.json` and every affected agent's `openclaw-agent.sqlite`; record the backup directory in the final report.
- After the fix, verify profile presence without exposing credentials. Inspect `auth_profile_store.store_json` and report only profile IDs/providers/types, never token values.
- Run a real non-delivered agent healthcheck immediately after restart. Config output and gateway health are insufficient.
- If `doctor --fix` removed a previously working profile and runtime auth fails, stop the gateway, preserve the broken post-fix DB, restore the known-good pre-fix SQLite backup with mode `0600`, restart, and retest.
- Prefer `openclaw models auth login --provider openai --agent <id>` or `openclaw configure` when a human can complete auth.
- If recovering a known-good local migration and the user has asked for direct repair, inspect OpenClaw-created auth backups such as `auth-profiles.json.sqlite-import.*.bak` or `auth-profiles.json.openai-provider-unification.*.bak` and restore only the relevant provider profile into each affected agent auth store.
- After repair, `openclaw models status --agent <id>` should list an OpenAI OAuth/token profile and the agent healthcheck metadata must show the intended provider/model.

## Model-default precedence and runtime verification

`openclaw models set <provider/model>` updates the global default only. It does **not** override an explicit per-agent model in `agents.list[*].model`; `openclaw models status --agent <id> --json` reports `modelConfig.defaultSource: "agent"` when that override wins. Also note that `openclaw models --agent <id> set ...` is rejected—the models setter does not support per-agent writes.

When changing the effective model for the default agent:

1. Set the global default:
   - `openclaw models set openai/gpt-5.6-sol`
2. Inspect precedence:
   - `openclaw models status --agent main --json`
   - `openclaw config get agents.list`
3. If `main` has an explicit override, update the matching list entry (verify the index from `agents.list` first):
   - `openclaw config set 'agents.list[0].model' 'openai/gpt-5.6-sol' --dry-run`
   - `openclaw config set 'agents.list[0].model' 'openai/gpt-5.6-sol'`
4. Restart the gateway when runtime reload is uncertain, then run the tiny agent healthcheck.
5. Treat config output as intent only. Success requires the healthcheck metadata to report the expected `provider` and `model`; a text reply alone can still come from an old per-agent override.

Do not silently change sibling agents when the user asks only for the default agent. Report which agents remain on the old model.

## Stable-channel model-support checks

When a user requires both a new model and stable-only software, verify those constraints independently before updating:

1. Query authoritative npm dist-tags (`npm view openclaw dist-tags --json`) and active channel (`openclaw update status --json`). Do not assume the numerically newest installed build is stable.
2. Inspect the exact stable package, not the currently installed beta, for model identifiers/capability code. A safe pattern is `npm pack openclaw@<stable-version>` in a temporary directory followed by a content search for the model family.
3. If stable lacks support but the installed beta has it, do not downgrade or upgrade automatically: explain that stable-only and model support conflict and ask which outcome to prioritize.
4. If the user chooses model support, keep the existing compatible build and change only the model configuration. If they choose stable, warn that model support will be lost before switching channels.

### CLI Node mismatch and runtime model recovery

If `openclaw` aborts with a missing Homebrew `libsimdjson` dylib, inspect the LaunchAgent's Node executable before reinstalling anything. The shell may select broken Node 22 while the gateway runs healthy Node 24; scope CLI commands to the gateway's working Node directory via PATH. Do not change global Node links just to run diagnostics. For a persistent CLI-only repair when `~/.local/bin` already precedes Homebrew in the user's interactive PATH, create an executable `~/.local/bin/openclaw` shell launcher that prepends the gateway's verified working Node directory and execs that Node with the installed OpenClaw entry point and `"$@"`. Verify resolution and gateway status in a fresh interactive login shell; do not rely on the diagnostic terminal's exported PATH. Leave global Node links and credentials untouched, and distinguish this scoped workaround from repairing the broken Homebrew Node installation.

When a model is listed but a real turn fails with `Unknown model` under the Codex runtime, try one gateway restart, then a non-delivered `openclaw agent --model <known-working-model>` healthcheck. If that succeeds and the requested model still fails, back up config and restore only the affected agent's explicit model to the verified working one. Run another healthcheck without `--model` to prove effective configuration, probe channels, and report the model downgrade explicitly rather than claiming the original model is repaired. Inspect recent sessions for explicit model overrides before asking the user to test the existing chat.

### Rejected subscription catalog models and stale overrides

For `model_not_found` / `model_not_in_accessible_catalog`, extract only structured error/model/session identifiers from the current log path reported by `gateway status`; legacy `~/.openclaw/logs/gateway*.log` may be months out of date. Correlate run IDs with session keys rather than assuming a displayed session model caused a heartbeat failure. Inspect `agents.defaults.heartbeat.model` separately from agent defaults, active session `modelOverride`, and enabled cron payload models. Prove an alternate model with a non-delivered healthcheck before changing it, and disclose the explicit model substitution.

On entries-based configuration use `agents.entries.<id>.model`, not an old list index. Clear only proven-stale active session overrides through supported `sessions.patch` (`model:null`, guarded with `expectedSessionId`); clear obsolete enabled-job overrides with `cron edit <id> --clear-model`. Read back exact targets and prove schedules, delivery settings and other payload fields unchanged. Do not run production cron jobs merely to test routing or touch disabled jobs unnecessarily. Keep sibling defaults when independently verified working.

With extended-stable, 2026.9.33 rejects an explicit numeric `update --tag` as `extended-stable-tag-unsupported`; use the existing channel after verifying npm dist-tags and a dry-run. If candidate Doctor fails maintenance ownership and updater rolls back, inspect durable update status, settle via `update repair`, and verify actual CLI/gateway versions. A successful repair is not a successful upgrade. Prefer a verified narrow model repair over bypassing update ownership safeguards. Long updates can outlive a tool deadline; check process identity and update receipts before starting another operation.

### Catalog support is not runtime support

A model appearing in `openclaw models list`, provider docs, or plugin capability code proves only that OpenClaw recognizes the identifier. The bundled Codex app-server can still reject the request with `The '<model>' model requires a newer version of Codex`.

Before recommending an OpenClaw/plugin update as a model fix:

1. Run a real agent healthcheck and inspect returned provider/model metadata or the exact provider error.
2. Inspect the installed `@openclaw/codex` package's dependency on `@openai/codex`.
3. Inspect the candidate release package with `npm pack @openclaw/codex@<version>` and compare that pinned dependency.
4. If current and candidate releases pin the same Codex version, do not claim the candidate will fix runtime support merely because its OpenClaw version is newer.
5. Prefer restoring a known-working model while waiting for a release that demonstrably bundles a compatible runtime; do not take a beta solely on speculation when the user requested stable-only software.

## SQLite upgrade bootstrap deadlocks

When `doctor --fix` itself refuses `audit-events-v2`, reproduce the failure, back up config and every agent/shared SQLite database with SQLite's backup API, and verify the service is stopped. Inspect the installed version's `repairOpenClawStateDatabaseSchema` definition and export (hashed module names are version-specific). Test the package's own repair entry point with `{path: <scratch copy>}` before using it against the exact live shared DB; do not invent SQL or patch out admission checks. Then rerun normal Doctor to migrate agent stores/config.

An obsolete `telegram-<account>-allowFrom.json` can halt all later migrations if the account no longer exists. Verify configured account IDs and archive only the orphan file into the repair backup; never map its permissions onto an active account by guesswork.

If session recovery reports `active_sqlite_transcript_verification_failed`, compare the named event with its SQLite counterpart without printing conversation contents. Doctor can migrate inbound-context labels in SQLite (` (untrusted metadata):` → `: ⟦openclaw:ctx⟧`) while retaining the old JSONL, causing a later content conflict. Back up that exact JSONL; prove equal event counts and that EVERY differing event is explained solely by this label transform before updating the source. Some events are zstd-compressed: use the installed Node's `node:sqlite` and `node:zlib` `zstdDecompressSync`, preserving plaintext exports at mode 0600 in scratch. Never rewrite IDs or merge unrelated transcripts to satisfy checks. Rerun `doctor --session-sqlite recover --session-sqlite-all-agents --json`, then Doctor; deferred historical header/filename mismatches may remain non-blocking and must be reported as unmigrated, not deleted.

An interrupted updater may leave the LaunchAgent disabled and unloaded; Doctor can complete with a verified restart once blockers are resolved. Verify `gateway status`, channel probes, a non-delivered agent response, and `PRAGMA quick_check` on all affected DBs. Preserve historical source files and distinguish successful runtime/schema repair from incomplete historical transcript import.

### Deferred historical header/filename mismatches

Inventory every `historical_transcript_deferred` item into a JSON file, dedupe/count in code, and locate actual protected archives when the original source paths no longer exist. Prove identity before repairing: check the matching archived trajectory's `session.started.data.sessionFile`, every trajectory `sessionId`, agent-scoped session keys, and exact sets of toolCallIds against the transcript. Require no SQLite session-window collision, one header, valid full JSONL, unique IDs, and complete per-file evidence. Do not infer ownership from filename alone. Where every independent trace proves the filename ID and only the transcript header differs, a backed-up header-only correction is justified; keep message-body bytes unchanged and preserve original IDs/hashes in a repair receipt.

The 2026.9.33 CLI `--session-sqlite restore` has no per-file selector and restores whole target manifests, often many unrelated files. Do not use broad restore for a narrow repair. For precise recovery, inspect the installed exported manifest helpers and maintenance lock; use `withDoctorSqliteMaintenanceLock`, validate each exact recorded archive identity, then `moveMigrationArtifact(archive, original, identity, callback)`. The callback must durably update the ORIGINAL manifest's `restore.consumedArchives` and `restoredFiles` before archive unlink, matching the stock private receipt ordering. Preserve unrelated moves and existing receipts. Back up original archives, manifests, config and all databases first. This is a custom targeted repair, not a stock CLI restore. Never rewrite protected archive bytes in place or fabricate filtered manifests.

After restoring and correcting proven headers, `recover` may report `sqlite_entry_missing`: use `doctor --session-sqlite import --session-sqlite-all-agents --json` to actually import absent historical sessions. Verify EACH imported event against its preserved original (allow only the intended header-ID correction), every original checksum, aggregate counts, database `quick_check`, and empty `update status` migration warnings. Start the gateway and run non-delivered checks for each affected agent. A successful repair command alone is insufficient. If Python SQLite cannot read WAL state, use Node's `node:sqlite` backup API; never use immutable snapshots while WAL exists.

## Memory search regression after backend migration

Use this diagnostic sequence when the user says search worked before an upgrade, including when chat OAuth still works. This is a root-cause investigation, not a validated automatic repair recipe.

1. Read `openclaw memory status --help`, then reproduce with `openclaw memory status --deep --agent main`. Record the installed version, effective backend/provider and exact failure without exposing credentials. Preserve working chat authentication.
2. Compare only relevant fields from current `~/.openclaw/openclaw.json`, adjacent backups and dated backups: `memory.backend`, `memory.qmd`, `memory.search`, legacy `agents.defaults.memorySearch`, and version metadata. Do not dump whole configuration files containing secrets. Bracket the change using before/after backup contents; modification timestamps alone do not prove who changed it.
3. Inspect the installed package's migration documentation and implementation. If old settings select QMD but current settings omit them, check whether that version deliberately retires QMD and removes its settings. Do not blindly restore retired keys or assert that OAuth stopped working: the actual change may be a different search engine selecting a different embedding path.
4. Inspect index metadata read-only, not memory contents. Discover tables using `sqlite_master` and `PRAGMA table_info`. Older indexes may have `meta`/`embedding_cache`; migrated agent databases may have `memory_index_meta`/`memory_embedding_cache`. Group cache rows by provider/model and min/max `updated_at` to distinguish old migrated vectors from recent successful embedding calls. Never treat cache presence as proof that today's provider is usable. Inspect retained agent QMD indexes separately and preserve them.
5. Check canonical memory files and extra-path configuration independently of indexes. A missing provider or derived index does not prove the memories were deleted; conversely, retained files do not prove recall is operational. Keep each assertion scoped to what was inspected.
6. Verify any proposed upgrade against the exact candidate's auth/embedding support and the account's capability before claiming it fixes the issue. Do not generalize OAuth embedding support across releases from one installed-version error or an unverified newer-doc claim.
7. Before applying a repair, back up configuration and databases and obtain approval for any new billing mode or remote recipient of memory text. After an authorized repair, require both a successful deep probe and an actual `openclaw memory search` query against known retained content, using that version's help for arguments. Do not mark the problem fixed from provider status alone.

Report the evidenced transition in plain language, for example old search backend → migration → current failing provider selection. Separate this finding from still-unverified repair options. Do not recommend an API key merely because the error requests one when the user's intended mode is subscription OAuth.

## Reporting standard

Final report should distinguish:

- Gateway/process health.
- Channel transport health.
- Agent runtime/model/auth health.
- Exact repair actions taken and backup paths.
- Remaining warnings that are non-blocking vs warnings that still affect replies.
