# Lab 2 | Spreadsheet variance

*Approx. 15 minutes · beginner/intermediate · synthetic input*

## Setup

Copy sample-data/costs.xlsx or import costs.csv. Columns A–C contain Category, Prior and Current. Use only the copy. Open prompts 9–12.

## Run

Enter =C2-B2 in D2 and =IF(B2=0,"N/A",(C2-B2)/B2) in E2. Fill through row 4; format percentages. Ask Copilot for a concise comparison; check formulas independently.

## Reference answer

Compute: +20 / +20%. Storage: -20 / -25%. Monitoring: +15 / N/A. Totals: prior 180, current 195, change 15 or 8.33%. ±10% scenarios: 175.50 and 214.50.

## Acceptance and failure cases

All values match. Zero baseline has no finite percentage. Test blank or text input separately; flag it, do not interpret it as zero. No changes outside intended cells on the practice copy.

## Record and recover

Record the formula, result and check. If a range or value is wrong, undo or discard the copy. Do not claim scenario assumptions are forecasts.
