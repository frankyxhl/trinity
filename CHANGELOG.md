# Changelog

## [Unreleased]

### Added
- Add a Codex Responses wrapper for `MiniMax-M3` with API-key loading, resume support, and Codex session paths.
- `trinity doctor --probe-timeout SECONDS` overrides the 10s `--live` probe
  timeout for slow providers (positive number; default unchanged).

### Changed
- `glm` now uses its own GLM home `~/.trinity-glm` (it starts empty; the old GLM config dir is no longer used) and its sandbox denies writes by default (only the working directory, the GLM home and `/dev` stay writable), the shared temp and cache roots, all XPC service lookups, Apple events, `launchctl`, `open`, `osascript` and the account file. Each call gets its own run dir under `~/.trinity-glm/runs/` for `TMPDIR` and, when the caller's cwd is fenced or outside the work roots `~/Projects`, `~/.citizens` and `~/.pfc-state`, for the cwd.
- `glm` now runs the sandboxed CLI from a fresh `/private/tmp/trinity-glm-cwd.*` directory, with a stderr note, when the caller's physical working directory is inside a fenced path, instead of failing with `EPERM` on the current directory. The sandbox profile is unchanged.
- `glm` now grants `Read,Grep,Glob,Edit,Write,Bash` with `--allowedTools` and adds a write fence to the sandbox profile, denying `~/.secrets`, `~/.ssh`, `~/.config/gh`, `~/.claude`, `~/.codex`, `~/.citizens`, `~/.pfc-state` and the deny-list paths while allowing the permitted working directory. The fence also denies `file-write-unlink` on every ancestor directory of those paths, so a parent cannot be renamed or removed to move fenced content elsewhere. Deny-list lines are either a bare absolute path, which may contain one space, or `<station> <absolute path>`, whose path field is fenced and may not contain a space; any other line, including a non-absolute path, a bare path with a trailing space, or a line with three or more fields, is refused before the sandbox starts.
- `minimax` wrapper now sets `CODEX_PROVIDER_ROUTED=1` in codex's environment, overriding any caller value, so the station's codex router knows the provider was already chosen.
- `glm` now keeps the exact bytes of the physical working directory, including trailing newlines, so a control-character check refuses a cwd whose name ends in a newline instead of letting it resolve to a sibling path.
- Widen the `glm` sandbox fence to `~/.claude`, `~/.codex`, `~/.citizens` and `~/.pfc-state`, allow a deep working directory inside `~/.citizens` or `~/.pfc-state`, and escape quote and backslash characters in profile paths.
- Route `glm` through `providers/bin/glm` — `claude` against Z.ai's Anthropic-compatible endpoint, sandboxed, with `ZAI_API_KEY` or `~/.secrets/zai_api_key` — retiring the droid CLI path (`GLM-5.2` → `glm-5.3-flash`).
- Pin agy-opus to Claude Opus 5.5 (Medium), `claude-opus-5-5-medium`.
- Pin both DeepSeek model variables to `deepseek-flash`.

## [4.1.0] - 2026-10-21

### Added
- `codex` adapter for `trinity call`: runs `codex exec` for a new session or `exec resume` to continue, with the profile's model, sandbox and `CODEX_HOME`; captures the session id from the stream and classifies the exit (ONE-030–035). A run is `ok` only after the session file confirms the model and the sandbox.
- `opencode` adapter for `trinity call`: runs `opencode run --format json` for a new session or `-s` to continue, with the profile's model and config; captures the session id from the stream and classifies the exit (ONE-050–055). A run is `ok` only after the session database confirms the model.
- Call options: `--prompt-file` (repeatable, mutually exclusive with `--prompt`), `--output`, `--log-dir`, `--time-s`, `--gate`, `--model` (ONE-010–015).
- Memory gate for a call: `none|light|heavy`, from the profile or the command line (ONE-060–065).
- `cost_usd` in the journal's usage whitelist for `opencode` calls (ONE-053).

### Changed
- `claude-code` now runs on the shared process loop; its argv, env, journal lines and result are unchanged (ONE-016).

### Fixed
- A gate reading that says go after `time_s` is used up now stops with `timeout` instead of starting the harness with no time limit (ONE-064).

## [4.0.2] - 2026-10-15

### Changed
- Dispatch no longer reads or checks quota: a call runs, and a provider 429 ends on the existing error path. quota.py removed.
- agy-opus wrapper no longer reads `/usage` or refuses on the five-hour budget; `AGY_OPUS_MIN_5H_PCT` and `AGY_OPUS_USAGE_TIMEOUT` are removed.

## [4.0.1] - 2026-10-12

### Security
- Bump mako (test-only dependency, via pytest-bdd) 1.3.12 -> 1.4.3 in requirements-dev.txt and uv.lock: fixes GHSA-5639-2j2p-m4mx (path traversal through a Windows drive-letter URI in TemplateLookup; affects <= 1.4.1).

### Changed
- GitHub Actions: github/codeql-action init and analyze 4.37.9 -> 4.38.3 (bumped together; mismatched versions fail CodeQL), astral-sh/setup-uv 10.0.1 -> 10.3.0, actions/upload-artifact 7.0.1 -> 7.0.2, actions/download-artifact 8.0.1 -> 8.0.2. All still pinned by commit SHA.
- Dev dependencies: cyclonedx-python-lib 11.11.0 -> 11.12.0, filelock 3.32.4 -> 3.32.5, msgpack 1.2.1 -> 1.2.2, platformdirs 4.10.0 -> 4.11.7.

## [4.0.0] - 2026-10-12

### BREAKING
- Gemini provider removed. Existing installs keep their old Gemini registration and agent file until removed by hand; use Codex (now in the default review panel) instead.

### Added
- Provider `agy-opus`: Claude Opus 4.6 (Thinking) worker via the Antigravity
  CLI — third fallback after Codex and GLM (TRI-0002, pfc D120). New wrapper
  `providers/bin/agy-opus` pins the model, serialises runs with a pid lock
  held for the whole run, clears agy's shared scratch dir only when no
  other agy process is alive, and refuses to start when the Google-plan
  `Claude and GPT models` five-hour bucket is below 20% remaining
  (`AGY_OPUS_MIN_5H_PCT` override); worker card `trinity-agy-opus`; registry
  + install-manifest entries; wrapper behaviour tests
  (`tests/test_agy_opus_wrapper.sh`). Not a review/jury seat.
- Review guidance: TRN-1008 §4 "Common R1 universal blockers" catalogue now
  includes lazy-CLI-defaults — argument defaults must not touch filesystem or
  environment at parser-build time (getcwd, expanduser-on-missing-HOME, env
  reads); resolve lazily at dispatch. Motivated by PR #276 R1 (closes #278,
  TRN-3047 §11 retrospective F1).
- rules: TRN-3054-PRP — compression-scoring carve-out for contract-pinning
  test growth (issue #277, TRN-3047 §11 F2). Option A recommended (carve-out
  with finding-ID citation + audit), Option B (codified sub-threshold
  adjudication) rejected with rationale. Status: Draft — awaits the
  TRN-1008 loop.
- rules: TRN-3055-CHG — late-block divergence bookkeeping, split out of
  TRN-3054 per owner ruling PFC-2502/D25: fold records (estimates + baseline
  commit + stable locator), locator-span actuals with content-anchored
  endpoints, per-component/member/record/CHG 10% tiers, non-overlapping
  attribution, and its own implementation surfaces (block_divergence tool +
  tests). Status: Proposed — awaits the TRN-1008 loop.

### Fixed
- `providers/bin/claude-code`: the wrapper previously passed no credential, so
  the nested `claude` reported "not logged in". It now selects a Claude Code
  seat via `TRINITY_CLAUDE_CODE_ACCOUNT` (`a`/`b`/`c`, default `b`), reads that
  seat's token from `~/.claude/fleet-token.<account>`, and hands it to the
  exec'd `claude` only as `CLAUDE_CODE_OAUTH_TOKEN`. It fails closed (exit 1
  before `claude` runs) when the account is invalid or the token file is
  missing, empty, or readable/writable by group or other; the token is never
  printed and inherited `CLAUDE_CODE_OAUTH_TOKEN` / `ANTHROPIC_API_KEY` /
  `ANTHROPIC_AUTH_TOKEN` no longer reach the nested process (D2596-FIX3).
- `providers/bin/claude-code`: hardened — on Darwin a failed `ls -lde` now refuses (cannot inspect ACL) instead of falling open, and the `ACCOUNT=` prompt token must be exactly a/b/c (empty or malformed errors instead of silently defaulting to b).
- Claude-family transcript lookup and provider templates now use one shared
  Claude Code 2.1.220 project-slug encoder. `claude-code`, `deepseek`, and
  `openrouter` replace every non-ASCII-alphanumeric UTF-16 code unit with `-`
  and reproduce Claude's 200-unit truncation plus signed 32-bit JavaScript
  hash suffix in lowercase base 36. This fixes valid resumes for project paths
  containing underscores, dots, spaces, punctuation, Unicode, or more than
  200 UTF-16 units. The installed helper has an explicit guarded-failure path
  before transcript scanning; Droid-based GLM/MiniMax slash-only encoding is
  unchanged. TRN-3002.
- `session-path` resolver for claude-family providers (`deepseek`,
  `openrouter`, `claude-code`) now keeps the leading dash in the project
  slug, matching the claude CLI's actual on-disk layout
  (`~/.claude-*/projects/-Users-frank-...`). Previously the resolver stripped
  the leading dash and returned exit 3 ("transcript file not found") for
  every claude-family provider; it only appeared to work because the worker
  agent improvised a fallback to the dashed directory. Literal anchors pin
  the real macOS and Linux leading-dash behavior independently from the
  canonical encoder fixtures. Closes #262.
- droid-based providers (`glm`, `minimax`) now derive the new session id from
  `droid exec -o json`'s own `session_id` field (the process's own stdout)
  instead of `droid search "<phrase>" --json | sessions[0]`. `droid search` is
  a content search not isolated by model/instance, so two droid providers
  dispatched in parallel with similar prompts cross-linked session ids in
  `.claude/trinity.json` and subsequent resumes cross-pollinated context.
  Response text is now read from the same JSON's `result` field. A static
  guard in `tests/test_build_providers.sh` fails the build if the templates
  revert to `droid search`. Closes #263.

### Removed
- Removed Gemini provider; Codex joins default review panel. Existing installs
  keep their old Gemini registration and agent file until removed by hand.
- `scripts/_compat.py` — the shared guarded-`fcntl` helper (TRN-3041). Reverses
  the over-engineering-audit verdict (2026-06-23, issue #238): `session.py` and
  `install.py` now `import fcntl` directly. Behavior delta: on a platform
  without `fcntl`, scripts now fail with the raw `ImportError` traceback
  instead of the friendly one-line message — the scripts are POSIX-only and CI
  runs ubuntu/macos only, so the guard bought nothing. `tests/test_compat.py`
  deleted with the module; the fake-installed-layout fixture no longer copies
  the file.
- `STRICT_REVIEW_TEMPLATES` re-export from `scripts/codex.py` (TRN-3052).
  The module-level dict in `scripts/_review.py` was inlined into
  `resolve_strict_review` (one-entry registry); the re-export of the deleted
  name carried no consumers (verified by grep). The #206 module-split
  promise ("existing importers unaffected") is intact — no importer ever
  existed for this name. `resolve_strict_review`, `strict_review_metadata`,
  and `STRICT_REVIEW_OUTPUT_SCHEMA` remain re-exported unchanged.
- `--latest` flag from `trinity status` (TRN-3053). Introduced by TRN-2028
  as a forward-compat placeholder (`store_true` with zero readers of the
  parsed value anywhere in the repo), it is now deleted. Behavior delta:
  `trinity status --latest` previously succeeded as a silent no-op
  (identical to bare `trinity status`); it now exits 2 with the argparse
  "unrecognized arguments" message. Bare `trinity status` output is
  byte-identical. Also synced: comment in `scripts/_review.py` and the
  codex-compatibility reference doc no longer mention the flag. Closes
  #245.

### Changed
- Secret Scan runs a pinned, checksum-verified gitleaks 8.30.1 binary instead
  of gitleaks-action; CodeQL and the macOS test leg/gate run only on GitHub
  (skipped on the self-hosted Forgejo, which has no action mirror for these and
  no macOS runner). Shape tests updated. Historic dummy test tokens are listed
  in `.gitleaksignore`.
- Codex default pin `gpt-5.6-sol` → `gpt-6.1-sol`; documented `gpt-6-luna`
  as an optional alternative through the existing `trinity.json` CLI overlay.
  Both models verified on codex-cli 0.160.0.
- Rules status-hygiene sweep: TRN-3034/3035/3036/3037/3038/3040
  `Proposed` → `Approved` (all implemented and merged — PRs #102/#105/#109/
  #114/#117/#119, each cited in the doc's Change History); TRN-2001/2003/
  2005/2006/2007/2009 `In Progress` → `Completed` (shipped: 598c995,
  1dbb740, PR #1 52a83fb, PR #4 bcc89e1, PR #8 be08ab8, PR #13 f4e2f3d);
  TRN-3045/3046 Status normalized to plain `Approved` (was a non-af-vocabulary
  annotation — fixes both pre-existing `af validate` errors); TRN-1201 D1
  archived (fixed via PR #308, d7971c6). `af validate`: 181 documents,
  **0 issues** (only the known FXA-2315 tag warning remains).
- CI: `test` workflow Python matrix trimmed from 3.11/3.12/3.13/3.14 to
  **3.14 only** (owner decision 2026-08-30) — 8 matrix jobs → 2; OS matrix
  (ubuntu-latest, macos-latest) unchanged. `requires-python = ">=3.11"` in
  `pyproject.toml` is untouched. The required status checks (`ubuntu-latest`,
  `macos-latest` aggregator gates) are not matrix entries, so branch
  protection needed no change. Contract test
  `tests/test_test_workflow_matrix.sh` updated to pin the new matrix.
- codex provider: bump pinned model `gpt-5.5` → `gpt-5.6-sol` (GPT-5.6
  family released 2026-07-09) in `providers/registry.json`,
  `providers/codex.md`, `providers/codex.delta.md`, `README.md`,
  `SKILL.md`, and the sample cli string in
  `tests/test_provider_registry.py`. Note the id is `gpt-5.6-sol` — bare
  `gpt-5.6` is rejected with a 400 on ChatGPT-account Codex. Live-verified
  via `codex exec -m gpt-5.6-sol` on 2026-07-31. **Requires codex-cli ≥
  0.144.0** (GPT-5.6 availability — same documentation-only precedent as
  the TRN-2005 `≥ 0.125` note for gpt-5.5); older CLIs reject the model.
  Upgrade codex-cli before reinstalling Trinity. Minimum documented next
  to the effort-flag note in `providers/codex.md` / `codex.delta.md`
  (codex bot P2 on PR #307).
- deepseek provider: default `ANTHROPIC_MODEL` switched from
  `deepseek-v4-pro[1m]` to `deepseek-v4-flash` in `providers/bin/deepseek`
  (docs synced in `providers/deepseek.md` / `deepseek.delta.md`). The
  V4-Flash-0731 official build's agent benchmarks exceed V4-Pro-Preview
  at a fraction of the price, and the official endpoint runs 1M context
  by default — the `[1m]` suffix is no longer needed (the API normalizes
  it away; verified against `api.deepseek.com/anthropic` on 2026-07-31).
  `ANTHROPIC_SMALL_FAST_MODEL` stays `deepseek-v4-flash`. Regression
  assertion updated in `tests/test_anthropic_compat_wrappers.py`.
- `scripts/_review.py` `resolve_strict_review` inlines the single
  `STRICT_REVIEW_TEMPLATES` entry (TRN-3052). The module-level dict and
  tuple-key `.get()` are gone; the supported combo is now an explicit
  `if (sop, rubric) != ("COR-1602", "COR-1609")` check followed by the
  template dict-literal (content byte-identical to the prior registry
  entry). TRN-3034 Option A's anti-drift rationale is preserved:
  `pass_threshold` and `decision_rule` stay co-located in one dict
  literal; only the one-entry registry indirection dies. The
  threshold-flow mechanism (write_synthesis reads
  `strict_review["pass_threshold"]` from the resolved template object) is
  untouched. Characterization tests in `tests/test_strict_review.py` pin
  the full envelope shape (top-level `pass_threshold`, `enabled`,
  `output_schema`, normalized `sop`/`rubric`) plus the nested template
  content, guarding the TRN-3034 regression path. Closes #242.
- `scripts/_review.py` `make_review_dir` rewritten to use
  `tempfile.mkdtemp` (TRN-3051). The 100-iteration `FileExistsError` retry
  loop + exhaustion `SystemExit` are gone; one atomic `mkdtemp` call with
  `prefix=f"{stamp}-{slug}-"` does the job. Two declared behavior deltas:
  (a) every dir name now ends in `-<8 random chars>` (mkdtemp's
  `_RandomNameSequence` suffix; previously the suffix appeared only on
  same-second collisions via the `-<index>` fallback), and (b) the parent
  review dir is created with mode **0700** (mkdtemp's contract; previously
  umask-derived, typically 0755). Subdirs `raw/` and `logs/` keep umask
  defaults via plain `mkdir()`. `_status.py` latest-review ordering is
  unaffected (sort key is `(name[:15], mtime)`; the 15-char stamp leads,
  so the random tail never enters the key; mtime tiebreak still
  load-bearing for same-second creates). `skills/trinity-zc/SKILL.md`
  review-dir layout line updated to reflect the always-present `-<rand8>`
  tail. Closes #241.
- `scripts/_version.py` shrunk from an 18-line importlib spec/exec dance
  to a ~13-line textual parse (~7 functional lines + docstring). Issue #237
  originally asked to delete `_version.py` and repoint 5 callers to a
  dual-mode `from . import __version__` / `from __init__ import __version__`;
  plan-review panel R1 (TRN-3049) rejected that implementation
  (`from __init__` fallback registers `scripts/__init__.py` in
  `sys.modules["__init__"]`, executes it under two module names, and
  distributes the import-dance risk across 5 files). Superseded by this
  API-preserving shrink: `load_version()` is unchanged, so the 5 script
  callers, both test `EXPECTED_VERSION` loaders, `install-manifest.json`,
  and `tests/test_install_sh.sh` are all untouched — zero caller/test churn.
  `__init__.py` is now never executed by `_version.py` (textual read via
  `re.search`), eliminating the side-effect-execution risk; the module
  docstring records the double-quoted format dependency maintained by
  `make bump` (Makefile perl substitution). Closes #237.
- `scripts/_doctor.py` `_make_health_result` drops its dead `auth=None`
  parameter (TRN-3050). The result dict still carries the `"auth"` key
  hardcoded to `None` — consumers (`result.get("auth")` in
  `_format_provider_block`) and the `cmd_doctor` wrapper-auth overwrite
  are unaffected. The single call site that passed `auth=None` explicitly
  drops the kwarg. Behavior-preserving; pinned by existing result-shape
  tests. Separately, `detect_env_pollution`'s `base_env=` parameter is
  **deliberately kept**: it is a load-bearing test-injection seam (six
  literal-dict call sites in `tests/test_doctor_preflight.py`), kept per
  issue #244's own "justified + kept if a test genuinely needs it" AC
  clause; a docstring comment records the disposition. Closes #244.
- `scripts/install.py` `main()` now uses `argparse` (matching
  `scripts/codex.py` / `scripts/discover.py`) instead of three hand-rolled
  `while i < len(args)` loops for `register` / `register-from-registry` /
  `unregister`. The documented CLI surface is unchanged; `--version`
  semantics are byte-identical (pre-parse `argv[0]` guard, kept because
  argparse `store_true` cannot run after the subparsers' required
  positionals error). Usage errors now exit **2** (argparse/POSIX
  convention) instead of 1, and `-h`/`--help` is now supported at the top
  level and on each subcommand. `--global-config` defaults lazily via
  `is None` (issue #278 principle) so an explicit empty string passes
  through verbatim. Two deliberate success→error changes: providers
  literally named `-x`/`--cli` can no longer be registered, and
  space-separated dash-token `--cli -x` values need the `--cli=-x` form.
  One addition: flags may now precede positionals (e.g.
  `register --cli x p`). Closes #239.
- `scripts/discover.py` `main()` now uses `argparse` (matching
  `scripts/codex.py`) instead of a hand-rolled `while i < len(args)` flag
  parser. The documented CLI surface is unchanged; usage errors now exit
  **2** (argparse/POSIX convention) instead of 1, and `-h`/`--help` now
  print help and exit 0 (previously rejected as unknown). Closes #240.

## [3.3.0] - 2026-06-19

### Fixed
- `msgpack` upgraded to 1.2.1 in `uv.lock`/`requirements-dev.txt` to clear
  GHSA-6v7p-g79w-8964 (flagged by the `pip-audit` CI gate).
- Reconciled a `uv.lock` ↔ `requirements-dev.txt` drift: prior Dependabot
  bumps updated `requirements-dev.txt` directly without regenerating
  `uv.lock`, so the lock still resolved stale versions (`msgpack` 1.1.2,
  `cyclonedx-python-lib` 11.7.0, `filelock` 3.29.0, `idna` 3.17). Ran
  `uv lock --upgrade-package` for all four and re-exported so both files now
  agree at `msgpack` 1.2.1, `cyclonedx-python-lib` 11.11.0, `filelock`
  3.29.4, `idna` 3.18.
- GitHub Action pin regression tests no longer hardcode the major version in
  the `# vN` comment match (`# v6`/`# v7`/`# v2`/`# v4` → `# v[0-9]+`) across
  `tests/test_dependency_audit_workflow.sh`,
  `tests/test_test_workflow_matrix.sh`, `tests/test_gitleaks_config.sh`,
  `tests/test_codeql_workflow.sh`, and `tests/test_coverage_visibility.sh`.
  The assertions still require a full 40-char SHA pin plus a version comment
  (both security properties preserved) but tolerate Dependabot major-version
  bumps, which previously broke CI on every such PR (e.g. setup-uv 6→8,
  gitleaks-action 2→3).

### Changed
- `glm` provider upgraded from GLM-5.1 to GLM-5.2 (Z.AI, released
  2026-06-13). GLM-5.2 is not in droid's built-in catalog and is served
  via BYOK, so the registry CLI now uses the custom-model reference
  `droid exec --auto medium --model custom:GLM-5.2`
  (requires a `~/.factory/settings.json` `customModels` entry with an
  **explicit** `"id": "custom:GLM-5.2"` pointing at the Z.AI endpoint —
  without it both the Claude-side `scripts/install.py` register path and
  the Codex-side `scripts/codex.py init-config` path emit a warning and
  dispatch fails; the manual-install instructions in `README.md` document
  the required Factory `customModels` entry for the copy-paste path that
  runs neither installer).
  `--reasoning-effort` is omitted: Factory's Droid Exec docs mark it
  unsupported for `custom:` models, and testing confirmed droid silently
  ignores it (an out-of-profile `xhigh` level was accepted without error),
  so carrying it would be dead, misleading config (matches the MiniMax M3
  wiring). Registry-managed native-CLI bump
  per TRN-1006 §A: `providers/registry.json`,
  `.agents/trinity.codex.json`, and `providers/glm.delta.md` updated;
  `providers/glm.md` regenerated via `make build`. Docs (`README.md`,
  `SKILL.md`), the TRN-1006 pin-value table, the provider-issue template
  placeholder, and the `glm` CLI-signature assertions in
  `tests/test_build_providers.sh`, `tests/test_codex_adapter.py`,
  `tests/test_install_sh.sh`, and `tests/test_provider_registry.py`
  updated to match.
- `scripts/codex.py` (2295+ lines, ~86 functions) split into three focused
  per-subcommand modules — `scripts/_doctor.py` (health checks, preflight,
  `cmd_doctor`), `scripts/_review.py` (review orchestration, prompt building,
  `cmd_review`), and `scripts/_status.py` (status rendering, `cmd_status`) —
  while keeping `scripts/codex.py` as the stable CLI entry point and
  re-exporting all previously public names so existing importers are
  unaffected. Closes #206.
- `minimax` provider upgraded from MiniMax 2.7 to MiniMax M3 (released
  2026-06-01). M3 is not yet in droid's built-in catalog, so the CLI now uses
  the BYOK reference `droid exec --auto medium --model custom:MiniMax-M3`
  (requires a `~/.factory/settings.json` `customModels` entry with an
  **explicit** `"id": "custom:MiniMax-M3"` — without it droid auto-generates
  an indexed id like `custom:MiniMax-M3-<n>` and the registry CLI string will
  not resolve; `--reasoning-effort` dropped — unsupported for `custom:`
  models). Reverses
  the TRN-3035 built-in-id decision out of necessity until droid ships M3
  natively.
- Dependency bumps (Dependabot, weekly cadence). GitHub Actions —
  `astral-sh/setup-uv` 6.8.0 → 8.2.0 (#198), `gitleaks/gitleaks-action`
  2.3.9 → 3.0.0 (#199), `actions/checkout` 6.0.2 → 6.0.3 (#200),
  `github/codeql-action` 4.36.0 → 4.36.2 (#201). Dev dependencies —
  `ruff` 0.15.15 → 0.15.17 (#222), `idna` 3.17 → 3.18 (#203),
  `msgpack` 1.1.2 → 1.2.1 (#221, see Fixed above), `filelock`
  3.29.0 → 3.29.4 (#223),
  `cyclonedx-python-lib` 11.7.0 → 11.11.0 (#220). The `setup-uv` and
  `gitleaks-action` major bumps were unblocked by the action-pin test fix
  above.

### Added
- `samples/regression-prompts.md`: manual regression prompt set for Claude
  Code SKILL.md dispatch paths (single dispatch, named-instance resume,
  `provider*N`, preset expansion, reserved words, heartbeat, session
  output-file resolution), with a TRN-1007 §5 readiness-gate item requiring a
  run when SKILL.md, `providers/_base/`, or `scripts/session(_path).py`
  change. Closes #211.
- PR CI test matrix now also covers Python 3.14 on both Ubuntu and macOS,
  matching the local development venv, while preserving the existing
  `ubuntu-latest` / `macos-latest` aggregate required-check names. Closes #208.
- PR CI now restores the uv dependency cache in each test matrix leg before
  `make setup`, keyed by `pyproject.toml` and `uv.lock`. Closes #162.
- GitHub Actions workflow steps are now pinned to full commit SHAs with trailing
  version comments, while Dependabot remains configured to update actions.
  Closes #163.
- The Codex adapter internals are split into focused provider runtime,
  provider-state metadata, and review-schema modules, while keeping
  `scripts/codex.py` as the stable CLI entry point. Closes #164.
- PR CI now uploads per-matrix-leg coverage artifacts containing `coverage.xml`
  and the `htmlcov/` HTML report, while keeping the existing 80% coverage gate.
  Closes #161.
- PR CI now runs the test workflow across a Python version matrix covering
  3.11, 3.12, and 3.13 on both Ubuntu and macOS, while preserving the existing
  `ubuntu-latest` and `macos-latest` required-check names as aggregate gates.
  Closes #160.
- `.github/CODEOWNERS` now maps the repository default, GitHub automation,
  runtime/provider surfaces, rules, tests, and release metadata to @frankyxhl.
  Closes #159.
- `CONTRIBUTING.md` now documents setup, tests, lint, coverage, branch naming,
  PR expectations, and release preparation, with a README entry point. Closes
  #158.
- MIT license metadata is now explicit through a root `LICENSE` file and
  `pyproject.toml` declaration. Closes #156.
- `SECURITY.md` now documents supported security scope, response expectations,
  and private vulnerability reporting channels. Closes #157.
- Dependabot version updates for the root uv lockfile and GitHub
  Actions workflows now run weekly from `.github/dependabot.yml`. Closes #152.
- CodeQL code scanning now runs for Python on pull requests and pushes
  targeting `main`, on a weekly schedule, and by manual dispatch. Closes #153.
- Secret scanning now runs Gitleaks on pull requests, pushes to `main`, and
  manual dispatch, with Trinity-specific rules for provider API keys and bearer
  tokens. Closes #154.
- Dependency vulnerability auditing now runs `pip-audit` against the locked dev
  requirements on pull requests, pushes to `main`, a weekly schedule, and manual
  dispatch. Closes #155.
- TRN-2018 M1 — review status observability. `trinity status` now renders a
  live `Live state:` section when reading M1 metadata, showing each provider
  in `queued` / `running` / `finished` / `failed` / `timed_out` state with
  `pid`, `rc`, and elapsed seconds (when set). Pre-M1 metadata still renders
  via the legacy `Providers:` section unchanged. `metadata.json` is now
  written by `init_metadata` before `run_providers` and updated atomically
  via `_review_metadata.update_provider_state` as each provider transitions
  through its lifecycle, so observers no longer have to wait for the entire
  review to finish to see state.
- Incremental `logs/<provider>.std{out,err}.log` files written during
  `trinity review`. Stdout streams through a PTY-backed reader so
  line-buffered child processes flush progress before exit; stderr streams
  to its own log file. The existing `raw/<provider>.txt` artifact is composed
  from these logs after completion and preserves the `_STDERR_SENTINEL`
  boundary contract (TRN-3022 coupling).
- `trinity session-path <provider>[:<instance>]` — resolve absolute JSONL
  transcript path for a Trinity session. Unblocks token-efficiency audits
  and replay debugging. Closes #108.
- `rules/TRN-1209-REF-Multi-Agent-Loop-Config.md` — instantiates COR-1622
  parameter schema for trinity. Single source of truth for loop bindings
  (`<repo>`, `<consent-signal>`, `<panel-providers>`, `<wakeup-tool>`, etc.)
  plus trinity-only extension bindings (`$AGENT_GH_LOGIN`, `$TRUSTED_REACTOR`,
  concurrent-PR cap N≤2, agent-branch prefix regex, CLARIFY round-counter
  cap, fast-review-tier providers). CHG-3039.
- `rules/TRN-3039-CHG-Align-With-Promoted-PKG.md` — records the alignment
  rationale and surfaces.

### Changed
- Release workflow artifact actions bumped as a matched pair:
  `upload-artifact@v7` + `download-artifact@v8` (kept on the same v4+ backend
  so the verify→publish release-notes handoff stays compatible). The
  `test_release_workflow.sh` action-version assertions are now ref-agnostic
  (present + pinned, any `@vN` or `@<sha>`) instead of hard-coding exact
  versions, so Dependabot action bumps and #163 SHA-pinning no longer fail CI.
  Supersedes #176 and #177.
- Dev dependency setup now resolves from committed lock artifacts:
  `uv.lock` is the canonical lock, `requirements-dev.txt` is the pinned pip
  fallback, and `make setup` installs via `uv sync --locked --dev` when uv is
  available. Release CI now keys the uv cache from `pyproject.toml` and
  `uv.lock`. Closes #151.
- TRN-3044 — TRN-1008 now requires an explicit Review Completion Gate before
  a PR can be called done or mergeable. The gate records `CLEAN` / `WAIT` /
  `BLOCKED` for the current head SHA, requires paginated GitHub reviews and
  thread-aware review state, treats stale bot reviews and unresolved non-outdated review
  threads as blockers, and adds a bounded no-wakeup fallback for runtimes without
  `ScheduleWakeup`. The §7 post-push closure checklist expands to 6 items
  to record the gate state, and TRN-1209 now clarifies bot-actor API login
  matching for current-head evidence. Pure-docs PRs skipped by workflow
  `paths-ignore` record `CI=N/A (paths-ignore)` when no required checks are
  configured.
- `install-manifest.json` — new manifest-driven install file listing. Both
  `install.sh` and `make install` read provider/script/bin file lists from
  this single source of truth instead of maintaining hardcoded, drift-prone
  copies. Add a new provider or script by editing `install-manifest.json`
  alone; both consumers pick it up automatically. The old TRN-1801
  install-list parity-diff check is subsumed by the manifest — drift between
  the two consumers is no longer possible by construction. Closes #79.
- TRN-3043 — designated `.agents/skills/trinity/SKILL.md` as the source of
  truth for the Codex skill text and made `plugins/trinity/skills/trinity/SKILL.md`
  a build-time copy. New `scripts/build_codex_skill.sh` wired into
  `make build` and `make verify-built`; pre-commit hook now also enforces
  byte-identity between the two copies. Both files remain on disk for
  packaging portability. Closes #76.
### Removed

- Withdrawn the unreleased TRN-3024 loopback MCP bridge: deleted the runtime
  server, provider injection paths, MCP regression tests, install-manifest
  entry, and operator docs. Trinity review dispatch is again independent
  parallel provider execution followed by synthesis. Closes #168.
- `dev/pr_update.py` and its 333-LoC test companion `tests/test_pr_update.py`. Replaced by `scripts/pr-update.sh` (~30 lines) driven from the same `make pr-update` target. Closes #74.
- `scripts/_compat.py` — new shared module exposing the guarded `fcntl`
  import. On `ImportError` (e.g. Windows), prints the existing
  unsupported-platform message to stderr and exits 1. Duplicated inline
  guards in `scripts/session.py` and `scripts/install.py` replaced
  with dual-mode `from ._compat import fcntl` / `from _compat import fcntl`
  imports, and the curl installer now downloads the shared helper alongside
  the other Python scripts. No behavioral change to lock call sites. Closes #78.
- TRN-3042 — TRN-1008 plan-review now requires GLM + DeepSeek + MiniMax
  (`trinity-minimax` added as the third plan reviewer). Code-review remains
  GLM + DeepSeek unless explicitly overridden. Worker routing is now
  role-split: implementation work goes to GLM; test-code work goes to
  DeepSeek. TRN-1209 bindings updated in lockstep.
- TRN-2018 M1 — `trinity status` (and `trinity status --latest`) behavior
  change: missing or empty `.trinity/reviews/` directory now exits **0**
  with `no reviews found` on **stdout** (was: exit 1 with
  `no reviews dir at <path>` / `no reviews under <path>` on stderr). Per
  CHG-2018 §Status Command contract.
- TRN-2018 M1 — `make_review_dir` (scripts/codex.py:1261) now creates
  `logs/` alongside `raw/` when constructing the review directory.
- TRN-2018 M1 — interrupted reviews (`KeyboardInterrupt` / `ReviewInterrupted`)
  now leave both `metadata.json` (init-time state with `status=running` and
  `provider_states` for each selected provider) and `incomplete.json`
  (cleanup status). Previously: interrupted reviews left only `incomplete.json`.
  `_print_review_summary` continues to surface `incomplete.json`'s status as
  the top-level verdict, so this change is internal to the artifact layout.
- `scripts/_version.py` — new shared module exposing `load_version()`. The
  identical inlined `_load_version()` helper that lived in `scripts/session.py`,
  `scripts/config.py`, `scripts/discover.py`, `scripts/install.py`, and
  `scripts/codex.py` (5 copies × ~8 lines each = ~40 LoC) is gone; each call
  site now imports `load_version` from `_version` (dual-mode: direct script
  exec + package import). Pure DRY refactor — no behavior change, same
  importlib mechanism for reading `scripts/__init__.py`. Closes #77.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` adopts PKG `COR-1617 §11
  Retrospective` (alfred v1.16.0). NEW `### 11. Retrospective` subsection
  inserted before Loop restart; existing `### 11. Loop restart` renumbered
  to `### 12.`. §Steps numbered list goes from 12 → 13 entries. §0 mapping
  table drops the `(no trinity equivalent)` row + "Phase 11 Retrospective
  NOT adopted" overlay. Body §11 → §12 renumbering across §1, §1.5, §2,
  §10, §12, §Guard Rails, §Failure Modes (~17 occurrences); §Examples and
  §Change History rows preserve historical §11 references. Trinity overlay
  on §11: codex-catch metric uses TRN-1209 `<bot-actors>` binding
  (`chatgpt-codex-connector[bot]`). §11 fires on ANY §10 (B) merge-watch
  wake that observes `mergedAt != null`, with two execution shapes split
  on `current_branch == watched_branch`: (i) on-watched-branch — full
  Steps 1-4 + cleanup + arm §12 (canonical State A); (ii) off-watched-
  branch — read-only inline (Steps 1-3, no cleanup, no §12-arm) to
  preserve active-work cancellation when the orchestrator has moved to a
  new agent-prefix branch. State B's mergeable-handoff still defers §11
  (PR not merged); once merge observed, retro runs via path (i) or (ii).
  Closes #83.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` aligned with the promoted
  PKG multi-agent loop family (COR-1615/1617/1618/1619/1620/1621/1622).
  New §0 "Relationship to PKG cluster" prologue maps every overlapping
  section to its owning COR doc and lists trinity-only overlays
  explicitly (§1.5 comprehension check; §10/§11 dual-state mergeable-gate;
  §11 State-B 3-branch guard; CHG-3037 wake-prompt-refs; CHG-3038
  round-counter; fast-review tier ≥9.5). Per-section "Shared with
  COR-XXXX" annotations added under each header that overlaps PKG.
  §Related list updated. CHG-3039.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` §1.5 CLARIFY workflow now
  uses comment-based dialogue (operator replies via new comment, not body
  edit) to avoid §1 rocket-gate body-edit invalidation. §1 rocket-gate prose
  documents the existing `commented` exemption explicitly. §Threat Model
  extended for comment-spoofing/spam analysis. Closes #100.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` — §11 gains a mermaid
  `flowchart TD` visualizing the dual-state entry-precondition flow:
  stop-marker FIRST guard, three accepted branch states (a) `main` /
  (b) watched-branch token / (c) agent-prefix branch, with branch (c)
  expanded into all THREE conjunctive decision nodes (regex
  `^(codex|claude)/` + open-PR check + own-PR-mergeable check). PR #109
  R4 caught the wake prompt silently dropping conditions (2)+(3); the
  diagram now makes the 3-condition requirement visually obvious. Shares
  vocabulary with the §1 mermaid (ALL-CAPS node IDs, no-op exits, enter
  phase 1). Closes #111.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` — §Failure Modes (b)
  counter-mechanism amendment + (f) active-work cancellation guard
  extended to cover §10 merge-watch counter dual-format + §10(B)
  procedure prose now documents extraction from both formats. CHG-3037's
  initial amendment only covered §1 idle-retry counter (`idle wake <N>
  of 12`); merge-watch counter (`merge_watch_count=<N> of 24` ref-style
  vs `merge-watch wake N of 24 for branch <BRANCH_NAME>` legacy inline)
  now both accepted formats. Closes the post-merge codex-bot finding on
  PR #114.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` — §11 State-B git-branch
  guard branch (c) regex broadened from `^codex/` to `^(codex|claude)/` to
  accept Claude orchestrator branches alongside Codex (historical
  convention). Reflects reality: this repo's PRs are authored by either
  family. §2 branch hygiene + §11 branch-base policy parameterized to
  `<agent-prefix>/<slug>`. Multi-condition guard (open PR + own mergeable)
  unchanged.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` — wake prompts refactored
  from inline FIRST/SECOND/THIRD pseudocode to § references (CHG-3037).
  New §Guard Rails entry "Wake-procedure duty" mandates orchestrator MUST
  Read referenced § literally on each wake. §Failure Modes (b)/(c) amended
  for dual-format support (ref-style + legacy inline). Eliminates the
  prompt-drift bug class caught in PR #109 R4. Closes #112.
- `rules/TRN-1000-SOP-Workflow-Routing-PRJ.md` — Decision Tree gains routing
  entries for TRN-1007 (PR Readiness), TRN-1008 (Multi-Agent Review Loop),
  TRN-1009 (Issue Filing). New `## Coverage audit` section with `comm -23`
  drift-detection snippet (every TRN-NNNN-SOP file must have a routing
  entry). Pre-existing staleness fixed: `pytest trinity/tests/` →
  `pytest tests/`; §What Is It? scope updated. Closes #104.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` — §10 split into parallel
  mergeable-handoff trigger + merge-watch loop; §11 entry precondition relaxed
  to dual-state (A: post-merge, B: post-mergeable-handoff); §1 phase 1 gains
  orchestrator-side concurrent-PR cap (N≤2, fail-closed); §2 branch hygiene
  notes State-B rebase-cost; §Failure Modes adds "Mergeable-but-revoked"
  subsection. Closes #106.
- `rules/TRN-2002-PRP-Remote-Install-Script.md`, `rules/TRN-2008-PRP-Remove-Zsh-Dependency.md`,
  `rules/TRN-2010-PRP-Codex-Review-Adapter.md` — archived to `rules/archive/`. These PRP
  documents covered completed CHG work (TRN-2003, TRN-2009, TRN-2011 respectively) and were
  superseded by the corresponding implementation records. The active `rules/` directory is
  now uncluttered while preserving full git history via `--follow` on the archive paths.
  Closes #75.

### Added
- `providers/minimax.delta.md` + `providers/minimax.md` (auto-built) — new trinity-minimax worker provider backed by MiniMax 2.7 via `droid exec --model minimax-m2.7`. Mirrors the GLM-5.1 wiring; second non-Anthropic non-OpenAI voice for review/dispatch. Closes #103.
- `rules/TRN-1009-SOP-Issue-Filing.md` — canonical checklist for filing GitHub
  issues in `frankyxhl/trinity`: identity gate, `[Kind]:` title format,
  8-heading Blueprint intake body, `- [ ]` AC-checkbox gotcha, post-filing
  `/blueprint` round-trip, and 🚀-on-body placement. Standardizes the bot
  conventions surfaced by issues #55/#84/#88/#100. Closes #89.
- `trinity doctor` now surfaces wrapper-provider auth state (env-or-file
  precedence with mode 600/400 check, mirroring `providers/bin/<wrapper>`),
  timeout sanity warnings (timeout < 60s), shell env pollution from the
  TRN-3023 clearlist (so operators can audit `direnv` setups), and the
  resolved CLI string per provider. Required-provider auth issues are fatal
  (exit 1); optional-provider issues are demoted to warnings (exit 0). (#38)
- `resolve_preset_providers` returns `providers` (REQUIRED) and
  `optional_providers` keys in its metadata dict alongside the existing 5;
  doctor uses these to render REQUIRED/OPTIONAL split.
- `rules/TRN-1007-SOP-PR-Readiness.md` — gate checklist run by the author
  before opening a PR. Closes the documentation-drift gap PR #61 and PR #64
  surfaced (CHG passes panel + bot review but README/CHANGELOG drifts
  silently). Each new CHG's Acceptance Criteria table now references the
  relevant SOP sections by default. (#65)
- Structured review output schema (TRN-3022): providers may emit a fenced
  JSON block (`decision`, `weighted_score`, `blocking`, `advisories`) at
  the end of review output. Synthesis enriches the Status column with
  scores and renders a per-provider Findings section when structured data
  is present. Free-form providers continue to work via legacy returncode
  fallback. The addendum is code-side, gated on `task_type == "review"`.
  Closes #39. Foundation for #55.
- Synthesis aggregate summary (TRN-3028): `synthesis.md` now opens with a
  `## Summary` block (verdict, provider counts, mean score, blocking +
  advisory totals, convergence). `trinity review` also prints a one-line
  stderr summary on completion. Builds on TRN-3022 structured output.
  Closes #55.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` — captures the
  end-to-end orchestrator loop developed across PRs #66-#72: auto-pick →
  branch hygiene → plan → 4-provider plan-review (TRN-1800 weights,
  all-individual ≥9.0) → worker dispatch heuristic → verify → PR open
  → CI/bot/code-review panel iterate → triage → handoff. Drafted at
  TRN-12xx scope; intended for COR-1200 promotion once stable.
- `scripts/scan_rocket_issues.sh` — single-call GraphQL label-narrower
  for the TRN-1008 §1 rocket-gate Phase 1 scan (TRN-3029, CHG-3029).
  Returns OPEN issues with `blueprint-ready` label currently present;
  per-candidate `verify_rocket_eligibility` (REST) is authoritative for
  the full 5-check gate. Splitting narrowing from truth-checking avoids
  GraphQL nested-connection truncation bugs (reactions, timeline,
  labels) that any one-shot scanner would hit. Bash 3.2 compat; jq
  required. Installed to `~/.claude/skills/trinity/scripts/`.
- `tests/test_scan_rocket_issues.sh` — 8 mocked-`gh` test cases
  (T1a-T1h) covering label-presence, pagination, REPO discovery
  failure, `gh api` failure mid-pagination, empty repo, missing `jq`,
  and 100+ issues forcing pagination. (TRN-3029, #85)

### Changed
- `scripts/codex.py` — `STRICT_REVIEW_DECISION_RULE` parameterized per template
  (decoupled from fast-review-tier 9.5 default). Strict COR-1602/COR-1609
  reviews now correctly PASS at the template's `pass_threshold: 9.0`.
  Closes #98.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` §1 + NEW §1.5 + §5 + §7 + §8 + §Guard Rails + §Failure
  Modes + §Threat Model — orchestrator-discipline bundle: (1) §5
  worker dispatch is now DEFAULT (orchestrator-direct reserved for
  explicit exceptions list); (2) NEW §1.5 comprehension check (6-point
  rubric, PROCEED/CLARIFY/REJECT outcomes) inserts between Phase 1
  rocket-gate and Phase 2 branch hygiene; (3) §Guard Rails wait-state
  guard rule (no "I'll wait" without armed wake) + §7 5-item post-
  push closure-checklist + §8 entry-gate verification. **Operator-
  visible**: orchestrator dispatches more work to workers; reads
  unclear issues critically before branching; ensures every R-push
  has all 5 closure artifacts (reply on bot threads, 👍/👎, wake
  armed, status surfaced) before declaring complete. CHG-3033
  (PR #N). Closes #91, #92, #94.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` §1 rocket-gate now
  evaluates a 5th check (TRN-3029, CHG-3029): `blueprint-ready` label
  currently present AND most-recent `LABELED` event has `actor.login`
  ∈ `{iterwheel-blueprint[bot], $TRUSTED_REACTOR}`. Two-layer gate:
  intake quality (label) + consent (🚀). Mermaid `V` node and
  fail-closed prose use generic "all checks (see spec table)" wording
  — single source of truth. Bypass clause amended count-free: live
  chat input subsumes both consent and intake-quality signals.
  §Threat Model extended with the new attack/defense pair plus the
  bot-timing-race note. Closes #85.
- `rules/TRN-1006-SOP-Provider-Model-IDs.md` amended (TRN-3027): pin-location
  table now references `providers/registry.json` as authoritative for
  native-CLI providers (codex, glm); Section A steps replace "edit Makefile
  + install.sh register lines" with "edit `providers/registry.json`" — the
  install layer derives both from the registry post-TRN-3020. Wrapper
  providers (deepseek, openrouter, claude-code) keep model pins in
  `providers/bin/<name>` env blocks until TRN-3026 lands.
- `tests/test_install_sh.sh` path-sanity guard switched from a deny-list
  (`*' '*|*'?'*|*'#'*`) to a positive allow-list (`[A-Za-z0-9._/+-]+`).
  Catches `[`, `]`, `*`, `;`, `&`, `(`, `)`, quotes, `\`, `%`, and
  non-ASCII paths that bash globbing or `file://` URL parsing trip on.
  TRN-2027. (#57)
- `format_health_results` gains a `verbose` parameter (default False) plus
  `env_pollution` and `preset_metadata` kwargs. `cmd_doctor` calls with
  `verbose=True`; `cmd_review --check-providers` continues to use the
  default and emits the existing single-line format unchanged.
  First line per provider is still `{provider}: OK - {executable} (timeout Ns)`
  for grep compatibility. (TRN-3021)
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` §1 / new §11 — phase 1
  self-drives via `ScheduleWakeup` idle-with-retry (1800s wake, matches §8
  "no work pending" cadence rule); explicit §11 Loop restart step (60s wake,
  §8 hard floor) replaces §10's informal "Move to phase 1" line. §Failure
  Modes gains "ScheduleWakeup unavailable / loop stop conditions" subsection
  covering 5 cases. **After a PR is handed off, the orchestrator
  automatically resumes picking without waiting for a cron tick.** External
  `/loop 10m` cron becomes optional. CHG-3030 (PR #90). Closes #90.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` §10 merge-watch loop —
  fixes two correctness bugs from PR #93 R7 codex-bot review: (1)
  active-work cancellation: merge-watch wake's `prompt=` now embeds
  watched-branch token; mismatch on wake → wake is no-op (no auto-
  switch-and-pull). (2) Cap extended: `merge-watch wake N of 12` (270s
  × 12 = 54min) → `N of 24` (1800s × 24 = 12h) so async / branch-
  protected merges complete naturally. **Operator-visible**: merge-
  watch tolerates user-directed picks during the wait + waits up to
  12h for late merges (was ~54min, then silent abandonment). CHG-3031
  (PR #96). Closes #95.
- `rules/TRN-1008-SOP-Multi-Agent-Review-Loop.md` §4 + §8 panel rules:
  4 providers (gemini + codex + glm + deepseek) → 2 providers (glm +
  deepseek); PASS gate raised from "all-individual ≥9.0" to "both
  individual ≥9.5". §Failure Modes "≥3 viable providers" tiering
  replaced with 2-provider availability rule (no fall-through).
  §Guard Rails count-free per R17 SSOT. Codex's code-review
  contribution preserved via post-push bot
  (`chatgpt-codex-connector[bot]`); trinity-gemini signal lost
  (accepted tradeoff). **Operator-visible**: future panels run 2
  providers + ≥9.5 gate; expected ≥1 more R-iteration on average
  vs prior 4-provider/9.0 (PR #87 R3 9.0/9.0 would have been FIX
  under new rule). CHG-3032 (PR #97). Closes #88; supersedes #86.

## [3.2.0] - 2026-05-07

### Added
- `claude-code` is now a first-class Claude Code provider. `make install` and
  `install.sh` install `trinity-claude-code.md`, register
  `~/.claude/skills/trinity/bin/claude-code -p`, and ship an isolated nested
  Claude Code wrapper that disables Trinity recursion, uses separate
  `CLAUDE_CONFIG_DIR`, disables slash commands, and defaults to
  `--model sonnet --effort high`.

### Changed
- GLM now uses Droid Core `glm-5.1` with explicit highest supported reasoning
  effort: `--reasoning-effort high`. Claude Code installs keep
  `--auto medium` for normal development tasks, while Codex-native review
  config stays read-only and only changes the model/effort flags.
- `README.md` refreshed to track current SKILL behavior: documents preset
  dispatch (`/trinity review|fast-review|deep-review` plus `r`/`fr`/`dr`
  aliases) in the Command Reference and a new "Review presets" section, adds
  a `presets` / `preset_aliases` snippet to the manual `~/.claude/trinity.json`
  example, updates the Architecture diagram to include `scripts/`, `bin/`, and
  the deepseek/openrouter/claude-code agent files, and restructures the Codex
  Compatibility section into Install / Provider health / Run a review /
  Update a PR / Repo-local skill & plugin subsections without dropping
  concrete examples.

## [3.1.1] - 2026-05-06

### Fixed
- README install-version examples now match the release version, and the release metadata gate covers README examples via `make bump`, `make release-prep`, and tests.

## [3.1.0] - 2026-05-06

### Added
- Codex-native review adapter: `.agents/trinity.codex.json`, `scripts/codex.py`, `bin/trinity`, and `make install-codex` install a `trinity review --providers glm,gemini,deepseek` workflow under `~/.codex/` / `~/.local/bin`. The wrapper collects tracked plus untracked git changes, saves raw provider outputs, and writes deterministic review synthesis markdown without using Claude Code worker-agent runtime.
- `rules/TRN-2010-PRP-Codex-Review-Adapter.md` and `rules/TRN-2011-CHG-Codex-Review-Adapter.md` document the approved design and implementation record. New tests cover Codex config/install/review behavior plus Claude Code compatibility.
- `trinity doctor` and `trinity review --check-providers` preflight Codex review providers for config shape, command lookup, executable permissions, and timeout values before review dispatch.
- `trinity review --base <base> --head <head>` and `trinity review --pr <number>` add committed branch / GitHub PR review modes for Codex-native Trinity review.
- Codex config now seeds `review`, `fast-review`, and `deep-review` preset definitions plus `r`/`fr`/`dr` aliases, and `make install-codex` preserves those sections in `~/.codex/trinity.json`.
- `trinity review --preset <name>` and `trinity doctor --preset <name>` now resolve review presets and aliases, use `review.default_preset` by default, preserve `review.default_providers` as the compatibility fallback, and record skipped optional providers in review metadata.
- Strict COR review mode: `trinity review --sop COR-1602 --rubric COR-1609` prepends COR-1609 weights, COR-1611 calibration guidance, PASS threshold, and required output schema to Codex-native reviews.
- `make pr-update` and `dev/pr_update.py` add a guarded PR update helper that validates, amends or commits, pushes, and comments with verification evidence.
- Codex-native review dispatch now runs selected providers concurrently up to `review.max_parallel_providers`, logs progress on stderr, cleans up provider process groups on timeout or interrupt, writes `incomplete.json` for partial reviews, and adds review-only prompt guidance.

### Fixed
- Backfilled validator-required sections and change-history tables in older TRN docs (`TRN-1001` through `TRN-1005`, `TRN-2002`, `TRN-2003`), bringing `af validate --root .` to 0 issues.
- Codex review provider calls now use a short prompt-file handoff instead of passing the full rendered review prompt as argv, avoiding OS argument-length failures on large diffs.
- Codex DeepSeek review config now uses the installed `~/.codex/skills/trinity/bin/deepseek -p` wrapper instead of the locally rejected `droid exec --model deepseek-v4-pro[1m]` alias.
- Committed PR branches can now be reviewed without relying on dirty working-tree diffs, avoiding misleading "(no tracked or untracked git diff)" review prompts after changes are already committed.
- Duplicate Codex review provider selections are rejected before creating a review directory so one provider result cannot overwrite another.
- Local Claude Code state is ignored so `.claude/` runtime files do not leak into project commits.

## [3.0.0] - 2026-04-29

### Added
- Codex compatibility packaging: repo-local skill at `.agents/skills/trinity/SKILL.md`, local plugin manifest at `plugins/trinity/.codex-plugin/plugin.json`, bundled plugin skill at `plugins/trinity/skills/trinity/SKILL.md`, and repo marketplace entry at `.agents/plugins/marketplace.json`. Added `tests/test_codex_compat.py` to validate the import surfaces and README smoke-check documentation while preserving the existing Claude Code install path.

## [2.0.5] - 2026-04-26

### Fixed
- `Makefile` `bump` target: replace BSD-only `sed -i ''` with portable `perl -i -pe` for both `__version__` (in `scripts/__init__.py`) and `REQUIRED_VERSION` (in `SKILL.md`) rewrites. The prior form failed on Linux because GNU sed treats `''` as the input file path — a Linux maintainer running `make bump` would have hit the same trap class as the v2.0.0 stat-order incident. Found by the first run of the TRN-1801 evolve cycle (signal: cross-platform shell trap grep). Pre-existing version pins were already in sync (VERSION=2.0.3 / `__version__=2.0.3` / `REQUIRED_VERSION=2.0.3`), so this is preventive, not a fix-after-incident. New `tests/test_make_bump.sh` adds two regression cases — T1 verifies `perl -i -pe` rewrites both pin files and preserves unrelated lines; T2 is a static guard that fails if anyone re-introduces `sed -i ''` in the bump target. Wired into `make test`.
- `rules/TRN-1006-SOP-Provider-Model-IDs.md`: backfill canonical SOP structure — add `Last reviewed` metadata, `## When to Use`, `## When NOT to Use`, and rename `## Steps — Updating a Model ID` to `## Steps` with a one-line preamble (the suffix tripped `af validate`'s exact-match section check). Brings the SOP added in v2.0.3 to the same shape as TRN-1801 / TRN-1000.
- Metadata backfill across 8 PRJ docs flagged by `af validate`: `TRN-1004-SOP-Release.md` and `TRN-1005-SOP-Install.md` now carry `Last reviewed: 2026-04-26`; `TRN-2003/2004/2005/2006/2007/2009-CHG-*.md` now carry both `Last updated` (matching their original `Date`) and `Last reviewed: 2026-04-26`. Drops `af validate` issue count from 43 → 24.
- `rules/TRN-1003-SOP-Version-Bump.md` line 24: replace stale "BSD `sed -i ''` syntax" note with the new portable `perl -i -pe` form and a pointer to `tests/test_make_bump.sh`. Caught by Codex in the §5 Reviewer A gate on the diff — active-SOP drift would have left a future contributor reading "never invoke `make bump` from CI" while the actual implementation was already cross-platform. Added `Last reviewed` while touching the metadata.

### Notes
- First run of the TRN-1801 evolve cycle. Four-reviewer gate met (Codex 9.1 / DeepSeek 9.5 / GLM 9.2 / Gemini 9.3, mean 9.275, all PASS ≥9.0). Codex initially returned 8.4/FAIL on the diff (caught the TRN-1003:24 active-SOP drift blocker that lead missed); resolved by C5 patch then re-gated to PASS. Shipped as merged PR #14. Skipped C3 (TRN-1001/1002/1003/1004 structural-section retrofit) — atomicity rule splits it into 16 sub-candidates, deferred for a future cycle.
- **v2.0.4 was skipped.** A `v2.0.4` tag was pushed to origin pointing at the cycle-1 PR-merge commit (where VERSION was still 2.0.3), without the `Release v2.0.4` commit having reached origin. CI's `verify` job correctly rejected the mismatch (TRN-2007 working as designed — no GitHub Release was published). Per TRN-1801 guard rail "fix forward with a patch bump, do not force-push the tag," the cycle ships as v2.0.5. The dead `v2.0.4` tag remains on origin with no Release attached.

## [2.0.3] - 2026-04-26
### Added
- `rules/TRN-1800-REF-Evolution-Philosophy.md` — PRJ-layer override of COR-1800 for the trinity repo. Defines trinity-specific behaviour baseline (the union of `make test` / `make verify-built` / `make lint` / `install.sh` share-readiness against tmp HOME / Linux CI parity / dispatch sample), and overrides COR-1800's code-evolution and document-evolution weight tables plus the signal-source table with trinity-specific axes (cross-platform parity, generated-vs-source build via `_base/`, `Makefile`↔`install.sh` provider-parity, model-ID drift vs vendor docs).
- `rules/TRN-1801-SOP-Evolve-Trinity.md` — concrete evolve loop wired to TRN-1800. Six-step Signal → Candidate → Evaluation → Implementation → Review → PR cycle; signal-collection commands are runnable shell snippets (build drift, provider parity, BSD/GNU shell traps, model-ID drift, install.sh smoke against `mktemp -d`, CHANGELOG `[Unreleased]` lag, SOP↔code drift, `af validate`); surface taxonomy distinguishes single-purpose files vs multi-section docs vs symmetric multi-file refactors (the two recognised symmetric classes are `_base/*.md` → 5-provider cascade and the two Anthropic-compat `bin/` wrappers); guard rails explicitly call out the v2.0.0 stat-order class of macOS-only-test-passes-but-Linux-CI-fails bug. Mirrors the CLD-1800/1801 shape used in the `~/.claude/` repo.
- `rules/TRN-1000-SOP-Workflow-Routing-PRJ.md` decision tree: paths 6 (TRN-1006 model-ID pinning) and 7 (TRN-1801 evolve cycle) added with explicit trigger phrases ("run evolve", "audit trinity", "bump model"); existing feature/incident/TDD paths shifted to 8/9/10. Future sessions reach the new SOPs from a cold start via `af read TRN-1000`.

### Fixed
- `rules/TRN-1801-SOP-Evolve-Trinity.md` §1 parity-diff command produced false positives — Makefile uses TAB indent + `$(HOME)` while install.sh uses 4-space indent + `${HOME}`, so a literal `diff` reported every line as drift even when parity was fine. Now normalised via a `_norm` shell function (`sed -E 's/^[[:space:]]+//; s/\$\(HOME\)/${HOME}/g'`) before sort. Caught by DeepSeek in Round-1 of the 3-model strict review on the docs.
- `rules/TRN-1000-SOP-Workflow-Routing-PRJ.md` metadata: `Last updated` and `Last reviewed` were stuck at 2026-03-21 despite multiple 2026-04-26 edits to the decision tree. Bumped to current date. Caught by Codex in the same review.
### Changed
- `providers/bin/deepseek`: pin `ANTHROPIC_MODEL` to `deepseek-v4-pro[1m]` (1M-context tier) instead of the bare `deepseek-v4-pro` (default-context tier). The `[1m]` suffix is a literal model-ID convention for the 1M-context variant — same shape as Anthropic's `claude-opus-4-7[1m]` — NOT an ANSI escape. Regression assertion in `tests/test_anthropic_compat_wrappers.py::test_t1_deepseek_env_key_sets_anthropic_env_and_passes_argv` guards future copy-paste from accidentally stripping the suffix. `ANTHROPIC_SMALL_FAST_MODEL` stays at `deepseek-v4-flash` (small-fast tier rarely needs 1M context).
- New SOP `rules/TRN-1006-SOP-Provider-Model-IDs.md` documenting the `[1m]` suffix convention, where each provider's model ID is pinned (native-CLI providers vs Anthropic-compat wrappers), and the update workflow with shell-quoting guard rails.

### Fixed
- `README.md`: refresh stale version examples (`Trinity 1.4.0` → `2.0.1`, `TRINITY_VERSION=1.1.0` → `2.0.1`) and document the new `bin/` wrappers shipped in v2.0.0. The "What was installed" table now lists `~/.claude/skills/trinity/bin/{deepseek,openrouter}`. The "Or install manually" block was actively misleading on v2.0.0 — it omitted the `mkdir -p .../bin/`, `cp providers/bin/*`, and `chmod +x` steps, so anyone copying it ended up with broken DeepSeek/OpenRouter providers (no wrapper script to invoke). The manual `trinity.json` example also picks up the `-m gpt-5.5` codex pin (TRN-2005, shipped in v1.6.0) that was never reflected.

## [2.0.1] - 2026-04-26
### Fixed
- `providers/bin/{deepseek,openrouter}`: swap `stat` invocation order — try GNU `stat -c '%a'` first, fall back to BSD `stat -f '%Lp'`. The original BSD-first order broke on Linux because GNU `stat`'s `-f` is `--file-system` (filesystem-info mode, not format-string), which returns exit 0 with a multi-line block of filesystem stats, so the `||` fallback never fires and `PERM` ends up as multi-line garbage that fails the `case 600|400)` match. All key-file paths refused with a confusing "perm <multiline> 600" message. macOS local tests passed because BSD stat's `-f '%Lp'` works there. Caught by the v2.0.0 release CI on Linux runner — TRN-2007's verify/publish split prevented a broken release from being published. After the swap: GNU `-c '%a'` is the unambiguous primary path (Linux); BSD `-c` is invalid and fails fast (macOS), letting the `-f '%Lp'` fallback return the right value. Existing tests T2/T5/T6/T6b/T7 are the regression — they were the ones that failed on Linux CI and now pass on both platforms.

## [2.0.0] - 2026-04-26
### Changed (BREAKING for re-install)
- **Removed `.zshrc` dependency from `deepseek` and `openrouter` providers** (TRN-2008 PRP / TRN-2009 CHG). Both providers now use portable POSIX `sh` wrappers shipped at `providers/bin/{deepseek,openrouter}` and installed to `~/.claude/skills/trinity/bin/` by `install.sh` and `make install`. Fresh users no longer need to copy any shell-rc snippet to use these providers. API key resolves from `$<PROVIDER>_API_KEY` (env wins, 12-factor) or `~/.secrets/<provider>_api_key` (mode `0600` or `0400`; anything more permissive is hard-refused with a stderr message). The wrappers `exec claude --dangerously-skip-permissions "$@"` so signals propagate cleanly. **Migration:** existing users with `"cli": "deepseek_cy -p"` / `"openrouter_cy -p"` in `~/.claude/trinity.json` MUST re-run `install.sh` (or `make install`) — it overwrites those two `cli` entries to absolute-path form. After re-install, the legacy `deepseek_cy` / `openrouter_cy` zsh functions in `.zshrc` are no longer reached and can be deleted at leisure. Other providers (`glm`, `codex`, `gemini`) untouched. Approved per COR-1602 strict review (4 reviewers, converged in 2 iterations: Codex 8.9, Gemini 9.8, GLM 8.8, DeepSeek 10.0) plus a final GLM implementation review. New `tests/test_anthropic_compat_wrappers.py` (17 cases) covering env precedence, perm-check refusal, mode-400 acceptance, `--resume` argv ordering, and the BSD/GNU `stat`-fails-on-exotic-FS branch; new T9 + T11 in `tests/test_install_sh.sh` covering bin-script install + legacy migration. PR #13.

### Fixed
- `.github/workflows/release.yml` `Publish GitHub Release` step: when a `push.tags` event finds a release already published (Path A duplicate-trigger or Path B re-run), the step exits cleanly (exit 0) instead of failing with "Release already exists". Surfaced on the v1.8.0 end-to-end run — TRN-2007 D11's PAT path re-triggers the workflow on every Path A push (PAT-pushed tags fire workflows; GITHUB_TOKEN-pushed ones don't, which the original review missed). The `workflow_dispatch` retry path still fails loud on existing release (operator explicitly asked to re-publish; tell them it's already done). Trade-off documented inline: a maintainer admin-bypass force-push to a tag with a stale release will silently skip publish — the tag-protection ruleset's "Restrict updates" rule narrows the risk window. Multi-model review on the initial fix (Codex PASS / Gemini FAIL on force-push concern) → log message neutralized + 5 T11 assertions covering control-flow placement, not just string presence.
- `.github/workflows/release.yml`: new `preflight` job short-circuits the duplicate tag-push trigger before `verify`/`publish` run (issue #11). Prior fix exited cleanly at the publish step but still burned ~3 min on `verify` (checkout + setup-uv + install + verify-built + test + lint + extract-notes). Preflight runs a single ~5s `gh release view` check; on tag-push events for already-published tags it sets `skip=true` and both `verify` and `publish` are skipped via `if: needs.preflight.outputs.skip != 'true'`. `workflow_dispatch` events bypass the preflight check entirely (operator intent: run it). The publish step's in-script `EVENT_NAME == push` exit-0 branch is retained as defense-in-depth for the race window between preflight and publish. New T12 (9 assertions) + T1/T11 updates (3 changes) cover the new job structure (103/103 total).

## [1.8.0] - 2026-04-26
### Added
- **One-click release** via Actions UI (TRN-2007). The `workflow_dispatch` trigger on `release.yml` now accepts an optional `tag_name` input; leaving it empty derives `vX.Y.Z` from the `VERSION` file on the dispatched ref, creates and pushes the tag, then publishes — all in one workflow run. Click "Run workflow" from the Actions tab on `main` and you're done. A new main-only guard rejects one-click attempts from feature branches; the explicit-`tag_name` retry path remains unchanged. TRN-1004 SOP restructured into Path A (one-click) / Path B (tag push CLI) / Path C (retry).
- **2-job verify/publish split + concurrency + env-mapping hardening** (TRN-2007 D9–D12, post multi-model review). The release workflow is now `verify` (read-only, runs verify-built/test/lint/extract-notes/upload-artifact — third-party actions like `astral-sh/setup-uv` cannot push tags) → `publish` (write, only first-party actions, downloads artifact, creates+pushes tag, calls `gh release create`). New `concurrency: { group: release, cancel-in-progress: false }` prevents simultaneous dispatches from racing. All `${{ github.* }}` references in `run:` blocks moved to `env:` mapping. `gh release create` scoped via explicit `--repo "$GITHUB_REPOSITORY"`. New `tests/test_release_workflow.sh` T10 (12 assertions) + T11 (17 assertions) cover all of the above (81/81 total).

### Changed
- `.github/workflows/release.yml`: bump action pins to Node 24 majors — `actions/checkout@v4`→`@v6`, `actions/upload-artifact@v4`→`@v5`, `astral-sh/setup-uv@v5`→`@v6`. Resolves Node 20 deprecation annotation surfaced on the v1.7.0 release run. setup-uv@v8 was skipped because it removed floating major tags (`@v8` no longer resolves) — staying on `@v6` keeps the workflow low-maintenance. `tests/test_release_workflow.sh` assertions updated.

### Fixed
- `.github/workflows/release.yml`: add `cache-dependency-glob: 'Makefile'` to the `setup-uv` step. Resolves the "No file matched to [**/uv.lock,**/requirements*.txt]. The cache will never get invalidated." annotation surfaced on the v1.7.0 release run. Trinity has neither `uv.lock` nor `requirements*.txt`; deps live in `Makefile` (`uv pip install pytest ruff`), so that file is the right cache key.

## [1.7.0] - 2026-04-26
### Added
- `.github/workflows/release.yml`: tag-push triggers automated GitHub Release publish (TRN-2006). Strict semver glob `v[0-9]+.[0-9]+.[0-9]+` for trigger; `workflow_dispatch` with `tag_name` input for manual retry. Defense-in-depth tag/VERSION validation, tag-must-be-on-main check, CHANGELOG section extraction (fail on empty), least-privilege permissions (global `contents: read`, only the publish job gets `contents: write`). No third-party publish actions — direct `gh release create` only.
- `make release-prep`: local-only target replacing `make release`. Runs verify-built/test/lint, stages 4 metadata files, commits `Release vX.Y.Z`, creates local tag. Does NOT push, does NOT publish. CI handles the publish on tag push.
- `tests/test_release_workflow.sh`: 52 assertions covering workflow structure, semver regex, CHANGELOG awk extractor (4 fixture cases: full / last / missing / header-only), tag↔VERSION matcher (whitespace-trim + leading-`v` handling), Makefile invariants. Wired into `make test`.

### Changed
- `make setup`: uv → pip fallback. Local devs and macOS keep using uv (faster); CI installs uv via `astral-sh/setup-uv@v5`. If neither, falls back to stdlib `python3 -m venv` + `pip`.
- TRN-1003 step 4: now references `make release-prep` instead of `make release`. Adds explicit warning that `make bump` uses BSD `sed -i ''` and must NEVER run in CI.
- TRN-1004: full rewrite for the new flow (PR-merge → `release-prep` → tag push → CI publishes). Documents `workflow_dispatch` as the only sanctioned retry path.
- TRN-1000 decision tree path 4 wording.

### Removed
- `make release`: deleted (not deprecated). Calling it now prints `make: *** No rule to make target 'release'` — intended footgun-prevention.

### Notes for users
- **One-time setup required**: protect the `v[0-9]+.[0-9]+.[0-9]+` tag pattern in repo settings → Rules → Rulesets, restricting create/update/delete to maintainers. Without this, anyone with write access can publish a release by pushing a tag.
- The release workflow uses the workflow-issued `GITHUB_TOKEN` only — no PAT, no OIDC, no secrets. Supply chain is `actions/checkout@v4` + `astral-sh/setup-uv@v5` + `actions/upload-artifact@v4` + direct `gh` calls.

## [1.6.0] - 2026-04-26
### Changed
- `trinity-codex`: pin model to `gpt-5.5` via `-m gpt-5.5` on every `codex exec` / `codex exec resume` call (TRN-2005). Default codex CLI registration in `Makefile` and `install.sh` now includes the flag, so `make install` / remote `install.sh` produce a deterministic codex provider regardless of the user's local `~/.codex/config.toml` default model.
- `trinity-codex` agent prose: GPT-5.4 → GPT-5.5.

### Notes for users
- **Requires codex-cli ≥ 0.125** (when `gpt-5.5` became available). Older CLIs will fail with "unknown model"; upgrade codex-cli before reinstalling Trinity.
- **Reinstall recommended** to pick up the pinned `-m gpt-5.5` flag in `~/.claude/trinity.json` and the refreshed `trinity-codex.md` agent file.

## [1.5.0] - 2026-04-25
### Changed
- **Provider templates now built from shared partials** (TRN-2004). `providers/*.md` are generated from `providers/_base/{common-session,common-tail,family-wrapper}.md` + `providers/<name>.delta.md` via `scripts/build_providers.sh`. Single source of truth, single edit propagates to all 5 providers. Source LOC reduced ~200 lines; install footprint and runtime behavior unchanged.

### Fixed
- `trinity-codex`: replace `-c reasoning.effort=high` (silently ignored by codex-cli 0.124+) with `-c model_reasoning_effort=$EFFORT`. Default `xhigh`. Per-prompt `EFFORT=<level>` override parsing (valid values: `none`, `low`, `medium`, `high`, `xhigh`).
- `trinity-openrouter` / `trinity-deepseek`: replace race-unsafe `ls -t | head -1` JSONL selector with prompt-marker grep (`TRINITY_TRACE`). Bash 3.2 compatible (works on macOS default `/bin/bash`); robust under sub-second concurrent dispatches in the same project.
- All 5 providers: lifted "If the provider produces code, verify it looks reasonable before returning" rule into common partial — previously inconsistent (codex/glm only).

### Added
- `make build`: regenerate `providers/*.md` from partials.
- `make verify-built`: assert committed providers match generated output (drift gate). Runs as part of `make test` and `make release`.
- `make install-hooks`: install pre-commit hook that runs `verify-built`.
- `tests/test_build_providers.sh`: 96 assertions (T1 determinism, T2 frontmatter, T3 trailing LF, T4 partial invariants, T5 no stale `@include`, T6 semantic section presence + H3-under-H2 hierarchy walker, T7 drift sentinels for the 3 bundled fixes).
- SOP updates: TRN-1003 notes `make build` runs in `make bump`; TRN-1004 adds `make verify-built` prerequisite.

### Notes for users
- **Reinstall recommended** to pick up the three bundled bug fixes — especially the codex reasoning-effort fix, which silently degraded Codex output on 1.4.0.
- **Local hand-patches will be overwritten on reinstall.** If you previously hand-patched `~/.claude/agents/trinity-codex.md` or `trinity-deepseek.md`, the upstream fixes subsume those patches; reinstalling 1.5.0 overwrites your local edits (intended behavior).

## [1.4.0] - 2026-04-24
### Added
- DeepSeek V4 provider (default model: `deepseek-v4-pro`, 1M context, session resume via `claude --resume`)

### Fixed
- `install.sh`: download + register `openrouter` provider (missing since v1.3.0)
- `providers/codex.md`: replace removed `-r xhigh` short flag with `-c reasoning.effort=high` (codex CLI 0.124+ dropped the short form)

## [1.3.0] - 2026-04-04
### Added
- `session.py heartbeat <output_file>`: parse JSONL output files and report agent activity
- OpenRouter provider with portable `run_openrouter()` fallback (no custom wrapper required)
- 6 new heartbeat tests (46 total)

### Changed
- Release SOPs (TRN-1003, TRN-1004): require code commit before version bump

## [1.2.1] - 2026-04-03
### Fixed
- Include heartbeat code in release (v1.2.0 only had version-bump files)

## [1.2.0] - 2026-04-01
### Added
- `session.py heartbeat <output_file>`: parse JSONL output files and report agent activity, replacing inline Python snippets

## [1.1.1] - 2026-03-22
### Added
- README: "If You Are an AI" installation guide for LLM agents

## [1.1.0] - 2026-03-22
### Added
- Remote install script (`install.sh`): `curl -fsSL .../install.sh | bash`
- Shell test suite (`tests/test_install_sh.sh`): 8 integration tests (T1-T7, T3b)
- Default provider registration (glm, codex, gemini) on install via `install.py register`
- trinity-gemini: specify `--model gemini-3.1-pro-preview` for all CLI calls
- 2 new session tests (whitespace-only file, corrupt JSON) — 40 pytest tests total

## [1.0.0] - 2026-03-21
### Added
- Initial release: session.py, config.py, discover.py, install.py
- Provider templates: glm, codex, gemini
- SKILL.md with full /trinity command set
- 38 pytest tests
