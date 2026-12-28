---
name: agent-ablation-studies
description: Use when comparing agent configurations ("arms") across independent runs — e.g. tool availability, knowledge sources, or prompt variants — to measure token/tool-call cost and answer quality, or when asked for a red/green or A/B test of agent behavior. OpenCode-first mechanics with adaptation notes for other harnesses.
---

# Agent Ablation Studies

Announce at start: "I'm using the agent-ablation-studies skill to run a controlled agent experiment."

## Overview

**Purpose (harness-agnostic):** a controlled experiment comparing agent configurations (arms) on an identical question set, with N independent runs per arm. Deliverables: per-run cost metrics (input/reasoning/output tokens, tool calls), validated answers, quality grades, and evidence that runs were isolated and tool policies were enforced.

**Core principle:** one variable at a time; every run isolated; every artifact machine-validated.

**How to read this skill:** each phase states its purpose first, then the OpenCode implementation (details in `references/`), then adaptation notes. OpenCode facts were verified against 2.6.7 — re-verify against your running version before relying on them.

## When to use

- Comparing tool/knowledge/prompt configurations (red/green, A/B).
- Validating that a tool or knowledge source actually enables correct answers.
- Measuring context/tool-call cost across retrieval strategies.

**Not for:** one-off questions, single-session tasks, ordinary code testing (use the project's test framework).

## Workflow

Copy this checklist and track progress:

```
Eval progress:
- [ ] 1. Design: arms, questions, runs, grading mode
- [ ] 2. Scaffold: eval folder, agent config, prompt file, state copies
- [ ] 3. Pre-flight: one test session per arm
- [ ] 4. Launch + wait: waves of independent sessions
- [ ] 5. Measure: tokens, tool calls, transcripts
- [ ] 6. Validate: output format per run
- [ ] 7. Grade (conditional — references/grading.md)
- [ ] 8. Report + cleanup
```

**1. Design** — *Purpose:* arms (one variable each, including a must-fail baseline), identical question set, runs per arm (chosen from effect size + smoke variance — no hard number), ONE pre-specified primary metric, grading mode. *OpenCode:* `references/eval-design.md`. *Adaptation:* design concepts carry to any harness; only mechanics change.

**2. Scaffold** — *Purpose:* a dedicated eval folder holding everything; folder-local agent config (never global); one prompt file; private copies of shared state. *OpenCode:* layout + config patterns in `references/eval-design.md`.

**3. Pre-flight** — *Purpose:* catch systematic failures (agent resolution, permission denials, metrics gaps) before spending real runs. One small probe session per arm, created inside the real run directory (exact arm config). The probe prompt must actively test the policy: attempt a disallowed action (expect rejection) and exercise an allowed one (expect success) — a denied arm's "0 tool calls" is vacuous unless the probe proves the denial fires. Tool census vs allowlist; delete probe sessions before the real wave.

**4. Launch + wait** — *Purpose:* independent sessions, identical prompts delivered from the file, bounded-concurrency waves. Completion = the session's `outcome` field — never "some text exists". *OpenCode:* table below + `references/api-facts.md`.

**5. Measure** — *Purpose:* per run, cumulative input/reasoning/output tokens, tool-call census, context size; transcripts stored chronologically (the message API may return newest-first — sort by `time.created` or request `order=asc`).

**6. Validate** — *Purpose:* every final answer must be machine-parseable before grading. Unparseable → rerun the session fresh (a reformat re-prompt contaminates measurements); parseable-with-deviation → record the deviation, no rerun (see Output format below).

**7. Grade** — conditional; mechanical checks first, LLM judging only for content correctness. `references/grading.md`.

**8. Report + cleanup** — per-arm summary, per-question matrix, per-run metrics, findings, limitations, raw-data map. Delete eval sessions (verify absence), stop stale stateful servers, keep artifacts.

## Hard invariants

- The shared prompt comes from ONE file, byte-identical across runs; deliver from the file, never retype.
- Arm-specific guidance lives in the agent definition (system prompt + permissions), never in the shared prompt. (Lightweight alternative + its fairness trade-off: `references/eval-design.md`.)
- Every run: own session + own directory; private copies of any shared state; checksums before and after.
- Never modify global config for eval purposes; config is folder-local (or per-session permissions).
- Shared-state checksums unchanged; prompt-file (and rubric/expected-facts) checksums recorded with the results — any change starts a new eval version (idea: Leostruka's agent-eval).
- The tool census must match each arm's allowlist; a mismatch is a harness bug — investigate before trusting results.
- Long-lived stateful servers (MCP etc.) cache state at startup: after any data change, use fresh instances.
- Isolation keeps the eval correct, not secret — permission rules can be worked around; probes verify enforcement, they are not a security boundary (details: `references/eval-design.md`).

## Output format for eval agents (default for answer-based evals)

Give every eval agent the SAME explicit output format in the shared prompt — without it, each agent formats freely and parsing breaks (numbering styles varied across runs in real use). If the task spec defines its own equivalent format, the spec wins — it must stay machine-checkable:

```
Every answer is a section starting with a line beginning exactly `A<n>:`
(n = question number). Answer text may span multiple lines until the next
section. If a question cannot be answered, the section's entire content is
the single word UNKNOWN. Nothing is printed outside the A1:..AN: sections.
```

Validate every run's final reply mechanically (regex over the last assistant text in chronological order; build the validator at eval time). Two tiers:

- **Unparseable** — sections missing, out of order, or empty: a violation → fresh rerun (record the failed attempt; ITT reporting per `references/grading.md`).
- **Parseable with deviation** — all sections present, in order, non-empty, but with extra content outside them (e.g. a preamble): do NOT rerun — rerunning a systematic deviation does not converge. Record the deviation as a format-compliance finding and grade the content.

The prompt's format ask stays strict (agents are told to print nothing outside the sections) — the leniency lives in the validator, never in the ask. For non-answer-based evals, define an equivalent machine-checkable output format first.

Grade CONTENT, not formatting: the report has no "formatted correctly" column or table — format compliance is a parsing precondition, never a quality metric.

## Orchestration: native first, fallbacks documented

Prefer native tools; use a fallback only where no native tool exists (same pattern as using-git-worktrees).

| Capability | Native (OpenCode Code Mode) | Fallback when no native tool |
|---|---|---|
| Create session | `tools.opencode.session.create` — resolves the agent against the **calling** session's location | `POST /api/session` — resolves the agent against the **target** location; `model` must be an object |
| Send prompt | `tools.opencode.session.prompt` | `POST /api/session/{id}/prompt` |
| Interrupt | `tools.opencode.session.interrupt` | `POST /api/session/{id}/interrupt` |
| Wait for completion | none | `POST /api/experimental/session/{id}/wait`, or poll `GET /api/session/{id}` until `outcome` is set |
| State / metrics / transcripts | none | `opencode api get ...` (shapes in `references/api-facts.md`) |
| Delete session | none | `DELETE /api/session/{id}` |

The shell is only a transport for `opencode api` (it handles service discovery + auth). The `subagent` tool is unsuitable for eval runs: child sessions inherit the parent's directory, breaking per-run isolation.

Prompt delivery and the "never retype" invariant: native `session.create(prompt=...)` / `session.prompt` require the text inline in the tool call; to deliver byte-identically from the prompt file, use the HTTP prompt endpoint with file-based delivery (e.g. `jq -Rs` over the file). The HTTP create path also resolves the agent against the TARGET location — useful when the controlling session cannot (or should not) host the eval config.

*Adaptation:* map each row to the host harness's equivalents (session/child API, tool-policy mechanism, usage endpoints). Invariants, output format, and phases are harness-agnostic.

## Quick reference

| Situation | Action |
|---|---|
| Arms need different system prompts | Folder-local agent definitions (Pattern A, eval-design.md) |
| Arms differ only in tool restrictions | Per-session permission rules at creation (Pattern B) |
| Agent won't resolve at session creation | Code Mode resolves against the caller's location; HTTP against the target — check which path you used |
| HTTP session create returns 400 | `model` must be `{providerID, id, variant}`, not a string |
| A run looks truncated | Sort messages chronologically first; completion = `outcome` field |
| Tool count looks wrong | Count tool parts by presence + `state.status`; the `executed` flag can be false on completed parts |
| Answers come back in varying formats | Give every arm the same explicit output format + validate; rerun only when unparseable |
| Shared data changed between rounds | Fresh per-run copies + fresh server instances; checksum |
| A read-allow rule isn't matching | Internal files match on location-relative paths; absolute-path read rules match external paths only |
| Transcripts look incomplete after completion | Message persistence can lag `outcome` — verify the final message is present before parsing |
| Runs seem to affect each other | Isolation breach — stop, find the shared state, rerun isolated |

## Common mistakes

| Mistake | Reality |
|---|---|
| Retyping the prompt per run | Drift contaminates comparisons; always deliver from one file |
| Arm hints in the shared prompt | Leaks the manipulation to every arm; guidance belongs in agent definitions |
| Parsing messages in API order | May be newest-first; the "last" message becomes the first — sort or request `order=asc` |
| Treating any text as completion | Mid-run narration matches; use `outcome` |
| Trusting `executed` for tool calls | False on completed parts; count presence + status |
| Global config edits for eval agents | Affects every session on the machine; folder-local or per-session only |
| Reusing stateful servers across rounds | In-memory state goes stale after data changes; fresh instances |
| Grading before validating | Invalid answers distort grades; validate first, rerun on violation |
| Skipping pre-flight | Systematic failures burn all runs; test one session per arm first |

## Worked example (miniature)

Two arms, three questions, one read-only fixture file — the smallest complete eval:

```
eval-folder/
  prompt.txt                 # questions + output format (identical for both arms)
  runs/notools/run-1/        # arm A: every tool denied
  runs/reader/run-1/         # arm B: read allowed for the fixture path only
```

- Arm A permissions: deny-all — `[{action: "*", resource: "*", effect: "deny"}]`.
- Arm B permissions: deny-all, then allow the private fixture copy by its location-relative path: `[{action: "read", resource: "fixture/handbook.txt", effect: "allow"}]`. Files inside the session's own working directory MUST be matched with relative paths — absolute-path `read` rules match external paths only and silently miss internal files.
- Arm guidance lives in the agent DEFINITION, not the shared prompt: B's system prompt carries the minimal location hint ("the handbook is at `fixture/handbook.txt` in your working directory"); A's says it has no tools. An arm whose guidance path is missing fails silently — the operability probe below catches it before real runs.
- Each run gets its own byte-identical private copy of the fixture inside its run dir (invariants demand private copies); checksum it before and after.
- Pre-flight: one probe session per arm inside the real run dir. B: a probe that reads the NAMED fixture verifies rule-matching; a second probe WITHOUT naming the file verifies the arm's own guidance is sufficient. A (deny-all): no tool is even offered, so a rejection is unobservable — verify zero tool parts AND no fabricated tool-call text in the reply instead.
- Launch both from the same `prompt.txt`; wait on `outcome`; measure tokens + tool census.
- Validate the format parses; grade mechanically against expected facts (A: all `UNKNOWN` as designed; B: correct facts).
- Checksum the fixture before/after; delete sessions; report the table.

Full-scale runs add: ≥10 runs per arm in waves, private state copies, LLM-judge grading where mechanical checks don't suffice (`references/grading.md`), and a report with per-question matrices.

## References

- `references/eval-design.md` — arms, runs, questions, isolation, fairness, config patterns, pre-flight, integrity.
- `references/api-facts.md` — verified OpenCode API/config facts + how to re-verify.
- `references/grading.md` — mechanical / user-supplied / LLM-judge grading modes, rubric, verdict schema.
