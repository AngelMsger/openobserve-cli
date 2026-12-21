# Changelog

All notable changes to `openobserve-cli` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.19.3] - 2026-12-21

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.1`. A headless session sharing a config
  directory now reports incomplete replacement or logout for credentials
  recorded in an unavailable keychain. Fresh headless accounts still use
  the file fallback without launching D-Bus. Unix file replacement restores
  mode `0600`. Secret Service providers can expose `login` without `ReadAlias`,
  and malformed collection lists cause a storage error.

## [0.19.2] - 2026-12-20

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.0` so Linux and Unix sessions without a Freedesktop Secret Service or initialized `login`/`default` collection (such as WSL, containers, CI runners, and headless servers) automatically fall back to the `0600` credentials file on `auth login`, `auth status`, `doctor`, and `auth logout` instead of failing with `CREDENTIAL_SAVE_FAILED` / `CREDENTIAL_STORE_INACCESSIBLE`. Locked existing keychains and sandbox-blocked session buses continue to fail closed.

## [0.19.1] - 2026-11-29

- Pin agent-cli-kit v0.9.1. A standalone checkout can locate the shared CLI contract in the pinned module and the workspace rules in a sibling hub.

## [0.19.0] - 2026-11-10

### Added

- `webauth.PingVerifierLogging`: `PingVerifier` with a `--verbose` request log
  writer. `PingVerifier` keeps its signature and logs nothing.
- `pkg/errors` re-exports agent-cli-kit's `RedirectGuide`, which names the
  setting and next steps a redirect's error gives.

### Changed

- An alert or dashboard write that fails after it may have reached
  OpenObserve (network error, 429, 5xx, redirect) now reports "Write outcome
  is unknown for …", `retryable: false`, and the read that shows the result as
  `next_steps` (`alert get` / `dashboard get` with the write's `--org` and
  `--folder`, or `alert list` / `dashboard list --title` for a create), instead
  of a retryable error that invited a second alert or dashboard. Definite
  refusals such as 403, 404 and a stale dashboard hash are unchanged. This is
  agent-cli-kit v0.6.0's shared write rule.
- `READONLY_BLOCKED` uses agent-cli-kit's shared wording: the message names
  the refused call (`operation "DeleteAlert" blocked: read-only mode is
  enabled`), the hint says nothing was sent and that read-only mode is the
  user's setting (`OPENOBSERVE_CLI_READ_ONLY`, `defaults.read_only`), and the
  next steps are `--dry-run` and, only for a write the user authorized,
  `--allow-writes`. Code, category and exit code are unchanged.
- `pkg/errors` re-exports agent-cli-kit's `WriteTarget`, `FromWrite`,
  `WriteSucceeded`, `MissingWriteIdentity`, `ShellArg`, `ReadOnlyBlocked` and
  their codes. Terminal checks and prompts (`auth login`, `config init`) use
  agent-cli-kit's `terminal` package; their wording is unchanged.

### Fixed

- `pkg/transport`, for a library caller that passes its own HTTP client
  (`Options.Doer`): a read with a body (a `RetryMethods` verb, or a request
  marked with agent-cli-kit's `transport.AsRead`) that the client turned into
  a GET on a 301, 302 or 303 is answered by that redirect, not by the GET's
  page, and a transient failure of that page no longer retries the read. This
  is agent-cli-kit v0.8.1. The CLI's own client never follows such a redirect,
  so the CLI's behavior is unchanged.
- `search` behind a 307 or 308 redirect (an http-to-https upgrade, a moved
  route) sends the same search again, and a transient failure of a search is
  retried, as for any read. Search is a POST, and agent-cli-kit follows and
  retries a POST only when the CLI marks it as a read (`transport.AsRead`).
  A 301, 302 or 303, which would turn it into a GET without the query,
  reports the redirect (`HTTP_<STATUS>`, server, exit 9).
- A redirect the client does not follow is not retryable and says where it
  points (the scheme and host only) and what a redirect usually means (a
  login page, a single sign-on proxy, or a `--base-url` that should use
  https), with `doctor` as the next step. It was a retryable server error,
  but the same request is redirected again. A 3xx without a `Location` (a
  300 or 304) is not retryable either, with a hint that the same request
  gets the same answer. The rule is agent-cli-kit v0.9.0's
  `CLIError.WithRedirect`, shared by the family.
- A read that loops through 10 redirects reports the last one (`HTTP_FOUND`
  or the redirect's own code, server, exit 9, not retryable, with the
  redirect hint). 0.18.0 reported `NETWORK` (exit 8, retryable, a
  DNS/TLS/timeout hint), although nothing retried it.
- `doctor`'s `connectivity` check reports a redirect with status
  `redirected` instead of `unreachable`, and its `detail` adds the redirect
  hint (where it points, and to check `--base-url`). 0.18.0 showed only
  "OpenObserve returned HTTP 302". The status and detail rules come from
  agent-cli-kit's `doctor` package, shared by the family.
- `alert create` and `dashboard create` no longer report success with an
  empty ID when OpenObserve's response names none, or when it cannot be
  decoded: the write happened, so they fail with
  `WRITE_SUCCEEDED_RESPONSE_INVALID` and name the list that finds it.
- Only a 2xx response counts as success. A write answered with a redirect (a
  login page or single sign-on proxy, or `http` to `https`) is an unknown
  outcome with the redirect's status and a hint on what a redirect usually
  means, instead of the page it landed on confirming the write: agent-cli-kit
  v0.8.0's transport returns a write's redirect instead of following it, so a
  307 or 308 no longer sends the write again either.
- `config init`'s plain prompts no longer take an answer cut short by a failed
  read (not the end of input) as the answer.

- Mask passwords embedded in the server URL in `--verbose` request logs, with
  agent-cli-kit v0.6.0's transport.

- SQL search now exposes `--type logs|metrics|traces` consistently on run,
  histogram and tail, retaining it across paging. `trace get` explicitly queries
  the traces namespace instead of the server's default logs namespace. Stream
  inspection rejects ambiguous names across types with `STREAM_AMBIGUOUS`.
- Skill management and `version` reject unexpected positional arguments instead
  of silently ignoring them.
- Align the companion Skill (`0.6.0`) with `doctor`'s `redirected` status, the
  command tree, handshake version, authentication recovery, write defaults and
  folder/revision handling. Correct alert threshold semantics and distinguish
  stored definitions from working delivery/rendering. Shorten the entrypoint
  and make backup examples fail on errors.
- `--verbose` now logs each request to the server (method, URL and status) on
  stderr for every command, `doctor`, the login check and the browser-session
  check. It used to log a bare `> METHOD URL` line only for the connectivity
  probes, so most commands logged nothing although the error guidance points at
  the flag. It uses agent-cli-kit's transport log, which never writes headers or
  bodies, so the parse-error guidance no longer says `--verbose` shows the raw
  response; it says what `--verbose` shows: each request's URL and status. The
  release check, which asks for a newer version, is not logged.

## [0.18.0] - 2026-11-02

### Fixed

- Dashboard imports select the declared version and skip inactive null version
  slots. Malformed exports fail before sending a request. Updates retain backup
  revisions (unless `--hash` overrides them), preventing stale exports from
  silently overwriting newer edits; bare definitions prefetch a hash and stop
  without writing if it is missing. Offline plans describe that prefetch.
- Dashboard planning uses the shared `DescribeWrite` entry point, and the
  read-only wrapper blocks updates before their prefetch. List page-size and
  permission guidance follow the Dashboard API contract.
- PromQL NDJSON preserves scalar/string pairs in one summary record and emits
  no series rows for empty/null vectors and matrices; advisories remain visible.

- `metrics query` and `metrics query-range` accept only a reply that says
  `status: success`, names its result type and carries a result shaped like it
  (a list for vector and matrix, a `[time, value]` pair for scalar and string;
  undocumented types pass through). A reply without them, such as a proxy's page
  or a cut-short body, used to read as an empty result; it now fails with
  `PROMQL_RESPONSE_INVALID` (parse, exit 10). A reply that is not JSON at
  all keeps its `DECODE` error instead of being relabeled `PROMQL_ERROR` with
  metric-name advice.
- The server's PromQL `warnings` and `infos` are no longer dropped. The JSON
  result carries them, and with `--format ndjson` or `--fields` they arrive on
  stderr as a `query_advisories` notice, as in prometheus-cli.
- Alert management now calls the ID-based v2 API and the `/enable` toggle
  endpoint. List models read `alert_id`, and updates retain the requested ID
  when the server returns only an acknowledgement. API tests and the mock
  server now use upstream response shapes.
- Alert previews and execution share API-layer request builders. Dry-run stays
  offline and credential-free, and reports invalid base URLs. Backup/edit/restore
  preserves exact JSON numbers and removes response metadata for library users
  as well as CLI callers. Alert permission errors point at Alerts permissions.
- Dashboard guidance reports the shared `conflict` exit code correctly (11).
  Refresh the release scope documentation and companion Skill to `0.5.2`.

### Changed

- The public client composes additive `Reader` and `Writer` interfaces. The
  read-only wrapper embeds only `Reader`, so a future write without a blocking
  implementation fails to compile. Existing alert method signatures are kept.
- Alert list help and Skill guidance describe discovery across visible folders;
  use `--folder` to restrict discovery or target a non-default folder.

### Added

- Alert management: `alert list|get` discover alerts and their definitions
  (the meta store is invisible to the query commands), and
  `alert create|update|delete|enable|disable` manage them. Writes support
  `--dry-run` request plans, deletion requires `--yes`, and all are blocked
  by read-only mode with a structured `READONLY_BLOCKED` error (exit 5);
  `create` and `update` accept a full `alert get` backup and strip
  server-managed fields, and `enable`/`disable` toggle the alert without a
  definition file. `pkg/apiclient` grows `ListAlerts`, `GetAlert`,
  `CreateAlert`, `UpdateAlert`, `DeleteAlert` and `SetAlertEnabled`.
- Dashboard management: `dashboard list|get` discover dashboards and their
  definitions (the meta store is invisible to the query commands), and
  `dashboard create|update|delete` manage them from JSON files. Writes
  support `--dry-run` request plans, deletion requires `--yes`, and all
  three respect read-only mode with a structured `READONLY_BLOCKED` error;
  `update` uses an explicit or saved revision, or prefetches the current hash
  for a bare definition; a stale revision fails with a `conflict` error
  (exit 11). `pkg/apiclient` grows `ListDashboards`, `GetDashboard`,
  `CreateDashboard`, `UpdateDashboard` and `DeleteDashboard`, with write
  previews and execution sharing the API-layer request builders
  (`DescribeWrite`) so dry-run stays offline and credential-free and reports
  invalid base URLs. Backup/edit/restore preserves exact JSON numbers and
  unwraps the `dashboard get` envelope for library users as well as CLI
  callers.

### Contributors

- Thanks to @missedone, the project's first external contributor, for adding
  Alert and Dashboard management in #11 and #10.

## [0.17.0] - 2026-10-27

### Changed

- `auth reuse` prefers a long-lived credential to a browser session. A context
  without a working login (its session expired, was rejected or is absent)
  adopts a password or token already verified for the same service and
  organization, under any scheme: another context's, or one stored for this
  service that no context points at any more, paired with the usernames the
  service's contexts record. Contexts under the destination's own scheme still
  come first and a browser session comes last. A working login, including a
  working session, is never replaced automatically. A username under `session`
  or `token` is now only a label: such a context is checked instead of being
  reported `unchanged`, and a context on the same stored session no longer makes
  the command fail when that session is gone. Checks the command did not make
  before run within ten seconds (or `--timeout`), adopt only when the keychain
  itself showed the destination has no working login, and otherwise leave the
  earlier answer. A scheme supplied by flag, environment, `.env` or a credential
  variable keeps reuse within it. The decision now comes from agent-cli-kit's
  shared `reuse` package.
- The `auth reuse` result adds `scheme`, `username` and `next_steps`;
  `AUTH_REUSE_AMBIGUOUS` adds `details.candidates`.
- `auth login --browser` never overwrites the username a context records; the
  captured email is still reported.
- `config set-context`, `auth guide`, missing-credential errors, `doctor` and
  HTTP 401 errors list `auth reuse` before any sign-in step when the configuration
  file shows that a stored login could apply. A 401 on a session context offers
  `auth login --browser` instead of `config init`.
- Update the companion Skill to `0.3.11` for `auth reuse`.

### Added

- `auth reuse --from-scheme <scheme>` selects the credential stored for the
  service under that scheme; with `--from-context`, paired with that context's
  username. An explicitly selected password or token replaces a browser session
  even while it works.
- `auth login --browser` stops with `BROWSER_LOGIN_REPLACES_LOGIN` (exit 11)
  before opening a browser when the context's password or token login still
  works; `--replace` signs in anyway and reports `replaced_scheme`. When that
  check cannot read the stored password or token, it stops with
  `CREDENTIAL_STORE_INACCESSIBLE` and its host recovery before opening a browser.

## [0.16.1] - 2026-10-19

### Changed

- The `skill` commands, the Skill notice and `doctor` read the Skill version,
  load state, installed copies and agent directories through agent-cli-kit's
  `skill` package instead of a private copy. Output is unchanged.

### Fixed

- Preserve partial credential-save outcomes and return host credential-store recovery for failed login persistence or logout.

## [0.16.0] - 2026-10-12

### Added

- `config delete-context <name>` removes a context. Its stored secret (a
  password, token or browser session) is removed too, after the config file is
  written, unless another context on the same server and authentication scheme
  still uses it. Deleting the current context makes the first remaining one
  current; the only context cannot be deleted (`LAST_CONTEXT`).

### Changed

- `config get-contexts` lists contexts, matching the rest of the family; its
  output is unchanged. `config contexts` keeps working as a hidden command.
  Hints and next steps (`UNKNOWN_CONTEXT`, `CONTEXT_BASE_URL_MISMATCH`,
  `org use`, `auth reuse`) and the `--from-context` help now name
  `config get-contexts`.
- A new context name from `config init --context` or the wizard's "add" prompt
  is saved trimmed and in lower case (`--context Prod` writes `prod`), as
  `config set-context` already did. A blank `--context` fails with
  `CTX_NAME_EMPTY`. Existing names keep their spelling and still match in any
  case.
- Update the companion Skill to `0.3.10` for the context commands.
- Layered configuration, context selection, the config file write and
  `config set-context` planning now come from agent-cli-kit's `config`
  package. Commands, output, error codes, hints and the `config.yaml` format
  are unchanged. `pkg/config` keeps its exported names and registers
  openobserve-cli's settings with the kit when it is imported;
  `pkg/config.File` is now an alias of the kit's `File[NamedContext, Defaults]`
  with the same fields and methods.
- Credential validation, header encoding, keychain lookup and the credential
  recovery errors now come from agent-cli-kit's `auth` package. Messages, error
  codes and stored credentials are unchanged, and `pkg/auth` keeps its exported
  names; `pkg/auth.Credential` is now an alias of the kit's `Credential`.
- Output rendering, argv correction, the release check, and the code behind
  `pkg/credstore`, `pkg/errors` and `pkg/transport` now come from the shared
  [agent-cli-kit](https://github.com/AngelMsger/agent-cli-kit) module. Commands,
  output, exit codes, hints and stored credentials are unchanged, and
  `pkg/credstore`, `pkg/errors` and `pkg/transport` keep their exported names.
  `credstore.NewStoreWithBackend` no longer runs the macOS default-keychain
  probe: a store over a caller-supplied backend always attempts that backend.
  `credstore.NewStore`, which uses the system keychain, still probes first.
- The o3 desktop app is archived, so the `SESSION_BROWSER_MANAGED` hint, the
  missing-session recovery step, the README, the docs and the companion Skill
  no longer point to it. Browser sessions are signed in with `auth login
  --browser`.

## [0.15.0] - 2026-10-06

### Changed

- Enforce the family time-window contract on every command that takes
  `--since`/`--from`/`--to` (`search run`, `search histogram`, `trace search`,
  `trace get` and `metrics query-range`): `--since` can no longer be combined
  with `--from` or `--to`, and `--to` requires `--from`. Such a window now
  fails with a `BAD_TIME_RANGE` usage error (exit 2) before any request.
  Previously `--since` silently took precedence and `--to` on its own was
  reported as a missing time range.

### Fixed

- Preserve NDJSON continuation metadata on stderr, including projected and
  filtered empty pages. Trace notices and table footers use `--offset`; empty
  backend trace pages cannot repeat a non-advancing offset.
- Expose single-page SQL search continuation in NDJSON. When a full page has
  no larger server total, verify the next offset with at most one single-row
  read using the same SQL and resolved time window. JSON summaries and `--all`
  streaming/cap notices remain unchanged.
- Update the companion Skill to `0.3.8`, including fixed absolute windows for
  manual offset continuation and the time-window flag rules.
- List all seven sibling CLIs in the README and on the landing page, and name
  the thirteen coding agents `skill install` detects on the landing page.

## [0.14.0] - 2026-09-24
### Added

- Add `auth reuse` to verify and associate an existing matching login with a team
  context without another login or copying secrets; include dry-run and explicit
  source selection for ambiguous identities.


## [0.13.0] - 2026-09-17

### Added

- Add offline `config set-context` with target-specific presets, explicit conflict
  handling, activation, and dry-run; add `--auth-scheme`, `--credential-url`, and
  matching environment variables.
- Add `auth guide` with display-only credential pages, navigation fallbacks, and
  product-aware guidance shared by login, setup wizards, and missing credentials.

### Fixed

- Persist the personal username and authentication scheme after login; verify
  authentication and reject a mismatched service before storing credentials.
- Preserve credential-page metadata and replace configuration files atomically.

## [0.12.2] - 2026-09-16

### Fixed

- Inject a fixed release version into the update-notice end-to-end test so
  shallow CI checkouts do not depend on tag discovery.

## [0.12.1] - 2026-09-16

### Fixed

- Make the companion-Skill doctor test use both Unix `HOME` and Windows
  `USERPROFILE`, so native Windows CI validates version alignment against the
  isolated test home instead of the runner account.

## [0.12.0] - 2026-09-16

### Added

- Close the CLI/Skill upgrade loop: update notices provide ordered CLI upgrade,
  Skill refresh and agent-reload steps; versioned handshakes detect stale or
  legacy loaded Skills; `skill status` compares loaded, installed and embedded
  versions; and `doctor` reports companion-Skill state without changing its
  connectivity verdict. npm setup text now treats Skill refresh as an explicit
  post-install/post-upgrade step. Skill bumped to `0.3.4`.

## [0.11.4] - 2026-09-16

### Fixed

- Credential fallback tests now check POSIX permissions only where supported
  and verify Windows DPAPI protection through the complete store save/load path.
  This fixes the Windows CI assertion without changing credential storage.

## [0.11.3] - 2026-09-16

### Skill

- Correct shell error recovery to preserve the original exit status. Narrow
  discovery to unknown identifiers, keep incident windows fixed, and separate
  finite inspection from bounded live monitoring. Clarify pagination budgets
  and evidence-based reporting without dumping raw logs. Skill bumped to `0.3.3`.

## [0.11.2] - 2026-08-12

### Added

- **Broader skill install agent matrix.** `skill install` now treats Cursor,
  the shared Agents tree, Gemini CLI, GitHub Copilot, OpenCode, Continue,
  Windsurf, Kilo Code, and Roo Code as first-class targets alongside Claude
  Code, Codex, Grok Build, and Pi (13 agents total). Auto-detection probes
  each product's home and project markers; `--agent` accepts the full id
  list. Installation guides, generated CLI docs, and help text stay in sync.

## [0.11.1] - 2026-08-11

### Added

- **Pi skill install target.** `skill install` now deploys the companion Skill
  for Pi (`--agent pi`) to `~/.pi/agent/skills/<name>` globally and
  `./.pi/skills/<name>` with `--project`. Auto-detection probes `~/.pi` /
  `./.pi` alongside Claude Code, Codex, and Grok Build. Installation guides,
  generated CLI docs, and agent help text list the new target.

## [0.11.0] - 2026-08-11

### Added

- **Grok Build skill install target.** `skill install` now deploys the companion
  Skill for Grok Build (`--agent grok`) to `~/.grok/skills/<name>` globally and
  `./.grok/skills/<name>` with `--project`. Auto-detection probes `~/.grok` /
  `./.grok` alongside Claude Code and Codex. Installation guides, generated CLI
  docs, and agent help text list the new target.

## [0.10.0] - 2026-08-01

### Added

- **`auth login --browser` signs in through a real browser.** Instances behind
  SSO, where neither a password nor a generated token works, can now be
  authenticated from the CLI alone — previously the only path was installing the
  o3 desktop app. Capture drives a Chromium-family browser over the DevTools
  Protocol, so it works on macOS, Linux and Windows, and stores the session in
  the same keychain entry o3 uses: signing in through either client
  authenticates both. The browser profile is remembered so SSO is not repeated
  on every login; `--fresh-profile` opts out.
- **`pkg/webauth` is the shared capture core.** The cookie shaping, the
  login-success heuristic, the injected capture script and the verify-by-Ping
  contract now live in one public package used by both the CLI and o3, instead
  of being duplicated — the capture script in particular was previously trapped
  in an Objective-C string literal where a fix could never reach the CLI.

- **New error codes.** `BROWSER_NOT_FOUND`, `BROWSER_NO_DISPLAY`,
  `BROWSER_SIGNIN_CANCELLED`, `BROWSER_SIGNIN_TIMEOUT` and
  `BROWSER_LAUNCH_FAILED` cover browser sign-in; `FRESH_PROFILE_NEEDS_BROWSER`
  rejects `--fresh-profile` without `--browser`; `PROFILE_REMOVE_FAILED`
  reports a browser profile `auth logout` could not delete;
  `CONTEXT_BASE_URL_MISMATCH` reports a captured session that was stored but
  could not be recorded on the active context. All are catalogued in the
  Skill's `errors-and-exit-codes` reference.
- New dependency:
  [`github.com/coder/websocket`](https://github.com/coder/websocket), the
  WebSocket client the DevTools Protocol connection is built on. It is pure Go
  with no dependencies of its own, so `CGO_ENABLED=0` builds are unaffected.

### Changed

- **`SESSION_BROWSER_MANAGED` now points at the CLI's own browser sign-in.**
  Running `auth login` or `config init` against a context that uses a captured
  session used to direct the user to the o3 desktop app; it now offers
  `openobserve-cli auth login --browser`. The same stale instruction in the
  `CREDENTIAL_NOT_VISIBLE_OR_MISSING` next-steps has been repointed too.
- **`auth logout` now also deletes the remembered browser profile** at
  `~/.angelmsger/openobserve/browser-profile`, and reports whether one was
  there in a new `browser_profile_removed` field. Logging out previously left
  the identity provider's own session on disk, so the next `auth login
  --browser` silently signed back in as the same user.
- `auth login --browser` prints a one-line notice on stderr when it opens the
  browser, instead of producing no output at all for up to ten minutes.
- `--fresh-profile` without `--browser` is now a usage error rather than being
  silently ignored.

### Fixed

- **A browser-captured session is now actually usable.** `auth login --browser`
  stored the session in the keychain but never wrote `auth.scheme: session` to
  the config file, and nothing else could: `auth.Resolve` defaults an unset
  scheme to `basic` and `config init` refuses to write `session`. The login
  reported success while every later command either failed to find a credential
  or silently carried on with the context's stale password — so the feature
  worked only for users who already had o3, exactly the audience it exists to
  free from it. It now records the scheme and the captured email on the active
  context (creating that context when the server came from `OPENOBSERVE_URL`),
  rewriting only that context's `auth` block and leaving the rest of the file
  untouched.
- **The injected capture script is scoped to the instance's hostname.** It is
  evaluated in every document the sign-in window loads, so an identity provider
  on another origin — full-page or in an iframe — that sent its own
  `Authorization` header had that header captured, written to the user's
  keychain, and then sent on every request to the OpenObserve instance. The
  script is now inert unless `location.hostname` is the instance host or a
  subdomain of it; `webauth.ProbeJS` takes that host as a second argument.
- **Closing the sign-in window ends the command immediately.** On macOS the
  browser process outlives its last window, so the CLI never noticed and spun
  on a dead DevTools session for the full ten-minute timeout before reporting
  `BROWSER_SIGNIN_TIMEOUT` — `BROWSER_SIGNIN_CANCELLED` was effectively
  unreachable there. `Target.detachedFromTarget` is now watched alongside
  process exit.
- **`--fresh-profile` no longer leaves the throwaway profile behind on
  Windows.** The profile directory was removed without waiting for the killed
  browser to exit, which fails with a sharing violation while Chrome still
  holds handles inside it — leaving a complete profile of live
  identity-provider cookies in `%TEMP%` on every use, precisely what
  `--fresh-profile` exists to prevent. The browser is now reaped, with a
  bounded wait, before the directory is removed.
- **`auth login --browser` no longer rewrites a context that points at another
  server.** `OPENOBSERVE_URL` and `--base-url` override the server but not the
  context name, so a browser login against an overridden server stamped
  `auth.scheme: session` — and the newly captured email — onto a context still
  naming the original one. Nothing surfaced until the override went away, at
  which point that context looked up a session credential filed under a
  different server and every command failed. The write is now guarded by the
  account key both sides will actually resolve; when they disagree the new
  `CONTEXT_BASE_URL_MISMATCH` error reports that the session was stored but the
  scheme was not recorded, and how to select the right context. Creating a
  fresh context for the server just signed in to still works, including for a
  scheme-less `OPENOBSERVE_URL` with a trailing slash, whose raw and normalized
  forms used to hash to different account keys and orphan the credential.

## [0.9.1] - 2026-07-31

### Fixed

- The macOS keychain-availability probe is cached per `Store` rather than once
  per process. The answer depends on `HOME`, so a process-wide cache leaked one
  answer into every later store — in practice a test that substituted `HOME` to
  simulate a keychain-less host still reached the real keychain, and stalled on
  the very dialog the probe exists to avoid.

## [0.9.0] - 2026-07-31

### Added

- New `pkg/credstore` package: the credential store (OS keychain with a
  protected-file fallback) moved out of `internal/` so the o3 desktop app can
  use the same implementation. Both tools already share one keychain service
  name and one fallback file; a second implementation would let them diverge on
  hosts without a usable keychain.

### Fixed

- **macOS: never provoke the "Keychain Not Found" system dialog.** Storing a
  secret ran `security add-generic-password`, and when the process had no
  default login keychain the Security framework put up a modal whose default
  button — "Reset To Defaults" — resets the user's default keychain. The command
  then exited 154, surfacing as an opaque "exit status 154". The store now asks
  `security default-keychain` first, which answers the same question with no UI,
  and routes straight to the file fallback when there is no keychain to write
  to. No application should be able to raise that dialog.

## [0.8.1] - 2026-07-31

### Fixed

- A browser-captured session (`session` scheme) is no longer rejected when it
  carries an `Authorization` header but no cookies. An OpenObserve instance
  using native email + password login authenticates its own web app with a
  header built in the browser and sets no cookies at all, so a valid capture
  from one was refused with "session has no cookies" — o3's browser sign-in
  could never complete against such an instance. A session is now accepted when
  it carries cookies, an `Authorization` header, or both.

## [0.8.0] - 2026-07-16

### Added

- Windows is now exercised on a native CI runner, including the Go test suite,
  PowerShell completion generation, npm platform mapping and the npm launcher.
- Windows credential-file fallback is encrypted with per-user DPAPI. Existing
  plaintext fallback files remain readable and migrate on the next write.

### Changed

- Installation documentation now includes native PowerShell setup, checksum,
  `PATH`, environment-variable and persistent completion examples.
- README and the docs-site footer now list all five sibling CLIs, including
  the new [jira-cli](https://github.com/AngelMsger/jira-cli).
- The npm package README follows the family-canonical rich form: quick-start
  commands, checksum and companion-Skill notes, and an installation-guide link.

## [0.7.0] - 2026-07-14

### Added

- Credential-resolution failures now include an optional machine-readable
  `recovery` action for Agent hosts. When the user's home or OS keychain is not
  visible, the CLI requests one retry in host scope; `doctor` also reports a
  per-check `status` and `recovery_scope`.

### Fixed

- Keychain access failures are no longer collapsed into `AUTH_NO_TOKEN` and no
  longer steer sandboxed agents toward re-running `config init`. Browser-session
  recovery keeps o3 as the only refresh path after a host retry confirms the
  session is genuinely missing.
- Local cross-build artifacts under `dist/` are now ignored and removed by
  `make clean`, keeping release preparation from dirtying the worktree.

## [0.6.0] - 2026-07-12

### Added

- **The public auth package now supports browser-captured sessions shared with
  o3.** A `session` credential replays captured cookies and an optional
  Authorization fallback, allowing the CLI and desktop GUI to use the same
  context and keychain entry without requiring a service account.

### Fixed

- **Invalid captured sessions can no longer pass validation and produce an
  anonymous request.** Empty, malformed, cookie-less, and header-injection
  session values now fail with `AUTH_BAD_SESSION`; request decoration also fails
  closed if validation was skipped by a library caller.
- **CLI credential flows now explain that browser sessions are managed by o3.**
  Editing such a context with `config init` or running `auth login` returns the
  actionable `SESSION_BROWSER_MANAGED` error instead of falling through to the
  basic/token wizard and failing with `BAD_SCHEME`.

## [0.5.0] - 2026-06-29

### Added

- **The CLI now flags which context your commands will hit when several are
  configured.** A config can hold multiple named contexts, but an agent shelling
  out usually has no idea more than one exists — when none is selected
  explicitly it silently uses the saved `current_context` and can query the
  wrong O2 instance or org. Now, gated on `>1` context (single-context setups see
  nothing): `--help` ends with the active context, the full list, and how it was
  selected; and a real command run emits a structured `_notice` on stderr when
  the active context was chosen implicitly, so the ambiguity is visible before
  results are trusted. The notice self-silences once a context is selected
  explicitly (`--use-context` or `OPENOBSERVE_CONTEXT`); opt out entirely with
  `OPENOBSERVE_CLI_NO_CONTEXT_HINT=1`.

## [0.4.0] - 2026-06-28

### Fixed

- **An unknown subcommand of a command group no longer looks like success.** A
  typo such as `config use-contexts` (for `config use-context`) printed the group
  help to stdout and exited `0`, so an agent or script read it as a successful
  no-op. Cobra flags unknown commands only at the root; a nested non-runnable
  group instead falls through to help-and-exit-0. Every group (`config`, `org`,
  `search`, `metrics`, `trace`, `auth`, `stream`, `skill`) now returns a
  structured `UNKNOWN_COMMAND` usage error on stderr with exit code 2 and a
  "Did you mean" suggestion; a bare group invocation still prints help.

### Changed

- **The credential and config-file models are now importable too.** Following
  the API-client move in 0.3.0, the pure credential model moved to `pkg/auth`
  (`Credential`, header construction, validation, account keying, and the
  `transport.Decorator` it becomes) and the on-disk YAML config-file model moved
  to `pkg/config` (the file schema with named contexts, file IO, and context
  helpers). An external consumer — e.g. the o3 desktop GUI — can now build
  authenticated requests and read/write the same config file without
  reimplementing either. The CLI-only layered loader (flags/env/file) and the
  keychain/secret resolution stay in `internal/config` and `internal/auth`,
  which re-export the moved symbols so all existing call sites compile unchanged.
  No CLI behavior change — a package-path move plus documentation.

## [0.3.0] - 2026-06-25

### Added

- **The API client is now an importable Go library.** The HTTP client that
  powers the CLI moved out of `internal/` into `pkg/` (`pkg/apiclient`, `pkg/transport` and `pkg/errors`), so external
  Go projects — e.g. a GUI — can import and reuse it: the `Client` interface, the
  `Build` factory, the normalized models and the structured `*errors.CLIError`
  values. See the "Use as a Go library" section in the README. No CLI behavior
  change — a package-path move plus documentation.

## [0.2.4] - 2026-06-25

### Fixed

- **The companion Skill drifted out of sync with the CLI.** The agent-facing
  Skill (`skills/openobserve/`) — read by coding agents instead of `--help` —
  did not document the `{"_notice":{"update":{…}}}` stderr notice (only the
  `skill` one), so agents met an unexplained notice; nor did it list the `skill`
  command group, `config contexts` / `use-context`, the `--format table` output,
  or `--use-context`. All are now documented, and an AGENTS.md rule requires the
  Skill to be updated in lockstep with the CLI. (Skill content only — no behavior
  change.)

## [0.2.3] - 2026-06-24

### Fixed

- **The "update available" notice was suppressed on failed commands.** It was
  emitted from a `PersistentPostRunE`, which cobra runs only after a command
  succeeds — so a command that errored never surfaced the notice, even when a
  newer release existed. It now fires from `Execute` after the command runs, on
  success and failure alike. The stderr-only delivery, the skip list, and the
  `OPENOBSERVE_CLI_NO_UPDATE_NOTIFIER` opt-out are unchanged.

## [0.2.2] - 2026-06-24

### Added

- **Companion-Skill discovery for agents.** Agents sometimes shell out to this
  CLI without loading the `openobserve` Skill, bypassing the usage recipes and
  query guidance it maintains. The root `--help` now carries an `AGENT NOTE`
  pointing at the Skill; `openobserve-cli skill status` reports whether the Skill
  is loaded (via the `OPENOBSERVE_CLI_SKILL` handshake) and installed; and any
  real command run non-interactively without that handshake prints a one-line
  `{"_notice":{"skill":…}}` hint to **stderr** (stdout stays clean). The hint is
  silent for humans (TTY), self-silences once the Skill sets
  `OPENOBSERVE_CLI_SKILL=1`, and can be turned off with `OPENOBSERVE_CLI_NO_SKILL_HINT=1`.

## [0.2.1] - 2026-06-16

### Changed

- **`config init` now handles an existing configuration like the sibling CLIs.**
  When a config already exists it lists the contexts and asks whether to **edit**
  one (prompts prefilled from it, other contexts kept), **add** a new one, or
  **replace** everything — instead of silently overwriting the `default` context.
  `config init --context <name>` remains a non-interactive shortcut that targets
  a context directly and skips the prompt. Works in both the `--pretty` TUI and
  the plain (pipe-friendly) wizard.

## [0.2.0] - 2026-06-16

Completes the three pillars — metrics and traces become first-class — and adds
the highest-value query ergonomics. Still read-only.

### Added

- **Metrics (PromQL).** `metrics query` evaluates a PromQL expression at an
  instant; `metrics query-range` evaluates it across a window at `--step`
  resolution. Times are converted to the seconds the Prometheus-compatible API
  expects (PromQL uses seconds, not the microseconds `_search` needs). A bad
  expression returns a structured `PROMQL_ERROR` pointing at
  `stream list --type metrics`. Metrics are no longer queried awkwardly as SQL.
- **Traces (first-class).** `trace search` lists recent traces (trace_id,
  duration, services) — the map for finding a slow or erroring request; `trace
  get <trace_id>` reassembles every span into a parent/child waterfall with each
  span's offset from the trace start. JSON returns a nested tree; `--format
  ndjson` streams the spans flat. Parent linkage and span fields are read
  defensively, so orphaned spans surface as roots rather than disappearing.
- **Live tail.** `search tail` follows a stream like `tail -f`, polling on
  `--interval` and printing new rows as ndjson until interrupted; `--since`
  backfills a window first.
- **Large / awkward inputs.** `--sql` (and `metrics --query`, `trace --filter`)
  accept `@file` / `@-` to read from a file or stdin. `search run --all` pages
  through every matching row as ndjson, bounded by `--max` (truncation is
  announced on stderr — never silent).
- **Runtime update notice.** After a successful command, a one-line
  `{"_notice":{"update":…}}` is emitted on stderr when a newer release is
  available (24h cached; bounded; never fails the command). Silence it with
  `OPENOBSERVE_CLI_NO_UPDATE_NOTIFIER`; `doctor` also reports update status and
  takes `--no-update-check`.

## [0.1.0] - 2026-06-16

Initial release — a read-only, agent-facing CLI for OpenObserve (O2).

### Added

- **Stream discovery.** `stream list` (the high-signal map), `stream schema`,
  `stream get` and `stream stats` over logs / metrics / traces streams, so SQL
  only ever references real stream and column names.
- **SQL search.** `search run` builds a query from `--stream`/`--where`/`--order`
  or runs a full `--sql`; `search histogram` returns time-bucketed counts (the
  volume map) before pulling rows. Human time ranges — `--since 1h`, `--from`/
  `--to` as RFC3339, a date, an epoch (seconds/millis/micros) or `now-30m` — are
  converted to the microsecond timestamps the API requires.
- **Organizations.** `org list` discovers identifiers; `org use` sets the default
  one. Org objects are decoded leniently (into a raw map) so fields that vary in
  type across OpenObserve versions/editions — e.g. `plan` as a number — never
  break the response; output is a lean curated projection.
- **Auth.** Email + password (Basic) or a pre-generated token, stored in the OS
  keychain with a `0600` file fallback, plus `OPENOBSERVE_*` environment
  passthrough for headless / agent use. SSO (dex / Authentik / Okta) is supported
  via a Service Account, and a 403 returns RBAC-aware `next_steps`.
- **Setup & diagnostics.** `config init` (interactive TUI with `--pretty`, plain
  line-by-line wizard otherwise — also works over a pipe), `config show` /
  `contexts` / `use-context`, multiple kubectl-style named contexts, `auth login`
  / `status` / `logout`, and `doctor`.
- **Agent-friendly output.** JSON by default, a `{items, next, has_more}` list
  envelope, `--format json|table|ndjson`, `--fields` projection, and structured
  errors (`category` / `code` / `hint` / `next_steps` / `retryable`) mapped to
  stable exit codes (0–11). Common LLM argv slips (`--streamName`, `--limit100`)
  are corrected before parsing and echoed as a `_notice` on stderr.
- **Read-only safety scaffolding.** `defaults.read_only` /
  `OPENOBSERVE_CLI_READ_ONLY` / `--allow-writes` are wired end-to-end, ready for
  the write commands planned after v0.1.
- **Companion Skill.** An `openobserve` Skill embedded in the binary and deployed
  with `skill install`, with `references/` covering getting-started (incl. SSO),
  searching, streams and errors.
- **Distribution.** npm (`@angelmsger/openobserve-cli`), `go install`, prebuilt
  release binaries and `make install`. A generated CLI reference
  (`docs/cli/`) and a GitHub Pages landing page.

[Unreleased]: https://github.com/AngelMsger/openobserve-cli/compare/v0.19.3...HEAD
[0.19.3]: https://github.com/AngelMsger/openobserve-cli/compare/v0.19.2...v0.19.3
[0.19.2]: https://github.com/AngelMsger/openobserve-cli/compare/v0.19.1...v0.19.2
[0.19.1]: https://github.com/AngelMsger/openobserve-cli/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.16.1...v0.17.0
[0.16.1]: https://github.com/AngelMsger/openobserve-cli/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.12.2...v0.13.0
[0.12.2]: https://github.com/AngelMsger/openobserve-cli/compare/v0.12.1...v0.12.2
[0.12.1]: https://github.com/AngelMsger/openobserve-cli/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.11.4...v0.12.0
[0.11.4]: https://github.com/AngelMsger/openobserve-cli/compare/v0.11.3...v0.11.4
[0.11.3]: https://github.com/AngelMsger/openobserve-cli/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/AngelMsger/openobserve-cli/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/AngelMsger/openobserve-cli/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/AngelMsger/openobserve-cli/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/AngelMsger/openobserve-cli/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.2.4...v0.3.0
[0.2.4]: https://github.com/AngelMsger/openobserve-cli/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/AngelMsger/openobserve-cli/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/AngelMsger/openobserve-cli/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/AngelMsger/openobserve-cli/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/AngelMsger/openobserve-cli/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/AngelMsger/openobserve-cli/releases/tag/v0.1.0
