# Bonus 3 — Word — preserve unrelated content

Synthetic input: Heading: Access requests. Paragraph 1: “Requests needs manager approval.” Paragraph 2: “Emergency access follows the approved incident process.”

Weak prompt: Improve the document.

## Copy-ready prompt

```text
Correct grammar in paragraph 1 only; preserve the heading and paragraph 2 exactly. Do not change policy.
```

## Acceptance criteria

Paragraph 1 becomes “Requests need manager approval.” Heading and paragraph 2 match the input verbatim. Fail: changed policy or other text. Compare before and after.

Reference expectations are manually determined, not observed live outputs.
