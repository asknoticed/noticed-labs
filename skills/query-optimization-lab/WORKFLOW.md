# Query Optimization Workflow

## Goal

Optimize queries in this repo systematically enough that a cheaper model can follow the process without improvising.

The loop is:

1. reproduce
2. benchmark
3. hypothesize
4. change one thing
5. benchmark again
6. keep or discard
7. only then adjust concurrency

## Step 1: Reproduce The Exact Query Shape

Do not optimize from a description like “the LinkedIn matcher is slow”.

Instead:

- read the application code
- locate the exact SQL
- list all queries in the hot path
- note which ones execute per request or per job
- note whether concurrency multiplies the cost

Record:

- file path
- function name
- SQL text or query builder shape
- tables touched
- expected selectivity
- whether the query is one-off or repeated in a fan-out loop

## Step 2: Choose Local Data Strategy

Pick one:

### A. Production-like local data

Use when:

- local imports already exist
- correctness depends on realistic distributions
- table size and skew matter

### B. Synthetic benchmark data

Use when:

- the local database is empty
- you need a controlled cardinality test
- you want repeatable before/after comparisons

Synthetic data should preserve:

- number of rows
- duplicate history / versions
- skew
- hot keys
- wide-vs-narrow columns
- join cardinality

Do not seed tiny toy data for a query that fails only at scale.

## Step 3: Build Or Reuse A Benchmark Script

Preferred location:

- `apps/noticed-agent/scripts/benchmark-<area>-queries.ts`

Preferred capabilities:

- `setup` command
- `bench` command
- `all` command
- exported helpers for comparison

Minimum helper set:

- `runQueryWithSummary(name, query)`
- `compareBenchmarks(before, after)`
- `printBenchmarkComparison(comparison)`

Good benchmark scripts also:

- seed an isolated benchmark database
- qualify table names so the benchmark is self-contained
- print deltas in human-readable units

Repo default for multi-family validation:

- `apps/noticed-agent/scripts/benchmark-query-optimization-suite.ts`

Use it in two phases:

1. `individual`
2. `workload`

Or run `all` to do setup plus both phases in one go.

## Step 4: Measure The Right Metrics

Always compare:

- `read_rows`
- `read_bytes`
- `memory_usage`
- `elapsed_ns`
- `result_rows`

Interpretation:

- `read_rows` high: the query is scanning too much
- `read_bytes` high: wide columns or too much data read
- `memory_usage` high: large hash tables, wide group-bys, sorts, joins
- `elapsed_ns` high: expensive scan/join/aggregation, or lots of I/O
- `result_rows` changed: possible correctness regression

## Step 5: Use Small Hypotheses

Each experiment should test one idea only.

Good hypotheses:

- “Probe user_ids first, then hydrate once”
- “Scope lookup rows before joining”
- “Remove duplicate aggregation pass”
- “Replace wide join with pre-aggregated subquery”
- “Use helper lookup table instead of repeated argMax”

Bad hypotheses:

- “Refactor everything”
- “Try a bunch of optimizations”
- “Raise concurrency and tweak SQL and indexes together”

## Step 6: Prefer Query-Shape Patterns That Scale

### Probe then hydrate

Use when:

- multiple signals point to the same entity
- each signal currently scans the wide source table

Pattern:

1. each signal returns only `id`
2. union/dedup IDs
3. hydrate wide fields once

### Scope before join

Use when:

- a query joins a relatively small target set to a huge lookup

Pattern:

1. compute the relevant target IDs
2. reduce the lookup to only those IDs
3. join the scoped lookup

### Collapse repeated aggregations

Use when:

- multiple query branches each do `argMax`, `max`, or `GROUP BY` on the same big table

Pattern:

1. aggregate once on the smallest needed set
2. reuse the aggregated result

### Separate correctness from throughput

First make one query cheaper.
Only later decide how many workers can run it together.

## Step 7: Decide Keep Or Discard

Keep when:

- correctness holds
- the important bottleneck metric improves materially
- the improvement plausibly survives concurrency
- the combined suite still improves after the micro-benchmark win

Discard when:

- the query still scans almost everything
- benchmark wins are tiny relative to complexity
- correctness changes
- the change only improves one metric while making the real bottleneck worse
- the micro-benchmark wins disappear in the mixed workload suite

## Step 8: Revisit Concurrency

Only after query shape improves:

- raise concurrency in steps
- observe retry rate
- observe timeout / OOM / socket-hang-up rate
- stop increasing when queue churn outweighs throughput

Good progression:

1. improve query
2. deploy
3. measure live queue progress
4. raise throughput
5. re-measure

## Investigation Checklist

Copy this when running the skill:

```markdown
Query Optimization Run
- [ ] Identify exact hot query
- [ ] Reproduce locally
- [ ] Build or reuse benchmark
- [ ] Record before metrics
- [ ] Make one change
- [ ] Record after metrics
- [ ] Verify correctness
- [ ] Decide keep/discard
- [ ] Only then consider concurrency
```

## Repo-Specific Notes

- Main local guide: `docs/local-clickhouse-query-benchmarking.md`
- Existing benchmark helpers: `apps/noticed-agent/scripts/benchmark-linkedin-match-queries.ts`
- Existing additional benchmark example: `apps/noticed-agent/scripts/benchmark-priority-enrichment-queries.ts`

When working on a new hot path, prefer adapting one of the existing benchmark scripts rather than inventing a new style.
