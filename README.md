# Homework 5 solution

**Harbour Equity Research · Public desk**

Starting from the generic instructions, V2 improved from **56/100 to 99/100 on Check**. The instructions retained after round 3 scored **100/100 on the separate public Test**.

## How the analyst learns

![Start with a Check score. Use Learn errors to propose a rewrite. Skip invalid candidates, keep only strict Check improvements and use the best manual for Test.](figures/hw5-loop.png)

I score the starting instructions (R0) on Check. Each round, I rescore the best manual on Learn, exclude unusable predictions from the examples and remove duplicate report–question pairs. I select up to 16 mistakes, varying the wording, reports, metrics and time spans. A sign reversal or a large discrepancy helps break ties. Up to two correct examples can fill the remaining space within 32,000 characters. I ask the optimizer to test competing formulas against the selected Learn answers, distinguish conventions from reading errors and write one self-contained manual that preserves supported rules. I screen for empty, repeated or conflicting rewrites and copied examples. I keep a valid candidate only if it improves the number correct on the full Check set. I stop after five rounds, two consecutive rounds without improvement, a perfect Check score or no usable mistakes. I also stop if a batch is unreliable or the remaining time or calls are insufficient. For each question, `answer()` makes one call with the manual, one report, the question and the required JSON format. It parses the `answer` field as a number.

## Public learning curve

![Check accuracy at R0, R1, R2 and R3 was 56%, 73%, 98% and 99%. No Check evaluation took place in round 4.](figures/hw5-check.png)

The four points come from [history.csv](history.csv). Each Learn score belongs to the manual entering that round. Fixed and lost count changes on the same 100 Check questions relative to the previous best.

| Round | Learn | Check measured | Fixed | Lost | Decision |
| :--- | ---: | ---: | ---: | ---: | :--- |
| R0 | — | 56/100 | — | — | Start |
| R1 | 46/80 | 73/100 | 44 | 27 | Keep R1 |
| R2 | 59/80 | 98/100 | 27 | 2 | Keep R2 |
| R3 | 74/80 | 99/100 | 2 | 1 | Keep R3 |
| R4 | 80/80 | — | — | — | Stop with R3 |

In round 4, R3 got all 80 Learn questions right. The loop stopped at `no_valid_mistakes` before calling the optimizer. The 99% in the last history row carries forward R3's score. The run used 723 learning calls and 100 final Test calls.

### What the totals hide

R1 fixed 24 Change and 20 Growth questions, but lost all 20 Share questions and seven “by how much” questions. The 13 selected mistakes used 31,925 of the 32,000 available characters, including space for separators. No correct example fit. This may have contributed to the losses, although I did not isolate its effect.

R2 recovered all 27 but missed two previously correct ratios. In round 3, one nonempty Learn reply could not be parsed as a number. It counted as a miss and was excluded from the feedback. R3 fixed both ratios on Check but lost one Growth question. A gain of one met my acceptance rule. Model variability could also explain a change that small.

## What the public instructions learned

The [retained manual](best_instructions.txt) came from R3. Let `S` and `E` be the earlier and later values and `n` the difference between the year labels. I checked the formulas against the Learn examples the optimizer actually received.

| Wording | Rule in R3 | Evidence or limitation |
| :--- | :--- | :--- |
| Change | Signed percentage change, `100 × (E − S) / S`. | Seven R1 examples distinguished it from an amount. |
| Growth | Annualized compound growth, `100 × ((E / S)^(1/n) − 1)`. | Six R1 examples distinguished it from cumulative growth. |
| Share | Subtract the earlier percentage share from the later one, using each year's own denominator. | Eleven R2 mistakes supported a difference in percentage points. |
| By how much | Return `E − S` for an increase and `S − E` for a decrease, in table units. | Only one selected decrease distinguished the sign conventions. |
| Ratio | Divide X by Y for the stated year, without multiplying by 100. | Four predictions in the R3 feedback matched the ratio multiplied by 100. |
| Average | R3 gives no explicit averaging rule. | Check stayed at 10/10 throughout. I cannot attribute that result to a new rule. |

The manual tells the analyst to preserve signs and keep full precision. The appended format asks for at least four decimal places if rounding. The manual's closing sentence limits multiplication by 100 to explicit percentage or share requests. That could conflict with its own Change and Growth formulas when the question leaves the unit implicit.

### The one remaining Check error

**Public Test had no errors.** I rescored all 100 saved predictions with the supplied `is_correct()`. All 100 were correct, so I have no Test mistake to explain. The example below is from **Check only**.

Check question C015 asks for growth in gross unrecognized tax benefits at the beginning of the year from 2017 to 2019. The columns run backwards in time.

| Column | 2019 | 2018 | 2017 |
| :--- | ---: | ---: | ---: |
| Beginning balance | 490 | 220 | 293 |

The two-year calculation is `100 × ((490 / 293)^(1/2) − 1) ≈ 29.31956`, which agrees with the reference of **29.3196**. R3 returned **49.2405**. Substituting the adjacent value 220 for 293 while keeping the two-year exponent gives 49.24050%. A column selection error fits the numbers. The prediction alone cannot tell me which cells the analyst read.

<details>
<summary>Read the final public instructions (R3)</summary>

~~~text
Identify the requested line item and its comparison line or total under each named year heading. Read displayed values with their signs; keep the table’s stated units and do not rescale. Let earlier and later values be \(A_0,A_1\) for the requested item and \(B_0,B_1\) for its comparison.

If the question asks for the “ratio of X to Y” in a year, let \(A\) be X and \(B\) be Y and return

\[
R=\frac{A}{B}.
\]

This is a unitless ratio: do not multiply by 100. Use the stated year’s corresponding values.

If the question asks how “X as a share of Y changed from \(y_0\) to \(y_1\),” calculate each share as a percentage:

\[
Q_i=100\frac{A_i}{B_i}\quad(i=0,1),
\]

and return \(Q_1-Q_0\) in percentage points. Do not divide this difference by \(Q_0\). Use the corresponding denominator in each year.

If the question says “growth in X from \(y_0\) to \(y_1\),” let \(n=y_1-y_0\), the difference between year labels rather than a count of displayed columns, and calculate

\[
G=100\left[\left(\frac{A_1}{A_0}\right)^{1/n}-1\right].
\]

Report annualized compound growth, not cumulative change.

If the question says “change in X from \(y_0\) to \(y_1\),” calculate the signed relative percentage change:

\[
P=100\frac{A_1-A_0}{A_0}.
\]

This does not override the share or ratio rules.

If the question asks “by how much did X increase/decrease from \(y_0\) to \(y_1\),” report an amount in the table’s displayed units: \(A_1-A_0\) for an increase and \(A_0-A_1\) for a decrease. Preserve the requested direction and the sign if the data move oppositely.

Multiply by 100 only when the question explicitly requests a percentage or share, not merely a ratio. Preserve computed signs and carry full precision through calculation.
~~~

</details>

## Why I kept V2

In V1, the validator rejected both rewrites before scoring. It read a prohibition on using external tools as a request to use them. V1.1 corrected that mistake, but its candidates still asked the analyst to consult past feedback or compare reports. V2 changed only the optimizer's system prompt. The optimizer compares examples, and the analyst gets a manual it can apply to a single report.

On two synthetic development desks, V1.1 and V2 tied on the first accuracy criteria. Both reached 48/48 on each desk, with 40/40 conflicting and 8/8 unchanged Check pairs correct on both sides. The next preregistered criterion was the fraction of candidates that required information the analyst could not see. That was **5/5 for V1.1 and 0/4 for V2**. This decided the choice. V2 had more correct-to-wrong transitions across candidate evaluations (13 versus 7). Each version ran only once per desk, and the model responses varied. I used no development Test scores for selection.

### Independent evaluation on two new desks

I froze V2 before the evaluation. An external monitor stopped the first attempt when a response ended with no answer text. The runner had not saved its Test predictions. I recorded that attempt as interrupted. I then separately authorised a fresh pair of desks under the same scoring rules. For the new batch, the monitor would let the runner score an isolated empty response as a miss. Each ran once, in order B then A, in a separate process starting from R0.

| Synthetic desk | Initial Check | Check after one rewrite | Final Test |
| :--- | ---: | ---: | ---: |
| B | 63/96 | 96/96 | 120/120 |
| A | 48/96 | 96/96 | 120/120 |

The desks saw identical questions and reports. Five question types had conflicting answers with disjoint scoring intervals. The number of conflicting Check pairs answered correctly on both sides rose from **0/80 to 80/80**. On new Test reports, both sides were correct on **100/100 conflicting pairs** and **20/20 unchanged Ratio pairs**. A single fixed answer could never satisfy both sides of a conflicting pair.

The two manuals specified different rules for Change, Growth, Share and “by how much”. Each difference had support in both full Learn sets. I excluded Average because one manual left the averaging formula implicit. I also checked how many of these differences both optimizers could infer from at least two reports of that type in their own feedback. **None of the four met this stricter test.** For example, B received eight Growth mistakes and A received just one. In several categories one desk was already correct. The desks shared a template and each needed only one rewrite. This leaves stability over repeated rewrites and performance on the instructor's private desk open.

# Task 3 · Reflection on working with AI

**I want to be able to defend a number after I close the chat.** If I have to explain the growth rate in this assignment, my first step should be to point to the two year headings. Changing just the starting cell takes me from 29.32% to 49.24%. A clear explanation of the formula would have made either answer sound convincing.

**Make a prediction first.** Before I ask an agent to solve a problem, I want to write down the unit, the sign I expect and one plausible alternative. Then I can ask it to invent a case where the two interpretations give different answers. A decrease is a better test of a sign convention than another increase. Designing that test is a skill I want to keep practising myself.

**Test the safeguard too.** One V1 rewrite said, “Do not use files, tools, code, or external sources.” My validator missed the prohibition and rejected the whole rewrite before I could measure its effect. I would now pair a prohibition with a similar sentence that actually requests the forbidden action. I can ask AI for variations, but I should decide what each one means before looking at the validator's verdict.

**Ask what got worse.** A jump from 56 to 73 looked good until I saw that every Share answer had been lost. For future projects, I will ask for one example that improved and one that regressed, then check both against the source. I can let AI do the repetitive comparisons while I decide which trade-offs I am willing to accept.

**Keep the right to stop.** I want to set the spending limit and the success criteria before a run. When the monitor ended a run over one empty answer, I had to decide whether a new attempt was justified. I kept the failed run on record and required fresh data. I am responsible for that decision and for saying which evidence is missing, even when the next run goes well.

---

## Running the public example

Use Python 3.10 or later in a separate working copy. Install the dependencies with `python3 -m pip install -r requirements.txt`, set `DEEPSEEK_API_KEY` locally and run `python3 hw5.py --desk public_desk`. A live run incurs API charges and overwrites the output files. New generations can differ from the ones reported here.

The annual report tables and notes come from [TAT-QA](https://github.com/NExTplusplus/TAT-QA) (Zhu et al., ACL 2021, CC BY 4.0). The course supplied the questions and desk answers.
