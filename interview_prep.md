# Interview Preparation

**Alice Mungai** | Junior Data Analyst | Python, SQL, pandas, Data Visualisation

Answers are short on purpose, about 30 to 60 seconds when spoken. Each technical answer ends with an example from my own projects, so I can show I have done it and not only read about it.

---

## Part 1: Technical questions

### 1. What is a LEFT JOIN, and when would you use it?

A LEFT JOIN returns every row from the left table, plus the matching rows from the right table. If there is no match, the right-side columns are NULL.

I use it when I must not lose rows from the main table. In my mobile-money agent cleanup, I joined 600 transactions to an agent register with a LEFT JOIN. Seven transactions belonged to agents missing from the register. An INNER JOIN would have silently dropped them. The LEFT JOIN kept all 600, and I flagged the seven with `unknown_agent = True` and set their county to "Unknown".

To find rows with no match, I add `WHERE right_table.id IS NULL`.

### 2. How do you handle missing data?

First I find out why it is missing, because that decides the fix. Then I choose one of three actions: drop it, fill it, or keep it and flag it.

- **Drop** rows only when few are affected and the gap is not part of the question.
- **Fill** with a sensible value, such as the median for numbers, and always record that I did.
- **Keep and flag** when the missing value is itself information.

Example: in the agent data, 20 amounts were missing or invalid. I filled each with the median amount for the same transaction type, and added `amount_imputed = True` so anyone using the data can tell real values from inferred ones. In my capstone, 8 delivered orders had no delivery date. I kept them, because the goods were delivered, and only excluded them from delivery-time calculations.

### 3. What is the difference between mean and median, and when do you use each?

The mean is the sum divided by the count. The median is the middle value when the data is sorted. The mean is pulled by extreme values. The median is not.

I use the median when the data is skewed, such as delivery times, prices or incomes, and the mean when the data is roughly symmetric. I report both when they differ a lot.

Example: in the Olist data, average delivery time was 12.6 days but the median was 10.2 days. The gap tells me a minority of very slow deliveries pull the average up. For a typical customer, 10 days is the better description.

### 4. What does a p-value mean?

A p-value is the probability of seeing a result at least as extreme as mine if there were really no effect. A small p-value (commonly below 0.05) means the result would be unlikely by chance alone, so I treat the effect as real. It does not tell me how big the effect is, and it is not the probability that my hypothesis is true.

Example: in the PesaPap A/B test, group B converted at 13.81% against 10.46% for group A. The chi-square test gave p = 0.0061. If the new sign-up screen made no difference, a gap this large would happen in about 0.6% of experiments. I also reported the 95% confidence interval (1.01 to 5.67 points), because it shows the size of the effect, and the real gain could be as small as about 1 point.

### 5. How would you investigate a sudden drop in sales?

I work from the outside in, and I check data problems before business explanations.

1. **Check the data.** Is the drop real? Look for missing days, a broken data feed or a changed definition.
2. **Split revenue into parts.** Revenue = number of orders x average order value. Which part fell?
3. **Break it down.** By product, branch or region, channel, customer type and time. Find where the drop is concentrated.
4. **Look for causes.** Price changes, stock-outs, promotions that ended, seasonality, a competitor, or a delivery problem.
5. **Report it.** State what changed, how much, and what I would test next.

Example: in the Duka Electronics data, June revenue was 19% below the April peak. Splitting it showed the number of orders stayed about the same, but the average order fell from KES 80,948 to KES 67,305. So the problem was smaller baskets, not fewer customers, which pointed me to the product mix.

---

## Part 2: Behavioural questions (STAR)

### Story 1: A data problem that would have given a wrong answer

**Question:** Tell me about a time you found a problem in your data.

- **Situation:** I was analysing a sign-up experiment for PesaPap, a Kenyan payments start-up, to advise whether to roll out a simplified sign-up screen.
- **Task:** I had to produce a KPI scorecard and a recommendation the Head of Growth could trust.
- **Action:** While validating the data, I found 3,737 of 12,000 transactions (31.1%) were dated before the user's signup date, which is impossible. I did not delete them. I kept the raw table unchanged, built a SQL view called `valid_transactions` that keeps only transactions on or after signup, and ran every KPI, segment and cohort result on that view. I documented the issue and the rule in the README.
- **Result:** All results rested on 8,263 valid transactions, and anyone could trace what I excluded and why. I reported the 31.1% as a caveat, so the stakeholder knew the data feed needed fixing.

### Story 2: Receiving critical feedback

**Question:** Tell me about a time you got critical feedback and what you did.

- **Situation:** My capstone was reviewed, and the feedback said several required files were missing, including the cleaning script, SQL queries, dashboard and slides.
- **Task:** I needed to find out whether the feedback was right, and fix whatever was really missing before resubmitting.
- **Action:** I did not assume the reviewer was wrong or right. I ran `git ls-files` and checked file sizes, and found that the files existed, were pushed and had real content. The real gap was that the README had no link to a working dashboard. I built the Looker Studio dashboard from my own specification, tested the link in a private window, added the link and a screenshot to the README, and re-ran all three notebooks from top to bottom to prove the project runs end to end. I also mapped each rubric item to exact lines in my SQL file, for example the JOIN, the GROUP BY with HAVING and the window functions.
- **Result:** The repository went from a README that only described a dashboard to one with a live link, a clean end-to-end run, and a clear reply that pointed the reviewer to each requested item.

---

## Notes to self before an interview

- Say the example, not just the definition.
- Give the number first, then what it means.
- If I do not know, say what I would check and how.
- Keep "association, not proof of cause" ready for any analysis question.
