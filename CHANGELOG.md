# Changelog

All notable changes to switchboard are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v0.11.1] — 2026-12-22

A security and activity-card release. Builds move to Go 1.26.12 with updated
`golang.org/x/net` (v0.64.0), OpenTelemetry (v1.47.0), and `go-jose/v4`
(v4.1.6) to clear six `govulncheck` findings reachable on `main`. On both
Slack and Google Chat, tool and subagent activity in `status` and `stream`
modes now coalesces into a single kept card per turn — a `task_card` on Slack
and a `cardsV2` card on Google Chat — eliminating per-tool message spam,
Google Chat's 1-write/sec quota trips, and `"Message deleted by its author"`
tombstones on failed agent thread starts.

Upgrading requires no config, flag, or Slack/Google Chat scope changes. Both
platforms latch back to plain text automatically if a card payload is rejected
(or under `--googlechat-cards off`), and existing session, approval, and
outbound-ingress behaviour carries over unchanged.

### Security

- Bumped Go to 1.26.12 (go.mod and the Dockerfile's `GO_VERSION`),
  `golang.org/x/net` to v0.64.0, OpenTelemetry (`otel`, `otel/metric`,
  `otel/trace`) to v1.47.0 and `go-jose/v4` to v4.1.6 for six findings
  govulncheck reported reachable on `main`: GO-2026-7051, GO-2026-7052,
  GO-2026-6974, GO-2026-6810, GO-2026-6812 and GO-2026-6813 (#209).

### Added

- **`dev/rig`, the live test rig, in the repo.** Scripts to build and run a
  core-agent daemon with the Slack and Google Chat gateways against the real
  apps (Chat over Pub/Sub, or over HTTP through a cloudflared tunnel), from
  any machine, one at a time. Config and secrets live in
  `~/.config/switchboard-rig`, binaries, token, session database and logs in
  `~/.local/state/switchboard-rig`; nothing secret is in the checkout.
  `dev/rig/README.md` covers setting up a machine, moving the rig between
  machines, and handing the Chat app back. It complements
  `dev/demo/slack-rig` (the shipmind workload on Slack) and ignores the
  `RIG_*` variables that one reads from the shell.
- **`dev/demo/daemon --permissions MODE`.** Any mode but the default `yolo`
  also turns off core-agent's built-in allow list, so approvals can be
  tested end to end.
- **`verify-no-secrets` presubmit.** Fails on anything shaped like a private
  key or a live Slack (including rotating and refresh forms), Google API or
  GitHub (classic or fine-grained) token, in tracked files and in
  untracked ones git is not ignoring.

### Changed

- **Google Chat draws a turn's tool activity as one `cardsV2` card, kept when
  the turn ends** (#107). Under `--googlechat-cards rich` (the default) and
  `status`, `status` and `stream` turns edit a single `cardsV2` card in place
  (coalesced to at most one redraw every 3s, with backoff on errors) instead of
  posting a message per tool frame. Because Google Chat's web client collapses
  any expanded `Collapsible` section on `messages.patch`, the card stays
  uncollapsed while running (title alone in `status`; title plus the rolling
  5-line `Recent` window in `stream`) and sets `Collapsible: true`
  (`UncollapsibleWidgetsCount: 1`) on the finalising edit so the kept record
  folds to one line with the full nested subagent history under the chevron.
  Cards roll over at 60 lines (`chat.ActivityLineLimit`), elide excess lines
  in-card on unsplit bursts rather than clamping to 4 KB text, never call
  `Delete` (avoiding `"Message deleted by its author"` tombstones, with
  background retries on transient 429s), and latch back to plain text on HTTP
  400/413 card rejections or under `--googlechat-cards off`.
- **Slack draws a turn's tool activity as one `task_card`, kept when the turn
  ends** (#180). In `status` and `stream` modes on Slack, once a turn calls a
  tool, the progress placeholder becomes a single `task_card` edited in place
  (coalesced to at most one redraw every 3s, with backoff on errors) and kept
  above the answer as **Done · 40s · 12 calls** (or **Stopped**, or
  **Interrupted by a restart · N calls** across shutdown/restore). Subagent
  inner calls (`_fallback`, `propose-change`, `spawn_agent`) nest under the
  parent call that delegated to them; calls with no result in a frozen segment
  render with a neutral `–` mark (`N unfinished`). `status` keeps tool names
  and verdicts only; `stream` adds each call's argument summary, duration
  (including `<0.1s`), and a live rolling 5-line `rich_text` window beneath the
  folded card while the turn runs. Cards roll over cleanly at 400 lines, split
  around mid-turn narration, and latch back to plain text on `invalid_blocks`
  without extra scopes or manifest changes. `chat.Reply.Activity`,
  `chat.DrawsActivity`, and `chat.RetryAfter` provide the provider-neutral
  seam.

### Fixed

- **Failed `agent <name>` thread starts no longer leave `"Message deleted by its
  author"` tombstones on Google Chat.** When opening the agent's session fails
  after posting the thread starter, `startAgentThread` now edits the starter in
  place into the failure notice on `DeleteLeavesTrace` platforms instead of
  deleting it and posting a second message.
- **Google Chat rate-limit errors surface `Retry-After` and
  `google.rpc.RetryInfo` delays through `chat.RetryAfter`,** matching the Slack
  adapter so card-finalisation retries honour server-supplied backoff windows.
- **Google Chat `stream`-mode tool activity no longer trips the 1-write/sec
  per-space quota** (#107). Coalescing a turn's tool calls and subagent inner
  calls into one in-place `cardsV2` card (at most one edit every 3s) replaces
  the per-frame notice posts and per-result edits under `--googlechat-cards
  rich` and `status`.
- **Delegation argument summaries skip `include_input` / `includeInput`** so
  subagent calls show the start of `request` instead of `true`.

## [v0.11.0] — 2026-11-18

Long subagent delegations (`_fallback`, `propose-change`, and synchronously
awaited `spawn_agent`) now surface their inner tool calls live in both `status`
and `stream` modes across Slack and Google Chat, and agent frames carrying both
assistant narration text and `functionCall` parts now post both the narration
and the tool activity.

Upgrading requires no config or flag changes: switchboard uses `core-agent`
`v3.1.0+`'s existing `/sessions/<app>/<sid>/agents/<name>/events` route
automatically and disables subagent polling cleanly against older daemons.

### Added
- **Subagent inner-tool progress in `status` and `stream` modes** (#193). While a
  parent subagent call (`_fallback`, `propose-change`, or a synchronously awaited
  `spawn_agent`) is in flight, switchboard tails
  `GET /sessions/<app>/<sid>/agents/<name>/events` at ~1s until the parent call's
  `ToolResult` arrives or the turn ends, working identically across Slack and
  Google Chat:
  - In `status` mode, the single progress placeholder updates in place with the
    subagent's active tool and call count (for example,
    ``⏳ Working… 25s · running `_fallback` › `get_k8s_logs` (call 23)``).
  - In `stream` mode, inner tool calls post standalone activity notices
    attributed to the subagent (for example,
    `▸ Running **propose-change** › **vcs_clone**` ticking off in place to
    `✔︎ Ran **propose-change** › **vcs_clone**` with argument summary and `⏱`
    duration from the subagent's event timestamps, coalescing sub-second
    call+result pairs arriving in the same poll batch into a single settled
    post).
  - Synthetic subagent loop-control calls (`finish_task`, `return_result`,
    `report_done`, `report_completed`, `mark_task_done`, `schedule_next_turn`)
    are suppressed. Ordinary tools answer `404` once and are cached per session
    so repeated calls to them never poll; daemons returning `501` or `412`
    disable subagent polling for the session on the first probe; `off` and
    `indicator` modes never poll.

### Fixed
- **Agent frames carrying both narration text and tool calls no longer drop
  their tool activity**. When a single completed `EventAgent` frame carried
  assistant narration alongside `functionCall` parts, `relay` returned after
  delivering the text, skipping `postActivity` (and subagent watches) for that
  frame in `status` and `stream` modes.

## [v0.10.0] — 2026-11-18

Outbound-ingress threads posted without a `session` binding — the normal shape
when chat runs a task-per-conversation `kind: "ax"` agent or when an
independent alert task opens a thread — now carry their posted context into the
first inbound human reply, without requiring chat-history scopes on Slack or
Google Chat. Also moves the build toolchain to Go 1.26.11 for GO-2026-6859.

Upgrading requires no config or flag changes: unbound outbound posts, in-place
`PATCH` edits, appends, and continuation rollovers are tracked automatically
when `--ingress-addr` and an inbound adapter run together, and bound threads
(`session` set) continue to adopt their daemon session unchanged.

### Added
- **Unbound outbound-ingress threads carry their posted context into the first
  inbound reply** (#194). When `POST /v1/messages` omits `session` — the normal shape
  when chat runs a task-per-conversation `kind: "ax"` agent or when an
  independent incident task posts an alert — the router remembers what its
  ingress posted in that thread (including in-place `PATCH` edits, appends, and
  rollover continuations; bounded to 1024 threads, 64 messages, and 32 KiB per
  thread, and persisted in `--state-dir`) and prepends it once to the first
  human reply's `Inject`, without needing chat-history scopes on Slack or Google
  Chat. Bound threads (`session` set) continue to adopt their daemon session
  without seeding.

### Security
- **Go 1.26.11** for GO-2026-6859 (`net/http` `MaxBytesReader` header race);
  `govulncheck` now flags switchboard under 1.26.10. Both `go.mod` (which CI
  and `release-images.yml` read) and `Dockerfile`'s default `GO_VERSION` move
  to 1.26.11.

## [v0.9.2] — 2026-11-01

A follow-up to v0.9.1's asserted-caller fix, this time for mast daemons.
mast's attach surface refuses `X-Asserted-Caller`, in an ax task or running
as a daemon, so v0.9.1's default of asserting to a `kind: "mast"` daemon
agent failed every request. mast agents now default `assert_caller` to false,
as ax agents already did; every other kind still asserts.

Upgrading changes nothing that works today: a mast agent that works already
sets `assert_caller: false`, which still applies, and an explicit value always
wins. Set `true` on a mast agent only if your mast build accepts proxy
assertions, which none does yet; switchboard warns if you do, now for agents
added through the admin API as well as the config file.

### Changed
- **`kind: "mast"` daemon agents now default `assert_caller` to false**
  (#186). mast's attach surface refuses `X-Asserted-Caller` (it has no
  proxy-capable authenticator),
  so the old default, true, failed every request to a mast daemon with
  "caller is not permitted to proxy". Defaults are now: `ax` false, `mast`
  false, every other kind true. An explicit value still wins.
  - **Migrating:** nothing to do for a mast agent that works today, since it
    must already set `assert_caller: false`, which still applies. Set
    `"assert_caller": true` explicitly only if your mast build accepts proxy
    assertions; none does today.
  - An explicit `true` on a mast agent is warned about at startup, and now
    also when the admin API adds one and when a stored runtime agent is
    restored at startup. The warning about
    a mast agent asserting by default is gone, since it no longer can.

## [v0.9.1] — 2026-11-01

A fix for ax agents running mast. v0.9.0 asserted the chat user to every
agent in `X-Asserted-Caller`, and mast in an ax task, which authenticates one
bearer token, refuses that header rather than ignoring it, so no thread could
open a session. switchboard now asserts no caller to `kind: "ax"` agents by
default.

Whether the chat user is sent is now a per-agent setting, `assert_caller`, on
the agent entry next to `token_env`. Set it `true` on an ax agent whose task
runs core-agent with the gateway in `proxy_identities`, and the user goes out
on every request again, approvals included. Everything else carries over from
v0.9.0: daemon and core-agent agents assert as before, and who may answer a
prompt is still decided by `--approvers` and the personal-agent owner check.

Upgrading changes nothing configured. A `kind: "mast"` daemon agent still
asserts by default; startup now warns about it, and it needs
`"assert_caller": false` unless mast is set up to let the gateway proxy.

### Fixed
- **ax agents could not open a session with mast** (#186). switchboard
  asserted the chat user in `X-Asserted-Caller`, and mast in a task, which
  authenticates one `MAST_ATTACH_TOKEN` with no table allowing a proxy,
  refuses the header: every thread failed with "caller is not permitted to
  proxy". switchboard now asserts no caller to `kind: "ax"` agents, on the
  session, turn, event and approval requests alike.
  - New per-agent `assert_caller` (a bool on the agent entry, next to
    `token_env`; the admin API takes it too): false by default for
    `kind: "ax"`, true for every other kind, so daemon and core-agent agents
    assert as before. Set it true on an ax agent whose task runs core-agent
    with the gateway in `proxy_identities`, and the chat user goes out on
    every request again, approvals included.
  - Who may answer an ax agent's prompt is still switchboard's decision
    (`--approvers`, standing approvers, the personal-agent owner check), made
    before anything is sent. The thread names the presser, and the audit log
    still records the chat user.

## [v0.9.0] — 2026-10-31

A release about agents that are not daemons somebody runs. On Agent
Substrate an agent can be an ax task: a sandbox that suspends when idle and
wakes on the next request. An agent of `kind: "ax"` is a task template, and
switchboard gives each conversation a task of its own, or each person one
(`ax.scope: "owner"`), or everyone one (`"shared"`). It starts the task on the
first message and speaks the usual session contract to it through Substrate's
router.

**Tasks can sleep, and are cleaned up.** A conversation lets go of its streams
to the task shortly after its last turn, so ax can suspend it, and picks the
stream up again on the next message. Thread tasks quiet for 14 days are
deleted, tasks made from an older template are replaced, and the admin API
lists and deletes an agent's tasks.

**Built for Agent Substrate v1.0.** The router is reached over mTLS, with the
pod's own Substrate certificate and the servicedns trust bundle, both
followed as they rotate. switchboard speaks the ax fork rebased for v1.0
(`mastersingh24/ax` `substrate-v1-12dbe16`), whose own Task fields were
renumbered.

Upgrading is free for anyone not using ax agents: daemon agents, the chat
adapters and the admin API carry over unchanged, and everything ax is off
until an agent declares it. Two things to know. ax agents need that rebased
ax-server or a later one, since an older one misreads the renumbered fields,
plus `deploy/components/ax-router-mtls` and the pod's SPIFFE ID on ate-setup's
`--ingress-allowed-spiffe-ids`. And purser moves to v0.5.0, so under
`--admin-auth oidc` an issuer whose keys won't load now draws a 503 instead
of a 401.

### Added
- **ax agents: a task per thread** (#170, `docs/ax-backend.md`). An agent of
  `kind: "ax"` is an ax task template, and each conversation gets a task of
  its own on Agent Substrate.
  - switchboard creates the task, resumes it and waits for it to answer, then
    speaks the usual session contract to it through the atenet router.
  - A slow start shows in the thread.
  - The task's name is deterministic and recorded with the conversation, and
    a restart returns to it on the next message.
  - New settings: `ax` per agent, `--gateway-id`, and
    `--admin-ax-template-dir` for ax agents added through the admin API.
  - **Idle tasks suspend** (#171). An open stream would otherwise keep the
    task awake.
    - **When:** a conversation lets go of its streams to the task
      `ax.stream_linger` (default 1m, at least 10s) after its last traffic.
    - **Only if:** no turn is running, the agent says it is idle, and no
      approval question is waiting.
    - **After:** it reattaches on the next message, waking the task, and
      resumes the stream where it left off.
    - The idle reaper now also honours what the daemon reports.
  - **Personal and shared agents** (#172).
    - **`ax.scope: "owner"`** gives each person a task of their own, and every
      thread they start with the agent is a session in it. Its threads answer
      their owner only, messages and approval presses alike.
    - **Ownership is persisted** with the routing table and survives rebuilt
      sessions and scope changes. Others' messages are audited as
      `not_owner`.
    - **`"shared"`** is one task for everyone; startup warns.
  - **Task cleanup** (#173).
    - **Thread tasks:** a thread's task is deleted once its conversation has
      been quiet for `ax.delete_after` (default 14 days, `0` keeps). The
      thread's next message starts over and says why.
    - **Template changes:** a thread task made from an earlier template is
      replaced (`ax.replace_drifted`).
    - **Admin API:** `GET /v1/agents/{name}/tasks` lists an agent's tasks,
      and `DELETE /v1/agents/{name}/tasks/{task}` deletes one of them.
  - **The router is reached over mTLS** (#181). Agent Substrate v1.0's router
    serves TLS only and admits only allowlisted pod certificates.
    - `ax.router` defaults to
      `https://atenet-router.ate-system.svc.cluster.local`.
    - switchboard presents its podidentity pod certificate and verifies the
      router's certificate against the servicedns trust bundle, under the name
      `atenet-router.ate-system.svc`. Both files are re-read as they rotate.
    - New settings: `ax.router_credential_bundle_file`,
      `ax.router_trust_bundle_file` and `ax.router_server_name`. A runtime
      agent uses the defaults only.
    - A TLS handshake the router refuses, or that fails verification, ends a
      task start at once with that error rather than retrying until
      `ax.ready_timeout`.
    - `deploy/components/ax-router-mtls` mounts the two projected volumes. The
      pod's SPIFFE ID has to be on ate-setup's `--ingress-allowed-spiffe-ids`.
    - An explicit `http://` router still works, for development and tests.
  - **The rebased ax fork** (#182). `internal/axapi` is re-vendored from
    `mastersingh24/ax` `substrate-v1-12dbe16`, the fork rebased onto
    upstream ax for Agent Substrate v1.0.
    - The fork's Task fields are renumbered (`egress`, `http`, `idle` and
      `on_completion` are now 100 to 103), so switchboard needs that
      ax-server or a later one. An older one misreads them.
    - Templates bind one `workspace:` instead of a `workspaces:` list, and
      may set `config`.
    - A task ax reports as `Unknown` because Substrate is unreachable (Ready
      reason `SubstrateUnavailable`) fails its start with "Agent Substrate is
      unavailable" instead of a resume attempt.
    - Templates are checked against the fork's validation at startup,
      `onCompletion` included.

### Changed
- **purser v0.5.0** (from v0.1.0), for the pod-certificate and rotating
  trust-bundle sources the router client uses. One behaviour change reaches
  the admin API: under `--admin-auth oidc`, a request whose token can't be
  checked because the issuer's keys won't load now gets a 503 with
  `Retry-After` instead of a 401, so a client retries instead of discarding a
  good token.

## [v0.8.0] — 2026-10-21

A release about managing agents without restarting the gateway, and about
switchboard proving who it is. v0.7.0 put several agents behind one chat app,
fixed in a config file. v0.8.0 lets an operator add, replace and remove them
at runtime. It also lays the groundwork for doing that without a shared
secret per agent.

**An admin API.** `--admin-addr` serves `/v1/agents`, `/v1/defaults` and
`/v1/channels`. Callers authenticate through
[purser](https://github.com/go-steer/purser): OIDC for people, mTLS for
automation, or a token on loopback for a laptop. Every request needs an admin
named by `--admin-allow`. What the config file declares stays pinned. A
change that would leave a channel unable to start a thread is refused.
Changes survive a restart under `--state-dir`, and every change is audited
with who made it.

**switchboard can authenticate as itself.** Instead of a bearer token per
agent, the gateway can present one workload identity: a SPIFFE SVID, as GKE
managed workload identity delivers it, or a certificate from a standard CA.
Each agent entry then names how it is reached. A daemon has to accept mTLS
for this to be used; core-agent's support is go-steer/core-agent#1313, and
until it lands agents stay on bearer tokens.

**The daemon clients follow no redirects.** A 3xx used to be followed, and
net/http resends the bearer token on a same-host hop, https to http
included. The image is built with Go 1.26.10, for a `crypto/x509` advisory
reachable from switchboard.

Upgrading needs no flag change: everything new is off until configured. One
thing can stop a config that used to load. An agent's `daemon_url` must now
be a bare `http(s)://host[:port]`, with no path, query or user info, because
the contract's paths are appended to it. A daemon that answers with a
redirect now fails the call instead of being followed.

### Added
- **An admin API for agents** (#157, `--admin-addr`). It adds, replaces and
  removes agents, moves the global default, and sets a channel's default
  agent and allow list, all at runtime with no restart.
  - **Authentication** is by purser: OIDC for people (`--admin-oidc-issuer`,
    `--admin-oidc-audience`), mTLS over the gateway's own identity for
    automation, or a static token on loopback only.
  - **Admins** are named by `--admin-allow` (`email:`, `domain:`, `id:`).
    Every request, reads included, needs one. Email grants match only a
    verified email.
  - **OIDC off loopback needs TLS** (`--admin-tls-cert-file`,
    `--admin-tls-key-file`).
  - **A runtime agent's `token_env` must start with
    `--admin-token-env-prefix`** (default `SWITCHBOARD_AGENT_TOKEN_`), so an
    admin can't point the gateway's own secrets at a server of their choosing.
    `daemon_url` must be a bare `http(s)://host[:port]`, for config agents
    too.
  - **What the config declares is pinned** (`409`). A change that would
    break something is refused (`422`), and a channel's runtime settings
    can narrow it but not widen it past the config's defaults.
  - **Changes are saved** in `registry.json` under `--state-dir`, and every
    change is an `admin` audit record naming who made it.
- **switchboard can authenticate to an agent as itself** (#158,
  `docs/agent-identity.md`). Instead of a bearer token per agent, the gateway
  presents one workload identity through
  [purser](https://github.com/go-steer/purser)'s client half, and an agent
  entry names `auth` instead of `token_env`.
  - `--identity spiffe-files` reads an SVID from files, as GKE managed
    workload identity delivers it (`--spiffe-dir`,
    `--spiffe-trust-domain`).
  - `--identity spiffe-workload-api` reads one from a SPIFFE Workload API
    socket (SPIRE).
  - `--identity pki` uses a certificate from a standard CA.
  - `auth.method` `spiffe` requires the daemon to present `server_id`; `pki`
    verifies it against the CA, with an optional `server_name`.
  - A certificate method needs an https URL, and sends no bearer token.
  - The gateway's certificate rotates without a restart; the CA file is
    read once.
  - Existing `token_env` entries are unchanged.
  - It needs a daemon that accepts mTLS; core-agent's support is
    go-steer/core-agent#1313.
  - `pkg/daemon.Config` gains `MutualTLS`: the HTTP client authenticates, and
    no `Authorization` header is sent.

### Security
- **Go 1.26.10** for GO-2026-6809 (`crypto/x509` now distrusts compromised
  intermediate certificates), which govulncheck reports as reachable from
  switchboard under 1.26.9. The `go` directive, which the release image
  builds with, and the Dockerfile's default `GO_VERSION` both move to 1.26.10.
- **The daemon and approval clients follow no redirects.** A 3xx from a
  daemon was followed. net/http keeps the `Authorization` header on a
  same-host hop, including https to http, so the bearer token, the asserted
  caller and the message could go to wherever it pointed. The contract has
  no redirects, so a 3xx is now an error (`daemon.NoRedirects`).
- **gRPC v1.83.2** for GO-2026-6443, now that the SPIFFE Workload API client
  uses it directly.

## [v0.7.0] — 2026-10-11

A release about running more than one agent behind one chat app. A
switchboard used to front exactly one daemon. It can now front several
core-agent or mast daemons, and a person chooses which one a conversation
goes to.

**Several agents, one per thread.** A config file lists the agents, a global
`default_agent`, and per-channel defaults and allow lists. A thread belongs
to the agent it started on for its whole life, and its approvals go to that
agent's daemon. `agent` lists a channel's agents, and
`agent <name> <prompt>` starts a thread with one. A bare `agent` opens a
picker: a dialog on Google Chat, a modal on Slack. Answers and permission
questions name their agent: on Slack they post under the agent's name and
icon (with the optional `chat:write.customize` scope), and on Google Chat
the card carries it in a header.

**Google Chat threads behave.** The agent's answer starts its own thread
from a starter message, since Chat won't take an app's reply into a slash
command's thread. The ⏳ placeholder is edited into **✔ Done** or
**✖ Stopped** instead of being deleted, so turns no longer leave
"Message deleted by its author" behind. core-agent's checkpoint summaries no
longer appear before each follow-up.

**Tool notices are quieter and say more.** MCP calls show what they act on
(`pod · us-central1/std-simian-test`) rather than an output format or an
internal handle, and the marks are monochrome `▸` `✔` `✖`.

**A GKE example** (`deploy/examples/gke-demo`) runs a platform agent and a
small general-purpose one behind both gateways, with the Chat HTTP ingress,
Workload Identity and durable state.

Upgrading needs no flag or config change. Without an `agents` list nothing
about routing changes and no reply is signed. When moving to a list, make
the daemon you were using its `default_agent`, and existing threads and
approval buttons keep working without a migration. Images are built with Go
1.26.9 for the net/http advisories listed under Security.

### Security
- **Go 1.26.9 and `golang.org/x/net` v0.60.0** for net/http advisories
  GO-2026-6608, -6610, -6611, -6612, -6613 and -6617, which govulncheck reported
  against Go 1.26.6 and x/net v0.57.0. The `go` directive, which the release
  image builds with, and the Dockerfile's default `GO_VERSION` both move to
  1.26.9. The images had been building with 1.26.3 while CI used the 1.26.6
  toolchain line.

### Added
- **Several agents behind one gateway, phase 1 of multi-agent** (#140). A
  config file can register several core-agent or mast daemons (`agents`, each
  with its own `daemon_url` and `token_env`), name a global `default_agent`,
  and give a channel its own `default_agent` and an `agents` allow list.
  - A conversation belongs to the agent it started on for its whole life, and
    its approvals go to that agent's daemon.
  - With an `agents` list, the agent is written into the state records and
    the approval buttons' decision ids. Without one, nothing names an agent,
    so existing records and buttons belong to whatever the default agent is.
    Moving to a list needs no migration as long as the daemon you were using
    becomes the `default_agent`, and startup warns when that choice is left
    implicit.
  - A thread whose agent has been removed gets a notice and is not rerouted.
  - Without an `agents` list, nothing changes.
  - The admin API follows in a later phase.
- **The agent picker on Google Chat** (#140, phase 3b). A bare `/agent`
  replies with the agent list and a **Start a conversation…** button
  (`interaction: OPEN_DIALOG`). It opens a dialog with:
  - a dropdown of the space's agents, the default selected, each with its
    new `description`;
  - an optional prompt;
  - **Start**, which starts the thread exactly as the typed form does.

  A slash command with **Opens a dialog** ticked opens the dialog directly,
  but only once the app has been removed from the space and re-added: Chat
  caches a space's command settings (measured). The button works either way.
  A Slack slash command's reply now goes through the markdown conversion. HTTP ingress only. Agents gain an optional
  `description` in the config file. The listing reply is a markdown card, so
  its bold renders: the plain acknowledgment card's icon line showed literal
  asterisks.
- **Which agent answered** (#140, phase 5). With an `agents` list, answers
  and permission questions name their agent.
  - **Slack** posts them under the agent's `display_name` and new optional
    `icon_url`. This needs the `chat:write.customize` scope, now in the
    sample manifest; without it, replies go out as the app.
  - **Google Chat** heads the card with the agent's name and icon. A plain
    answer gets a card for it, as for a usage footer. A text answer leads
    with the name when it still fits one message; a longer one goes unnamed,
    so the name never changes how a reply is split.
  - `icon_url` must be https, at most 1024 characters.
  - The gateway's own messages stay the app's. A gateway without an `agents`
    list looks as before.
- **The agent picker on Slack** (#140, phase 3c). A bare
  `/switchboard agent` opens a modal (`views.open` with the command's
  trigger id): a select of the channel's agents, the default preselected,
  each with its `description`; an optional prompt; **Start**, which starts
  the thread exactly as the typed form does and tells only you. If Slack
  won't open it, or there's nothing to pick, the command answers with the
  listing as before. Needs no new scope.
- **The GKE example runs two agents** (#140). `deploy/examples/gke-demo` adds
  a small general-purpose core-agent (`general`, on `gemini-3.5-flash-lite`,
  no cluster tools) next to the platform agent. Both gateways register both
  agents, with `platform` as the default, and Chat maps slash command 100 to
  `agent`.
- **`agent`: talk to a particular agent** (#140, phase 3a).
  - `agent` lists the agents a channel offers and marks the default.
  - `agent <name> <prompt>` starts a thread with that agent. On Google Chat
    the command's own thread becomes the agent's. On Slack
    (`/switchboard agent …`) a starter message opens the thread.
  - Inside a thread that already has an agent, it names that agent rather
    than switching.
  - Commands now carry their argument text as typed and, on Chat, the
    conversation they were typed in.
  - The pickers (above) build on it.
- **A GKE deployment example: `deploy/examples/gke-demo`** (#131). It runs a
  switchboard-dedicated gke-platform-agent daemon (core-agent `:main`, ask-mode
  approvals) with switchboard's Google Chat and Slack gateways in front of it,
  in one namespace. Chat uses the HTTP ingress behind a GKE Gateway with a
  Certificate Manager map and calls the Chat API by Workload Identity, with no
  key file. Both gateways keep durable state and track `:main`. The README
  lists the one-time steps (static IP, DNS, IAM, secrets) and the cutover.

### Changed
- **Stream notices for MCP tools show what the call acts on.** The argument
  summary picked a command, path, query or URL, and otherwise fell back to the
  alphabetically first field. A GKE call then read `TABLE` (its output format),
  and `retrieve_raw` read `call_4216138` (an internal handle). Without one of
  those fields, a call now shows up to four identifier facets (kind, name,
  namespace, location) joined with `·`, such as
  `pod · us-central1/std-simian-test`. Resource paths are shortened to their
  last two ids. A facet is shown only if its value looks like a name, so a
  manifest under `resource` is skipped, and each facet is redacted on its own.
  Noise fields are never the fallback. The line stays redacted and within 120
  bytes. "One argument per call" now reads "one argument, or up to four
  identifier facets".
- **Tool notices use heavy monochrome marks:** `▸` running, `✔` succeeded,
  `✖` failed, replacing 🔧/✅/❌, which read as clutter in a busy thread. ✔ and
  ✖ carry the text-style variation selector, so clients draw the glyph rather
  than a colour emoji. Approval records ("✅ **Allowed**…") are unchanged.

### Fixed
- **No more "Message deleted by its author" on Google Chat.** Chat leaves
  that tombstone wherever an app deletes a message in a thread, so every
  turn's ⏳ placeholder left one. On Chat the placeholder is now edited into a
  final line instead (**✔ Done · 12s**, or **✖ Stopped · 12s** for a turn that
  didn't finish), and the clock is no longer moved below narration, since a
  move is a post and a delete. Adapters report it through a new
  `chat.DeleteLeavesTrace` capability. On Slack nothing changes.
  - A clock left by an earlier turn, or by a restart, is finalised as
    stopped.
  - With a queued message (#42), the next turn's clock stays above the
    previous answer instead of moving below it.
  - A crash inside the half-second persist window after an answer can make
    the restarted gateway relabel that turn's "Done" as "Stopped".
- **`agent` on Google Chat answers in a thread, not as loose messages.**
  Phase 3a used the slash command's own thread for the agent's conversation,
  but Chat won't take an app's reply into a slash command's thread. Its
  `REPLY_MESSAGE_FALLBACK_TO_NEW_THREAD` silently started a new top-level
  thread for every post (measured on the GKE deployment), so the answer
  arrived as a loose message and follow-ups would have scattered. Chat now
  starts from switchboard's own starter message, as Slack does. The Chat
  adapter also reports the thread a post actually landed in, and logs when
  Chat moved a reply, rather than claiming the thread it asked for. A long
  reply's later parts follow it there. For the outbound ingress this means a
  post's response, and the binding it makes, name the thread Chat really
  used, which can differ from the one requested.
- **The `agent` listing reads as a list**, and the startup line names the
  registered agents rather than a stale default daemon URL.
- **A multi-call tool notice on Google Chat no longer runs together on one
  line.** A frame of several calls was one markdown paragraph, and Chat dropped
  the blank lines between its calls. The header and each call are now separate
  widgets, which always stack.
- **A long structured answer on Google Chat gets its usage footer again.**
  With core-agent 2.10 the footer is added by editing the answer once its
  turn ends, and the edit was gated on the answer's *text* form fitting one
  Chat message (4,096 bytes). A structured answer goes out as a single card,
  which holds far more. So an answer that was never split, such as a pod table
  whose aligned columns rendered 23 bytes past the text limit as a 4.7 KB
  card, lost its footer. The check now follows how the answer was actually
  sent.
  - **Ingress timelines:** the same check governs when an ingress timeline
    rolls over. Under rich cards, a structured timeline now grows in one card
    (up to about 26 KB) before starting a new message, where it used to roll
    over at 4 KB.
  - **Rejected card edits:** an edit whose card Chat rejects no longer clamps
    a text too long for one message into that message. The edit fails and the
    message is left as it was.
- **core-agent's checkpoint summaries no longer appear in the thread.** After
  a turn that ends with `mark_task_done`, core-agent writes a checkpoint row
  into the session history when the next message arrives. The row is
  model-role text ("All requested tasks have been completed. Summary: …") and
  switchboard relayed it like an answer, so every follow-up question in a
  thread was preceded by it. Rows tagged `compaction` (a checkpoint or a
  summary) are now skipped, the same rule core-agent applies to its own
  history.
- **A permission prompt with buttons no longer lists its answers as well.**
  The prompt text carries the answers as a `•` list, so a platform without
  buttons can still show them, and both adapters rendered that list above the
  buttons too. Where the answers are buttons, the list is now left off. On
  Google Chat without an action URL, and anywhere the buttons can't be posted,
  the list is still there.

## [v0.6.0] — 2026-10-05

A release about reading a turn in chat. Everything here came out of watching
real turns go by on a live Google Chat rig: what the agent ran, how long it
took, what it cost, and an answer that looks like its source and not like raw
markdown.

**Stream mode shows the turn as it happens.** `progress stream` now has the
turn clock the other modes had. Each tool call is a small block: the verdict,
the command in a code block, and how long it took on its own line.

**Answers render properly on Google Chat.** Markdown tables arrive as aligned
columns, not pipe source. Inline code renders monospace in the gateway's own
cards. With `--show-usage`, every answer carries its cost footer, not only
those that happened to need a card.

**core-agent 2.10's new event order is handled.** 2.10 sends a turn's answer
before the turn's end. That put the cost footer a turn late and made a
placeholder flicker on every answer. Both orders now work.

**Approvals on Google Chat match Slack.** A Broad answer (`allow-session*`,
`allow-always`) takes a confirming second press. A permission prompt's command
renders as code that the agent can't break out of. A press from someone
other than the session's opener is no longer mistaken for an answered
question.

Upgrading needs no flag or config change. Stream-mode notices look different,
so any tooling that scraped their old one-line text needs updating.

### Added
- **`progress stream` shows the turn's clock and how long each call took.**
  Stream was the one mode that showed what the agent runs and the one mode
  with no clock, so a long turn in it gave no sign of how long it had been
  going. It now also posts the "⏳ Working… 45s" placeholder, ticking and
  deleted when the answer lands, as in `indicator`. Each finished call on a
  notice says how long it took (`⏱ 2.3s`, on its own line), measured at the
  gateway. Calls under 0.1s, and collapsed `×N` calls, show none.
- **Every Google Chat answer carries the `--show-usage` footer.** The footer
  rides a card, and an answer with no headings or rules does not get one, so
  plain answers (most of them) went out as text without the cost the
  operator had asked to see. With `--show-usage` on, a plain answer is now
  sent as a simple card of markdown paragraphs with the footer under it, as
  long as it fits in one Chat message (a longer plain answer still goes as
  chunked text, without the footer, which keeps restart delivery exact).
  Without `--show-usage`, nothing changes. Mentions are now defused in every
  answer card, as they already were in text.
- **A Broad answer takes two presses on Google Chat, as on Slack** (#92).
  The answers that outlive the request (`allow-session*`, `allow-always`)
  applied on one tap on Chat, while Slack asks first. Chat has no native
  confirmation, so the first press now swaps the buttons for a line naming
  the grant, with **Yes, allow** (the real press) and **Back** (the
  question's answers restored). It is built from the click alone, because
  the click carries its hosting card. Nothing is remembered between the two
  presses, so a restart in between costs nothing. Approver checks are
  unchanged, because only Yes reaches the router. Pub/Sub deployments render
  no buttons and are unaffected.

### Changed
- **Stream-mode tool notices show each command in a code block, with its
  duration on a line of its own.** In `progress stream`, a tool notice's
  argument was plain text after the tool name, and a frame of calls was a
  bulleted list. A call now reads as a small block: the tool and its verdict
  (`✅ Ran **bash**`), the argument in a fenced code block, and `⏱ 12s` below
  it. A frame of several calls is a summary header and one block per call. On
  Google Chat the notice is a markdown paragraph so the block renders, since
  the icon-line card can't show one. The argument passes through the same
  fence neutraliser as an approval prompt's command. The tool name is bold and
  keeps only the characters tool names are made of, so a model-supplied name
  can't carry a link or other markup. Status mode's terse line is unchanged.
- **Inline code in the gateway's own Google Chat cards renders as `<tt>`.**
  Before, the backticks showed literally, because the HTML subset those cards
  use has no monospace. `<tt>` and `<font face="monospace">` render monospace
  in a card, while `<code>` and a markdown paragraph's code span do not,
  measured on a live card.
- **Markdown tables read as tables on Google Chat.** Chat renders no tables,
  in text or in a card's `MARKDOWN`, so an agent's pipe table arrived as raw
  source. Its `| :--- | :--- |` delimiter line read like a blank first row.
  A table is now laid out as aligned columns in a code block, with a dashed
  rule under the header and right-aligned columns kept. Cell markup is
  flattened, because a code block would show it instead of rendering it:
  paired emphasis loses its markers, a code span keeps its contents verbatim
  (so `__init__.py` and `2**10` survive), and a link becomes `label (url)`.
  The match is deliberately narrower than GFM, so prose is never rewritten.
  Indented tables, list items, a pipe over a setext underline, and a table
  that padding would grow past three times its size (one very long cell in an
  early column, whose width pads every row) are left as written, with at most
  16 KB added to any one reply. Text with no
  table is unchanged, and a table already inside a code block is left alone.
  The converter is `chat.TablesToCode`, in the shared package, so Slack can
  adopt it too.

### Fixed
- **The usage footer lands on the answer it belongs to with core-agent 2.10.**
  That daemon sends a turn's answer *before* the turn-complete carrying its
  usage, where earlier ones sent it after. The footer stayed banked and was
  attached to whatever text came next, usually the next prompt's answer. Now
  the event after the turn-complete decides. A model text is the answer, the
  older order, and works as before. Anything else, or 1.5s of quiet on the
  stream, means the answer was already posted. It is then edited to add its
  footer, on both platforms (Slack's `Update` now renders the footer too). An
  answer split across messages goes without a footer rather than giving its
  cost to the next one. A boundary that nothing claims is cleared, and a text
  arriving after its turn has ended is never read as narration. So no
  leftover state can cut the next turn short or strand a stopped clock.
- **No more placeholder that appears and vanishes on every answer.** With the
  answer arriving ahead of its turn-complete, the gateway read each answer as
  mid-turn narration for a moment and re-anchored the progress placeholder
  below it, posting a new one that the turn-complete deleted a second later.
  Re-anchoring after possible narration now waits 1.5s, so the boundary lands
  first and nothing is moved. Real narration still pulls the clock below
  itself, just 1.5s later. An answer known to have ended the turn, or one with
  a queued message taken up behind it (#42), moves the clock at once.
- **A Google Chat HTTP-ingress shutdown can no longer misuse its WaitGroup**
  (#93). Shutdown drains the turns requests have started, but `Shutdown`
  gives up on its deadline with handlers still running. A handler that
  started a turn while the drain was waiting could add to the WaitGroup
  concurrently with its `Wait`, which the runtime may report as a panic.
  New turns are now refused from the moment shutdown begins, under the same
  lock that counts them. Before, a request served during Shutdown's grace got
  `200` and a turn that died at once on the cancelled context. A refused
  request is answered `503` with `Retry-After`, so the person sees Chat's
  error and can resend; nothing was started, so a resend duplicates nothing.
- **A permission prompt's command renders as code on Google Chat.** The
  question card used the HTML subset the gateway's own cards use. That subset
  has no monospace, so the fenced command showed up between literal ```
  lines. The question now renders with Chat's `MARKDOWN` text syntax, the
  same one answer cards use.
- **An agent can no longer break out of the code block on an approval
  prompt**, on either platform. The command is shown in a fenced block, and
  the tool and subagent names in code spans. A command containing ``` closed
  the block early, so whatever followed rendered as the gateway's own text: a
  fake "✅ Allowed", a reassurance, or a link, with the real command partly
  hidden. A backtick or a blank line in a name did the same to its span. Runs
  of three or more backticks in the command are now broken with a zero-width
  space, so the command still reads exactly as given (one cost: a command
  containing ``` now pastes with invisible characters). In a name, a backtick
  becomes a look-alike (ˋ) and line breaks are flattened.
- **A press from someone other than the session's opener is no longer
  reported as "answered elsewhere"** when the daemon returns 404 (#106).
  On a daemon that enforces session ACLs, answering a prompt needs write
  access. Of the identities switchboard asserts, only the opener has it, and
  anyone else gets the same 404 an ended question gets. Switchboard took that
  404 as settled: it took the buttons down and logged at INFO, while the turn
  stayed parked with no way left in the thread to answer it. Now such a press, unless a decision has already been
  recorded here, leaves the question up. The presser is told it either ended
  or only the conversation's starter can answer, the log warns and names the
  opener, and the audit record reads `refused_or_settled`. The opener's own
  press is unchanged. Letting other approvers answer under ACL enforcement
  would need the daemon to grant them write access to the session. The
  trade-off: on a daemon without ACLs, someone else pressing a question that
  really ended now gets the notice, and the buttons stay up until the opener
  presses.

## [v0.5.1] — 2026-10-04

A fix release for the Google Chat buttons v0.5.0 introduced. The HTTP ingress
they depend on cannot receive an event in v0.5.0: the first event of the first
live session failed to decode, and since Chat's HTTP delivery writes every
number as a float, no event can. This release fixes that and two more defects
found in the same session. Every HTTP fixture had been hand-written, and the
test daemon enforced no session ACL, so none of the three could show up in CI.

**Upgrade if you run `--googlechat-ingress http`.** Chat's HTTP delivery
writes every number as a float, and v0.5.0's decoder rejected the whole event
on the first one. Numbers are now normalized before decoding. Pub/Sub traffic
is untouched.

**Upgrade if you run `--approvals` against a daemon that enforces session
ACLs**, on either platform. The prompt stream was read without an asserted
caller, the daemon answered with its disguised 404, and switchboard stopped
watching for prompts after the first try. The turn then waited at the daemon
with no question in the thread. A related case remains open (#106). A press
from an approver who is not the session's owner gets the same disguised 404,
which is read as "answered elsewhere" while the turn stays parked.

**Treat any log written with `--googlechat-log-events` as sensitive.** The flag
logged each event verbatim:
- An HTTP event carries the sender's live OAuth access token and two ID tokens.
  These expire within the hour.
- Events on either ingress can carry a `configCompleteRedirectUri` token.
- A legacy-dialect event carries the app's verification `token`, a standing
  credential.

Credentials are now redacted before logging.

The button flow itself is now verified live: a mode button and an approval
both arrived as clicks, and each card was edited in place by the click's own
response. Nothing else changes, and there are no new flags.

### Fixed
- **Permission prompts reach the thread on a daemon that enforces session
  ACLs.** The prompt stream was opened with no asserted caller, as the relay's
  own credential, which core-agent's ACL does not let read another caller's
  session; it answers that with the same `404` a missing session gets, and
  switchboard gave up on the session's prompts for good on the first try
  (`ERROR … giving up on permission prompts`). The turn then sat parked at the
  daemon with nothing in the thread to press. The stream is now read as the
  caller who opened the session — the identity the event relay already
  subscribes as. Found live on Google Chat, where it was the last thing between
  `--approvals` and a working button.
- `--googlechat-log-events` no longer writes credentials into the log. An
  event on the HTTP ingress carries the sender's live OAuth access token and
  two Google-signed ID tokens in `authorizationEventObject`, and the flag
  logged the payload verbatim — so the debugging aid that exists to capture
  fixtures put a bearer token for the person typing into whatever collects the
  log. Those values, the legacy dialect's verification `token` and the
  `configCompleteRedirectUri` token are now `REDACTED`, keys kept, the rest of
  the payload byte-for-byte apart from whitespace, and a payload that does not parse is
  redacted too.
- The Google Chat **HTTP ingress decodes real events** again; in v0.5.0 it
  dropped every one. Chat's HTTP delivery spells every number as a float
  (`"offset": -3.6E6`, `"startIndex": 0.0`, `"commandId": 1.0`) and the
  generated `chat/v1` types refuse a float in an int64 field, so each event
  failed decode with an `ERROR … decode event` line and got no reply,
  whatever kind it was. Only `appCommandId` had been made
  float-tolerant, and every fixture was written with ints. Numbers are now
  normalized before decoding; Pub/Sub payloads, which already send ints, are
  left byte-for-byte as they were. Found on the first live HTTP event, which is
  now a fixture.

## [v0.5.0] — 2026-10-04

A release about what survives. Until now a restart cost every thread its
session, a Google Chat room could not answer a permission prompt at all, and
nothing recorded who in chat had told the daemon what. Each of those is now
something a deployment can rely on rather than work around.

**Conversations outlive the process** (#86, #87). With `--state-dir`, the
routing table — each thread's session, the identity its relay subscribes as,
its delivery watermarks — is written to disk, so the next message after a
restart lands in the session the thread already had, and an answer produced
during the outage is still delivered. Answers are keyed and the attempt is
recorded before the post, so across a restart each one reaches the thread
effectively once: Google Chat drops a repeat natively, and Slack checks only
the answers actually in doubt (the Slack side was verified live). With durable
state on, an idle thread's daemon streams are released after
`--session-idle-ttl` (12h by default) and re-attach on its next message.
Without `--state-dir` threads are held in memory as before and the banner says
so; answers still carry their key (a Chat `requestId`, Slack message metadata),
which changes nothing visible.

**Google Chat can approve** (#29). A second ingress, `--googlechat-ingress
http`, receives events over a verified HTTPS endpoint instead of Pub/Sub, and on
it cards carry buttons: a permission prompt becomes a card with an answer per
button, a press arrives as the person who clicked, `--approvers` applies as it
does on Slack, and the click's own response carries the edit that records how
the question ended. Pub/Sub stays the default and stays inert — no click reaches an add-on there. Every request is
checked against a Google-signed ID token, this endpoint as the audience, and a
required, pinned `--googlechat-service-account`. Broad answers have no
"are you sure" step on Chat yet (#92).

**Approvals are narrower and more honest.** `--standing-approvers` (#85) names
who may press `allow-always`, the one answer that outlives the room it was
pressed in. An answer to a mast write-gate park waits up to fifteen minutes for
the resume turn it releases, and is no longer reported as lost when it was not
— the respond half of #84; the change-set card and edit are still open.
A thread whose session the daemon lost recovers on the next message whoever
opened the session, and an ACL refusal is no longer mistaken for a lost
session (#88).

**`--audit-log` records every turn and press** (#89): one JSON line joining the
platform's message ID, the asserted caller, the session and the outcome —
never the message text. Switchboard is the only component that sees both ends
of that link.

Upgrading needs no configuration change: no new feature is on by default, and
`--standing-approvers` defaults to `channel`, no tighter than `--approvers`.
The fixes do change default behaviour — a mast park press waits longer, a lost
session is dropped with a notice instead of failing every turn, and
`approval.Client.Respond` now honours the caller's deadline rather than capping
it at 30 seconds. With approvals on, the banner now states on every start
whether a standing grant needs more than any other answer.
`google.golang.org/grpc` moves to v1.83.1 for GO-2026-6348.

### Added
- `deploy/slack/app-manifest.yaml`: the Slack app as a manifest — Socket Mode,
  `app_mention`, interactivity, the `/switchboard` command, and the bot scopes
  the adapter's API calls need, including the optional `*:history` scopes for
  restart verification. Paste it to create the app or to update an existing
  one, so its configuration lives next to the code that depends on it instead
  of only in the console.
- **Answers are delivered effectively once across a restart.** With
  `--state-dir`, each answer is keyed by its session and seq and the attempt
  is written to the state file before the post, so a restarted gateway knows
  exactly which answers may already be in the thread. Google Chat drops a
  repeat natively (the key becomes the message `requestId`). On Slack the key
  rides in message metadata and only a possibly-posted answer is checked
  against the thread first — which needs the optional `*:history` scopes;
  without them, or for a message Slack has not yet returned, the worst case is
  one duplicate. `chat.Reply` gains `Key` and `Verify`.
- `--state-dir` makes **conversations survive a restart** (#86). The
  conversation → session routing table — each thread's session, the identity
  its relay subscribes as, its delivery watermarks, plus ingress bindings and
  `progress` overrides — is snapshotted to `state.json` (debounced; written
  to a temp file, synced and renamed; once more at shutdown). After a restart
  the next message in a thread goes to the session it had instead of a new
  one; recently active threads re-attach at boot so an answer produced during
  the outage is still delivered, older ones on their next message or on a
  press. Delivery is at-least-once across a crash and exact across a clean
  shutdown; questions on screen are not asked again; a frozen placeholder is
  taken down. An unparseable file is moved aside with an error; an unwritable
  directory stops the run at startup. Threads untouched for 30 days are
  forgotten. Also `$SWITCHBOARD_STATE_DIR` and `state_dir` in the config
  file, and a `deploy/components/durable-state` kustomize component adding
  the volume. Without it nothing changes, and the banner says threads are in
  memory.
- `--session-idle-ttl` releases an **idle conversation's daemon streams**
  (#87): with `--state-dir`, a thread with no traffic for the TTL (default
  `12h`, `0` = never) closes its relay and prompt streams and re-attaches on
  its next message, instead of holding both open until a restart. Turns in
  flight and outbound-ingress-bound threads are never reaped. A TTL without
  `--state-dir` is refused. Also `$SWITCHBOARD_SESSION_IDLE_TTL` and
  `session_idle_ttl` in the config file.
- `--audit-log` writes an **ingress audit record** (#89): one JSON line per
  turn and per approval press, joining the chat message (the platform's own
  message ID), the asserted caller, the `app/sid` session and the outcome —
  the link between "who said it in chat" and "what the daemon was told", which
  switchboard is the only component able to see and previously wrote nowhere.
  Never the message text. `stdout` keeps it apart from the operational log on
  stderr; a file is appended to, created `0640`, and a run that cannot open it
  does not start. Also `$SWITCHBOARD_AUDIT_LOG` and `audit_log` in the config
  file. `chat.Message` gains `MessageID`, filled by both adapters.
- Google Chat cards carry **buttons on the HTTP ingress** (#29), which puts
  Google Chat on the approval gate: a permission prompt renders as a card with
  a button per answer, a press reaches the router as the person who clicked,
  and `--approvers` narrows it exactly as it does on Slack. The welcome and the
  `progress` ack get back the row of mode buttons #52 removed. Over Pub/Sub
  nothing changes — no click reaches an add-on there (#28), so every card
  stays inert and a question still arrives as prose.

  A click is answered in its own response: the edit recording how the
  question ended goes back as an add-on `updateMessageAction`, so the card
  changes the moment it is pressed — and the same edit is sent over REST right
  after, because nothing confirms the response landed or that Chat accepted
  the card in it. A press slower than ten seconds is acknowledged with `{}`
  and its edit follows over REST; a refused or stale
  press leaves the question alone and says why beside it. A legacy-dialect
  click is acknowledged and answered over REST.

  Each button sends its click to the endpoint's full URL — Chat's add-on
  runtime fails a bare function name without sending anything — so the gateway
  uses `--googlechat-endpoint-url`, or learns the URL from the first verified
  event; until then a card that would carry buttons goes as text. A run with
  approvals on whose Chat answers cannot be buttons (Pub/Sub, or cards off)
  says so at startup. Broad
  answers get no "are you sure" step on Chat yet, unlike Slack: Chat has no
  native confirmation.
- `--standing-approvers` gates the one answer whose reach is not bounded by the
  room it was pressed in (#85): `allow-always`, which saves a grant to the
  daemon that outlives the session. Under the default `--approvers channel`,
  anyone who could post in a room could also write that standing grant; now a
  run can let the room approve calls while naming who may make one permanent.
  A standing press must pass both lists, so this only narrows, and someone it
  refuses is told **Not a standing approver** and can still answer for the
  request. Also `$SWITCHBOARD_STANDING_APPROVERS` (an empty value is refused,
  like `$SWITCHBOARD_APPROVERS`) and `standing_approvers` in the config file,
  per channel too. `nobody` turns permanent grants from chat off and keeps
  one-shot approvals. Defaults to `channel` — no tighter than `--approvers` —
  so nothing changes on upgrade, and the approvals banner now says on every
  start whether a standing grant needs more than any other answer, and warns
  when no approver is also a standing approver.
- Google Chat can receive over **HTTP** instead of Pub/Sub (#29):
  `--googlechat-ingress http` serves `POST /chat` on `--googlechat-listen`, and
  the Chat app's connection settings name that URL instead of a topic. Same
  events, same decoder, same egress — nothing below the adapter can tell which
  transport a turn arrived on. Pub/Sub stays the default, because it exposes no
  inbound surface; this one is a public endpoint, and what it buys is everything
  needing a synchronous response: the card clicks this release adds, and the
  dialogs #29 may add later.

  Every request is verified before its payload is read: a Google-signed ID
  token, taken from the `Authorization` header or the body's
  `authorizationEventObject.systemIdToken` (Chat sends both, so a proxy that
  strips the header does not break delivery), checked against this endpoint's
  URL as the audience and against `--googlechat-service-account` as the caller.
  That last one is required and has no unpinned mode — every Workspace add-on's
  traffic is signed by an address of the same
  `service-<project number>@gcp-sa-gsuiteaddons.iam.gserviceaccount.com` shape,
  so a check that stops at "Google signed it" accepts every add-on on the
  platform as this one. `--googlechat-endpoint-url` pins the audience for
  deployments behind something that rewrites `Host`.

  A verified request is answered `200 {}` at once and the turn runs behind it:
  Chat allows the endpoint ~30 seconds and a turn is routinely longer, so the
  answer arrives in the thread over REST as it always has. An event the gateway
  cannot act on is answered `200` too, for the reason Pub/Sub events are always
  acked — a retry would be a duplicate turn rather than a second chance.
  Shutdown drains the turns already in flight. `deploy/README.md` covers the
  port, the NetworkPolicy rule and the certificate this needs in-cluster;
  `docs/googlechat-setup.md` covers the console side.
- `docs/googlechat-setup.md` documents the Chat **service identity** step
  (`gcloud beta services identity create --service=chat.googleapis.com`).
  Enabling the Chat API is not sufficient and the omission is invisible: both
  registrations resolve to the same service account, so every IAM check passes
  while Chat drops all deliveries upstream of anything observable — no requests,
  no audit entries, no errors, over Pub/Sub or HTTP. The console's "Service
  account email" field is the one marker. Also lists what has been ruled out
  empirically as causing the same symptom, so the two days it cost in a sibling
  project are not spent again.
- `docs/DESIGN.md` §3.4 designs the Google Chat HTTP interaction endpoint (#29)
  ahead of building it: ingress as a per-deployment choice with Pub/Sub still
  the default, request authentication (the part with no Pub/Sub analogue, where
  authorization was the subscription's IAM), the ~30-second response budget, and
  what gating buttons on the ingress requires of the card builder. Records that
  HTTP delivery serializes numbers as proto-JSON floats where Pub/Sub sends
  ints — which the `commandID` decoder then rejected into a silent zero (fixed
  below), so an HTTP deployment would have dropped every command while the
  fixtures stayed green.

### Fixed
- An answer to a **mast write-gate park** is no longer cut off by a slow
  resume turn and then reported as undelivered (#84). mast serves its durable
  parks on `/perms` as `control_plane_write` prompts and replies to
  `/perms/respond` only after the turn the answer releases has run, on the
  request itself; switchboard capped every respond at 30 seconds, so a longer
  turn was cancelled mid-run and the thread was told "that answer didn't reach
  the agent — try pressing again" about an answer that had. A press on that
  kind now waits up to fifteen minutes, one that still runs out (or is cut by
  shutdown) is reported as possibly in force rather than as worth retrying,
  and `approval.Client.Respond` honours a caller's own deadline instead of
  capping it. The question for that kind also says that, where the gate takes
  an edited call — mast's does, and no button offers it — that answer is given
  at the agent.
- Bumped `google.golang.org/grpc` to v1.83.1 (GO-2026-6348, heap exhaustion
  via HTTP/2 DATA frame fragmentation, reachable through the Pub/Sub
  subscriber; `govulncheck` was failing the build against v1.83.0).
- A thread whose session the daemon has lost recovers on the next message,
  whoever opened the session (#88). The discard-and-notice path ran only for a
  session adopted through the ingress, so a session switchboard created itself
  — the common case — that came back `404`/`410` left its dead entry in the
  map, and every later turn in that thread failed the same way until the
  process restarted. Its relay, likewise, reconnected forever to a stream that
  could never return. Both paths now drop the entry, unbind only if it was a
  binding, and tell the thread; the wording still distinguishes a session the
  thread was following from one opened for it, and a turn left waiting on a
  lost stream has its "Working…" placeholder taken down.

  A 404 on inject is no longer taken at its word. Under ACL enforcement
  core-agent refuses a caller with the same 404 a missing session gets, so
  the second person to reply in someone else's thread looks exactly like a
  lost session — for adopted sessions this was already misread. The router
  now confirms by probing the session as the identity its relay subscribes
  as, and keeps the entry unless that probe is refused too; the refused
  caller gets the ordinary failed-turn notice.
- The Google Chat decoder reads a command ID spelled as a whole-number float
  (`"appCommandId": 100.0`), which is how proto-JSON — and so the HTTP ingress
  — serializes the integer Pub/Sub delivers as `100`.
  `strconv.ParseInt` rejects that spelling, and the decoder deliberately never
  errors, so the ID became `0`, matched no configured command, and the command
  was dropped with nothing in the logs. Pub/Sub never sends that spelling;
  the HTTP ingress in this release does, and this fix landed ahead of it so
  that every command on it was not silently dropped. A value that is not
  actually an integer (`1.5`) or does not fit (`1e20`) still decodes to `0`.

### Changed
- The Google Chat adapter's event handling is split from its Pub/Sub envelope:
  `dispatch` now owns only the ack, and `handleEvent` takes the raw payload. No
  behaviour change — groundwork for the second ingress (#29), whose equivalent
  of "always ack" is "always answer 200".

## [v0.4.0] — 2026-09-04

A release about what switchboard says while it works. No new surface, no new
verb, nothing a room can do that it could not do before — three things that
were reporting badly now report honestly, which is the difference between a
gateway you can run and one you can only watch.

**A thread that does not wait its turn keeps its clock** (#42). One progress
placeholder is kept per conversation, and every way a turn could end used to
delete it — so asking a second question before the first had answered cost the
second turn its clock, its elapsed time, and, if the timing was unkind, its
usage footer to the wrong answer. An answer with something queued behind it now
re-anchors the placeholder below itself instead of retiring it, a turn that
narrated or died freezes it rather than deleting it, and a backlog that went
stale across a stream outage resynchronises on the next idle daemon. This needs
a daemon that advertises `inbox` events; without one the previous behaviour
applies unchanged and switchboard says so once at stream open.

**Every log line carries a severity** (#49). Records were ingested at
`DEFAULT`, so nothing in a deployment could alert on an error and nothing
reached Error Reporting. All ~100 call sites are now classified against one
rubric, JSON renders Cloud Logging's `severity` in Cloud Logging's vocabulary,
and the two optional listeners' own runtime errors — a recovered handler panic,
a failed TLS handshake — stop bypassing the logger entirely. There is no
`DEBUG` and no `--log-level`. Structured attributes are still to come.

**Pushing a tag is the whole release** (#76). The GitHub Release is built from
the tag's own changelog section rather than by hand, which is why v0.2.0 and
v0.3.0 shipped images and signatures but no release. This is the first tag
where that step is not a thing anyone has to remember.

Upgrading costs one thing: eight startup warnings dropped the `warning:` they
carried in their own text, because the level says it now. A run that greps its
own logs for `warning:` should grep for `WARN`.

### Added
- Pushing a tag now publishes the GitHub Release, not just the image.
  `release-images.yml` grows a `github-release` job that builds the notes from
  the tag's own `CHANGELOG.md` section under the `go install` / `docker pull` /
  `cosign verify` preamble, and `CONTRIBUTING.md` records the three steps of
  cutting a release. The step had only ever been done by hand, which is why
  v0.2.0 and v0.3.0 shipped images and signatures but no release — the two tags
  where the tag was the last thing anyone did. It runs after the image is pushed
  so the `docker pull` in the notes works the moment the notes are readable, a
  tag with no matching changelog section fails rather than publishing an empty
  body, and an existing release — a draft included — is left alone, so
  hand-written notes still win by being drafted before the tag.
- Log lines carry a severity (#49). Text renders it in its own fixed-width
  column between the timestamp and the program name; JSON renders it as
  Cloud Logging's `severity`, in Cloud Logging's vocabulary (`INFO`,
  `WARNING`, `ERROR`), so an alert policy and Error Reporting see the failures
  without a parser in between. Records used to carry no level at all and were
  ingested at `DEFAULT`. All ~100 call sites were classified: `ERROR` for work
  switchboard could not do that costs a user or a turn, `WARN` for degraded but
  still going, `INFO` for lifecycle. There is no `DEBUG` and no `--log-level`.
- Runtime errors from the `--metrics-addr` and `--ingress-addr` listeners go
  through switchboard's logger at `ERROR`, prefixed with the listener's name
  (#49). `http.Server.ErrorLog` was unset, so `net/http` wrote a recovered
  handler panic or a failed TLS handshake to stderr through the log package's
  default logger — unstamped, and under `--log-format json` unparseable lines
  in the middle of the stream. A multi-line record — the stack dump that comes
  with a recovered panic, a Chat payload under `--googlechat-log-events` —
  stays one record: `json` escapes the newlines, and `text` now writes the
  continuation lines under a `    | ` gutter so none of them reads as a record
  of its own.
- Switchboard reads the daemon's `inbox` events, and warns at stream open if a
  daemon does not advertise them. They are the only description of a message's
  life before it becomes a turn, and the only way to know a session has work
  waiting behind the turn it is running.

### Changed
- Eight startup warnings dropped the `warning: ` they carried in their own
  message text; the level says it now, once, in a place a filter can see (#49).
  A run that greps its own logs for `warning:` should grep for `WARN` instead.
- The `Logf` field on both adapters' `Config` takes `chat.Logf` (#49), aliased
  to the same type the binary builds, so an adapter outside this module can
  still supply one. Naming the level type is what supplying it requires, and
  the renderers live under `internal/`.

### Fixed
- A second question asked before the first has answered no longer costs the
  second turn its progress placeholder and clock (#42). One placeholder is kept
  per conversation, so the first answer used to delete the message the second
  turn was counting on; an answer with something still queued behind it now
  re-anchors the placeholder below itself instead of retiring it, and the turn
  that picks the queued message up restarts its clock. The other two ways out
  of a turn are covered as well: a turn that narrated before finishing, and one
  that died on a `turn-error`, both freeze the placeholder for the queued turn
  rather than deleting it — the failure notice goes in below it and the
  placeholder moves back to the bottom. Needs a daemon advertising `inbox`;
  without one the previous behaviour applies unchanged.
- A stale backlog resynchronises on any idle daemon, not only one this
  connection watched start a turn. An `inbox` `dequeued` lost to a stream
  outage is never replayed — those events carry no `seq` — and the resync it
  needs used to be gated on a flag that the ordinary `turn-complete` path
  clears and a fresh connection never sets, so the lost id could strand a
  frozen placeholder under every answer for the life of the session.
- A follow-up message no longer discards the accounting of the turn already
  running, so the first answer keeps its usage footer instead of posting bare
  and having its spend folded into the follow-up's footer (#42). That covers
  the window after `turn-complete` too, where the turn is over but the answer
  carrying its figures has not arrived; conversely a turn that dies on the
  daemon's idle boundary now drops its figures the way a `turn-error` already
  did, so they are not billed to whatever answers next.

  Not fixed, and now the whole of what is left on #42: which turn an answer
  belongs to. `turn-complete` names a prompt id minted at turn start rather
  than the one `inject` returned (go-steer/core-agent#943), so switchboard can
  tell that another turn is owed but not which turn a given answer settles. In
  a thread running two overlapping turns a usage footer can still land on the
  wrong answer.
- `internal/version.Version` is `v0.4.0-dev`, so a build off main no longer
  claims to be the release that just shipped (#43). Same window
  `verify-version-fallback` keeps short after every tag.
- Documented image tags carry no `v`. `release-images.yml` builds them with
  metadata-action's `{{version}}`, which strips it — the registry holds `0.3.0`,
  `0.3`, `0`, `latest` — but the v0.3.0 notes, `deploy/README.md`, the README's
  cosign example and the workflow's own header comment all wrote `vX.Y.Z`, which
  is a pull that 404s. The Go module path keeps the `v` and is unchanged; only
  the image tag drops it, which is what made the two easy to conflate.

## [v0.3.0] — 2026-09-03

A release about answering back. v0.1.0 and v0.2.0 were one-directional: a room
watched a turn happen and could start another one. Two things here let the room
act on a turn in flight, and a third lets an operator describe the room itself.

**A blocked tool call becomes a question in the thread** (#40). A permission
prompt used to park a turn until whoever started it noticed a console; it now
reaches the people already in the conversation, with buttons, and the answer
releases the call. **Off by default, and turning it on is a real grant** —
anyone who can post in a conversation can answer its prompts, and some of those
answers outlive the request that raised them. Because that is a grant rather
than a rendering choice, it is announced on every start, like the outbound-only
banner. `--approvers` (#65) narrows who may answer to a named list, and the
banner says which posture is in force.

**Every setting now has one home** (#71). Twenty-three flags had grown nine
environment alternatives one at a time, so a Deployment set some settings under
`args:` and others under `env:` with no rule explaining which; `--config` reads
them all from JSON, with precedence **explicit flag > `$SWITCHBOARD_*` > file >
built-in default**. But the reason the file exists is the two things a flag
cannot do at all: hold structure — `ingress_allow` and `googlechat_commands`
stop being a list and a map flattened into one string — and scope a setting to a
channel. A `channels` block keyed by the platform's channel ID scopes
`approvals`, `approvers`, `progress_mode` and `show_usage`, which is what #65
wanted and could not express, since a flag has nowhere to put the channel. A
config file is the artifact designed to be checked in, so a key that reads like
a credential or a value that looks like a live one stops the run; unknown keys,
a missing `--config` target, and a channel key that is not the shape of a
channel ID are all startup errors, on the rule that a setting which silently
fails to apply is a security bug — the version of it that matters being a
narrowed approver list quietly becoming an open one.

The `deploy/` manifests moved onto that file: each overlay carries a
`config.json` that a `configMapGenerator` turns into a content-hashed ConfigMap,
and the container's argv is `--config` alone, because any setting left in
`args:` would outrank the file and an operator's ConfigMap edit would do nothing.

Two things carry over unchanged. **Google Chat still runs over Pub/Sub**, with
no card clicks (#28) — though the blame is now correctly assigned: that is the
**add-on** framework's limit rather than Pub/Sub's, and #29 still tracks the
HTTP interaction endpoint that would deliver them (#69). That bounds the
feature above: **approvals are answerable on Slack only.** A Chat room is
posted the same question with its options listed as prose — written once in
`chat.DecisionText` so a platform that cannot collect an answer still shows a
person one they can act on by other means — but no press can reach the gateway,
so the turn stays blocked until it is answered somewhere else. And **long-turn
progress still defaults to `indicator`**.

Upgrading from v0.2.0 needs no configuration change: every flag still exists and
still outranks the file, so an existing invocation keeps working untouched. What
changed shape is the shipped manifests — applying `deploy/overlays/slack` or
`deploy/overlays/googlechat` now creates a ConfigMap and a one-argument
container. Consumers should pin `v0.3.0` rather than a pseudo-version;
`switchboard version` reports it, whether the binary came from
`go install …@v0.3.0` or from `ghcr.io/go-steer/switchboard:0.3.0` — the module
version keeps the `v` and the image tag does not.

### Added
- Gateway config file (#71): `-c` / `--config` (or `$SWITCHBOARD_CONFIG`) reads
  every setting from JSON, with precedence **explicit flag > `$SWITCHBOARD_*` >
  file > built-in default**. Twenty-three flags had grown nine environment
  alternatives one at a time, so a Deployment set some settings under `args:`
  and others under `env:` with no rule explaining which; the file gives every
  setting one home. But the reason it exists is the two things a flag cannot do
  at all: hold structure (`ingress_allow` and `googlechat_commands` stop being
  lists and maps flattened into one string), and scope a setting to a channel.
  - **Per-channel settings.** A `channels` block keyed by the platform's channel
    ID scopes `approvals`, `approvers`, `progress_mode` and `show_usage`, over a
    `defaults` block that scopes them process-wide. #65 wanted "the SRE channel
    approves prod, a scratch channel approves nothing" and shipped global
    because a flag has nowhere to put the channel. A block outranks even a flag
    you passed — the flag says "everywhere" and the block says "here" — and a
    key that is not the shape of a channel ID on the platform being bridged is a
    startup error, since `"#sre"` is the obvious thing to write and would match
    nothing while reading as a room that had been narrowed.
  - **A channel's approver list replaces the wider one** rather than extending
    it: the block answers "who may approve here", and the additive reading
    cannot express *fewer* than the default at all. So a channel can widen as
    well as narrow — `["channel"]` puts a room back to anyone who can post in it
    — and the startup banner counts both postures rather than implying the
    default is a floor.
  - One resolver now serves every channel-scopable setting. Before this, the
    progress mode had `progressFor` and everything else was read straight off
    the router, which is the asymmetry that would have made the third scoped
    setting invent a third lookup.
  - **Credentials are refused, not documented against.** A key that reads like a
    credential, or a value that looks like a live one (`xoxb-…`, a PEM header),
    stops the run; tokens are named via `*_token_env` and held in the
    environment, as they already were for flags. A config file is the artifact
    designed to be checked in, which is why this is enforced.
  - Unknown keys are refused, a `--config` naming a file that is not there is a
    startup error, and there is no auto-discovery of a file in the working
    directory. All three are the same failure class: a config that looks applied
    and is not — and the version of it that matters is a narrowed approver list
    quietly becoming an open one.
  - Startup says which file it read and which channels it configured, and a
    `progress` command that contradicts a channel's `progress_mode` logs the
    divergence: a chat command is the one setting reachable from inside a room,
    so the account of why a channel stopped matching its own block should not be
    a message that has scrolled away.
  - **The `deploy/` manifests moved onto the file.** Each overlay carries a
    `config.json` that a `configMapGenerator` turns into the ConfigMap the base
    mounts at `/etc/switchboard/config.json`, and the container's argv is
    `--config` alone. Leaving any setting in `args:` would have been worse than
    verbose: a flag outranks the file, so an operator would edit the ConfigMap,
    roll the pod, and see nothing change. Generated rather than hand-written
    because the name then carries a content hash — switchboard reads the file
    once at startup, so `kubectl apply -k` has to roll the Deployment when the
    config changes, and a ConfigMap edited in place would not. The Google Chat
    overlay's Deployment patch is gone entirely, every arg it appended now being
    a key; the Slack patch keeps only its two `secretKeyRef` entries, which is
    the shape the split was aiming for — credentials in the pod spec, settings
    in the file. `namespace:` moved from the base to both overlays, because a
    generated resource is namespaced by the kustomization that generates it: set
    in the base, the ConfigMap lands in `default` while the Deployment does not,
    and kustomize rewrites a name reference only within one namespace, so the
    pod would mount a hashed name that exists nowhere.
- `--approvals`: relay a blocked tool call into the thread as a question with
  buttons, and send back what someone presses (#40). A permission prompt that
  used to park a turn until whoever started it noticed a console now reaches the
  people already in the conversation, and the answer releases the call. **Off by
  default, and it is a real grant to turn on**: anyone who can post in a
  conversation can answer its prompts, and some of those answers outlive the
  request that raised them. Because that is a grant rather than a rendering
  choice, it is announced on every start, like the outbound-only banner.
  Ignored under `--outbound-only`, which warns — there is no turn to unblock.
  - Subscription is gated on the capabilities frame — can this session ask? —
    rather than on a turn state saying it is asking right now. The backend
    declares an `awaiting_permission` state and emits it nowhere, so waiting for
    it would relay no prompt on any build shipping today. The cost is a second
    stream per session whose agent registered a broker; nothing is lost by
    attaching early, because a new subscriber is seeded with every prompt already
    pending. One watcher per session no matter how often the event stream
    reconnects, and it reconnects on its own without a cursor for the same
    reason.
  - A question is asked once, however often the prompt stream is cut. The
    seeding that removes the need for a cursor also redelivers everything still
    pending on *every* resubscription, and an idle stream is cut routinely, so
    each reconnect would otherwise add another copy of the same unanswered
    question with its own live buttons. The record of what has been asked is
    kept per session and the claim is given back if the post fails, since the
    next reconnect's seeding is the only retry there is. A stream that carried a
    prompt resets the reconnect backoff, as the event relay's does — without
    that, a session whose stream is cut periodically settles at the ceiling and
    the next question waits that long before anybody sees it.
  - A press names the session that asked, not just the prompt. A conversation's
    session can be replaced while a question is still on screen with live
    buttons, and answering it against whatever session the thread holds now
    would apply a decision — possibly a standing one — to something that never
    asked. Refused, and said so in the thread.
  - A press that does not reach the backend says so in the thread. It is the one
    inbound action with no reply of its own: the button flashes, the platform
    considers it delivered, and without a notice the person who pressed it
    watches an agent stay blocked with every appearance of having unblocked it.
  - An answered question is edited to record how it ended and who ended it, and
    the buttons come down with the edit. A question that stays pressable after
    it has been settled is worse than one that never rendered: it invites a
    second press that answers nothing, and it leaves a thread nobody can read
    the outcome off afterwards. The record keeps the question above it — an
    audit line reading "Allowed once by ana@example.com" with the command it
    allowed gone is not one — and it is phrased from the decision switchboard
    validated rather than from the label the platform round-tripped back, so
    nothing arriving from outside is rendered as a claim about what a person
    authorized. The approver named is the one the backend says it recorded; an
    approval it could attribute to nobody says that rather than reading as
    fine. A press that finds nothing left to answer marks the question settled
    without naming a decision, because switchboard does not know which one was
    made. Records are ranked rather than first-come: the one naming an approver
    outranks the one that names no decision and replaces it, whichever of two
    simultaneous presses returns first, and claiming the record and writing it
    are one step so the thread ends up in the order they were claimed.
  - Where the record cannot go onto the question it goes beside it. That covers
    a press naming a question this process never asked — a session adopted
    across a restart, or one the bounded record dropped — a platform that did
    not say which message was pressed, an adapter that cannot edit at all, and
    an edit that simply failed. A press is the one inbound action with no reply
    of its own, so every one of them has to end in something to read. Said on
    every such press rather than only the first, because those buttons stay
    live.
  - An edit that failed keeps its claim instead of giving it back. Handing it to
    a later press sounds generous, but the prompt is spent by then, so the only
    record that press could write is "no longer pending" — over an approval that
    was applied and named an approver. Nor is it reported as a failed press: the
    decision took effect whatever the thread ends up showing.
  - A press arriving where no session is bound at all is told so, rather than
    only logged. Nothing repopulates the session map at startup, so a restart
    leaves live buttons over a thread that cannot answer them until somebody
    posts in it again — the case with the most stale buttons on screen was the
    one saying nothing.
  - Every field interpolated into a question or its record is clamped, not just
    the detail: the tool, the asking agent, and the approver the daemon reports.
    All are unbounded on the wire, and the approver lands on an audit line, so
    it is flattened onto one line too — a name spanning a blank line would
    render as a second verdict under the real one.
  - A question is dropped from the record set the moment a decision is written
    onto it. Nothing outranks that, so nothing needs it again, and it is by far
    the largest thing the set holds.
  - An answer the daemon took and then failed to confirm is no longer reported
    as one that never arrived. `pkg/approval` grew `ErrMaybeApplied` for the two
    ways that happens — an unreadable 2xx body, and a 2xx that declines to
    acknowledge — and the thread is told to check the agent rather than to press
    again. Pressing again would find nothing pending, and the thread would
    settle on "expired" over a decision that took effect.
  - `pkg/approval` exports `Decisions`, the whole vocabulary, so a caller that
    has to be exhaustive over it can iterate the set instead of keeping a copy
    in step by hand. `Decision.Valid` reads from the same place.
  - `pkg/chat` grew the press seam: a `Reply` may carry a `Decision`, and a
    `Handler` takes the presses back. `HandlePress` is on the interface rather
    than an optional capability, so an adapter that renders buttons cannot be
    paired with a handler that has nowhere to send them — a person clicking and
    watching nothing happen is worse than the button never appearing. Answers are
    also written into the message text, so a platform that renders no buttons
    still says what the choices are.
  - Slack renders the question as Block Kit buttons and reads `block_actions`
    back. This needs the app's *Interactivity & Shortcuts* toggle, which is off
    by default and delivers no press without it, so `docs/slack-setup.md` makes
    it a numbered step rather than a footnote. The ack goes out first, before
    the payload is read as ours: Slack allows three seconds and then tells the
    person their request failed, which is exactly the wrong thing to say about
    a decision that is being applied. The press is attributed to whoever pressed
    it, from the callback's own user and never from the message being answered.
    Answers that outlive the request get a confirmation dialog, which is what
    Slack has to spend on friction. Every Block Kit limit is enforced on the way out —
    labels are clipped, unrepresentable options dropped, the element count
    capped — because exceeding one fails the whole post and takes the question
    with it. Buttons post whether or not `--slack-rich-blocks` is set: that flag
    is about how prose looks, this is about whether the question can be answered.
  - Google Chat has no interactive surface yet (#29), so it posts the question
    as prose with the answers listed.
  - A press against a conversation with no live session opens none. It can only
    ever answer a question posted into a live one, so a miss means the session
    went away in between — and a fresh session holds none of the old one's
    pending prompts. A prompt that is no longer pending is not reported as a
    failure: someone else answered first, or it timed out, and the question is
    settled either way.
- `--approvers`: who may answer one of those prompts (#65). It defaults to the
  literal `channel` — anyone who can post in the conversation, which is what
  `--approvals` already meant, so upgrading changes nothing. Naming that default
  is the point of it: the open posture becomes a value an operator can read back
  out of the process args instead of a door left open by omission. Pass a
  comma-separated list of the identities switchboard asserts — emails, or
  platform IDs under `--caller-id id`, matched without regard to case — to
  narrow it, and the startup banner reports how many were named rather than who.
  - `channel` is a defensible default and not a missing check. Presses arrive
    over a connection the platform authenticated, from somebody the platform
    rendered the buttons to, so membership is access control already enforced
    upstream — no membership call needed to rely on it. What switchboard cannot
    see is how wide the room is: a public channel is the whole workspace, and a
    Slack Connect channel reaches outside the org. That is the deployment that
    wants a list.
  - The gate runs before the prompt is located, so a press this gateway will not
    relay does not learn whether the question is still live or which session the
    thread holds. The refusal is posted rather than swallowed — a press that
    vanishes reads as one that worked — and it names no approver back, since
    reading the list out to whoever presses hardest turns a refusal into a
    directory. The buttons stay up: somebody else in the room may be allowed.
  - A list nobody could match is refused at startup instead of discovered from a
    thread. It is the failure that matters here, because it is invisible: an
    entry the gateway will never assert is just an approver who never presses, so
    the run starts, announces its approvers and then refuses every one of them.
    So the list is checked against the caller mode the same run selected — emails
    under `--caller-id "id"` and platform IDs under `email` are both refused — as
    are a display name, a semicolon or a space where a comma belongs, and a list
    that names nobody. `channel` cannot be combined with names, because the two
    ways of reading that disagree about everything that matters.
  - `SWITCHBOARD_APPROVERS` set to the empty string is refused rather than read
    as unset. Every other setting here treats empty as absent, which is right for
    a default and wrong for this one: an unset ConfigMap key renders as `""`, and
    resolving that to `channel` would widen the grant at the moment somebody was
    trying to narrow it.
  - `--approvers` with `--approvals` off warns and does nothing, and there is no
    value meaning "nobody" — leaving `--approvals` off is already that.
  - Slack only for now, and by circumstance rather than by design: the gate is on
    a press, and the add-on framework routes no click trigger to a Chat app, so
    none arrives to gate (#28, #29). It lives in the router rather than an
    adapter, so it covers Chat the day presses do.
- `pkg/approval`: a client for the agent backend's permission broker, the first
  half of turning a blocked tool call into a question someone in a chat thread
  can answer (#40). It streams pending prompts from
  `/sessions/<app>/<id>/perms/stream` and answers them at `perms/respond`, and
  it is a package of its own rather than a fifth verb on `pkg/daemon` because
  these two routes are optional — they exist only for a session whose agent
  registered a broker, and answer `501` for one that did not. Nothing posts
  buttons yet; this is the seam they will sit on.
  - Who approved is asserted in the header and never in the body. The wire
    format has a field for it, but the backend fills the audit line from the
    caller it verified and uses that field only to *check* a client's claim
    against the verdict — so sending it can never widen what gets recorded, only
    earn a `400`. `Respond` reads back what was recorded, so an approval nobody
    could be named on is distinguishable from one that was attributed, rather
    than both arriving as silence.
  - All six decisions the backend accepts are offered, narrowest first, except
    where a decision grants something other than what its label claims. A button
    that means less than it says is worse than an absent one; one that means more
    is worse than both. `allow-session-verb` goes when the gate could not extract
    a verb, since there is nothing to scope it to. Everything wider than
    `allow-once` goes on a control-plane write, because that gate records any
    non-deny answer as `allow-once` and deliberately remembers nothing, so
    "Always allow (saved)" there would report a standing grant on the file
    governing the agent's own permissions when nothing had been saved. On a
    path-scope prompt, `allow-session` and `allow-session-tool` go: the gate
    raising those reads neither on the way back in, so the same out-of-scope path
    keeps prompting — and the tool grant is not merely inert, since the file-write
    gate *does* read it, so approving an out-of-scope write that way would
    silently stop the prompting for every in-scope write by that tool. A prompt of
    an unknown kind gets the full set: withholding is a set of facts about
    specific gates, and guessing at an unfamiliar one risks leaving a blocked
    agent nothing but deny.
  - Labels name what a press actually does. `allow-always` on a path-scope prompt
    reads "Always allow this directory", because the backend widens the path to
    its enclosing directory tree and promotes a write to read-write before
    storing it — one press on a prompt reading `write ~/.ssh/authorized_keys`
    persists read and write over all of `~/.ssh`. `allow-session-tool` on a
    generic prompt does not name the tool at all, because a namespaced toolset
    reports its *namespace* there while the grant covers one underlying tool, so
    interpolating the field would offer "Allow every mcp this session" for a far
    narrower press.
  - `allow-always` is marked as outliving the request, because it persists across
    restarts and its blast radius is the whole backend rather than the thread it
    was pressed in. So is `allow-session-verb`, which scopes to a bash command's
    leading word — approving one `git push --force` also approves every
    `git reset --hard` for the session.
  - Prompt kinds are carried as opaque strings. The backend has already grown a
    fifth (`control_plane_write`), and a prompt of a kind this build has never
    heard of is still answerable — the alternative is an agent blocked forever on
    a question switchboard declined to ask.
- `daemon.Capabilities.Offers`: which optional routes the backend serves, read
  off the capabilities frame that already opens every stream (#40). Whether a
  session will answer `/perms` is therefore known before anything asks, on a
  frame switchboard was reading anyway — the alternative is spending a round trip
  to be told `501`. Distinct from `Advertises`, which is about which events
  arrive on the stream rather than which routes exist.
- Agent-initiated sessions: a POST to the outbound ingress may carry
  `"session":"<app>/<id>"`, and the thread the message lands in becomes that
  session's conversation (#38). A human replying there is injected into the work
  already in flight — carrying their own identity — and its answers come back to
  the thread, instead of the reply opening a fresh session that knows nothing
  about the incident. Switchboard subscribes to nothing on its own: the caller
  opens the session and names the thread. Only what happens *after* the bind is
  relayed, so adopting an hour-old session does not post its transcript into the
  channel — and the resume point is read again when the thread is adopted, so
  neither does the work the agent did between the alert and someone answering
  it. Three refusals, all of them before anything is posted, so a rejected
  bind leaves no unanswerable message behind: a session the agent backend does
  not have (`404`), a conversation that already has one (`409`), and a session
  already bound elsewhere (`409`, naming the thread to post to instead). A bind
  costs one round trip to the agent backend before the message goes out.
  `session` is POST-only (`400` on PATCH) and
  needs an inbound path (`400` on `--outbound-only`). Bindings are in memory,
  bounded at 1024, and lost on restart; a bound session the backend has lost is
  announced in the thread rather than swallowed — whether that surfaces on a
  human's message or on a quiet thread whose relay finds the session gone — and
  the caller's next post rebinds. Binding is a whole-instance capability: the
  ingress token says a trusted caller is on the line, not which one, so any
  holder can bind any session the backend has, and the `404`/`200` split tells
  it which ids exist. Authorization for what a session may do stays in the agent
  backend, per caller.
- `daemon.Client.HeadSeq`: a bounded probe that reports how far a session's
  stream has already got (#38), so a subscription can resume at the end of the
  backlog instead of replaying it. It ends on 300ms of quiet or 5s overall —
  neither is an error once the stream is open, while a cap that runs out before
  it opens is, because a head nobody measured is how a whole transcript ends up
  in a chat thread. A session the daemon does not have answers `404`, which is
  what makes it the existence check a bind needs.
- `switchboard_active_bindings`: how many conversations are tied to a session
  the gateway did not open (#38). It dropping to zero while those threads are
  still live is a restart, and is the shape of the one failure mode bindings
  have.
- `--outbound-only`: post without receiving, and without the credentials
  receiving takes (#23). A digest pipeline that drives the outbound ingress and
  never listens needs no Slack app-level token and no `--google-project` /
  `--google-subscription`, so `serve` opens no Socket Mode WebSocket, builds no
  Pub/Sub client, and on Chat needs no subscribe grant, topic or subscription
  provisioned. It reads no daemon token either — there is no turn to run. The
  banner says `outbound-only: posting to <platform>, receiving nothing` so the
  mode is visible on every start, and an inbound credential still set is ignored
  with a warning naming it. Three configurations are refused instead of guessed
  at: being unable to receive without having passed the flag, half of Chat's
  inbound pair, and `--outbound-only` with no `--ingress-addr`, which could do
  nothing at all while staying healthy to every probe.
- `chat.ErrNoInbound`, returned by an adapter's `Run` when it was built with no
  inbound source (#23). An egress-only adapter is a valid thing to have but not
  a thing to run, so this is a refusal rather than a block on a source that does
  not exist.
- The outbound ingress works on Google Chat (#39). `--ingress-addr` with
  `--platform googlechat` was refused at startup, so every agent-initiated use
  case — a scheduled digest, a monitoring escalation, an approval prompt raised
  at 3am — worked on Slack and was impossible on Chat. The ingress itself was
  already platform-neutral; what was missing was the guard's removal and the
  ref fix below.

### Fixed
- Docs attributed the missing Google Chat buttons to Pub/Sub, and recorded the
  legacy Chat-API dialect as *expected* to share the limit. It does not: legacy
  apps receive `CARD_CLICKED` over the same transport. The limit is the add-on
  framework's, whose connection settings route four triggers and no click —
  which is the half #28 actually measured; the legacy half is known from
  operating Chat and is marked as such wherever it is now written down, rather
  than borrowing #28's provenance. Nothing about the build changes — buttons are
  still unrendered in both dialects, and still wait on the HTTP interaction
  endpoint (#29) — but the
  reason is now the right one, which is what makes the decision reviewable:
  switchboard does not buy interactivity by staying on the framework Google is
  migrating off, since converting an app is one-way and a control that stops
  working at conversion is worse than one that waits for the ingress that will
  outlive it. `docs/DESIGN.md` §3.3, `README.md`, `docs/googlechat-setup.md`,
  and the `googlechat` package docs.
- A failed Slack `users.info` lookup is no longer cached as the caller's
  identity (#65). It falls back to the raw user ID so a turn is still
  attributed, and caching that was fine while the string only reached an audit
  line — but `--approvers` is keyed by it, so one rate-limit response on
  somebody's first press of the day would have mapped them onto `U0123ABC` for
  the life of the process and refused every approval they gave afterwards, with
  one `users.info` line from hours earlier as the only clue and a restart as the
  only cure. Now re-asked next time, which costs a call per turn while the API
  is unhappy and nothing at all when it is not; a lookup that succeeded and had
  no email to give is a fact about the user rather than a blip, so that one is
  still cached.
- Adding the app to a Google Chat space by @mentioning it was answered with
  silence (#55) — the first thing anyone installing it does, and indistinguishable
  from the missing Pub/Sub grant the setup doc warns about. Chat splits that one
  action across two events: the added-to-space half suppresses its welcome
  because a second event is coming, and the second event is a bare
  `@Switchboard` whose `argumentText` Chat strips to nothing, which the decoder
  read as no turn to run and dropped. Each half was right about its own case and
  the composition was a silence. A bare mention now decodes to the welcome —
  in any space, not only a just-added one, so the gateway remembers nothing and
  `@Switchboard` on its own is also how you ask what it accepts. The add still
  answers exactly once: the suppression stays, and only the message half posts.
  A message with no body and no mention, an attachment on its own, is still
  ignored.
- A Google Chat message that overflowed an `append` continued into a malformed
  conversation key (#39). The ingress builds a continuation from
  `ref.Conversation`, and a ref for a post into a bare space did not name the
  thread Chat assigned it — so the ingress fell back on Slack's rule that a
  top-level message's id is the thread it roots, and handed a *message*
  resource name (`spaces/AAA:spaces/AAA/messages/CCC`) to a thread field. The
  Chat adapter now returns a ref naming where the message actually landed. Only
  the bare-space case was affected, which is precisely what an alert posts to.
- An `append` that overflowed a message addressed by a key ending in a colon
  (`C0123:`, which names a channel and no thread) posted its continuation at the
  top level of the channel instead of under the message it continues (#39). Both
  adapters' egress already read a trailing colon as "no thread"; the ingress
  read it as "some thread".

### Changed
- `slack.New` no longer requires an app-level token (#23): an empty one builds
  an egress-only adapter, whose `Run` returns `chat.ErrNoInbound` rather than
  blocking on a socket it never opened. `serve` still refuses to start
  without one unless `--outbound-only` says the run means it, so a deployment
  whose app-token secret is emptied by a bad rotation crash-loops instead of
  quietly answering nobody. An outbound-only Slack run never calls `auth.test`,
  so a bad bot token surfaces on the first post rather than at startup.
- A post into a bare Slack channel is answered with the thread the message
  rooted (`C0123:1723742401.000100`) rather than the bare channel (#39). Both
  adapters now hold the same invariant — a ref names the thread its message
  landed in — so the ingress follows the ref instead of knowing each platform's
  threading rule. Following up with the key the POST returned already worked and
  still does; a caller that stored the bare channel is also unaffected, since
  the thread part plays no role in addressing a message.
- `internal/version.Version` is `v0.3.0-dev`, so a build off main no longer
  claims to be the release that just shipped (#43). Same window
  `verify-version-fallback` keeps short after every tag.
- A `501` from the agent backend is no longer treated as worth retrying (#40).
  It is a `5xx`, but it does not mean the backend is struggling — it means the
  route was never built for this session, and the same request gets the same
  answer for as long as that process lives. Retrying it is a loop, and telling
  an operator to try again is a lie. Every other code keeps the split it had.

## [v0.2.0] — 2026-08-20

A release about one mode. `--progress-mode stream` existed in v0.1.0 and said
almost nothing: every tool call rendered as "🔧 Running `bash`", so a
fifteen-call turn was fifteen identical notices and a parallel frame read
`` `bash`, `bash`, `bash` ``. It now says what each tool was called with and
whether it worked, groups a frame under one header, and edits that notice in
place as the results land.

That makes `stream` the first mode to put tool-authored text in a chat room,
which is a disclosure decision rather than a formatting one, so the posture is
written down in the README and enforced in the parse helper: **one scalar
argument per call**, never the whole object; flattened to one line and clamped
to 120 bytes; passed through a redaction pass for the credential shapes it
recognises. Tool *output* is never shown in any mode — a failure renders as
`exit 2` and nothing more. The redaction is a net, not a guarantee, and the
other four steps are what bound a miss to one clamped field. A deployment that
cannot accept even a clamped argument in the channel should run `status`, which
names tools without arguments, or `indicator`, which shows neither.

Two things carry over from v0.1.0 unchanged. **Google Chat runs over Pub/Sub**,
which keeps the no-public-webhook posture and costs anything needing a
synchronous response: no dialogs, and no card clicks at all (#28). #29 tracks an
HTTP interaction endpoint. And **long-turn progress still defaults to
`indicator`**; `stream` is opt-in per channel, and is now considerably more
worth opting into.

Upgrading from v0.1.0 needs no configuration change. Consumers should pin
`v0.2.0` rather than a pseudo-version; `switchboard version` reports it, whether
the binary came from `go install …@v0.2.0` or from
`ghcr.io/go-steer/switchboard:0.2.0`.

### Added
- `--progress-mode stream` now says what a tool was called with and whether it
  worked (#36). It rendered "🔧 Running `bash`" and nothing else, so a turn that
  made fifteen shell calls was fifteen identical notices, and a frame carrying
  three concurrent ones read `` `bash`, `bash`, `bash` ``. Notices now carry a
  one-line argument summary, group a parallel frame under a header, collapse
  calls a reader could not tell apart to `` `bash` ×3 ``, and are edited in
  place as each result lands — so a turn posts one message per frame rather than
  two per call. Arguments and results were already on the wire; `agentFrame`
  modelled neither.
- Tool results are read off the `agent` event at all (#36). They are authored by
  the tool, so the daemon labels the event `user`, and the role filter that tool
  *calls* need is what kept results invisible. A call now finishes as ✅ or
  ❌ with its exit code, from the two response conventions worth reading
  (a numeric exit code, an error field); an unrecognised shape is reported as
  success, because a tool that answered at all usually ran.
- The disclosure posture for tool arguments is written down, in the README and
  on the parse helper (#36). Arguments are untrusted, unbounded and exactly
  where a secret shows up, so `stream` shows one scalar argument per call,
  clamped to 120 bytes and an ellipsis, flattened to one line and passed
  through a redaction pass; `status` names tools without arguments and
  `indicator` shows neither;
  tool output is never shown in any mode. The redaction is a net, not a
  guarantee — the other four steps are what bound a miss to one clamped field.
  Until now the seam stopped at names with nothing saying why, which read as an
  oversight rather than as a choice.
- Three scrubbed payloads from the live Google Chat run join the replay corpus:
  the two events an @mention-add sends, and a space message carrying the
  `USER_MENTION` annotation that no captured DM could have (#30). The add pair
  confirms `chat.addedToSpacePayload.interactionAdd` — the last add-on field
  name still transcribed from prose rather than read off the wire — and
  incidentally reproduces #55: both halves replay to `ignored`, so an
  @mention-add is answered with silence.

### Fixed
- Tool activity and answers now dedupe against separate seq watermarks (#36).
  They shared one, so a tool frame raised the bar the answer had to clear, and
  an answer at or below that seq was discarded as a replay — the worst thing
  this gateway can do. Seqs only go up on a healthy stream, so this was
  unreachable in practice; the watermark exists for a stream that is not
  healthy, which is exactly when it must not be holding a tool frame's number.
- `verdict` no longer renders an implausible exit code into the thread (#36).
  A tool reporting `{"exit_code": 1e300}` produced a nineteen-digit "exit …"
  from a Go conversion whose result is undefined for an out-of-range float.
  Non-zero is still a failure; only the number is dropped.
- An HTTP tool no longer reports every successful call as a failure (#36).
  `status_code` was in the exit-code key list, where non-zero means failure, so
  `200` rendered ❌ with "exit 200" and a frame of them said "(3 failed)" — the
  verdict inverted for every tool that speaks HTTP. It is now read on its own
  terms, and only in the failing direction: 4xx and 5xx fail as "HTTP 404",
  while anything else says the request arrived and nothing more — the least
  specific signal in the object — so `{"status_code": 200, "error": …}` goes on
  to read the error rather than stopping there calling it a success.
- A falsy `error` field is no longer read as a failure (#36). `{"error": false}`,
  `{"error": 0}` and `{"error": {}}` are how many tools report success, and
  testing the field's presence marked all of them ❌.
- Tool arguments hold the documented 120-byte bound (#36). Redaction ran after
  the clamp, and `<redacted>` is longer than some of what it replaces, so a
  120-byte argument could reach the channel at 208 — README and the parse helper
  both promised a bound the code did not hold. Clamped on both sides now.
- Redaction catches the shapes it names (#36). `Authorization: Bearer …`,
  `AWS_SECRET_ACCESS_KEY=…` and a password in a URL's userinfo all went through
  untouched: the credential words had to be the whole name and sit immediately
  before the separator, which none of those forms do. The test suite used an
  authorization header as its exemplar secret and passed on a different
  alternative matching the token inside it, so the gap read as covered. A
  credential word may now sit inside a longer name, but only at a separator
  boundary — `AWS_SECRET_ACCESS_KEY` yes, `--max-tokens` and curl's `--anyauth`
  no, the last of which would otherwise hide the flag and leave the credential
  beside it. In the other direction `sk-` was matching inside ordinary words
  (`s3://bucket/some-sk-thing`), an empty flag value reached across the space
  and redacted the *next* flag, and a URL's `host:port` looked like userinfo.
  A plural or numbered credential name is recognised too — `--credentials`,
  `--secrets=`, `SECRET1=` — where requiring a separator after the word missed
  all of them. `token` is the one word left unpluralised, because a `tokens` is
  nearly always a count.
- A password in a URL is matched without reaching across the line for its `@`
  (#36). The argument is flattened to one line before redaction, so a run of
  non-space characters can span a whole JSON object: in
  `{"url":"http://host:8080","email":"alice@example.com"}` the search ran from
  the port to an ordinary email address and ate the port, the key and the local
  part, leaving invalid JSON and no secret found.
- An argument is redacted over a wider window than it is shown in, and that
  window never splits a word (#36). Clamping to the visible 120 bytes before
  redacting could cut a credential below the length that makes it recognisable,
  so an `sk-` key's head was published where the whole key would have been
  elided — and widening the window alone did not fix it, since redaction
  *shrinks* what it matches and enough secrets ahead of the key pull the cut
  back into view wherever it is put. On a word boundary a credential is either
  matched whole or absent.
- `statusCode` is read as well as `status_code` (#36), as `exitCode` already was
  beside `exit_code`. It is the field name on a Node response object, so a tool
  built on one reported its 404 as a success.
- A tool verdict survives onto a Google Chat card (#36). Cards strip the
  notice's leading emoji because the widget's icon says the same thing — true
  until tool notices gained verdicts, after which ✅ and ❌ were both deleted and
  replaced by the same static gear, and a card reader could not see that a tool
  had failed. The emoji now selects the icon.
- A frame answering several calls on one notice is one edit, not one per result
  (#36). Each result edited the message separately, and every edit but the last
  wrote a state that was already stale.
- A tool notice can no longer be registered against the wrong turn (#36). It is
  recorded after the send that posted it returns, and the next turn clears the
  list from another goroutine, so a slow send let the previous turn's calls
  collect this turn's results. Notices now carry the turn they were sent in, and
  the turn transition bumps the counter and clears the list under one lock — as
  two steps it left a window between them that a late notice could slip through
  whichever way round they were taken.
- An id-less tool result matches the *oldest* unanswered call of its name, not
  the newest (#36), across notices as well as within one. Calls go out in the
  order the model asked for them, so answering in that order — the ordinary
  case — meant every result was ticked off against the wrong line, and every
  argument shown next to a verdict belonged to another call. A result carrying
  an id switchboard has not seen no longer falls back on the name.
- Every id in a frame is honoured before any name in it is guessed at (#36). An
  id-less result filed first could take by name the very line an id-carrying
  result later in the same frame owned; that one then found the line answered
  and was dropped, so one call wore another's verdict and a second stayed at 🔧.
- A repeated call id resolves against the newest notice holding it (#36). Ids
  are meant to be unique and nothing here can check that, and a daemon numbering
  its calls per frame would repeat them — in which case the frame still being
  answered is the right one.
- A turn that talks before it answers no longer loses its progress clock (#42).
  "Let me check the logs…" arrives as a completed model turn indistinguishable
  from the answer, and was delivered as one: placeholder deleted, clock stopped,
  turn marked done — so the long part of the turn ran with nothing in the thread
  saying it was running, and the stream-lost notice was disarmed while it did.
  Interim text now re-anchors the placeholder below itself and keeps counting
  from the original start. What tells the two apart is turn-complete, so this
  needs a daemon that advertises it; against one that does not, every text still
  ends the turn as before. Overlapping turns in one thread are the other half of
  #42 and are not fixed here — that needs a turn identity switchboard is not
  given (go-steer/core-agent#840).
- A turn boundary now clears the progress placeholder of a turn that has already
  spoken, instead of freezing it (#42). Freezing is right for a silent turn —
  the stopped clock is the only sign the question was heard — but wrong once
  there is text above it, which is the state the re-anchor creates.
- `switchboard_agent_turns_relayed_total` no longer counts interim narration as
  a relayed turn (#42). It is still approximate against a daemon that does not
  advertise turn-complete, where every relayed message ends a turn as before.

### Changed
- `stream` mode's notices stay in the thread by decision rather than by accident
  (#36). `startProgress` is a no-op outside `indicator`/`status`, so nothing was
  ever retiring them; the question of whether `stream` is an ephemeral view or a
  durable trace is now answered — durable, since the trail is the reason to
  choose it over the other two, and README says so.
- The runbooks no longer say `switchboard version` "confirms the build identity
  you are testing" (#30). It does not, in a linked `git worktree`: Go stamps the
  enclosing checkout's HEAD, and the output gives no sign. Both setup docs now
  show the `-ldflags` build that is actually trustworthy.
- `docs/daemon-setup.md` records a Vertex 404 worth recognising (#30):
  `gemini-3.7-flash` 404d on `us-central1` and answered on
  `GOOGLE_CLOUD_LOCATION=global`. One model, one project, one day — noted
  because the symptom reads as a typo or a missing enablement rather than as a
  routing choice.
- `internal/version.Version` is `v0.2.0-dev`, so a build off main no longer
  claims to be the release that just shipped (#43). `verify-version-fallback`
  has demanded this since the `v0.1.0` tag was pushed — the window between the
  tag and this bump is the one thing the check is written to keep short.

## [v0.1.0] — 2026-08-20

The first tagged release. Everything below shipped in it; the sections are the
work as it landed on main rather than a summary written afterwards.

What it is: a chat gateway that puts a core-agent daemon in a Slack or Google
Chat thread. Transport only — it executes no tools and resolves no credentials,
and asserts the caller to the daemon with `X-Asserted-Caller`.

Two things a reader should know before pinning it. **Google Chat runs over
Pub/Sub**, which keeps the no-public-webhook posture and costs anything needing
a synchronous response: no dialogs, and no card clicks at all — the connection
settings do not route the trigger (#28). Cards are output; a setting is changed
by typing the command. #29 tracks an HTTP interaction endpoint. And **long-turn
progress defaults to `indicator`**: a placeholder that ticks and is retired when
the answer lands. `stream` relays every model turn and tool call, which is the
most transparent and the noisiest, and is opt-in per channel.

Consumers should pin `v0.1.0` rather than a pseudo-version; `switchboard
version` reports it, whether the binary came from `go install …@v0.1.0` or from
`ghcr.io/go-steer/switchboard:0.1.0` (#43).

### Added
- Every log line now carries the time it was written, and `--log-format json`
  (`SWITCHBOARD_LOG_FORMAT`) renders one JSON object per line for a collector
  (#49). Until now the entire logging surface was a single closure —
  `fmt.Fprintf(os.Stderr, prog+": "+format+"\n", ...)` — so a line had no time,
  no severity and no structure, and neither `log` nor `log/slog` appeared
  anywhere in the tree.

  A hosted deployment was not quite as blind as that sounds: Cloud Run and a
  k8s collector both stamp an ingestion time on arrival. But that is when the
  line was collected rather than when it happened, and it is missing outright
  from a local run, a redirect to a file, a `kubectl logs` dump taken without
  `--timestamps`, and log output pasted into an issue — which is how most of
  the Google Chat walkthrough findings arrived. The gap fell hardest on the
  behaviour that is hardest to reason about: the relay logs
  `stream ended (%v); resuming from seq %d in %s` on every reconnect, and
  whether a session flapped four times in a minute or four times in an hour is
  the entire diagnostic question. Ordering alone does not answer it.

  The stamp is fixed-width UTC to the millisecond in both formats, rather than
  RFC3339Nano, whose trailing-zero trimming renders a different width per line
  and makes an unreadable left-hand column. JSON goes through
  `slog.JSONHandler` for its escaping, which is not incidental: the relay logs
  raw daemon frames it cannot decode, and `--googlechat-log-events` logs whole
  Chat payloads, so quotes and braces in a message are the normal case — as is
  the occasional newline, which JSON escapes and text passes through verbatim.
  The entry text is under `message`, where Cloud Logging looks for it, rather
  than slog's `msg`; `time` is already both.
  The startup banner and the shutdown line went to stderr directly and now go
  through the logger too, so a JSON stream no longer opens with three
  unparseable lines — nor ends on one, since a startup failure is now logged by
  `serve` rather than printed by `main`, and a crash loop is when that line is
  read. Build identity is logged ahead of the config checks so an operator
  whose flags are rejected still learns which build rejected them. Not
  everything is the logger's: a flag that will not parse and a `--log-format`
  that cannot be rendered happen before there is a logger to say them through,
  `--help` and `version` keep their own output, and the `--metrics-addr` and
  `--ingress-addr` listeners still hand runtime errors to `net/http`'s default
  logger — the README lists them, and #49 tracks the last one.

  Two things a line still does not carry, both deliberate and both tracked in
  #49. There is no **severity**: nothing upstream distinguishes
  `slack: connected as %s` from `handle %s: surface error: %v`, so every record
  arrives at one level, and labelling them all `INFO` would mislabel the
  failures — worse than the `DEFAULT` that Cloud Logging assigns a record with
  no severity at all. Giving the call sites a level to carry is a pass over all
  54 of them. And the messages are still **unstructured**, with the component
  and the conversation key interpolated into the format string where no
  collector can filter on them; turning those into attrs means rewriting every
  message, and should wait until the message set has settled.

  The `Logf func(string, ...any)` hook on the adapter configs, the ingress and
  the router is unchanged, so no call site moved and `t.Logf` still works as a
  test logger.
- The relay reads the daemon's `status-update` and `capabilities` frames (#33).
  `inbox` and `pause` remain advertised and unconsumed.

  `status-update` carries the session's turn state, and its `idle` is the only
  turn boundary that does not depend on the daemon having classified how the
  turn ended: `turn-complete` fires when a turn succeeded and `turn-error` when
  it failed in a way the daemon could name, but the daemon's turn cleanup emits
  `idle` on both exit paths of any turn that started. Anything ending a turn
  outside those two — including a `turn-error` payload this build cannot read,
  which is logged and dropped rather than guessed at — used to leave the session
  marked in flight and its progress clock running to the hour-long backstop, and
  made the next unrelated outage announce a failure for a turn that had ended
  long before. Not every refusal is covered: core-agent's cost-ceiling and
  watchdog pre-flights return before that cleanup is installed and emit no frame
  at all, so a turn refused there still runs to the backstop.

  `awaiting_permission` and `awaiting_elicit` are deliberately not boundaries.
  The daemon has stopped on something only a human at its own console can
  answer, and the turn is still owed, so the state is logged — an operator
  otherwise watches a turn that will never move with no way to learn why — and
  nothing in the thread is retired. Relaying an approval prompt to a chat caller
  is a feature of its own, not a side effect of parsing a frame. core-agent
  defines both states and emits neither today, so this is written against the
  protocol rather than against observed traffic; it earns its place because the
  obvious spelling of the boundary — "not idle means working" — turns the first
  daemon to emit one into a turn boundary at exactly the wrong moment.

  An `idle` is only acted on once the daemon has reported the turn *running* on
  the same connection, and each boundary puts that flag back down. Every stream
  opens with a status snapshot that says idle on a session between turns, which
  would otherwise retire the placeholder of a turn posted a moment earlier and
  not yet injected; and the daemon sends `status-update` for reasons other than
  a turn changing state — a model swap, a permission-mode change — which
  otherwise end whatever turn has started since. The cost of scoping the flag to
  one connection is a turn that both starts and ends inside a stream outage
  staying in flight, which is what a `turn-complete` lost in the same gap
  already does; erring the other way retires a live turn's placeholder and
  disarms the stream-lost notice meant to cover the outage.

  `capabilities` is logged once per session: what the daemon is, what protocol
  it speaks, and which of the events switchboard relies on it does not advertise.
  Nothing negotiates on it — the daemon sends what it sends — but an older daemon
  degrades by *absence*, a thread that stays quiet or a reply with no footer, and
  absence looks nothing like a version mismatch from the outside. The legacy
  `agent` event is excluded from that check, since no conformant daemon
  advertises it; the frame describes the logical surface instead, so the traffic
  it carries is checked under the names that surface uses — a daemon
  advertising no `stream-chunk` relays no answers at all.

  Neither frame is relayed into a thread, and neither touches the seq the agent
  events are indexed by, which drives resume-after-reconnect and replay
  suppression.
- The `indicator` and `status` progress messages now tick: every 15 seconds the
  placeholder is re-rendered with how long the turn has been running, and in
  `status` mode with the tool it is on and the step count — "⏳ Working… 2m30s ·
  running `bash` (step 7)". Previously the only thing
  that ever changed a progress message was a tool call, so a turn that thought
  for four minutes without calling one was indistinguishable from a dead
  session. The clock runs from when the message was handed to the daemon rather
  than from when the placeholder landed, and stops on the daemon's
  `turn-complete` so a turn that ends without an answer freezes instead of
  ticking forever — with an hour-long backstop for the case where even that
  never arrives. Coarse on purpose — every tick is an API edit — and a failed
  edit backs off rather than retrying at the rate that provoked it, and never
  fails the turn. Status mode's tool notice now renders the same line as a
  tick: two writers, one message, one format. The clock still stops early in
  the two cases where the placeholder is retired before the turn is over — a
  model that narrates before calling a tool, and a follow-up question asked
  before the first answer lands — which needs a per-turn message identity the
  relay does not have yet.
- `--show-usage` appends each answer's model, tokens, cost and latency as a
  footer — a Block Kit `context` block on Slack, a card footer on Google Chat.
  The daemon has been reporting all of it and switchboard was dropping it, but
  not in a form that can be read off any single event. The daemon's "turn" is
  one model call, so a turn that makes five tool calls emits six
  `usage-update`s, each with a `last_turn` covering only the call that just
  finished; the conversational turn's tokens and cost are the *delta* of the
  running totals across it. Latency comes from `turn-complete`, which does fire
  once per conversational turn and does span the whole of it. Both events
  arrive *before* the agent event carrying the answer, so the relay banks the
  running difference and attaches the merged result on delivery. Off by
  default, because a turn's
  cost is spend data and a shared channel is the wrong place to disclose it
  uninvited; suppressed outside the rich renders, where a footer line would
  have to survive the per-message chunker. Per-turn only — a session running
  total would be stale the moment it landed on a message nothing will edit
  again. Held until `turn-complete`, so a model that narrates mid-turn does not
  get a footer covering part of its own turn. On Google Chat the footer needs a
  card to ride, so a prose answer — one with no heading, list, or code — carries
  none even in `--googlechat-cards rich`.
- `dev/demo/daemon` stands up a throwaway core-agent for local testing and
  demos: bearer-table auth, switchboard registered in `proxy_identities` so
  `X-Asserted-Caller` is honored, and a generated token printed for
  `$SWITCHBOARD_DAEMON_TOKEN`. Switchboard is a gateway and ships no agent, so
  every live walkthrough needed this config reconstructed by hand from
  `cmd/switchboard/integration_test.go`. Defaults to the echo provider (no model
  credentials); `--model`/`--provider` point it at a real one, since the demo
  steps that exercise markdown and structured answers need something that
  actually talks. Demo-only — it writes a token to disk and runs the agent in
  `yolo` permission mode.

- Google Chat **Workspace add-on** support (`pkg/chat/googlechat`). Google is
  migrating Chat apps from the Chat-API interaction-events framework to add-ons
  that extend Chat, which changes the shape of every event. The adapter detects
  the dialect **per event** and understands both, so the console conversion —
  which is irreversible and applies to all users at once — needs no coordination
  with a switchboard deploy. Pub/Sub remains the ingress, preserving the
  no-public-webhook posture; the cost is that nothing needing a synchronous
  response works, so no dialogs — and, separately, **no card clicks**: the
  connection settings route four triggers (message, app command,
  added-to-space, removed-from-space) and a click is not among them, so a live
  one errored in the UI with nothing reaching the subscription (#28). A click
  would not have needed a synchronous response, since it can be answered by
  patching the hosting message; it simply never arrives. Card updates are
  whole-message patches either way. No card the gateway sends carries a button,
  since one could only ever fail: the welcome names the accepted `progress`
  values in its text instead, still sourced from the handler rather than
  hard-coded, and the command ack is just the ack. Decoding and dispatching a
  click stays implemented and tested for the HTTP ingress in #29.
- Google Chat `cardsV2` rendering, gated by `--googlechat-cards`
  (`off` / `status` / `rich`, default `rich`). `status` renders the gateway's
  own messages — progress, tool activity, error notices, command acks, the
  welcome — as small icon cards; `rich` also lays a structured agent reply out
  as a card (a section per heading, dividers for rules, code fences verbatim).
  Plain text is always sent as the message fallback and a card Chat rejects
  falls back to posting the text, so a rich render never costs a reply. Three
  levels rather than Slack's boolean because gateway cards are short and
  authored here while an answer card lays out arbitrary model output.
- Google Chat replies are now translated into Chat's text dialect
  (`**bold**` → `*bold*`, `[label](url)` → `<url|label>`, headings → bold,
  rules, strikethrough, fences), mirroring the Slack `toMrkdwn` pass. Previously
  markdown from the agent was posted raw and arrived with its delimiters
  showing. Card widgets get a second pass into the small HTML subset Chat
  accepts, with `&<>` escaped — a command ack quoting
  `progress <off|indicator|status|stream>` would otherwise render as broken
  markup.
- `--googlechat-commands` (e.g. `"1=progress,2=help"`) maps Chat app-command IDs
  onto gateway verbs. Chat identifies a command by the numeric ID configured in
  the API console and never by its name, and add-ons never report an invoked
  function name back, so the mapping is how a dedicated `/progress` command is
  recognized. With no mapping the verb is still read from the command's argument
  text, so a single `/switchboard progress status` command keeps working.
- `docs/slack-setup.md`: the Slack runbook that never existed — app creation and
  Socket Mode, the scope each API call actually needs (derived from the adapter,
  not from memory), what the adapter does and does not engage on (`app_mention`
  only: a plain thread reply or an unmentioned DM is ignored), a demo script, and
  a troubleshooting table keyed by symptom. Slack was the first platform
  supported and the only one whose setup lived nowhere but the README's quick
  start.
- `docs/daemon-setup.md`: the core-agent daemon behind `--daemon-url`, extracted
  from the Chat runbook so both platforms share one copy. Adds the piece neither
  runbook had: running Slack and Google Chat **side by side against one daemon**
  — two processes since `--platform` takes one value, one registered identity
  since both now assert email, and separate sessions per platform thread.
- `docs/googlechat-setup.md`: Chat app + Pub/Sub setup, a demo script, and the
  two testing layers that do not need a live app — golden card JSON in
  `testdata/cards` (pasteable into Google's Card Builder to see a real render)
  and an event-replay corpus in `testdata/events` that runs raw payloads through
  the real dispatch path. Both regenerate with
  `go test ./pkg/chat/googlechat -run 'Golden|Replay' -update`.
- `--googlechat-log-events` logs every inbound payload verbatim, so real Chat
  traffic can be captured as decoder fixtures — the one thing hand-written
  fixtures cannot verify. Off by default: payloads carry message text and sender
  identity.
- `chat.Reply.Kind` classifies what the router is sending — agent turn, progress
  placeholder, tool activity, error notice, command ack — so an adapter can
  render the gateway's own chatter in the platform's idiom. Advisory: an adapter
  that ignores it (Slack) behaves exactly as before.
- `chat.CommandChoices`, an optional adapter-facing capability reporting the
  values a gateway setting accepts. It is what lets the Google Chat adapter name
  `progress`'s values on a card with the router remaining the single source of
  truth for the list.
- Outbound ingress (`--ingress-addr`, default disabled): an authenticated HTTP
  surface that lets another service post — and later edit — a message in a
  conversation with no inbound chat event to reply to (scheduled digests,
  monitoring escalations, async approval prompts). `POST /v1/messages`
  `{conversation, text}` returns the `{conversation, id}` ref;
  `PATCH /v1/messages` `{conversation, id, text}` edits it in place (`501` on a
  platform that cannot edit). Callers authenticate with a bearer token from
  `--ingress-token-env` (default `SWITCHBOARD_INGRESS_TOKEN`) — separate from
  the daemon token — and can be confined to a set of conversations with
  `--ingress-allow`. An optional `Idempotency-Key` header makes a retried POST
  return the original ref instead of double-posting. There is no `platform`
  field: the instance's `--platform` implies the target. Slack only for now;
  `--ingress-addr` with `--platform googlechat` is refused at startup. New
  `switchboard_ingress_requests_total{op,outcome}` metric.
- `PATCH /v1/messages` `{conversation, id, append}` adds a line to a message
  instead of replacing it, so a caller keeping a running incident timeline does
  not have to resend the whole body. Switchboard remembers the current text of
  the messages it posted (bounded, in-memory, last 1024); an append to anything
  it does not remember answers `409` and the caller sends full `text`. When the
  combined text would pass the platform's single-message limit the addition is
  posted as a reply in the same thread and answered `200` with the
  continuation's ref, rather than truncating the timeline. `text` and `append`
  are alternatives — a PATCH must carry exactly one.
- `chat.ErrNotFound` and `chat.ErrDenied`: provider-neutral classifications of
  a platform refusal, so the ingress can answer `404`/`403` for a permanent
  failure instead of reporting everything as a retryable `502`. New optional
  `chat.TextFitter` adapter capability (`FitsOneMessage`) backs the append
  rollover; a provider that does not implement it answers `501` to `append`.
- Slack egress accepts a thread-less conversation key (a bare channel ID),
  posting a new top-level message and returning the ts it rooted — so an
  ingress caller with no thread to reply in can post one and thread its
  follow-ups under `"<channel>:<id>"`. A chunked thread-less message now keeps
  its parts together under the first one instead of scattering across the
  channel.
- Thread-scoped error surfacing: a session-create/inject/wake failure now posts
  a notice into the originating conversation instead of only logging, so a
  turn that can't run doesn't just leave the thread silently dead. New
  `daemon.StatusError` (carries the daemon's HTTP status) and
  `daemon.IsTransient(err)` let the notice distinguish a retryable 5xx/network
  failure from a terminal 4xx.
- Health check + Prometheus metrics (`--metrics-addr`, default disabled): when
  set to a `host:port`, `serve` starts an HTTP server exposing `/healthz`
  (liveness, `200 ok`, no scrape dependency) and `/metrics`. The router
  instruments inbound turns and commands, core-agent requests
  (`create`/`inject`/`wake`, with latency), outbound sends, agent turns relayed,
  SSE reconnects, and active sessions — all series prefixed `switchboard_`. A
  metrics bind failure brings the process down so the health surface a
  deployment's probes depend on is never silently absent. The deploy manifests
  set `--metrics-addr=:9090`, expose a named `metrics` port, wire `/healthz` to
  the liveness + readiness probes, and narrow the NetworkPolicy from deny-all to
  admit only that port. Mirrors k8s-lookout's `serveMetrics`.
- Kubernetes deploy manifests (`deploy/`, kustomize): a platform-neutral `base`
  (ServiceAccount, deny-all-ingress NetworkPolicy, and a hardened single-replica
  Deployment — non-root, read-only rootfs, all caps dropped, `RuntimeDefault`
  seccomp) plus two overlays. `overlays/slack` appends `--platform=slack` and
  mounts the Slack app/bot tokens from a Secret; `overlays/googlechat` appends
  `--platform=googlechat` with the project/subscription and adds a Workload
  Identity annotation for ADC (Pub/Sub subscribe + Chat bot scope). The
  core-agent bearer token and Slack tokens ride env vars sourced from Secrets the
  operator creates out-of-band — never flags. No Service or health probe:
  switchboard exposes no listening port (both platforms are outbound), so
  liveness is the process itself. `deploy/README.md` documents the prerequisites
  (namespace, Secrets, Workload Identity) and `kubectl apply -k` usage. Mirrors
  the k8s-lookout `deploy/` layout.
- Image publishing (`.github/workflows/release-images.yml`): builds the
  distroless multicall image for `linux/amd64` and `linux/arm64` off the
  buildx-ready Dockerfile and pushes it to `ghcr.io/go-steer/switchboard`,
  mirroring core-agent. Every push to `main` (every merged PR) publishes a
  floating `:main` and an immutable `:main-<short-sha>`; a semver tag (`vX.Y.Z`)
  publishes `X.Y.Z`, `X.Y`, `X`, and `latest` (a prerelease tag publishes only
  its exact version and never moves `latest`). Build identity
  (`VERSION`/`COMMIT`/`BUILD_DATE`) is injected as build args and surfaces in
  `switchboard version`; a gha build cache is reused across runs. Every image is
  signed with Sigstore keyless (cosign, GitHub OIDC → Fulcio → Rekor), verifiable
  with `cosign verify`.
- Google Chat adapter MVP (`pkg/chat/googlechat`, `--platform googlechat`):
  Pub/Sub ingress (the app publishes events to a topic and switchboard pulls
  them from a subscription, so no public webhook is exposed — matching Slack
  Socket Mode and the distroless posture) and Google Chat REST egress
  (`spaces.messages` create/patch/delete, so every long-turn progress mode
  works). A conversation is keyed on space + thread, so a mention thread maps to
  one core-agent session; the caller asserted to the daemon is the sender's user
  resource name (`users/NNN`) — verified identity and per-caller credential
  resolution stay in core-agent (W0). Long replies are split across in-thread
  posts under Chat's message limit. Credentials come from Application Default
  Credentials (`--platform`, `--google-project`, `--google-subscription`; no
  secrets as flags). Reply formatting follows.
- Google Chat native slash commands (`pkg/chat/googlechat`): a configured slash
  command (e.g. `/switchboard progress status`) is mapped onto the same
  provider-neutral `chat.Command` seam Slack's `/switchboard` uses and routed to
  `Handler.HandleCommand` — so runtime per-channel progress control works on
  Google Chat with no router change. The command is detected from the event's
  `slashCommand` (its `argumentText` is already just the verb and arguments) and
  never reaches the daemon as a turn; the acknowledgment is posted back into the
  invoking thread (Google Chat has no ephemeral async reply). The command word,
  its argument list, and the caller's user resource name flow through unchanged.
- Slack adapter MVP (`pkg/chat/slack`): Socket Mode ingress that engages on
  app-mentions, normalizes them into `chat.Message` (mention markup stripped),
  and posts replies back into the originating channel + thread. Caller identity
  is the user's email (`users.info`, cached) or raw Slack user ID, selected by
  `--caller-id`.
- Session router (`cmd/switchboard`): in-memory `conversation → session` map
  keyed by channel + `thread_ts`; first turn creates a session and opens one
  long-lived SSE subscription that relays completed agent turns back through the
  adapter, subsequent turns inject + wake. `serve` now boots the Slack adapter
  from `--slack-app-token-env` / `--slack-bot-token-env`.
- SSE relay resilience (`cmd/switchboard`): the per-session event subscription
  now reconnects with exponential backoff (1s→30s, reset on progress) when the
  stream drops, resuming from the last seq seen so the daemon replays only new
  turns — a dropped stream no longer silently strands a conversation. Delivery
  is exactly-once: a turn replayed across the reconnect boundary is posted only
  once. First slice of Phase 2 hardening (#3).
- Long-turn progress feedback (`cmd/switchboard`, `--progress-mode`): with the
  default `indicator` mode the router posts a lightweight "⏳ Working…"
  placeholder into the thread when a turn is woken and deletes it as soon as the
  agent's reply is relayed, so a slow turn no longer looks dead; `off` keeps the
  prior silent-until-complete behavior. First slice of the long-turn feedback
  work (#3); `stream` and `status` modes and chat-command control follow. The
  egress seam grew to support this: `chat.Adapter.Send` now returns a
  `chat.MessageRef` and the interface adds `Update`/`Delete` (with an
  `ErrUnsupported` sentinel so a platform lacking them degrades to plain
  `Send`). Indicator mode needs the bot's `chat:delete` scope to clear the
  placeholder; without it the placeholder is left in place and the failure is
  logged.
- Long-turn progress modes `status` and `stream` (`cmd/switchboard`,
  `--progress-mode`): `status` keeps one message per turn — the "⏳ Working…"
  placeholder is edited in place to name the tool the agent is currently
  running (e.g. "🔧 Running `lookup`") and retired when the reply arrives;
  `stream` posts a standalone tool-activity notice per tool call in addition to
  relaying each completed turn, for maximum transparency (and noise). Both are
  driven off `agent`-frame tool calls (unambiguous), gated by the same
  exactly-once seq as turn delivery so a reconnect replay never reposts. Second
  slice of the long-turn feedback work (#3); chat-command control follows.
  `status` needs the bot's `chat:delete` scope (like `indicator`).
- Runtime per-channel progress control via chat commands (`cmd/switchboard`,
  `pkg/chat`, `pkg/chat/slack`): operators can change a channel's long-turn
  feedback mode without a restart. `progress <off|indicator|status|stream>`
  sets it, bare `progress` reports it, and the override is scoped to the
  channel it was issued in (other channels keep the `--progress-mode` default).
  Two surfaces: a native Slack slash command (`/switchboard progress status`,
  acked ephemerally) and a mention subcommand (`@switchboard progress status`,
  acked in-thread). The mention form matches only tightly (a known verb alone
  or with one argument) so a normal turn is never swallowed. This adds a
  provider-neutral `chat.Command` type and a `Handler.HandleCommand` method
  each adapter maps its native command surface onto (Google Chat slash commands
  later, no router change), plus a `Channel` field on `chat.Message` for
  channel-scoped settings. The native `/switchboard` command needs a one-time
  Slack app manifest entry (see README).
- `daemon.ToolCalls` helper to extract tool-call names from `agent` SSE frames.
- `daemon.AgentText` helper to extract assistant text from `agent` SSE frames.
- Slack mrkdwn rendering (`pkg/chat/slack`): replies now convert a model turn's
  standard markdown into Slack mrkdwn before posting — bold/italic/strikethrough,
  headers → bold, links → `<url|label>`, code spans/fences preserved (language
  tag dropped), and broadcast mentions (`<!channel>` etc.) defused. Long turns
  are split into multiple in-thread posts on paragraph boundaries, keeping code
  fences balanced across the split. Ported from hermes-agent's Slack adapter.
- Slack Block Kit rendering (`pkg/chat/slack`, opt-in via `--slack-rich-blocks`):
  replies can render as structured blocks — headers, dividers, nested
  rich_text lists, native table blocks (monospace fallback when a table
  exceeds Slack's limits), blockquotes, preformatted code, and mrkdwn section
  paragraphs. The mrkdwn text is always sent alongside as the notification
  fallback, the payload is clamped to Slack's block/section/header limits, and
  a rejected payload (`invalid_blocks`) automatically retries as plain text so
  a rich render can never lose a message. Ported from hermes-agent's
  `block_kit.py`; mrkdwn stays the default.

### Changed
- `--googlechat-cards` now defaults to **`rich`** rather than `status`, so a
  structured agent reply is laid out as a card out of the box. A card is not
  chunked, which makes `rich` the one mode in which a long fenced answer cannot
  break at a message boundary at all — with the widget truncation above fixed,
  it is the only mode with no content defect, and that is what a default should
  be. The escalation is narrow: `answerCard` returns nil unless the answer has a
  `#`/`##` header or a rule that actually draws, so conversational traffic
  behaves exactly as it did, and a render that goes wrong cannot cost a reply —
  a panic recovers into nil and a card Chat rejects falls back to posting the
  text. `status` stays supported and documented for an operator who wants
  gateway cards without model-authored ones, which is the whole reason this is a
  mode and not a bool.
- Google Chat now asserts the sender's **email address** as `X-Asserted-Caller`,
  matching what the Slack adapter has always done and what the daemon keys
  per-caller credentials by; `--caller-id id` restores the raw `users/NNN`
  resource name, and an event carrying no email falls back to it. One human
  reaching an agent from two chat platforms was previously two identities to
  provision. The address was on the wire all along: the generated `chat/v1`
  `User` type has no `Email` field, so decoding the actor through it threw the
  address away — `pkg/chat/googlechat/testdata/events/addon-live-message.json`
  is the captured payload that shows it.

### Fixed
- `go install`ed binaries no longer report themselves as a dev build (#43).
  `go install module@version` records the module version in the binary, but
  `internal/version` read only the `vcs.*` build settings — and those are
  stamped only when building from a checkout, never for a module-cache build.
  So the one field that *was* populated was the one field not read, and

  ```
  $ switchboard version    # go install ...@v0.0.0-20260819120633-a6e51f013566
  switchboard v0.1.0-dev (commit none, built unknown)
  $ go run ./cmd/switchboard version    # someone's uncommitted tree
  switchboard v0.1.0-dev (commit none, built unknown)
  ```

  were byte-identical, with no second field to fall back on.
  k8s-lookout hit this exactly (lookout#146, fixed in lookout#150).

  `resolveBuildInfo` now reads `debug.BuildInfo.Main.Version` — but *last*,
  behind both `-ldflags` and the VCS stamp, which is the part that is easy to
  get wrong. Since Go 1.24 a build from a checkout stamps `Main.Version` too,
  as a pseudo-version derived from the tags, so preferring it would have
  stripped the `-dev` marker off every developer's `go build` and replaced it
  with a restatement of the SHA already in the next field — and worse, a
  checkout sitting on a release tag would report the bare tag, i.e. a dev build
  claiming to be the release, which is the exact failure the new presubmit
  exists to prevent. What separates the two cases is the VCS stamp, written
  only when there is a checkout to stamp: no commit means a module-cache build,
  and there the module version is the only identity available. A `Version`
  injected by `-ldflags` without a `Commit` is also left alone. Nothing changes
  for a build from a checkout or for a release image.

  A `verify-version-fallback` presubmit comes with it, asserting that main's
  fallback is the next minor `-dev` after the newest release tag. The manual
  bump `internal/version` documents — "bump this manually on main right after
  cutting a release" — is the step that gets forgotten, and the cost of
  forgetting is every dev build claiming to be the release that just shipped.
  Pre-release tags are excluded: `--sort=-v:refname` ranks `v0.2.0-rc1` above
  `v0.2.0`, and `release-images.yml` publishes pre-release tags, so counting
  one would demand a wrong bump on every PR until the tag went away. CI now
  checks out with `fetch-depth: 0`, since a tagless checkout would let the new
  check pass on every branch. The package also gains its first tests.
- A long answer *about* markdown split into nonsense. A fenced block is closed
  only by a bare fence at least as wide as the one that opened it, so the
  `` ``` `` lines inside a ```` ```` ```` block are content — but the chunker
  counted every run of three or more backticks as one delimiter and split on the
  parity. It therefore read the inner opener as closing the outer block, and
  from there every break in the block was inverted: the piece was not closed and
  the next was not reopened, so the rest of the code arrived in the thread as
  prose with stray backticks around it — #31's exact symptom, on the one kind of
  answer most likely to be long enough to split.

  Counting was wrong in the other direction too. A run of backticks is only a
  fence at the start of its line; one with text in front of it is part of the
  prose, and counting it flipped the parity of everything after. Two things kept
  that from being worse than it was: only runs of three or more were counted at
  all, so ordinary `` `code` `` spans were safe, and a *matched* span
  contributed two runs and cancelled itself out. What it took was an unpaired
  one — a sentence naming the syntax, like "the `` ``` `` delimiter opens a
  block" — which is a line that turns up in exactly the answers this all goes
  wrong on. It does not have to be inside a code block to break one further
  down.

  Both are gone: where a block opens and closes is now tracked by a line-based
  scanner that carries the open block's *width*, and a continuation reopens with
  a marker of that same width rather than always three backticks. Reopening a
  ```` ```` ```` block with `` ``` `` closes it instead of continuing it, which
  is the same corruption reached one step later.
- A long Google Chat reply split mid-code-fence, so the backticks rendered
  literally. Chat's per-message ceiling is 4096 characters — counted here in
  bytes, which is conservative for multi-byte text — and an answer over it is
  posted as several messages; the split preferred a newline but knew nothing
  about `` ``` ``, so a break landing inside a fenced block left an odd number of
  fences in each half — raw backticks on screen in both, and the monospace lost
  in one. Slack's renderer had already solved that case, so the splitting itself
  now lives in `pkg/chat` and both adapters call it rather than keeping two
  copies to fix separately. They still differ where they should: Chat allows
  4096 to Slack's 3900.

  Further ways a split could corrupt a code block, found reviewing the shared
  version and fixed there, so Slack gets them too:
  - A break with no newline in reach could land *inside* the `` ``` `` itself.
    Both halves then hold a stray backtick, both count even, and no amount of
    balancing sees it — the same bug by another route. A break now never falls
    through a run of backticks.
  - The newline the break was taken on was trimmed along with every newline
    after it, so a blank line inside a YAML or Python block was deleted and the
    reader had no way to know. Exactly one line ending is consumed now, and the
    pieces rejoin into the answer the model actually wrote.
  - A break landing right after an opening fence posted `` ```/``` `` — an empty
    code block — and opened the real one on the next message. It now moves back
    a line so the opener travels with its code, for an opener carrying a
    language tag (`` ```go ``) as much as a bare one. The seam on the other side
    of the block does the same thing in reverse: a break landing right *before*
    the closing fence seals the piece, reopens on the next, and the answer's own
    closer arrives immediately after, so the empty block lands at the top of the
    continuation instead. That one moves back a line too, and when there is no
    line to move back to — the block's content starts what is left — the closing
    fence is pulled forward into the piece instead, which needs no marker at
    all. Two shapes needed more than moving the break: a block at the very top
    of the answer, where backing off the closer would land on the opener and
    put the empty block there instead; and a block whose first line is longer
    than a whole message, where the opener's own newline is the only one in
    reach. The break stops preferring a line ending for that one and cuts inside
    the long line, so the opener still travels with its code.
  - Fences were counted with `strings.Count`, which reads ```` ```` ```` as one
    delimiter plus a loose backtick and gets the parity backwards. A model
    reaches for a four-backtick fence when the answer is itself about markdown.
    Where a block opens and closes is now tracked by a scanner rather than by
    counting delimiters at all — see the entry above.
  - A break with no newline in reach could land between the two bytes of a
    CRLF, leaving the piece ending on a bare `\r` and the next opening on a bare
    `\n`. Model output reaches the chunker with its line endings as written;
    Chat does not normalise them. A lone `\r` is left alone — it is an old-Mac
    line ending and content, not half of anything.
  - The headroom reserved for the closing marker was three backticks and a
    newline, which is a byte short for the ```` ```` ```` block a model writes
    when the answer is about markdown: a piece closing one came back at 4097
    bytes against Chat's 4096. It is sized to the widest run in the answer now.
    The bound holds while the limit leaves room for both markers and a rune
    between them — it takes a run of two thousand backticks to defeat 4096 — and
    past that no piece can be both balanced and inside the limit, so an
    oversized piece is the better of the two failures.

  Not fixed there but fixed below: `--googlechat-cards rich` sends an answer as
  a card rather than as text, and the card path had a truncation of its own.
- A long answer-card paragraph in `--googlechat-cards rich` was cut at 3500
  bytes and given an ellipsis. A widget is one paragraph run, one fenced block,
  or one section body, so a single long code block was all it took — and the
  same answer in `status` or `off` arrived complete across two posts. Nothing
  was logged, unlike a card Chat *rejects*, which falls back to text; the
  reader's only signal was the `…`. The budget was a presentation argument ("a
  widget this long is already collapsed behind *show more*"), and collapsed is
  readable where truncated is gone. An over-long run now spills into consecutive
  widgets in the same section, split by the same fence-aware logic as the text
  path, since a widget boundary inside a `` ``` `` renders the backticks
  literally much as a message boundary does. The gateway's own widgets keep the
  clamp, as a backstop that cannot fire: their text is authored here, fixed, and
  nowhere near the budget. Splitting them would be no safer anyway — they carry
  HTML, and a clamp is a byte cut that can land inside a tag or an entity just
  as a split can. `maxCardHeader` keeps clamping too — a section header is one
  line in every client, which is a real presentation limit.

  Spilling lets a card grow without bound, so `answerCard` now measures the card
  it built and returns nil past 26,000 bytes, sending the answer as text — which
  splits into as many messages as it needs. Chat caps a whole message, text and
  `cardsV2` together, at 32,000 bytes and tells an app over that to send
  several; the margin covers the fallback text and usage footer riding on the
  same message. Measured here rather than left to Chat, because a rejected card
  costs a write against a per-space quota of one per second before the fallback
  can run. This, not `maxCardWidgets`, is the binding limit: widgets of up to
  3500 bytes reach 32 KB at around a dozen, and would need a quarter of a
  megabyte of answer to reach eighty. A card Chat rejects for size (413) now
  falls back to text like the 400 it already did.
- A turn that failed inside the daemon posted nothing. The daemon emits
  `turn-error` when a turn dies — a bad model name, a rejected credential, a
  rate limit — and nothing in switchboard parsed it, so the thread went quiet
  and the "⏳ Working…" placeholder sat there until something else retired it.
  The relay now surfaces the failure in the thread, carrying the daemon's own
  kind, code, message and hint rather than a generic apology, and taking the
  retry advice from the daemon's `retryable` flag instead of guessing from the
  kind. The two guardrail kinds (`cost_ceiling`, `watchdog`) are called out
  separately, because "try again" is the wrong advice for a turn the agent
  stopped on purpose and will keep refusing until an operator resets it — and
  since only the trip itself is classified as a guardrail, the refusals that
  follow it are recognised by the sentence the daemon puts in all three
  guardrail messages. The notice is separate from the turn rather than
  conditional on it, because a cost ceiling is enforced at the turn *boundary*:
  its `turn-error` arrives after the answer the turn already produced, and that
  is precisely the failure the reader most needs to hear about.
- A turn was silently abandoned when contact with the daemon was lost while it
  was running. This is the half `turn-error` cannot cover: the daemon that would
  report the failure is the thing that went away, so no event ever arrives and
  the relay has to notice the silence itself. After ~90 seconds with nothing at
  all on the stream and a turn still in flight, the thread is told once that
  contact was lost and the placeholder is retired; reconnects continue
  underneath, and an answer that does arrive later is still delivered. The
  grace is measured from the last event of any kind rather than the last
  answer, so neither a turn spent thinking nor a proxy cutting the SSE stream
  every few seconds is mistaken for a daemon that has gone away, and a rolling
  restart that finishes inside the window interrupts nobody.
- Every inbound message ran **two** agent turns and posted the answer twice.
  The router injected and then woke the session, but the daemon's inject
  already requests a wake as part of queueing the message, so the explicit
  wake started a second turn — with an empty prompt, since the inbox had just
  been drained. The router now injects only. This affected both adapters
  (`Router.Handle` is shared), so Slack duplicated replies too; it was easy to
  miss because the second turn's answer is often near-identical to the first.
  The real-daemon integration test now asserts one message yields one reply —
  the fake daemon in the unit tests replays a fixed script and cannot show it.
- Bumped the pinned Go toolchain to 1.26.6 (stdlib fixes for GO-2026-6089/-6090/
  -6091/-5972/-5026/-6218; `govulncheck` was failing the build against 1.26.5).
- Slack Block Kit rendering: bold/italic/strikethrough that wraps an inline code
  span (e.g. `` **Foo (`bar`)** ``) is now styled correctly instead of leaving the
  `**` delimiters literal — emphasis is resolved before code spans, treating code
  and links as opaque. A fenced code block nested under a list item is rendered as
  its own code block (dedented) rather than being flattened into the list item's
  text and mangled inline.
- Slack mention stripping now preserves newlines and indentation: an inbound
  turn's markdown block structure (headers, lists, tables, code fences) is
  newline-driven, and the previous strip collapsed all whitespace, flattening a
  multi-line message into a single unrenderable line.
- `daemon.CreateSession` now reads the daemon's `sessionID` (camelCase) response
  field; it previously looked for `session_id` and always failed against a live
  daemon. Sessions are now addressed by the app-qualified route
  (`/sessions/<app>/<id>/…`) to avoid the shortcut route's 409 on ambiguous ids,
  and `Subscribe` sends `since` + `protocol` query params.

### Added (scaffold)
- Initial scaffold: distroless multicall binary (`serve` / `version`).
- `pkg/daemon` — thin client for the frozen core-agent daemon contract
  (create / inject / wake / SSE stream), with `X-Asserted-Caller` per-turn
  attribution.
- `pkg/chat` — provider-neutral `Adapter` interface and normalized
  `Message` / `Reply` types.
- `docs/DESIGN.md` — switchboard chat-gateway design (W1 of the Hermes
  replacement epic).
- Contributor / agent guardrails ported from core-agent: `AGENTS.md` "How we
  develop", `CONTRIBUTING.md` (DCO, Conventional Commits, no attribution),
  `dev/ci/presubmits/*` + `dev/tools/ci`, the `review-gate` required CI check,
  and the opt-in `dev/claude/settings-review-gate.json` hook sample.
