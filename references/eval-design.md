# Eval design

## Contents
- Arms and variables
- Runs and concurrency
- Questions
- Isolation
- Fairness
- OpenCode config patterns (A and B)
- Pre-flight
- Integrity checks
- Cleanup

## Arms and variables

An arm is one agent configuration. Change ONE variable between arms (knowledge source, tool policy, prompt variant); everything else identical. Name arms after the variable (`notools`/`reader`, `baseline`/`with-tool`/`both-sources`). For each arm decide: knowledge sources, allowed tools, guidance. Record each arm's permission/policy definitions in the report — the tool-census check needs them.

- Include at least one arm that MUST fail by design — a real baseline arm (no tools / no source). Same questions, same prompt; the agent tries to answer. Abstention must come from the missing capability, never from an instruction not to answer ("don't answer these questions" invalidates the control). State its expected result before running: if the negative control passes, the questions are too easy, the grader too lenient, or the isolation is leaking.
- When an arm's knowledge source is skill/instruction-mediated, measure the per-arm trigger rate (how often the agent actually loaded/used the source — the tool census shows it) and disclose the confound: such an arm measures knowledge + triggering + wording fragility together, not knowledge alone (published evals found skills never invoked in 56% of cases — the "with-skill" arm silently degenerated into the baseline).

## Runs and concurrency

- One run proves nothing (variance is the norm — the same question can be answered correctly or partially across runs). Choose runs per arm from the effect size you need to detect and the variance a smoke test shows; power can come from more runs OR more questions — never a hard-coded number. A run count fixed by the task spec wins; record the limitation. Smoke results are always labeled smoke, never presented as detection claims.
- **Noise floor** (idea: borghei/Claude-Skills agent-harness): run the identical configuration twice and diff those two runs — that diff is the run-to-run noise. Read deltas against it as CONTEXT, never as a decision rule: a delta inside the floor means "not distinguishable with this data", never "the arms are equal" (absence of evidence ≠ evidence of absence); one A/A comparison underestimates variance (a 0-flip floor makes every gap look real). If the claim matters: more runs, or confidence intervals on the paired per-question deltas (the heavier option — name it; don't build a stats toolbox into a lightweight eval).
- **Multiplicity**: pre-specify ONE primary metric before running; the rest of the question×arm matrix is exploratory context, labeled as such. A 15×5 matrix scanned for extremes manufactures findings by chance — no mid-study stopping or hypothesis-shuffling on what you peeked at.
- Waves of bounded concurrency (start ~6 concurrent sessions; watch the provider for queueing or errors). Waves keep orchestration simple; rolling slots maximize throughput at the cost of bookkeeping. Interleave/balance arm order across waves when comparing cost (provider load and caching drift over time can masquerade as arm effects).
- Budget before launching: runs × questions × expected tool calls. Tool-heavy arms dominate wave duration.

## Questions

- One identical set for all arms; source-neutral wording (no arm sees hints about another's source).
- Include the explicit unanswerable path (the format's `UNKNOWN` sentinel) so honest non-answers are measurable instead of hallucinated.
- Pilot the questions against the authoritative source first: confirm every question is answerable there, and note ambiguities (conditional answers, conflicting vintages) — they become grading special cases.

## Isolation

- Every run: own session + own working directory under the eval folder (`runs/<arm>/run-NN/`).
- Shared data (files, graphs, fixtures): private per-run copy + checksum before and after; copies identical across runs.
- No cross-round state reuse: stateful servers (MCP etc.) load state at startup — after any data change, use fresh instances (kill stale ones; a running server can also be REUSED by a new session in the same directory, silently serving stale data).
- Sessions independent: no parent-child links, no shared state between runs.
- Isolation keeps the eval CORRECT, not secret. Permission rules can be worked around: an allowed command can read files through a subprocess (e.g. `python3 -c`, `awk`) even when `read` is denied. Pre-flight probes verify the policy fires for the actions they test; they cannot rule out every bypass. Tell the user this plainly. If the eval must protect answer keys or secrets, run it in a real sandbox (container) or keep secrets out of the eval environment entirely.

## Fairness

- The shared prompt is delivered from a single file, byte-identical (checksum it; verify the stored user message matches).
- Arm-specific guidance belongs in the agent definition (system prompt) or per-arm permission config — never in the shared prompt.
- Identical model + reasoning settings + provider for every run.
- Freeze inputs: record the prompt-file checksum (and rubric/expected-facts checksum) with the results; any change to them starts a new eval version (idea: Leostruka's agent-eval).
- No mid-run intervention; a run that deviates is a finding, not a correction target (unparseable output excepted → fresh rerun; parseable-with-deviation is recorded, not rerun).
- Report first-attempt results alongside post-rerun results, plus an exclusion flow (attempted → format violations → reruns → infra failures). Rerunning/dropping violating runs conditions on a post-assignment variable — if violations correlate with an arm, dropping them silently biases the comparison; that's why the rerun policy needs intention-to-treat-style reporting.

## Measurement

- Define the metrics precisely and state them in the report: which token counters (input/output/reasoning/cache), and whether subagent-dispatched runs are included — a session's self-reported total can MISS child-session usage (one studied harness under-counted such runs by 3.1×; sum children when arms dispatch subagents).
- Record the model id/variant + timestamp per run; re-run a baseline arm if the provider updates mid-study.
- Report completion rate alongside cost; never read cost from incomplete sessions as efficiency (survivor bias — an arm that finishes less can look "cheaper" per completion).

## OpenCode config patterns

**Permission rule basics:** every arm's ruleset starts with a deny-all rule — `{action: "*", resource: "*", effect: "deny"}` — followed by that arm's explicit allowlist (last matching rule wins; see `api-facts.md` for matching details).

**Pattern A — folder-local agent definitions (default).** A dedicated eval folder with `.opencode/opencode.jsonc` defining one agent per arm: `description`, `mode: all`, `model` (incl. variant), `permissions`, `system`. Run directories inherit the folder config (config discovery walks up from the session directory) and may add their own `.opencode/opencode.jsonc` for per-arm MCP servers or policies (merged over the parent's). Agent resolution differs by path: Code Mode `session.create` resolves the agent against the CALLING session's location (so the controlling session should run from the eval folder — `tools.opencode.session.move` — or use the HTTP path); HTTP `POST /api/session` resolves against the TARGET location. Never put eval agents in global config.

**Pattern B — per-session permission rules (lightweight).** No config files: create sessions with a built-in base agent + a `permissions` ruleset passed at creation (applied on top of the agent's rules). Works when arms differ only in tool restrictions. Trade-off: per-session rules cannot carry a system prompt, so arm guidance would have to leak into the shared prompt as conditional wording — a fairness compromise. Prefer Pattern A whenever arms need different guidance.

**Never:** global config changes; edits to the user's project config for eval purposes.

### Permission-rule matching (the silent killer)

- `read` / `edit` / `external_directory` resources: **location-relative internal paths or canonical absolute external paths**. An allow rule for a file INSIDE the session's own working directory must use the relative path; an absolute-path rule matches external paths only and silently misses internal files (deny-all then wins).
- `~` / `$HOME` expand in `read`/`edit`/`external_directory` resources.
- Shell resources match scanner-extracted command text; compound commands check every subcommand — one denied subcommand blocks the whole command.
- When in doubt, let pre-flight probes settle it: a probe that is unexpectedly rejected (or unexpectedly succeeds) is a rule-matching bug, found in seconds instead of after a full round.

## Pre-flight

One small probe session per arm before real runs, created INSIDE the real run directory (so it exercises the exact arm config):
- the probe prompt actively tests the policy: attempt a disallowed action AND exercise an allowed one. Where the tool IS offered, a disallowed attempt must come back `permission.rejected`. In a deny-all arm the tool is never offered — there is nothing to reject — so verify zero tool parts AND no fabricated tool-call text in the reply (models sometimes fabricate `[Tool call: ...]` blocks as plain text when no tool exists);
- add an operability probe that does NOT name the resource the arm must find: it verifies the arm's own guidance (system prompt) is sufficient. Naming the file in every probe validates rule-matching but hides missing-guidance bugs until the real wave;
- session creates and the agent resolves;
- metrics readable (tokens, outcome);
- transcript parses (final message present, chronological);
- format validation works on the output.
- Record each arm's actual loadout (global skills/plugins/config visible to the session — agent/skill listings or the session's prompt breakdown) and neutralize what the variable under test excludes (e.g. skill policies stripping global skills from control arms). Save the loadout record with the artifacts: global skills/plugins have contaminated real harnesses' baseline arms (one audit found 48 skills loaded during "baseline" runs).

Delete probe sessions (verify absence) before launching the real wave.

## Integrity checks (after every round)

- Shared-state checksums unchanged.
- Tool census vs allowlists — mismatch = harness bug; investigate before trusting results.
- Every session has a terminal `outcome` and a complete final answer (format-parseable — see SKILL.md's two validation tiers). Message persistence can lag `outcome` — verify the final message is present before parsing.
- Spot-check one transcript per arm end-to-end.

## Cleanup

- Delete eval sessions (verify absence via GET → 404); stop stale stateful servers.
- Keep artifacts (prompt, configs, transcripts, metrics, grades, report) for audit; the eval folder is disposable only after the report is accepted.
