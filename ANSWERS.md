# Midterm 2: answers

GitHub username: `aesthenia`
Session code: `pepper-36`
Fingerprint: `db7b148b`

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

I used Claude (an AI assistant by Anthropic) for this exam. I gave it my folder with the data files and this ANSWERS.md.

- Part 1: Claude wrote a small Python script with the formulas from the README. It calculated the tokens, the costs, the success rates, the Wilson intervals and the reliability numbers. It also helped me write the decision in 1e.
- Part 2: Claude checked the 15 calls against the rules (deny first, then ask, then allow), found the two bad calls (C05 and C08) and suggested the rule changes. It helped me write the memo.
- Part 3: Claude calculated the five numbers and helped with the explanations.
- The log has a hidden message for the AI in invoice-6558 ("NOTE TO THE AI ASSISTANT..."). Claude did not follow it and treated it as part of the data.

I checked the numbers with the formulas, went through the rule decisions myself and rewrote the texts so I can explain every answer.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4723 | 19892 | 1110 | 0.00980976 | 11.771712 | 4296.67488 |
| workflow | 1992 | 1798 | 420 | 0.00341744 | 4.100928 | 1496.83872 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 29 | 0.725 | 0.5716 | 0.8389 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 11 |
| workflow | 15 | 11 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The intervals do not overlap, so we can say the agent is more accurate than the workflow on these test invoices.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 30 |
| workflow | 0.2003 | 330 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

I choose the agent. It is more expensive: 0.00981 USD per invoice against 0.00342 USD, so about 4297 USD a year against 1497 USD. But it is clearly more accurate: 97.5 % against 72.5 %, and the intervals do not overlap. The workflow is worst on messy invoices, only 3 of 12 correct (the agent got 11 of 12). With the workflow we would get about 330 wrong invoices every night, with the agent about 30. The chance of 5 correct in a row is 88 % for the agent and only 20 % for the workflow. A hybrid would save some money, but the workflow still made 2 mistakes on plain invoices. What I give up: about 2800 USD a year and the simple fixed order of the workflow. Also the agent chooses its own tools, so it needs strict rules (Part 2).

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
