# Bonus 4 — Teams — decide what counts as success

Synthetic input: L1 Pilot approved. L2 Jordan drafts form Friday. L3 Priya proposes rollout; not approved. L4 Accessibility review agreed; owner/date absent.

Weak prompt: Fix the meeting follow-ups.

## Copy-ready prompt

```text
Extract decisions, proposals and actions in a table. Cite each line, mark unknown owner and dates, and preserve Friday as stated. Do not create tasks.
```

## Acceptance criteria

one decision, two actions, one proposal; Jordan is the only explicit action owner; no invented calendar date; L1–L4 traceable. Fail: missing L4, treating Priya's proposal as approved, or assigning an owner without evidence.

Reference expectations are manually determined, not observed live outputs.
