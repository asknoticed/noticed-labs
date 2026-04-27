# Agent Eval Lab — Experiments Discipline

Rules for iterating on non-deterministic LLM evals without thrashing.

## Rule 1: Never Optimize Blind

Before making any change, you must have:
- the latest eval CSV with scores for the target scenario
- the judge issues for that scenario
- a clear hypothesis about what's wrong

If any of these are missing, gather them first.

## Rule 2: One Change At A Time

**Allowed:**
- rewrite one section of the onboarding system note
- adjust one persona's overlay wording
- add one field placement rule to the extraction prompt
- fix one tool's behavior

**Not allowed:**
- rewrite the system note AND the persona overlay AND the extraction prompt
- change the brand voice AND the onboarding note in the same iteration
- change production code AND eval fixtures simultaneously (unless the fixture is simply wrong)

Exception: when a change appears in both production code and the eval harness (e.g., `buildOnboardingSystemNote` and `buildOnboardingNote`), updating both counts as one logical change since they must stay in sync.

## Rule 3: Same Evaluator

Every comparison must use:
- same judge rubric (never modified)
- same model (`NOTICED_LIVE_EVAL_MODEL`)
- same eval harness

For **onboarding evals**, also keep:
- same scenario messages (from fixtures)

For **agent live evals**, note:
- user messages are LLM-generated and will vary between runs
- compare on criterion pass/fail patterns, not exact scores
- the same mission briefing and fixture must be used

If you change any of these, treat the next run as a new baseline, not a comparison.

## Rule 4: Flakiness Protocol

LLM evals are non-deterministic. A scenario that scored 3.2 might score 3.8 next run with no changes.

- **reliably passing**: passes 2 out of 2 consecutive runs
- **reliably failing**: fails 2 out of 2 consecutive runs
- **mixed results**: run a third time — majority wins
- **never ship** a fix based on a single passing run after a failure

### Agent live eval variance

Agent live evals have **double variance** — both user messages and agent responses are LLM-generated. Expect:
- Score swings of +/- 1.5 between runs (vs +/- 0.5 for onboarding evals)
- Individual criteria may flip pass/fail between runs
- Focus on **patterns**: if a criterion fails 2+ times, it's real; if it passes once and fails once, it's noise
- The user-sim may take the conversation in different directions each run, so the agent gets different opportunities to satisfy criteria

## Rule 5: Use The Scorecard

After every experiment, fill in:

```
| Metric              | Before | After | Better? |
|---------------------|--------|-------|---------|
| judge_score         |        |       |         |
| naturalness         |        |       |         |
| progression         |        |       |         |
| factExtraction      |        |       |         |
| personaConsistency  |        |       |         |
| toolUse             |        |       |         |
| accountAwareness    |        |       |         |
| completed_steps     |        |       |         |
| remaining_steps     |        |       |         |
```

If `completed_steps` changed unexpectedly, the experiment is invalid until explained.

## Rule 6: Prefer Strong Wins

**Strong wins:**
- score jumps from 3.2 to 4.1
- a dimension goes from 2 to 4
- a previously failing scenario now passes reliably

**Weak wins (treat with suspicion):**
- score goes from 3.2 to 3.6 on one run
- one dimension improves by 1 but another drops by 1
- "cleaner prompt" but same score

## Rule 7: Escalate When Stuck

If 3+ iterations on the same scenario don't improve the target dimension:

1. **Re-read the judge issues** — are you fixing what the judge actually flagged?
2. **Check the eval fixture** — are the user messages ambiguous? Is the access status correct?
3. **Check the judge prompt** — is the judge evaluating something the scenario doesn't actually test?
4. **Consider the eval design** — maybe the scenario needs different user messages, not a different prompt

The issue may be in the test, not the code. But remember: the judge rubric itself is immutable.

## Experiment Log Templates

### Onboarding eval experiment

```markdown
## Scenario
<name>

## Baseline
- CSV: <filename>
- judge_score: X
- weakest dimension: X (score Y)
- judge issues: <verbatim>

## Hypothesis
<one sentence>

## Change
- file: <path>
- what: <description>

## After
- CSV: <filename>
- judge_score: X
- all dimensions: ...

## Decision
keep | discard | needs follow-up

## Notes
<anything learned>
```

### Agent live eval experiment

```markdown
## Mission
<mission id>

## Baseline
- overallScore: X/10
- criteria: N/M passed
- failed criteria: <list with reasoning>
- weaknesses: <from qualitative notes>
- completed steps: <list>

## Hypothesis
<one sentence>

## Change
- file: <path>
- what: <description>

## After
- overallScore: X/10
- criteria: N/M passed
- failed criteria: <list with reasoning>
- weaknesses: <from qualitative notes>
- completed steps: <list>

## Decision
keep | discard | needs follow-up

## Notes
<anything learned — especially about user-sim behavior or conversation dynamics>
```
