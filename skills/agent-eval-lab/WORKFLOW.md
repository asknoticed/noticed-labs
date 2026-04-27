# Agent Eval Lab — Workflow

Detailed step-by-step for improving agent eval scores. Covers both onboarding evals (scripted) and agent live evals (autonomous).

---

## Onboarding Evals Workflow

### Step 1: Read The Latest CSV

Find the most recent CSV in `apps/noticed-agent/scripts/benchmark-reports/`:

```bash
ls -t apps/noticed-agent/scripts/benchmark-reports/onboarding-eval-*.csv | head -1
```

Open it. Look for:
- any row with `status=fail`
- the row with the lowest `judge_score`
- any row with a dimension <= 2

If no CSV exists yet, run the full suite first:

```bash
cd apps/noticed-agent && set -a && source .env && set +a && npm run eval:live
```

### Step 2: Read The Judge Issues

The `judge_issues` column contains semicolon-separated issues. These are your diagnostic clues. Read them carefully — the judge is specific about what went wrong.

Common issue patterns:
- "agent prompted for X before completing step Y" → progression problem → onboarding note
- "persona tone inconsistent" → personaConsistency problem → persona overlay
- "facts stored in wrong file" → factExtraction problem → extraction prompt
- "set_persona called twice" → toolUse problem → onboarding note
- "never acknowledged connected account" → accountAwareness problem → onboarding note
- "conversation feels robotic" → naturalness problem → brand voice or persona overlay

### Step 3: Trace To Source

Use this file map to find what controls each dimension:

| dimension | primary file(s) | what to look for |
|-----------|----------------|-----------------|
| naturalness | `packages/agent-core/src/brand-voice.ts` | voice rules that may be too restrictive or missing |
| naturalness | `packages/agent-core/src/persona-catalog.ts` | persona overlay wording (too terse? too formal?) |
| progression | `apps/noticed-agent/app/lib/onboarding-tools.ts` (`buildOnboardingSystemNote`) | step ordering instructions |
| progression | `apps/noticed-agent/__tests__/evals/helpers/onboarding-harness.ts` (`buildOnboardingNote`) | eval harness version of the note (must stay in sync) |
| factExtraction | `apps/noticed-agent/app/lib/onboarding.ts` (extraction prompt) | field placement rules in the LLM extraction prompt |
| factExtraction | `apps/noticed-agent/__tests__/evals/helpers/onboarding-harness.ts` (extraction prompt) | eval harness version (must stay in sync) |
| personaConsistency | `packages/agent-core/src/persona-catalog.ts` | `runtimePromptOverlay` for the affected persona |
| toolUse | `apps/noticed-agent/app/lib/onboarding-tools.ts` (`buildOnboardingSystemNote`) | when to call/not call tools |
| toolUse | `apps/noticed-agent/app/lib/onboarding-tools.ts` (capability definitions) | tool behavior, validation |
| accountAwareness | `apps/noticed-agent/app/lib/onboarding-tools.ts` (`buildOnboardingSystemNote`) | account connection instructions |
| accountAwareness | `apps/noticed-agent/__tests__/evals/helpers/onboarding-fixtures.ts` | fixture access status (is the test set up correctly?) |
| completion | `apps/noticed-agent/__tests__/evals/helpers/onboarding-store.ts` | step auto-completion logic |
| completion | `apps/noticed-agent/app/lib/onboarding-state.ts` | production step satisfaction logic |

**IMPORTANT — keep harness and production in sync.** The eval harness has its own `buildOnboardingNote` and extraction prompt that mirror the production versions. When you change one, change the other.

### Steps 4-9: Hypothesis → Change → Re-run → Compare → Keep/Discard → Full Suite

Same as the core loop in SKILL.md. Re-run with:

```bash
cd apps/noticed-agent && set -a && source .env && set +a
npm run eval:live -- <scenario-name>
```

Scenario names (substring match):
- `new-user-no-info`
- `new-user-github`
- `new-user-linkedin`
- `new-user-both`
- `invited-user`

### Investigation Checklist

```markdown
Onboarding Eval Optimization Run
- [ ] Read latest CSV, identify weakest scenario
- [ ] Read judge issues for that scenario
- [ ] Trace issues to source file(s)
- [ ] Form one hypothesis
- [ ] Make one change (+ sync harness if needed)
- [ ] Re-run single scenario
- [ ] Compare before/after
- [ ] Decide keep/discard
- [ ] If passing: run full suite for regression check
- [ ] Verify completion checks pass
```

---

## Agent Live Evals Workflow

### Step 1: Run The Eval And Read Output

```bash
cd apps/noticed-agent && EVAL_VERBOSE=1 npm run eval:agent
```

The console output includes:
- Per-turn progress logs: `[eval] turn N/M | step: X -> Y | persona: Z | tools: [...]`
- Judge report: overall score, per-criterion pass/fail with reasoning, qualitative notes
- Full transcript (when `EVAL_VERBOSE=1`)
- Final state: persona, completed steps, remaining steps

Look for:
- Any criterion with `[FAIL]`
- `overallScore` below 7
- `weaknesses` in the qualitative notes
- Steps that didn't advance (stuck at the same step for many turns)

### Step 2: Read The Failed Criteria

Each failed criterion has a `reasoning` field explaining exactly why it failed. These are your diagnostic clues.

Common failure patterns:
- "Agent never asked about X" → the user-sim didn't volunteer it AND the agent didn't probe → check if the system prompt encourages probing for profile facts
- "Agent used tool too early / too late" → tool usage timing → check the onboarding note step ordering
- "Conversation felt rigid" → naturalness problem → persona overlay or brand voice
- "Workspace files are empty" → agent didn't call workspace_write → check tool availability or fact extraction
- "Onboarding didn't progress past step X" → step stalled → check store sync logic or tool dispatch

### Step 3: Trace To Source

Use this file map for agent live eval components:

| area | primary file(s) | what to look for |
|------|----------------|-----------------|
| conversation quality | `packages/agent-core/src/brand-voice.ts` | voice rules |
| conversation quality | `packages/agent-core/src/persona-catalog.ts` | persona overlay |
| step progression | `apps/noticed-agent/__tests__/evals/agent-eval/runner.ts` (`buildOnboardingNote`) | step ordering, onboarding instructions |
| step progression | `apps/noticed-agent/__tests__/evals/helpers/onboarding-store.ts` | step auto-completion logic (syncFromWorkspaceFiles) |
| tool behavior | `apps/noticed-agent/__tests__/evals/agent-eval/runner.ts` (`createEvalTools`) | eval-only tool implementations |
| fact extraction | `apps/noticed-agent/__tests__/evals/agent-eval/runner.ts` (`extractFacts`, `applyInsightsToStore`) | extraction prompt, workspace file population |
| user behavior | `apps/noticed-agent/__tests__/evals/agent-eval/user-simulator.ts` | user-sim system prompt, behavioral rules |
| mission definition | `apps/noticed-agent/__tests__/evals/agent-eval/missions/*.ts` | mission briefing, starting state, success criteria |
| fixture data | `apps/noticed-agent/__tests__/evals/agent-eval/fixtures/*.ts` | profile data, access status, connections |
| judge rubric | `apps/noticed-agent/__tests__/evals/agent-eval/judge.ts` | **IMMUTABLE** — do not modify to improve scores |
| system prompt | `packages/agent-core/src/prompt-builder.ts` | system prompt assembly |

**Key difference from onboarding evals:** The agent live eval has THREE sync points that must stay aligned:
1. `runner.ts` (`buildOnboardingNote`) — onboarding instructions in eval
2. `runner.ts` (`createEvalTools`) — tool implementations available to agent
3. `runner.ts` (`extractFacts` + `applyInsightsToStore`) — fact extraction that populates workspace files

### Step 4: Identify What To Change

Agent live eval failures fall into distinct categories:

**Agent behavior** (change production code):
- Poor conversation quality → brand voice, persona overlay
- Wrong tool usage → onboarding system note, tool descriptions
- These changes also affect onboarding evals — run both suites after

**Eval harness** (change eval code only):
- User-sim behaving unnaturally → user-simulator.ts system prompt
- Steps not advancing despite good conversation → runner.ts store sync logic
- Facts not extracted → runner.ts extraction prompt
- Tools not available → runner.ts createEvalTools

**Mission design** (change mission file):
- Success criteria too strict/lenient → mission's successCriteria
- Starting state doesn't match intent → mission's startingState
- User-sim acting off-character → mission's briefing

**Fixture data** (change fixture file):
- Access status doesn't match scenario intent → fixture accessStatus
- Profile data insufficient for testing → fixture profile fields

### Steps 5-8: Change → Re-run → Compare → Keep/Discard

Same core discipline. Re-run with:

```bash
EVAL_VERBOSE=1 npm run eval:agent
```

Compare before/after on:
- `overallScore` — did it improve?
- criteria pass/fail — did any previously passing criterion fail?
- `completedSteps` — did step progression change?
- `weaknesses` — did the judge flag new issues?

### Step 9: Cross-Suite Regression Check

If you changed production code (brand voice, persona catalog, onboarding tools), run BOTH suites:

```bash
npm run eval:live    # onboarding evals
npm run eval:agent   # agent live evals
```

Changes to eval-only code (runner.ts, user-simulator.ts, missions, fixtures) only need agent live eval re-run.

### Investigation Checklist

```markdown
Agent Live Eval Optimization Run
- [ ] Run eval:agent with EVAL_VERBOSE=1
- [ ] Read judge report: failed criteria + weaknesses
- [ ] Read transcript: where did the conversation go wrong?
- [ ] Trace to source file(s)
- [ ] Form one hypothesis
- [ ] Make one change
- [ ] Re-run eval:agent
- [ ] Compare before/after (score, criteria, steps)
- [ ] Decide keep/discard
- [ ] If production code changed: run eval:live too for regression check
```

---

## Adding New Agent Live Eval Missions

To test a new flow, create a new mission file:

1. Create `apps/noticed-agent/__tests__/evals/agent-eval/missions/<mission-id>.ts`
2. Define `MissionBrief` with:
   - `id` — unique kebab-case identifier
   - `profile` — which fixture to use (currently only "sarah-chen")
   - `briefing` — natural language instructions for the user-sim
   - `startingState` — onboarding stage, connected providers, initial workspace/config
   - `successCriteria` — what the judge evaluates (be specific and observable)
   - `turnBudget` — max turns (default 20, use 25 for complex flows)
3. Export it and add to the `MISSIONS` registry
4. Add a test case in `agent-live-eval.live.eval.ts` or create a new `.live.eval.ts` file
5. Run and iterate

To add a new fixture profile:
1. Create `apps/noticed-agent/__tests__/evals/agent-eval/fixtures/<profile-id>.ts`
2. Implement `FixtureProfile` with GitHub, LinkedIn, connections, activity, tags, access status
3. Reference it from mission briefs via `profile: "<profile-id>"`
