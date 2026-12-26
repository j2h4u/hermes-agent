# Local deployment and retained fixes

This is a short inventory of fixes, features and deployment choices we retain downstream,
not a PR tracker. At each upstream refresh, audit the complete source delta as well as
these listed behaviors, so unlisted additions and upstream replacements are not missed.
The listed regression files document the contracts; do not repeat upstream's
test suite during routine updates. Remove a local implementation only when the
candidate provides the same behavior. A closed or merged PR alone
does not establish that the selected upstream revision contains the fix. Do not
revert an adopted commit blindly: that can undo the upstream implementation too.

## Retained behavior

| Area | Why it remains local / removal condition | Main regression coverage |
| --- | --- | --- |
| Cron pinned-route fallback | Keep each job's provider/model/endpoint as its primary, then use the global fallback chain on supported resolution or runtime failures. Allow rebuilt-message restarts up to the retry budget plus the fallback chain length, so every fallback can be tried while runaway restarts remain bounded. Remove when upstream provides equivalent behavior at preflight, resolution and mid-run without leaking endpoint credentials. | `tests/cron/test_cron_pinned_job_fallback.py`, `tests/agent/test_turn_iteration_prep.py` |
| Telegram message provenance | Keep forward, reply, quote and channel context when batching, queueing, steering or replaying durable input; ignore topic-creation service messages as reply content. Remove only when upstream carries the same context through all these paths. | `tests/gateway/test_telegram_forward_context.py`, `test_telegram_reply_quote.py`, `test_forward_context_rendering.py`, `test_queue_command.py`, `test_steer_command.py`, `test_active_session_text_merge.py`, `test_telegram_text_batching.py`, `test_native_forward_context.py` |
| Telegram DM topic directory | Use upstream's configured-channel discovery while reading current topics through ConfigBackend and retaining configured names ahead of stale historical names. Keep the remaining naming/backend delta until upstream supplies the same precedence. | `tests/gateway/test_channel_directory.py`, `test_telegram_dm_directory_config.py` |
| Telegram attachment retention | Upstream preserves attachment flags through albums, shared text batching and busy follow-ups (the local padding implementation was retired on 2026-11-09). Keep the durable album and document regressions as guards; they read admissions through the authority's storage interface handle. | `tests/gateway/test_telegram_album_admission.py`, `tests/gateway/test_telegram_documents.py` |
| SQLite transient failures | Retry NULL/no-more-rows WAL errors on reads. On writes, retry before the transaction begins, or a SQLite callback error after successful rollback; do not retry uncertain callback settlement or commit failures. Keep until upstream has equivalent handling. | `tests/persistence_sqlite/core/test_no_more_rows_retry.py`, `tests/hermes_cli/test_state_db_guard.py` |
| Slow integrity checks | Upstream renews the startup-watchdog lease during unclean-start integrity checks. Retain lease renewal during backup integrity checks so a large healthy database does not trigger a restart loop; snapshot copying separately enforces its lock timeout. | `tests/hermes_cli/test_integrity_check_watchdog.py` |
| Cron storage contention diagnostics | Recognize in-process writer mutex timeouts and cross-process SQLite write-lock timeouts as local storage contention, rather than advising a provider change. | `tests/cron/test_cron_failure_summarizer_store_busy.py` |
| Remote file sync | External Compresr's Hermes cache calls `sync(force=True, raise_on_error=True)` to surface transport failures. Keep while upstream lacks this contract; an in-tree caller search alone misses this installed consumer. | `tests/terminal_backends/test_file_sync.py`, installed `compresr/integrations/hermes/cache.py` |
| Local Docker runtime | Preserve image revision stamps with canonical release versions, runtime UID/GID, root-safe operator shims and graceful shutdown of every gateway slot. `build.sh` passes `HERMES_BASE_VERSION` from the source's canonical Git version; never use pyproject's `0.0.0` placeholder, which falsely rejects compatible plugins. Retain local build choices: Kazakhstan Debian mirror, Firecrawl/Exa/Edge TTS extras, recursive bytecode/runtime exclusions, opt-in dashboard and test-container volume cleanup. Sealed stores and their snapshot exclusions now use upstream code/layout. | `tests/docker/`, `tests/scripts/test_docker_shutdown_wiring.py` |
| External Compresr | Install the external package reproducibly with a deterministic patched wheel shared by the image and PM environments; retain the absolute compression threshold plus Hermes YAML config loading. Review/remove the guarded package patch when a newer Compresr supplies both behaviors. | `tests/docker/test_compresr_wheel.py`, `docker/patch_compresr_threshold.py --verify`, isolated image smoke |
| External Muse | Use our pinned 0.5.4 fork of `j2h4u/hermes-muse`, with its own retained-change inventory. Upstream PR #28 replaced our duplicate notice code; preserve the remaining behavior. Nightly review evaluates every unjudged private turn in the existing 72-hour window, in any language, using the model assigned to Muse; keyword admission filters are removed. Review retains all assistant messages, supports full-turn reads, and carries findings across batches into the daily synthesis, including a summary-only run after the queue is empty. Generated launchers share `scripts/hermes-muse/`, excluded as a directory from our personal-code Ruff audit. Changed health diagnostics go through a wording agent; unchanged diagnostics stay silent. Only the health job's mode is migrated; other job settings/history are preserved. Keep until Muse upstream supplies equivalent behavior. Preserve compatibility with upstream delegation while updating the plugin through plugin management; the plugin does not patch Hermes core. | Separate fork: `tests/review_all_turns_acceptance.py`, nightly kernel contracts, `tests/health_acceptance.py`, `tests/native_host_contract.py`, `tests/wp6_acceptance.py` |
| Chromium / Playwright and browser sandbox | Use upstream managed Chromium 158.0.8127.88 (resolver revision 1254) and retain Docker browser sandbox wiring (seccomp/user namespaces and no automatic Docker-wide `--no-sandbox`). Retire the remaining sandbox changes when upstream provides equivalent behavior. Google Meet moved to an external plugin; its former Playwright pin and two sandbox launch flags are not included in core. | `tests/pm/test_chromium.py`, `tests/tools/test_terminal_browser_sandbox.py`, `tests/terminal_backends/test_docker_environment.py`, `tests/browser/test_bot_desktop_browser.py` |
| Native plugin manifest priority | Install native YAML plugins even when their repository also contains another harness's `plugin.json`. Adopted [#125937](https://github.com/NousResearch/hermes-agent/pull/125937) with attribution, keeping current app-availability diagnostics. Retire when selected upstream consistently uses its shared native/portable predicate at the install gate. | `tests/hermes_cli/test_plugins_cmd.py::test_install_gate_skips_foreign_plugin_json_when_native_manifest_present`, real Ponytail install |
| Detached Telegram status | One editable structural status message per parent turn, surviving detached children, with child heartbeat forwarding to keep its status current. Source: [#90677](https://github.com/NousResearch/hermes-agent/pull/90677), cherry-picked with attribution and adapted for Telegram deferred edits/flood waits. Remove when upstream has equivalent lifecycle, routing and retry behavior. | `tests/gateway/test_subagent_activity_board.py`, `tests/agent/subagents/test_delegate_status_heartbeat.py` |

## Upstream integration — 2026-12-26

Integrated upstream `0106a5d640` (v1.1.1 plus 368 commits, 4,177 commits after the
December 19 base `ca270f84d0`) and deployed image `1c48f34adb`. Conflicts were confined to
four test files: the pinned cron fallback contract keeps its local expectations, the `/steer`
forward/reply-context test stays beside upstream's unparametrized ancient-turn test, and two
tests upstream removed as low-value were not restored. Two overlay tests followed upstream
moves: album admission reads the authority's storage interface handle, and the child-heartbeat
test imports `_Heartbeat` from `agent/subagents/child_run.py`. Audited every retained source
difference against the new tip: upstream still excludes pinned jobs from the global fallback
chain and ships no forward/reply/quote provenance or detached activity board, so none of the
retained behaviors has an upstream replacement, and upstream's rework of `gateway/run*.py`, the
Telegram adapter, `cron/scheduler.py`, `persistence/sqlite/_holder.py` and
`agent/turn_iteration_prep.py` touches none of the local seams. `python scripts/check --base
upstream/main` passes; `gateway/run.py`, `gateway/run_busy.py` and `gateway/platforms/base.py`
carry a reviewed `health: allow FILE_LINES` comment for the one-line hooks they host.

Upstream's sealed-install drift fix (#161394, in builds since December 12) treats the build-only
pnpm as optional inside the image, so the planned local classification is not needed. The boot
migration raised `_config_version` from 59 to 61 without touching other keys or `.env`
(backups under `backups/config/`). Python 3.14.10, uv 0.13.8 and the Termux Node pins remain
ahead of upstream and are retained; Chromium is still 158.0.8127.88. Compresr 2.9.2 is the
latest release and its threshold patch verified in the plugin environment; `context.engine`
is the built-in `compressor` since the Compresr outage on December 26. Muse upstream has no
commits after December 17 (already in our fork), Ponytail equals its remote HEAD, the catalog
plugins had no update, and `hermes skills update` refreshed `rss-feeds` only. The Skills Hub
lockfile holds `official` and `url` sources, so the removal of skills.sh and ClawHub changes
nothing here. All nine enabled MCP servers connect from the new client.

## Source audit — 2026-12-13

Compared integration `a4879ec2a6` with upstream `f66040252c` and latest upstream
`8dda6c9fdf`, 135 commits after `f66040252c`. The inventory above records the remaining local contracts. Chromium
and `fetch_url` follow upstream. This audit records source state and does not assert
a deployment.

## Upstream integration — 2026-11-30

Integrated upstream `cfecf78752`; retained pinned cron fallback through preflight, resolution and runtime, local storage-contention notice, Telegram provenance and activity board, and browser sandbox. Upstream intentionally excludes pinned jobs from global fallback; the local behavior remains distinct. Google Meet and Feishu moved out of core; neither is configured in the current installation. The former Meet-specific Playwright pin and sandbox launch flags were removed with the unused bundled plugin; re-evaluate them before enabling the external plugin. Stable tag `v0.23.5` is reachable for image versioning.

## Previous full overlay audit — 2026-11-17

Integrated upstream `3e9d42b876` (8,861 commits since the installed base).
Compared every retained source difference, including features outside this inventory.
Removed the local duplicate post-commit maintenance hook in favor of upstream's
`maintain_after_commit`; retained transaction-aware transient SQLite retries.
The upstream PDF-album implementation remains authoritative. Forward/reply/quote
context, configured-topic naming through ConfigBackend, integrity progress leases,
external FileSync and native plugin manifest priority still need their local delta.

Adapted queued `/moa`, active steering and durable replay to upstream's new ingress
paths. The detached status board now follows the turn's current Telegram adapter
after reconnect, preserving the same owned message. Retained the browser sandbox
and patched-version floor. Chromium is now 157.0.8103.78, Python
3.14.10+20261110, Node 26.13.1 and uv 0.13.8, with verified PM target hashes.
Independent Termux Python/Node pins are preserved. Google Meet's Playwright
pin is 1.65.2 after a sandboxed Chrome 157 navigation/JavaScript/screenshot smoke;
certifi is 2026.10.23. pnpm is optional at runtime while source-install and build
paths still request it explicitly.

Muse is updated separately to our 0.5.4 fork, preserving semantic Russian review,
full-turn and cross-batch context, health wording, grouped launchers and the live
concurrent-store-read correction. Honcho's catalog now supplies 1.2.0. Advanced
delegation, Ponytail and Compresr package releases remain current. Automatic child
resume is a new opt-in upstream feature; this update does not enable it or change
our model routes and job settings. Runtime publication and health verification were separate from the source merge.

## Previous full overlay audit — 2026-11-09

Integrated upstream `7f01683b5a` (1,709 commits since the previous base).
Retired our attachment-flag padding implementation: upstream now preserves the
flags in Telegram albums, shared text batching and busy follow-ups. Retaining
the old padding in `MessageEvent.extend_media` would append flags twice. Keep
upstream's implementation plus the durable two-PDF regression and our separate
forward/reply-context propagation in its new Telegram batcher.

Adopted upstream's configured-channel discovery, keeping configured-name
precedence and ConfigBackend access. Preserved the other retained behaviors
after source comparison; upstream's progress flood window also feeds the local
detached activity board. Chromium 157.0.8103.38 and Playwright 1.64.1 remain
newer than the upstream pins. Node is now 26.13.0 and uv 0.13.7, pinned through
Hermes PM with hashes for all supported targets.

Muse upstream remains 0.5.3. Reconciled the installed health-wording and dispatch
corrections into our fork at `4f1bd86855de890ac6fd4ac2fce04fea623ee3f5`;
plugin publication was separate from building Hermes. At that audit, runtime
publication and restart were subject to the operator's maintenance hold.

## Previous full overlay audit — 2026-11-06

Refreshed against upstream `90d6b98fd8` (584 commits since the previous base).
Audited the complete retained source delta; no listed implementation has a full
upstream replacement. Kept upstream's pnpm build migration and new undo/rollback
contract fields alongside the local Docker behavior, browser pins and delegation
heartbeat fields. Python, Node and uv pins remain unchanged; pnpm is now 12.15.0.
Compresr 2.9.2 and Python Playwright 1.64.1 remain their latest published releases.

Basic Memory is an unused standby integration, not an active maintenance blocker.
Leave it available at the current version; its new tools/search architecture needs a
separate migration before it replaces the Russian-search overlay. Do not disable it.

## Previous full overlay audit — 2026-11-05

Refreshed against upstream `c55af2c93b` (541 commits since the previous base).
Compared every retained source delta; none of the listed behaviors has a complete
upstream replacement. Accepted upstream dependency updates alongside the local
Playwright pin. Kept upstream's bot-peer notice suppression on the local activity
board as well as its standard progress lanes.

Replaced the obsolete late container-finish hook with a dependency-ordered s6-rc
drain: upstream moved profile gateways to the unprivileged `/run/hermes-service`
supervision tree. Stop and wait for its gateway slots before that tree shuts down;
keep the existing bounded parallel waits and persisted desired state.

## Previous full overlay audit — 2026-11-03

Refreshed against upstream `c314285f07`. Retired our live-owner completion recovery
implementation and its early-replay assertion: upstream `6a065c1a58` adopted the fix,
and `8a10a3cbef`, `b847741865` and `e48531be29` add lost-copy checks, held-copy and
per-offer leases, and completed-record context release. Use upstream's implementation
and regression coverage unchanged. The detached Telegram activity board and its child
heartbeat forwarding remain local; reliable delivery and progress display are separate.

Retained the other behaviors above after comparing all downstream source differences.
Combined upstream's Telegram reply-expectation handling with retained provenance, and
adapted the local rendering fixtures to the new original-media-name parameter. Included
upstream's FAL/documents Docker extras alongside the local service extras.

## Previous full overlay audit — 2026-10-28

Compared all downstream files, including tests, generated contracts, documentation and
deployment choices, against upstream `ee7e0f5172`. No additional unclassified behavior
remains outside the groups above. Attribution and the link to this inventory stay local.

Retired the topic-label identity implementation: upstream `91171b7f0b` admits by route key
and adapter, covering mutable labels and speaker/profile drift more broadly. Accepted
upstream tests instead of retaining obsolete assertions rejecting display-field drift;
kept an explicit renamed-topic case on the upstream behavior.

Retired the hidden `.runtime/tools` layout and its PM store-resolution/identity patches:
upstream `a3dc841707` excludes published tool-store entries from source snapshots, and
`b74a29f016` resolves the image payload from its manifest. New images use upstream's
`/opt/hermes/tools` layout. Removed nested-layout-only tests; retained image provenance,
sealed-payload and snapshot checks. Existing images are not migrated in place.

Adapted the Telegram directory reader to the new ConfigBackend seam, including remote
settings without a local file and containment of backend outages during refresh. Kept
the integrity progress callback alongside upstream's rewritten SQLite snapshot code.
The activity-board PR was closed without merging; its implementation remains necessary.

## Update and deployment

### Update the complete Hermes installation

Every operator-triggered upstream refresh includes updating the separately installed
third-party components, not just rebuilding Hermes. This is part of the same maintenance
session, not an unattended updater. Discover the current enabled plugins, installed-skill
sources, package pins and MCP endpoints each time; the table below is a starting map,
not a closed list. Use the existing install metadata and lockfiles, not a new registry.

| Component | Update path |
| --- | --- |
| Compresr | Check the package release, update the image and PM wheel pins together, and reassess both retained package patches before rebuilding. A rebuild alone reinstalls the pinned version. |
| Muse | Refresh upstream in the separate `j2h4u/hermes-muse` fork, audit its `LOCAL_FIXES.md`, and install the resulting pinned revision through Hermes plugin management. Its persistent installation is not updated by rebuilding Hermes. |
| Advanced delegation | Refresh the installed official plugin from `NousResearch/hermes-official-plugins` through plugin management; retain role routes, model assignments and reasoning settings. |
| Honcho | Refresh its separately installed Hermes integration and managed SDK dependencies. The hosted Honcho service itself is provider-managed. Preserve the existing workspace and memory configuration. |
| Ponytail | Refresh the installed plugin from its canonical Git source and hub, https://github.com/DietrichGebert/ponytail, through the supported installer. Compare Git HEAD even when the manifest version is unchanged; track main without --ref so the gateway can update the plugin. |
| Other external plugins | Resolve their actual installation source and update through the supported installer. Missing provenance is a maintenance blocker to resolve, not permission to overwrite with a guessed source. |
| Third-party skills | Inspect the existing Skills Hub lockfile and other recorded sources; update installed external skills while preserving deliberate local changes. Bundled skills follow Hermes upstream; our own skills have no external version to fetch. |
| Browser and managed runtimes | Follow upstream Chromium and Playwright versions. Python, Node, uv and certifi updates are upstream-led: retain our current newer pins until upstream catches up, and do not bump proactively without a specific reason. Use Hermes PM and the image build, preserve compatible lockfiles, and audit the retained browser changes. |

Audit our fixes and features against each selected upstream revision before retaining
them. Upgrade available compatible releases subject to the runtime policy above; report an actual incompatibility or deployment
hold explicitly instead of silently skipping the component. Preserve disabled integrations
as disabled. Verify the changed components with targeted checks and real integration
smokes, including Muse job readiness and MCP registration, without rerunning upstream's
full test suites. Finish with a concise account of what changed, what was already current,
and any component that remains blocked. Keep plugin auto-apply enabled. Do not add a
timer, version registry, routine backup or rollback archive for this workflow.

### Source integration and deployment

`main` follows `upstream/main`; `overlay/local-fixes` holds the local integration;
`deploy` tracks `origin/deploy`. Fetch remotes separately:

```bash
git fetch upstream main
git fetch origin deploy
```

Merge upstream into the clean integration checkout, preserve the behavior above,
and inspect any pending-fix source commits before cherry-picking them with `-x`.
For upstream changes, rely on upstream CI instead of rerunning its tests locally.
Run `python scripts/check --base upstream/main` on the merged tree: it judges only the
overlay's own files. The image-backed tests under `tests/docker/` run against the built image
with `HERMES_TEST_IMAGE=hermes-agent:upstream-local` and one worker; `test_dump_build_sha.py`
expects the CI checkout stamp, so confirm the same fact with `hermes dump` in the image.
Keep the result committed and the source checkout clean before a build. Do not
create rollback branches, image archives or database copies for routine updates.
Remove task-owned temporary resources when done. Update the deployment branch
after deployment; do not rewrite published history merely to remove an
upstream-adopted commit.

Production Compose is `/opt/docker/hermes-agent`, not the repository Compose file.
Its `build.sh` accepts `HERMES_SOURCE_DIR` and builds the source plus the external
Compresr layer without restarting. `redeploy.sh` also switches the gateway. Verify
the intended source revision before using either script. Accepted local fixes and
upstream updates include rebuilding, deploying and verifying the live gateway;
the operator has authorized this workflow. An operator's hold on restarting stays
in force until explicitly released: building an image does not authorize a
restart. Do not restart for unrelated read-only investigations. Default deployment
is gateway-only; enable the dashboard only on explicit request.

State is mounted from `/home/j2h4u/.hermes` at `/opt/data`. Provider secrets,
including `GROQ_API_KEY`, come from that home's `.env`; behavior belongs in
`config.yaml`. Never print secrets or replace configuration during an update.
Writing commands inside the root-started container must run as `hermes` (or use
the protected operator shims); absolute Python paths bypass those shims.

Verify source/image provenance, health, Telegram connectivity, enabled MCP server
registration and the Compresr engine/threshold after deployment. A running
container alone is insufficient. Use an isolated `HERMES_HOME` for image smokes;
imports themselves may create state. Never run tests against the live home.
