# agent-ablation-studies

A skill for running controlled ablation studies on agent configurations: compare N
"arms" (agent configurations differing in exactly one variable — tool availability,
knowledge source, prompt variant) across M independent, isolated runs, measuring both
cost (tokens, tool calls, context size) and quality (machine-validated answers graded
against an answer key), and reporting with a full evidence trail.

OpenCode-first mechanics (sessions API, permissions/policies, folder-local config),
structured purpose-first so other harnesses can adapt it.

## When to use

- Red/green or A/B tests of agent behavior ("does this tool / skill / knowledge source actually help?")
- Comparing tool availability, knowledge sources, or prompt variants across isolated runs
- Measuring token/tool-call cost across retrieval strategies

## Install

Via the skills CLI (OpenCode, Claude Code, Codex, Cursor, and 70+ other agents):

```bash
npx skills add rsreds/agent-ablation-studies -g
```

Or manually: copy `SKILL.md` + `references/` into your agent's skills directory, e.g.
`~/.config/opencode/skills/agent-ablation-studies/`.

## Structure

- `SKILL.md` — the workflow (design → scaffold → pre-flight → launch → measure → validate → grade → report), hard invariants, the output format for eval agents, and the native-first orchestration table
- `references/eval-design.md` — arms, runs, questions, isolation, fairness, config patterns, pre-flight, integrity checks
- `references/api-facts.md` — OpenCode API/config facts (verified against 2.6.7; re-verify after upgrades)
- `references/grading.md` — mechanical / user-supplied / LLM-judge grading modes, rubric, verdict schema

## Testing

Developed test-first: a no-skill control run documented the baseline failures the skill
encodes (silent permission-rule mismatches, message-ordering traps, free-form output
breaking parsing); two skill-driven mini-evaluations verified the fixes; one full-scale
field study (2 arms × 10 runs, blind-graded) exercised the entire workflow end to end.

## Credits

Borrowed ideas are attributed inline in the skill: borghei/Claude-Skills `agent-harness`
(noise-floor discipline) and Leostruka's `agent-eval` in the devin-bundle (blind judging,
judge-blind pass bar, `infra_fail`, frozen-input hashes).

## License

MIT — see [LICENSE](LICENSE).
