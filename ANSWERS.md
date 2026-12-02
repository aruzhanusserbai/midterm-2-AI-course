# Midterm 2: answers

GitHub username: aruzhanusserbai
Session code: OTTER-82
Fingerprint: c51af9ed

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)
I used Claude Code (Claude Opus 5.5).
Part 1 and Part 3 numbers: it wrote and ran a short Python script that applies the README formulas (token cost with cache discount, Wilson interval, pᵏ, expected wrong invoices, return, Q-table size). I checked the agent cost by hand: 5496 × 1.20 + 22423 × 0.12 + 1130 × 6.00 = 16065.96, ÷ 1,000,000 = 0.01606596 USD.
Part 2: it applied the deny, ask, allow rules to the 15 calls and proposed the two rule changes.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |5496|22423|1130|0.01606596|20.885748|7623.29802|
| workflow |2060|3462|370|0.00510744|6.639672|2423.48028|

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |35|0.875|0.7389|0.9454|
| workflow |34|0.85|0.7093|0.9294|

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |16|10|9|
| workflow |16|11|7|

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The intervals overlap, so test set doesn't show that one design is more accurate than the other one and 35 vs 34 correct out of 40 can be just noise.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | | |
| workflow | | |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
