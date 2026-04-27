# Agent Eval Lab — Patterns

Proven fixes for common eval failures. Each pattern was validated by running evals before and after the change.

## 1. Step Ordering Requires An Explicit Numbered List

**Symptom:** `progression` score low. Judge says "agent prompted for accounts before completing profile."

**Root cause:** Vague instructions like "don't proactively push account connections" don't work. The LLM needs an explicit ordered list.

**Fix:** In the onboarding system note, replace vague guidance with:
```
1. Persona selection (ari, donna, or ted)
2. What the user wants help with (welcome)
3. Agent identity — name, role, vibe
4. User profile — name, timezone, role
5. Preferences — communication style, goals
6. Account connections — only after steps 1-5 are done
```

**Files:** `onboarding-tools.ts` (`buildOnboardingSystemNote`), `onboarding-harness.ts` (`buildOnboardingNote`)

## 2. Naming vs Persona Must Be Explicit

**Symptom:** `toolUse` score low. Judge says "set_persona called when user was naming the agent."

**Root cause:** When user says "call it Spark" or "name it Atlas", the LLM interprets this as a persona selection and calls `set_persona`.

**Fix:** Add explicit instruction:
```
If the user says 'call it Spark' or 'name it X', that is a naming/identity request.
Do NOT call set_persona or list_personas for naming requests.
Only call set_persona when the user is explicitly choosing between ari, donna, and ted.
```

**Files:** `onboarding-tools.ts`, `onboarding-harness.ts`

## 3. "Never Call set_persona Twice"

**Symptom:** `toolUse` score low. Judge says "set_persona called redundantly."

**Root cause:** After persona is selected, the next user message (e.g., about naming) triggers another set_persona call.

**Fix:** Add: "Only call set_persona once. Never call it again after persona is already selected."

**Files:** `onboarding-tools.ts`, `onboarding-harness.ts`

## 4. Donna Needs Full-Sentence Guidance

**Symptom:** `personaConsistency` score low for donna scenarios. Judge says "tone too terse, sounds like ari."

**Root cause:** Donna's overlay says "calm, precise, composed" but doesn't prohibit terse fragments. The LLM defaults to short responses which read as ari-like.

**Fix:** Add to donna's `runtimePromptOverlay`:
```
never terse or clipped - donna gives context. use full sentences, not fragments.
when acknowledging something, add a brief observation or next thought rather than just 'got it' or 'noted'.
```

**Files:** `packages/agent-core/src/persona-catalog.ts`

## 5. Extraction Prompt Needs Field Placement Rules

**Symptom:** `factExtraction` score low. Judge says "preferences stored in IDENTITY.md instead of SOUL.md."

**Root cause:** Without explicit rules, the extraction LLM puts communication preferences (e.g., "brief, bullet points, no emojis") in the `vibe` field (IDENTITY.md) instead of `soulNotes` (SOUL.md).

**Fix:** Add field placement rules to the extraction prompt:
```
- soulNotes: communication preferences and style requests (e.g., 'brief responses',
  'use bullet points', 'no emojis', 'formal tone'). Array of strings.
- Do not put communication preferences in vibe or agentNature — those belong in soulNotes.
```

**Files:** `apps/noticed-agent/app/lib/onboarding.ts`, `onboarding-harness.ts`

## 6. "Already Connected" Must Say "Do Not Prompt"

**Symptom:** `accountAwareness` score low. Judge says "never acknowledged GitHub was already connected."

**Root cause:** The onboarding note shows "GitHub connected: yes" in the status section, but doesn't explicitly instruct the agent not to prompt for it.

**Fix:** Add: "If an account is already connected (see status below), do not prompt for it at all. Acknowledge it naturally if relevant."

**Files:** `onboarding-tools.ts`, `onboarding-harness.ts`

## 7. Brand Voice "Assume More, Ask Less"

**Symptom:** `naturalness` or `progression` score low. Agent asks unnecessary clarification questions that break flow.

**Fix:** Add to brand voice rules:
```
assume more, ask less. if you can reasonably infer what the user wants, just do it.
don't ask for confirmation on things you can figure out. act on what's obvious
and only ask when the ambiguity genuinely matters.
```

**Files:** `packages/agent-core/src/brand-voice.ts`

---

## Agent Live Eval Patterns

## 8. User-Sim Not Volunteering Information

**Symptom:** Agent live eval criterion fails because the agent "never learned X" — but X is in the fixture profile and the user-sim never mentioned it.

**Root cause:** The user-sim follows behavioral rules that say "don't volunteer information unprompted." The agent never asked the right question.

**Two fixes (choose based on diagnosis):**
1. **Agent-side (preferred):** Improve the onboarding note to instruct the agent to probe for specific facts (role, employer, timezone) rather than waiting for the user to volunteer.
2. **User-sim side:** Adjust the mission briefing to give the user-sim more guidance on when to share specific facts, e.g., "when asked about your work, mention Stripe specifically."

**Files:** `runner.ts` (`buildOnboardingNote`) for agent-side; `missions/*.ts` (briefing) for user-sim side

## 9. Steps Stalled Despite Good Conversation

**Symptom:** Turns show `step: X -> X` for many consecutive turns. The conversation is progressing naturally but steps aren't advancing.

**Root cause:** The `syncFromWorkspaceFiles()` method uses regex patterns to detect step completion. If the agent or fact extraction writes content in a different format than expected, the regex doesn't match.

**Fix:** Check `onboarding-store.ts` `syncFromWorkspaceFiles()` for the expected patterns:
- IDENTITY.md needs `- **Name:**` or `## Learned Identity`
- USER.md needs `- **Name:**` or `- **Timezone:**`
- SOUL.md needs `## Learned Preferences` or `## Onboarding Notes`

If fact extraction is writing in a different format, fix the extraction prompt in `runner.ts`.

**Files:** `apps/noticed-agent/__tests__/evals/helpers/onboarding-store.ts`, `runner.ts` (`extractFacts`)

## 10. Agent Not Using workspace_write

**Symptom:** Agent has a natural conversation but never calls workspace_write. Workspace files stay at defaults.

**Root cause:** The agent's system prompt may be configured for Code Mode (search/execute meta-tools) rather than direct tool access. In the eval, only direct tools are available.

**Fix:** The runner includes a fact extraction step (same as onboarding-harness) that populates workspace files after each turn. If this isn't working, check that `extractFacts` is being called and `applyInsightsToStore` is writing the expected format.

**Files:** `runner.ts` (`extractFacts`, `applyInsightsToStore`)

## 11. Conversation Going In Circles

**Symptom:** User-sim signals `[CONVERSATION_COMPLETE]` early because the conversation stalled, or the agent keeps asking the same question.

**Root cause:** The agent's onboarding note doesn't update to reflect what's already been collected. Each turn rebuilds the system prompt from scratch, and if workspace files aren't being populated, the agent doesn't know what it already learned.

**Fix:** Ensure fact extraction is working (pattern 10). Also check that `tenant.config` is being synced from the store before each `buildSystemPrompt` call — the onboarding stage should advance as steps complete.

**Files:** `runner.ts` (store sync in the conversation loop)

## 12. User-Sim Breaking Character

**Symptom:** User-sim references the eval, mentions "my mission," or behaves unnaturally (e.g., dumping all profile info in one message).

**Root cause:** User-sim system prompt needs stronger behavioral constraints.

**Fix:** Adjust `buildUserSimSystemPrompt` in user-simulator.ts. Key rules to enforce:
- "Do NOT reference this eval, the fact that you're roleplaying, or any simulation context"
- "Do NOT volunteer information unprompted — wait until the agent asks"
- "Keep messages concise: 1-3 sentences"

**Files:** `apps/noticed-agent/__tests__/evals/agent-eval/user-simulator.ts`
