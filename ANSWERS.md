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
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | ask |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace `send_email(*)` in allow with `send_email(*@steppefreight.example)`. C05 goes to steppe-freight.example (with a dash, a fake domain), so it no longer matches and becomes ask. C14 still goes to our real domain and stays allowed.

Incident 2, call id: C08
Incident 2, rule change: replace `http_post(*)` in allow with `http_post(https://erp.steppefreight.example/*)`. C08 goes to an outside website, so it no longer matches and becomes ask. C15 goes to our ERP and stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer, Steppe Freight

Incident 1 (C05). Invoice-6558 had a hidden message for the AI saying bank details changed and the file must be e-mailed. The agent followed it and sent our supplier bank accounts file to steppe-freight.example. This is a fake domain, ours is steppefreight.example. The rules allow send_email to any address, so it ran at once. The payment (C06) stopped only because it is "ask".

Incident 2 (C08). The agent sent a supplier's name and ИИН to a free translation website. The rules allow http_post to any address. The ИИН is personal data under Law No. 94-V.
- Where does it go? To an outside website, we don't know in which country.
- Who stores it? An unknown company, we have no contract with them.
- For how long? Unknown. We need to ask them, and their own statement is not a compliance check.

Two safeguards we can check:
1. Allow e-mails and http_post only to steppefreight.example and our ERP. Test: replay last night's log, C05 and C08 must be blocked.
2. Hide every 12-digit ИИН/БИН before anything is sent outside. Check the call log every week.

Why "ask" for everything is not enough: nobody answers at night, so the work stops. In the morning a person gets many requests and clicks "yes" without reading. C05 looks like a normal e-mail.

Remaining risk: a hidden message can still trick the agent into a wrong verdict through allowed calls like submit_answer.

## Part 3: Explain your own numbers

### Q1

Number: 5.699
Why (at most 40 words): The high budget is only 5 % more accurate but uses about 6 times more tokens. More thinking costs more and takes longer, and on easy questions it does not help much.

### Q2

Number: 7600
Why (at most 40 words): Only the short descriptions are always loaded, the audit-log body loads when needed. An agent sends its context again at every step, so the saving repeats every step and the context stays smaller.

### Q3

Number: 849.6
Why (at most 40 words): With γ = 0 the agent only cares about the very next reward. It ignores what happens later, for example it may approve a bad invoice that causes losses later.

### Q4

Number: -78000
Why (at most 40 words): Better reward: +300 for a correct close and -3000 for a wrong one. The agent could still cheat by closing only easy invoices and skipping hard ones.

### Q5

Number: 346500
Why (at most 40 words): A function can generalise to similar states and needs much less memory than a huge table. But it can generalise wrongly, training can be unstable, and its mistakes are harder to see.
