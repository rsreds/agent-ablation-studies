# Grading

Grading answers the quality question the metrics can't. Pick the lightest mode that gives a trustworthy signal — mechanical first, LLM judging only where content correctness needs it. Not every eval is answer-based: behavioral, tool-use, or code evals need machine-checkable artifacts + checks instead; say so in the report.

## Contents
- Mode selection
- Answer keys
- LLM-judge protocol
- Verdict schema
- Aggregation & report

## Mode selection

1. **Mechanical** — output-format parseability, file/state checks, command success, exact/regex-matchable facts. No LLM. Prefer whenever the expected result is checkable.
2. **User-supplied Q&A** — if the user provides questions AND expected answers, skip key-building; grade against the supplied answers (mechanical where possible).
3. **LLM judge** — answer-based evals with no mechanical shortcut: build an answer key from an authoritative source, then judge content correctness.
4. **Non-answer-based** — define machine-checkable artifacts (state changes, tool sequences, build results); use judge rubrics only where content quality genuinely matters.

## Answer keys

- Build from the authoritative source; cross-check any secondary source used alongside it.
- If sources conflict (e.g. two vintages of the same fact), resolve with an explicit rule (usually recency) and record the conflict — it is often itself a finding.
- Record per-question special cases (conditional answers, partial-credit rules) BEFORE grading.
- Keep the key independent of the system under test; never derive it from the thing being evaluated.

## LLM-judge protocol

- One judge per arm (or per batch). Judges grade against the key + extracted answers ONLY — never transcripts or tool logs (avoids halo effects and source bias).
- **Blind judging** (idea: Leostruka's agent-eval): the judge must not know which arm produced which answer — shuffle or strip arm labels before judging; when arms are judged in separate passes, hide the cross-arm comparison.
- **The judge never sees the pass bar** (same source): a judge that knows the target rationalizes toward it; apply the bar yourself when reading the scores.
- Fixed rubric file, written before grading: verdict scale (e.g. correct / partial / wrong / unknown), what each means, special cases. `unknown` (honest non-answer) is distinct from `wrong`.
- **Define verdict semantics per eval before grading**: for isolation arms, `UNKNOWN` may be the DESIGNED expected answer — the rubric must encode per-arm expectations (e.g. UNKNOWN→correct for a no-source arm, UNKNOWN→wrong for an arm that has the source).
- **`infra_fail` is not `wrong`** (idea: Leostruka's agent-eval): infrastructure failures (harness errors, permission bugs, truncated sessions) are recorded as their own category, never scored as incorrect answers.
- Judges write machine-readable verdicts; validate the JSON (every run × question present, schema exact) before aggregation. A MISSING or invalid verdict is an error sample, never a silent pass. Constrain judge tool access to the minimum the grading needs; randomize grading order across arms/runs (judge drift and position bias are documented failure modes).
- Aggregate mechanically (script), never by a judge.
- Spot-check: read a sample of verdicts — especially all wrong/partial ones — against the key yourself.

## Verdict schema

```json
{
  "arm": "<arm>",
  "runs": {
    "run-01": {
      "1": {"verdict": "correct | partial | wrong | unknown", "note": "<= 15 words, only when not correct"}
    }
  }
}
```

## Aggregation & report

- Record the prompt/rubric checksums with the results ledger; a change to either starts a new eval version (idea: Leostruka's agent-eval).
- Per arm: accuracy (correct / graded), answered rate, mean input/reasoning/output tokens, mean tool calls, context stats.
- Per-question matrix across arms (correct/partial/wrong/unknown).
- Per-run metrics table; findings (including data-fidelity divergences between knowledge sources); limitations; raw-data map.
- Report first-attempt results and the exclusion flow alongside final results (see eval-design.md).
- Grade content, not formatting: no "formatted correctly" column or table in the report — format compliance is a parsing precondition, never a quality metric.
- Every report claim must trace to an artifact (metrics file, verdict file) — no unverified numbers.
- Report arm deltas against the noise floor (see eval-design.md): a delta inside run-to-run noise is not a finding.

## Credits

Borrowed ideas are attributed inline: borghei/Claude-Skills `agent-harness` (noise floor, diff discipline) and Leostruka's `agent-eval` in the devin-bundle (blind judging, judge-blind pass bar, `infra_fail`, frozen-input hashes). Neither is affiliated with this skill.
