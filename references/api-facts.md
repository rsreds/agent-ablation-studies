# OpenCode API & config facts

Verified against OpenCode 2.6.7 on 2026-12-28. Re-verify shapes against the running version after upgrades — `opencode api get /openapi.json` is the source of truth. This file exists so eval setup doesn't rediscover these by failing.

## Contents
- Transport
- Sessions
- Messages & transcripts
- Metrics
- Permissions & policies
- Config & discovery
- Agents
- Model references

## Transport

- `opencode api get|post|delete <path> [--data <json>]` — handles service discovery + auth. Raw `fetch` from code may lack auth; prefer the CLI.
- Health/info: `opencode api get /api/info`.
- All API responses are wrapped: `{data: ...}` (plus `cursor` when paginated). The shapes in this file describe the contents of `data`.

## Sessions

- Create: `POST /api/session` body `{title, agent, model, location: {directory}, permissions: [...], metadata: {...}}` → `{data: {id, ...}}`.
  - `agent` resolves against the TARGET location (inherited folder config applies); must not be `mode: subagent`-only or hidden, else the create is rejected ("Agent X can't run a session").
  - `model` MUST be an object `{providerID, id, variant}` — a string like `"provider/model#variant"` returns HTTP 400.
  - `permissions` (per-session ruleset) are applied on top of the agent's rules (Pattern B).
  - `metadata` is opaque and not shown to the model — tag runs (arm/run) for traceability.
- Code Mode equivalent: `tools.opencode.session.create({title, directory, agent, model, prompt})` — `model` is a STRING here; the agent resolves against the CALLING session's location (not the target). Returns `{sessionID, directory}`.
- Get: `GET /api/session/{id}` → `tokens {input, output, reasoning, cache}`, `outcome` (null while running; set when terminal), `agent`, `model`, `time`, `location`.
- Prompt: `POST /api/session/{id}/prompt` body `{text}` (accepts an idempotent message `id`); Code Mode `tools.opencode.session.prompt({sessionID, text, queue})`. The server appends a trailing newline to the delivered text — byte-identical verification should normalize the stored message's trailing `\n` before comparing.
- Wait: `POST /api/experimental/session/{id}/wait` blocks until the session's current work is done (204 on success). No native Code Mode equivalent. It can transiently return HTTP 400 on a healthy session — retry once, then fall back to polling `GET /api/session/{id}` for `outcome`.
- Interrupt: `POST /api/session/{id}/interrupt`; Code Mode `tools.opencode.session.interrupt`.
- Delete: `DELETE /api/session/{id}` — verify absence with a follow-up GET (404).
- Move: `tools.opencode.session.move({sessionID?, directory})` — takes effect at the next safe boundary; don't run destination-dependent tools in the same call.

## Messages & transcripts

- `GET /api/session/{id}/message?order=asc&limit=N` — the default order may be NEWEST-FIRST: always pass `order=asc` or sort client-side by `time.created` before parsing. Getting this backwards makes the "last" message the first (produces false "truncated run" conclusions). `limit` is capped at 200 (larger → HTTP 400); paginate with `cursor` for longer sessions.
- Message persistence can LAG the terminal `outcome`: after `outcome` is set (and `/wait` returns), the final assistant message may still be missing from this endpoint — verify its presence (or wait for the idle marker message) before collecting transcripts.
- Message shape: `{type: user|assistant|..., content: [parts], time: {created, ...}}`.
- Parts: `text`, `reasoning`, `tool`. Tool parts: the tool name is under `name` (not `tool`); status in `state.status` (`completed`/`error`/...); the `executed` flag can be `false` even on completed parts — count calls by presence + status, not by `executed`.
- Full export: `GET /api/experimental/session/{id}/export`.

## Metrics

- Cumulative per-session tokens: `GET /api/session/{id}` → `tokens.input/output/reasoning/cache` (input = cumulative prompt tokens across all steps).
- Context window: `GET /api/experimental/session/{id}/context/usage` → `window.measured` (current context size) + prompt breakdown.
- Cost fields can be 0 for zero-priced models — token counts remain the reliable metric.

## Permissions & policies

- Rules: `{action, resource, effect: allow|ask|deny}`; the LAST matching rule wins; base policy allows everything; config rules then agent rules are appended in that order (agent rules override config rules).
- Actions: `shell`, `edit` (covers edit/write/patch), `read`, `glob`, `grep`, `webfetch`, `websearch`, `skill` (resource = skill id), `subagent`, `question`, `external_directory`, `execute`, and MCP tools as `<server>_<tool>` (normalized names; wildcards like `memory_*` work).
- `read` / `edit` / `external_directory` resources: location-relative internal paths or canonical absolute external paths; `~` / `$HOME` expand in these resources. Allow rules for files INSIDE the session's own working directory must use relative paths — absolute-path rules match external paths only and silently miss internal files (deny-all then wins).
- Per-session `permissions` at session creation apply on top of the agent's ruleset.
- Policies (`policies` in config): hard denies that apply AFTER permissions and saved approvals — `{action: tool.use|skill.use|mcp.use|provider.use, resource, effect: deny}`. A denied skill or MCP server is removed entirely. Policies only tighten; they never grant.
- Shell resources match scanner-extracted command strings; compound commands check every subcommand — one denied subcommand blocks the whole command.

## Config & discovery

- Discovery walks from the session directory up to the filesystem root, merging `opencode.json(c)` files (direct files, then `.opencode/` files), farthest first; a run directory's `.opencode` config merges over the eval folder's.
- Agent definitions live under the top-level `agents` key (plural) in any config source, or as markdown files in `.opencode/agents/` (project) / the global agents dir; nested paths become part of the agent id.
- MCP local servers: one connection per directory by default (`pool: false`); `environment` map sets process env (e.g. a state-file path); `codemode: false` exposes tools directly (cleaner tool-call counting); servers load state at STARTUP — stale after external data changes, and a new session in the same directory can reuse the existing (stale) connection.
- Skills are discovered from global + project skill dirs; a `skill.use` policy deny removes them from the catalog entirely.

## Agents

- Definitions merge across config sources. `mode`: `primary` (session main), `subagent` (child sessions only), `all`. A session's main agent must not be `subagent`-only or hidden.
- Agent fields: `description`, `mode`, `model` (`"provider/model#variant"`), `system` (replaces the base prompt), `permissions`, `hidden`, `disabled`, `steps`.
- Debug resolution with `GET /api/agent?location[directory]=<dir>` (lists agents registered for that location, including inherited ones).

## Model references

- Config / Code Mode string form: `"provider/model#variant"` (variant optional).
- HTTP body form: `{"providerID": "...", "id": "...", "variant": "..."}` (`id` + `providerID` required).
