# Lab skills for production agents

a workshop by [noticed](https://noticed.so)

at noticed we ship a Postgres-backed pipeline, a 60M-row ClickHouse cluster, and a multi-tenant agent that talks to thousands of users. when something is slow, OOMs, or regresses, the wrong move is to "just try things". the right move is a **lab**: a tight, disciplined loop that measures before it changes, and changes one thing at a time.

this workshop is about how we encoded those loops as Claude Code skills, and how you can publish your own.

---

## 1. the problem with vibe-driven optimization

- a query starts OOMing under load. you change five things, push, and it works. you don't know which change fixed it.
- an eval score drops. you tweak the system prompt, scores recover, and you don't know whether the prompt change helped or whether the LLM was just having a good day.
- a week later it regresses, and you can't reproduce because there's no record of what you tried.

both failure modes have the same shape: **the change wasn't isolated, the metric wasn't pinned, and the experiment wasn't logged.**

---

## 2. what's a lab skill?

a skill is a directory with a `SKILL.md` file. Claude Code reads the `name` and `description` from frontmatter into its system prompt at startup. when the user does something that matches the description, Claude pulls in the full body and follows it.

a **lab** skill is a particular shape of skill that enforces a benchmark loop:

1. measure
2. hypothesize
3. change one thing
4. re-measure
5. keep or discard

the skill body owns the discipline. the repo owns the benchmarks. the LLM owns the hypotheses and the rewrites.

---

## 3. the two labs in this repo

### query-optimization-lab

| #   | subsystem               | what it owns                                                       |
| --- | ----------------------- | ------------------------------------------------------------------ |
| 1   | **scope**               | local ClickHouse only — production is read-only for diagnosis     |
| 2   | **find the hot path**   | `system.query_log` + `pipeline_errors` recipes                     |
| 3   | **benchmark suite**     | mandatory CSV reports, before/after committed alongside code       |
| 4   | **rewrite patterns**    | probe-then-hydrate, scoped joins, settings that actually spill     |
| 5   | **keep/discard rules**  | objective: bottleneck metric improved and correctness preserved   |
| 6   | **promote concurrency** | only after the query gets lighter                                  |

### agent-eval-lab

| #   | subsystem               | what it owns                                                       |
| --- | ----------------------- | ------------------------------------------------------------------ |
| 1   | **two eval systems**    | scripted onboarding (6 dimensions) + agent live (mission criteria) |
| 2   | **immutable judge**     | improve the agent, never the rubric                                |
| 3   | **trace to source**     | judge issue -> file responsible -> one-file change                 |
| 4   | **flakiness protocol**  | 2-of-2 to ship; mixed runs need a third                            |
| 5   | **output format**       | hypothesis / change / before / after / decision                    |

both skills share the same skeleton: `SKILL.md` for the loop, `WORKFLOW.md` for the file-by-file walkthrough, `PATTERNS.md` for proven moves, `EXPERIMENTS.md` for log discipline.

---

## 4. anatomy of a lab skill

```
skill-name/
├── SKILL.md         frontmatter (name + description) + the core loop, under ~300 lines
├── WORKFLOW.md      step-by-step with concrete files and commands
├── PATTERNS.md      reusable moves that you've seen work
└── EXPERIMENTS.md   how to log experiments + variance discipline
```

the four-file split is **progressive disclosure**:

- the agent always sees `SKILL.md` (frontmatter -> system prompt; full body when triggered)
- it pulls in `WORKFLOW.md` / `PATTERNS.md` / `EXPERIMENTS.md` only when the loop sends it there

this matters because Anthropic limits SKILL.md effectiveness past ~500 lines. the rest belongs in linked files.

---

## 5. demo: run the labs

### query lab

```bash
# 1. start local ClickHouse
npm run clickhouse:up

# 2. ask Claude Code to look at the slowest query in the pipeline
# the skill auto-triggers on words like "slow", "OOM", "socket hang up"

# 3. it'll capture a baseline CSV, propose one rewrite, run again,
#    and report keep/discard with the metrics
```

### agent eval lab

```bash
# 1. run the eval suite to get a baseline
npm run eval:live

# 2. tell Claude Code which scenario to fix
#    skill auto-triggers on "judge score", "regressed", "scenario failed"

# 3. it'll trace the failure to the source file, propose one prompt change,
#    re-run that single scenario, and only ship if the variance protocol passes
```

### things to try

1. **paste in a slow query and ask for ideas** — the skill should refuse to propose anything until it's run a baseline benchmark on the same dataset
2. **lower a judge threshold and ask the lab to "fix" the failing scenario** — it should refuse and remind you the judge is immutable
3. **make a one-line prompt change yourself, then run the lab** — watch it run, compare, decide, and write the experiment log

---

## 6. fork-and-adapt: writing your own lab

the two labs in this repo are noticed-specific (they reference `apps/noticed-agent/scripts/...`, ClickHouse settings tuned for our infra, our pipeline's topic registry). that's deliberate — skills get sharper when they know your codebase.

to adapt:

```bash
# 1. copy the skill folder into your own plugin repo
cp -R noticed-labs/skills/query-optimization-lab my-plugin/skills/

# 2. open SKILL.md and rewrite four sections:
#    - frontmatter description (what triggers your skill)
#    - "Repo Defaults" (your benchmark scripts, your DB URL, your guides)
#    - workflow command snippets (your `npm run` / `pnpm` / `bun` commands)
#    - any path references in WORKFLOW.md / PATTERNS.md

# 3. keep these sections — the discipline is portable:
#    - Core Loop
#    - Optimization / Keep-Discard Rules
#    - Output Format
#    - Flakiness Protocol (eval-lab only)
```

the skill becomes useful the moment its file map matches your actual repo.

---

## 7. publishing to marketplaces

once your skills work locally, four ways to share them:

### a) publish your repo as a personal marketplace

this is what `.claude-plugin/marketplace.json` in noticed-labs does. anyone can install with:

```bash
/plugin marketplace add <your-org>/<your-repo>
/plugin install <plugin-name>@<marketplace-name>
```

### b) submit to Anthropic's official marketplace

[anthropics/claude-plugins-public](https://github.com/anthropics/claude-plugins-public) accepts external submissions via the [plugin directory submission form](https://clau.de/plugin-directory-submission). external plugins must meet quality and security review.

### c) submit to obra/superpowers-marketplace

[obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) is the most active community marketplace, with the strongest opinion on agent methodology. PR an entry into their `marketplace.json` pointing at your repo.

### d) get listed on directories

- [claudemarketplaces.com](https://claudemarketplaces.com) — auto-indexes public marketplaces
- [skillsmp.com](https://skillsmp.com) — manual submissions
- [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — curated awesome list

---

## 8. why this is the right shape

three principles, in order:

1. **the benchmark is the judge.** intuition decides what to try; metrics decide what ships.
2. **change one thing.** if the experiment can't be inverted, you'll never know which change mattered.
3. **log discards as well as keeps.** discards are how the agent (and the team) learn. EXPERIMENTS.md exists for this.

the skill encodes those three rules so they hold even when you're tired, the on-call rotation rolled over, or the agent is running unattended.

---

## 9. references

- [Anthropic Agent Skills — engineering blog post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Anthropic skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Anthropic public skills repo](https://github.com/anthropics/skills)
- [Claude Code plugin marketplaces guide](https://code.claude.com/docs/en/plugin-marketplaces)
- [obra/superpowers — community methodology](https://github.com/obra/superpowers)
- [noticed-claw — sister repo on multi-tenant agent harness](https://github.com/asknoticed/noticed-claw)
