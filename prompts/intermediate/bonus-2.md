# Bonus 2 — Excel — keep the job small

Synthetic input: Prior 100, Current 120, USD; only a difference is requested.

Weak prompt: Automate my entire cost report.

## Copy-ready prompt

```text
On a practice copy, propose a formula for D2 using B2 (Prior) and C2 (Current). Do not add sheets, macros or workflows. Show the expected result.
```

## Acceptance criteria

`=C2-B2`, result 20 USD, no other changes proposed. Fail: changed unrelated cells or wrong arithmetic. Check formula on a copy.

Reference expectations are manually determined, not observed live outputs.
