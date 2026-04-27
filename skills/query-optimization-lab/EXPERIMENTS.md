# Experiment Discipline For Cheap Models

This file exists to keep low-cost models from thrashing.

## Rule 1: Never Optimize Blind

Always capture:

- the exact query
- the benchmark input
- before metrics

If any of these are missing, stop and gather them first.

## Rule 2: Make One Change At A Time

Allowed:

- rewrite one SQL branch
- add one scoped subquery
- split one query into probe + hydrate
- change one worker setting after query improvements

Not allowed:

- rewrite the benchmark, query, and worker settings together
- mix correctness refactors with performance changes
- change multiple query families in one experiment

## Rule 3: Use The Same Evaluator

For a valid comparison:

- same dataset
- same benchmark script
- same limits
- same environment

If the evaluator changed, treat it as a new baseline.

## Rule 4: Keep A Simple Scorecard

Use this table:

| Metric | Before | After | Better? |
|--------|--------|-------|---------|
| read_rows | | | |
| read_bytes | | | |
| memory_usage | | | |
| elapsed_ns | | | |
| result_rows | | | |

If `result_rows` changed unexpectedly, the experiment is invalid until explained.

## Rule 5: Use Keep / Discard

Every experiment must end with:

- `keep`
- `discard`
- `needs follow-up`

Do not leave ambiguous results hanging.

## Rule 6: Prefer Strong Wins

Good wins:

- large reduction in `read_rows`
- meaningful reduction in `memory_usage`
- removal of a repeated full-table aggregation
- completion under constrained memory where baseline fails

Weak wins:

- tiny latency improvement with no scan reduction
- cleaner code but same expensive plan
- faster local run that still times out in concurrency

## Rule 7: Promote Shared Knowledge

If a pattern works more than once:

- move it into a shared benchmark helper
- update docs
- update this skill if it changes the default playbook

This is the “research org code” idea:

- do not just improve one query
- improve the process that improves future queries

## Suggested Run Template

```markdown
## Query

## Baseline
- benchmark script:
- dataset:
- current shape:

## Hypothesis

## Change

## Metrics
- read_rows:
- read_bytes:
- memory_usage:
- elapsed_ns:
- result_rows:

## Decision
- keep | discard | needs follow-up

## Notes
```

## Escalation Rules

Escalate to a stronger model or slower investigation only when:

- the benchmark contradicts intuition repeatedly
- multiple rewrites show similar metrics
- correctness becomes unclear
- the bottleneck seems to be cross-query interaction, not one query

Otherwise stay disciplined and keep iterating locally.
