# Common Query Rewrite Patterns

## 1. Probe IDs, Then Hydrate Once

Use when:

- multiple signal queries hit the same wide source table
- each query currently loads full rows and aggregates them separately

Before:

- query by email and aggregate full rows
- query by name and aggregate full rows
- query by blog and aggregate full rows
- query by company and aggregate full rows

After:

- each signal returns `user_id`
- union and deduplicate
- one final hydrate query loads wide fields

Why it works:

- less repeated scanning
- less repeated aggregation
- lower peak memory under concurrency

## 2. Derive Secondary Signals From Hydrated Rows

Use when:

- one signal is just a stricter version of another

Example:

- `name_company` does not need a second full-table pass if `name` already found candidate IDs
- hydrate those IDs once, then check company in application code

Why it works:

- avoids duplicate scans
- keeps logic readable
- shifts cheap filtering out of the database

## 3. Scope Lookup Tables Before Joining

Use when:

- a query joins a small target set to a large lookup table

Before:

- `LEFT JOIN gh_users_lookup` on the full lookup table

After:

- build a target ID set first
- aggregate only those lookup rows in `u_scoped`
- join `u_scoped`

Why it works:

- smaller hash table
- lower memory pressure
- avoids `FillingRightJoinSide` style failures

## 4. Aggregate Once, Reuse

Use when:

- repeated `argMax`, `max`, or `GROUP BY` happen against the same table in the same flow

Pattern:

- compute one small aggregated intermediate
- reuse it downstream

Why it works:

- less total work
- less memory churn
- simpler benchmark interpretation

## 5. Benchmark Wide vs Scoped Join Shapes Explicitly

Use when:

- the suspected problem is the join shape, not just latency

Benchmark both:

- wide join baseline
- scoped join candidate

Compare:

- `memory_usage`
- `read_rows`
- completion under local memory cap

Why it works:

- some scoped rewrites do not reduce `read_rows` much
- they can still massively reduce hash-build memory

## 6. Separate Scan Cost From Fan-Out Cost

Use when:

- a queue worker runs the query many times in parallel

Ask:

- how expensive is one query?
- how many run together?
- does one query look okay but collapse under multiplied concurrency?

If yes:

- improve query shape first
- then set throughput based on the lighter query

## 7. Prefer Stable Bench Datasets

Use when:

- you are iterating with cheaper models

Rules:

- fixed row counts
- fixed skew
- fixed hot keys
- same benchmark database
- same limit parameters

Why it works:

- makes keep/discard decisions objective
- prevents “benchmark drift”

## 8. Watch For False Wins

A rewrite is suspicious if:

- latency improves but `result_rows` changes a lot
- memory improves but scan size is still huge
- only toy local data improves
- the query is faster once but unstable on repeat

Do not ship based on a single lucky run.

## 9. Throughput Tuning Rules

After a query rewrite:

- increase concurrency gradually
- watch retries
- watch `socket hang up`
- watch timeout rate
- watch OOM / memory-limit errors

If retries rise faster than completions:

- back down
- inspect whether the remaining issue is connection pressure, timeout, or still-too-heavy SQL

## 10. Autoresearch-Style Discipline

Apply these principles from iterative autonomous research:

- one experiment = one hypothesis
- fixed evaluator = same benchmark and same dataset
- objective keep/discard
- record the result in plain language
- turn repeated wins into reusable shared instructions

Suggested log format:

```markdown
Experiment
- baseline:
- hypothesis:
- change:
- before:
- after:
- decision:
```
