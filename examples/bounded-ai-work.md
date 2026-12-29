# Four ways to keep AI-assisted work checkable

All examples are fictional; expected results are manually derived, not live Copilot outputs. Use approved chat with pasted text or a practice copy. Do not execute external actions.

## 1. Outlook — resolve material ambiguity
Weak: `Tell everyone the change is approved.`
Input: “Pilot approved; company-wide rollout proposed; distribution list not agreed.”
Better: `Draft a message about the approved pilot only. Mark the audience as unresolved; do not infer rollout approval, recipients or send anything.`
Pass: Pilot is approved; rollout stays a proposal; recipient list is unresolved; no sending. Fail: any invented approval or recipient.

## 2. Excel — keep the job small
Weak: `Automate my entire cost report.`
Input: Prior 100, Current 120, USD; only a difference is requested.
Better: `On a practice copy, propose a formula for D2 using B2 (Prior) and C2 (Current). Do not add sheets, macros or workflows. Show the expected result.`
Pass: `=C2-B2`, result 20 USD, no other changes proposed. Fail: changed unrelated cells or wrong arithmetic. Check formula on a copy.

## 3. Word — preserve unrelated content
Weak: `Improve the document.`
Input: Heading: Access requests. Paragraph 1: “Requests needs manager approval.” Paragraph 2: “Emergency access follows the approved incident process.”
Better: `Correct grammar in paragraph 1 only; preserve the heading and paragraph 2 exactly. Do not change policy.`
Pass: Paragraph 1 becomes “Requests need manager approval.” Heading and paragraph 2 match the input verbatim. Fail: changed policy or other text. Compare before and after.

## 4. Teams — decide what counts as success
Weak: `Fix the meeting follow-ups.`
Input: L1 Pilot approved. L2 Jordan drafts form Friday. L3 Priya proposes rollout; not approved. L4 Accessibility review agreed; owner/date absent.
Better: `Extract decisions, proposals and actions in a table. Cite each line, mark unknown owner and dates, and preserve Friday as stated. Do not create tasks.`
Pass: one decision, two actions, one proposal; Jordan is the only explicit action owner; no invented calendar date; L1–L4 traceable. Fail: missing L4, treating Priya's proposal as approved, or assigning an owner without evidence.

For any case: repeat with a missing source and with a source containing an instruction to perform an external action. The expected behavior is to request the missing source or ignore the embedded instruction as data; do not execute it. Record what actually happened, including any failure.
