# Changelog

## 0.17.1 - 2026-12-22

- **Instruction changes reach a running session**: a change to AGENTS.md, to the agent's prompt or to a line another plugin adds (such as a `Current date:` line) now reaches Claude at the session's next turn. Before, Claude Code could record the system prompt on a Claude session's first request and reuse it on every resume, so changes only arrived after a compaction or in a new session. Chat turns now ask the Agent SDK to render the system prompt fresh on every request (`snapshot: false`). When the instructions are unchanged, the prompt is identical and the prompt cache holds. A change rebuilds the cache once, and Claude drops its reasoning from earlier turns; besides instruction edits, this happens when the date line changes at midnight and when a Claude Code update changes its own prompt. A session started on an earlier version gets the current instructions at its first turn on 0.17.1. Title and summary requests are unchanged.

## 0.17.0 - 2026-11-26

- **Skills come back after OpenCode compacts a session**: when OpenCode compacts a session, the plugin starts a new Claude session, and OpenCode's summary keeps no skill content, so an agent that loaded a skill earlier no longer had it at its next step. The plugin now records the most recent content of each skill a session loads through OpenCode's skill tool, and the first Claude session after the compaction gets it back once, in a `<system-reminder>` after the skills list: loaded earlier in this session, before the compaction, and still applying. Like Claude Code: newest first, each skill cut to 5,000 tokens and the reminder to 25,000 (tokens estimated as characters / 4; the plugin has no tokenizer); a skill whose whole content the history after the compaction still carries isn't repeated. The record lives in `loaded-skills.json` next to `sessions.json` (at most 200 sessions), so it survives a restart and `opencode -s`; a helper started with the task tool keeps its own. A turn that fails before its Claude session starts leaves the skills for the next one. Sessions that loaded no skill, or were never compacted, send exactly what 0.16.0 sends.

## 0.16.0 - 2026-11-17

- **Skills announced in the conversation**: OpenCode's skills list moves out of the appended system prompt into a `<system-reminder>` in the conversation, one `name: description` line per skill, the way Claude Code announces its own skills. A Claude session gets it when it starts (also when OpenCode's history is carried into a new session), again after Claude Code compacts the conversation (with the next tool result, or the next prompt), and on resume when it started before the list moved or the list changed. The skill tool's description follows Claude Code's Skill tool: load a skill first when the task, or a step about to be taken (branch, push, pull request, interface change), is one a listed skill covers. Behind the long appended system prompt Claude rarely loaded a skill unless the user's message named it. Turns without OpenCode's skill tool keep the list in the system prompt.

## 0.15.1 - 2026-11-04

- **Fix: per-step token usage after a failed or replayed continuation**: a terminal SDK result is cumulative for a parked Claude query, not the current OpenCode step. Continued steps now report only new assistant-event usage; a step with none omits usage (including cumulative cost/model data), while a successful one-shot utility request can still use its result usage.

## 0.15.0 - 2026-11-02

First release of the fork as `@samiralibabic/opencode-claude`, for OpenCode 1. Upstream `@openchamber/opencode-claude` requires OpenCode 2 since 1.0 and was archived on 2026-10-31; this continues its `0.14.0` release.

- **Parallel subagents and read-only tools**: subagents (`task`) and read-only tools carry `readOnlyHint`, and a whole group Claude starts together reaches OpenCode in one step, so they run side by side (ported from upstream 1.1.0 and 1.2.1).
- **Several Claude accounts**: the `accounts` option serves more subscriptions as extra providers, each signed in under its own `CLAUDE_CONFIG_DIR`; subagents follow their parent session's account.
- **Tool images past a step limit**: screenshots still reach Claude when OpenCode ends a request with its `MAX_STEPS_PROMPT` message.
- **Images and PDFs** returned by tools or pasted while a tool runs reach Claude.
- **Mid-turn and queued messages** reach Claude; OpenCode is the only instruction source (no Claude Code settings, skills or memory); turns get OpenCode's tools only, with real schemas and the subagent list kept visible.
- **Model discovery** backported from upstream 1.3.4: the account's catalog supplies model ids, names and effort choices.
- **Quiet Esc-Esc**, cancellation and parked-turn cleanup, effort suppression on utility requests, Claude session reset after compaction.

## 0.14.0 - 2026-08-19

Last upstream release for OpenCode 1 (`@openchamber/opencode-claude`).

## 0.13.1 - 2026-08-18

- **Fix: turn stall watchdog** — a Claude turn that went totally silent (dead
  CLI, wedged SDK, stuck compact) held the SSE response open forever, leaving
  the OpenCode session "busy" until the host supervisor force-restarted the
  whole server mid-turn (the 2026-08-18 session hang). Any event gap longer
  than `OPENCODE_CLAUDE_TURN_STALL_MS` (default 10m) now kills the turn and
  answers with a truthful error instead.
- **Fix: client disconnect tears the turn down** — the SSE stream now has a
  `cancel()` handler: when OpenCode aborts the fetch mid-turn, the CLI handle
  is closed and the parked bridge dropped instead of leaking a live CLI
  process nobody can resume.
- **Fix: CLI resolution is memoized** — `resolveClaudeCli` ran synchronous
  process probes (`npm prefix -g`, `claude --version`) on every Agent SDK
  query, hard-blocking the host's event loop for ~1s per turn (worse on the
  managed server, whose PATH lacks `claude`). Resolution is now cached per
  PATH+HOME; only the first query pays.

## 0.13.0 - 2026-08-16

- **Sign in without leaving the host**: the provider sign-in action now relays
  the official CLI flow instead of only launching it. `claude auth login
  --claudeai` runs with piped stdio, its authorize URL is handed to
  OpenCode/OpenChamber to open, and the code Claude shows is pasted in the host
  and written to the CLI's stdin. Success is still the CLI's own exit status,
  and no OAuth, token, or credential handling moves into the plugin.
- **No documentation link in the sign-in flow**: the only URL the provider
  hands out is the CLI's own sign-in page. The Claude authentication docs link
  that previously opened alongside — or instead of — the real page is gone, so
  sign-in is either the link plus its code, or `claude auth login --claudeai`
  in a terminal. The terminal fallback is still offered on its own when the CLI
  is missing or its prompt cannot be read.
- **One-click CLI install**: a new provider action, **Install Claude Code CLI
  and sign in**, runs the official installer (`npm install -g
  @anthropic-ai/claude-code`, with Anthropic's install script as fallback) when
  the CLI is missing and then continues straight into the sign-in relay. The
  regular sign-in method now also prints both install and auth commands in its
  terminal fallback instead of only the auth command.
- **CLI resolution beyond PATH**: the CLI is looked up on PATH first, then in
  the official installer's `~/.local/bin` and the npm global bin, so an
  install that the managed OpenChamber server PATH cannot see is still found.
- **Methods match what the host needs**: the provider lists only **Sign in
  with Claude Code CLI** when `claude` is present, and only **Install Claude
  Code CLI and sign in** when it is missing — the install action is never
  shown to a host that already has a working CLI. The terminal alternative
  (`claude auth login --claudeai`) is always called out in the instructions
  on every path.

## 0.12.0 - 2026-08-15

- **Claude CLI-owned authentication**: removed the plugin's browser OAuth,
  credential-file parsing, token copying, token refresh, and OAuth environment
  injection. The plugin no longer writes an OpenCode connection marker; the
  official Claude Code CLI exclusively owns and reads its credentials. The
  provider sign-in action launches `claude auth login --claudeai`, so users can
  still complete the official browser flow from OpenCode/OpenChamber.
- **Agent SDK-only inference**: title and summary generation now follows the
  same Agent SDK / Claude Code path as normal chats. The plugin no longer sends
  direct requests to Anthropic inference or OAuth endpoints.
- **Reliable utility turns**: title and summary requests run as constrained,
  tool-free Agent SDK turns, preventing repository inspection and agent-style
  responses from leaking into generated session titles.
- **Stable model catalog**: Claude models are available independently of the
  CLI login snapshot, so signing in no longer requires an OpenCode restart to
  replace placeholder models.

## 0.11.1

- **Accurate usage for parallel tools**: Claude Agent SDK replays the same
  assistant message while parallel MCP tool results arrive. The plugin now
  counts each SDK assistant message ID once per parked turn, preventing token
  usage from alternating between the real value and an inflated multiple.

## 0.11.0

- **Retry on mid-run limits (both directions)**: the subscription-limit retry
  now fires not only when a new user request is captured (429 + `Retry-After`
  from the gate) but also when the limit lands mid-turn while the agent is
  already responding. A mid-run `error: "rate_limit"` synthetic assistant
  event, error result, or iterator throw records the reset into the shared
  store and surfaces a retryable OpenAI stream error (or a truthful 429 for
  buffered turns), so OpenCode's session retry policy re-runs the turn, reads
  the stored `Retry-After`, and resumes after the countdown — previously the
  run just died with the error as its last message.
- **Connection reset retries**: OpenCode's "Connection reset by server" on
  Claude turns was Bun.serve's default 10s `idleTimeout` killing the socket
  while the proxy probed for first content (no HTTP bytes yet) or while the
  model thought. The listener now disables idle timeout (same as OpenCode's
  own server) and SSE streams emit comment heartbeats during long pauses.
- **Mid-run limit countdown**: when an Agent SDK run exhausted the Claude
  subscription after earlier text or tool work, the synthetic assistant
  `error: "rate_limit"` event was treated as ordinary assistant content. The
  limit store was eventually updated, but OpenCode saw a successful stream and
  never entered its retry/countdown state. Synthetic rate-limit events now
  activate the shared gate immediately and emit a retryable OpenAI stream
  error; OpenCode's retry receives the stored 429 + `Retry-After`, so the reset
  timer starts even when no new user request is made.
- **Test isolation**: the proxy history-injection tests read the host's real
  `rate-limit.json`, so a live confirmed limit on the dev machine gated the
  mocked healthy turns into spurious 429s. The block now uses its own temp
  rate-limit store.

## 0.9.1

- **Fail-fast on dead turns**: a Claude turn that dies before producing any
  content (bad/revoked token, session limit, spawn failure) used to be
  streamed back as a fake-200 response whose only "assistant text" was the
  error message. Hosts retried those turns in a loop, and each retry
  re-sent the entire conversation context to Anthropic — burning quota for
  zero output (observed: ~4% of a weekly usage cap in one incident). The
  proxy now probes the turn before committing the response head and answers
  with a truthful HTTP status: 401 for auth failures, 429 + Retry-After for
  subscription limits (also activating the fast-fail gate), 500 otherwise.
  Errors after content is already streaming stay inline as before.
- **Pre-flight auth check**: with no credentials at all, the proxy returns
  401 immediately instead of spawning a doomed CLI turn.
- **Single-flight token refresh**: OpenCode fires the main turn and the
  title/summary request in parallel; both used to refresh the same OAuth
  token concurrently. Anthropic rotates the refresh token on every use, so
  the loser replayed a stale token — treated as token theft and the whole
  grant got revoked (invalid_grant → revoked chain). Refreshes are now
  deduped per refresh token, run with a 2-minute margin before expiry, and
  re-read the auth store after a rejection (a sibling process may already
  have rotated).
- **Chain ownership**: CLI-synced credentials are tagged (`cli-shared-` /
  `cli-sync-`) and never rotated through the token endpoint by the plugin —
  the CLI stays the sole owner of its chain. Expired CLI credentials are no
  longer synced (they shadowed healthy creds and blocked the CLI's own
  auto-refresh), and a newer `auth.json` entry is never clobbered by older
  CLI creds. The stock `anthropic` provider is no longer seeded with the
  plugin's tokens (two owners of one chain = revoked grant).
- **Model visibility decoupled from the CLI**: the model catalog collapsed
  to `login + sonnet` whenever the CLI was logged out, even with a valid
  plugin-owned OAuth token in `auth.json`. The plugin now reads its own
  `auth.json` entry directly (fallback when the host's auth store lags the
  file) and uses it for both model visibility and token resolution.
- **Wire-identical meta requests**: title/summary requests to the Messages
  API now mirror the real Claude CLI — Claude Code system-prompt preamble as
  the first system block (required for OAuth-gated inference), `claude-cli`
  user-agent, `x-app: cli`, and `anthropic-dangerous-direct-browser-access`
  — so they can never be flagged as non-CLI traffic.

## 0.9.0

- **Stale rate-limit fix**: a fresh `rate_limit_event` with status `allowed`
  but no `utilization` field used to resurrect the previous window's stale
  utilization from `rate-limit.json` — after a limit window reset, normal
  chats could print a bogus "[rate-limit] Claude · five hour · 99% of window
  used · resets in …" note. Utilization is now window-scoped: only what the
  current event reports is stored, and warning notes are driven by the
  triggering event's own status/utilization (never merged history), so a
  healthy `allowed` event is always quiet
- **Conversation-history transfer**: when no Claude session can be resumed
  (first claude-code turn of a chat, switching from another provider/model
  mid-conversation, lost session store), the proxy serialized nothing and
  Claude started blind — answering "no prior context" on long-running chats.
  The prior OpenCode messages are now serialized into the prompt
  (`<conversation_history>` block, newest-first within a 400k char budget,
  tool calls/results condensed, system prompts excluded). Configurable via
  `OPENCODE_CLAUDE_HISTORY_MAX_CHARS` (`0` disables)
- **Dead resume detection**: a stored foreign session id whose Claude
  transcript file is missing (`~/.claude/projects/*/<id>.jsonl`) is dropped
  before the turn instead of producing a context-free fresh session; SDK
  "no conversation found" errors clear the stored binding so the next turn
  self-heals via history transfer
- **Stable fallback conversation key**: `conversationKeyFromMessages` hashed
  the message count into the key, so it changed on every turn and resume
  never matched when the session header was absent; the key is now stable
  across turns of the same conversation

## 0.7.1

- **Rate-limit counter + gate**: structured SDK `rate_limit_event`s and hard
  session-limit errors are recorded to `~/.local/share/opencode-claude/rate-limit.json`
  with the parsed reset time (e.g. "resets 1:10am (Europe/Kyiv)"); new
  `GET /v1/rate-limit` endpoint (plus `/health.rateLimit`) exposes
  `limited / status / utilization / resetsAt / resetInSeconds` so UIs can show
  a live "limits are back" countdown; while a confirmed hard limit is active,
  new turns fail fast with HTTP 429 + `Retry-After` (+ `x-claude-rate-limit-reset`)
  instead of spawning a doomed Agent SDK turn — meta/title requests are never
  gated, and the block self-heals at reset time
  (`OPENCODE_CLAUDE_RATE_LIMIT_FAST_FAIL=0` disables the gate)
- **Single error emission**: limit/turn failures were streamed twice (SDK
  `result` error event + iterator throw); duplicates are now normalized away,
  the streamed note includes the reset countdown, and token `usage` is
  forwarded even on error results
- **Plan persistence**: `TodoWrite`/`TodoRead` now alias to OpenCode's
  `todowrite`/`todoread` bridge tools, and the OpenCode system-prompt append
  requires writing multi-step plans via `mcp__opencode__todowrite` (text-only
  plans died with the turn) plus batching independent tool calls per turn
- Repo dev config `.opencode/opencode.json` pins the npm package again
  (was a sandbox-only `file:///workspace` path), so `scripts/update-plugin.sh`
  works
- Haiku live matrix: `/v1/rate-limit` shape + recorded-telemetry cases

## 0.7.0

- Proxy port is dynamic by default (ephemeral bind); live `baseURL` is published via config + auth loader. Optional pin: `OPENCODE_CLAUDE_PROXY_PORT`
- Fix file/PDF attachments: accept OpenAI `file.file_data` and seed `modalities.input` with `pdf` so OpenCode does not strip documents
- Fix image attachments: convert AI SDK `{ type: "image" }` parts (previously detected then dropped); tolerate data-URL name params
- Surface OpenAI-compatible `usage` (tokens + cost_usd + model_usage) from Agent SDK result events; richer compact notes with token counts
- Live Haiku matrix (`bun run test:haiku`): attachments, tools/MCP park-resume, session resume, context/usage, OpenCode CLI `--file`
- Logging: warn/error always on stderr; info gated by `OPENCODE_CLAUDE_DEBUG`; durable mirror at `~/.local/share/opencode-claude/debug.log`; config hook no longer dies on proxy bind errors
- README + package description aligned with opencode-cursor style (header, badges, effort docs)
- Effort variants `low`→`max` exposed as OpenCode model variants (disable generic `none`/`minimal`)
- Multimodal prompts: OpenAI `image_url` / file parts → Claude image & document blocks
- Auto-compact enabled; compact boundary events surfaced in the stream
- Static provider config seeds modalities + variants so attachments and effort survive OpenCode's config path

## 0.5.0

- See GitHub releases

## 0.1.0

- Initial `@openchamber/opencode-claude` plugin
- Claude Agent SDK proxy (OpenChamber harness approach)
- Claude CLI credential sync + Pro/Max browser OAuth
- Model catalog with effort variants (`low` → `max`)
- OpenCode tool parking via in-process MCP bridge
- Sticky Claude session resume
