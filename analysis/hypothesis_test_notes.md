# Hypothesis Test Notes

## 1. Business Question Behind the Test

Leadership must decide whether to launch the new onboarding and activation campaign
(Treatment) to all users, in place of the existing onboarding experience (Control). The
statistical test below answers the narrowest version of that question: **does the
Treatment group show a real, non-random improvement in the North Star metric (30-day
paid conversion rate)?** A "yes" is necessary — but not sufficient on its own — for a
launch recommendation, because guardrail metrics (Section 4 below and in the
recommendation memo) must also be checked before committing to a full rollout.

## 2. Primary Hypothesis Test — Paid Conversion Rate

- **Metric being tested:** 30-day paid conversion rate (`converted_to_paid`), the chosen
  North Star metric. This metric was selected because it is the most direct, monetizable
  signal of whether the new onboarding experience achieves the campaign's stated
  objective — improving user conversion — and it is what leadership's launch decision
  ultimately hinges on.
- **Null hypothesis (H0):** There is no difference in 30-day paid conversion rate between
  the Treatment group and the Control group (p_treatment = p_control).
- **Alternate hypothesis (H1):** There is a difference in 30-day paid conversion rate
  between the Treatment group and the Control group (p_treatment ≠ p_control).
- **Tail:** Two-tailed. Although the business hopes for an improvement, a two-tailed test
  was used because a launch decision should also be informed if the new experience
  performs *worse* than Control — an outcome we cannot rule out before testing.
- **Significance level (α):** 0.05 (95% confidence), the standard threshold for business
  experimentation decisions of this kind.
- **Test used:** Two-proportion z-test, appropriate because both groups' outcomes are
  binary (converted / not converted) and both sample sizes are large enough
  (n_control = 690, n_treatment = 710) for the normal approximation to the binomial
  distribution to hold.

### Test Inputs
| Group | Conversions | Sample size (n) | Conversion rate |
|---|---|---|---|
| Control | 22 | 690 | 3.19% |
| Treatment | 50 | 710 | 7.04% |

### Test Output
- Pooled-proportion z-statistic: **z = 3.264**
- P-value (two-tailed): **p = 0.0011**
- 95% confidence interval for the difference (Treatment − Control): **[1.56 pp, 6.15 pp]**
- Absolute lift: **+3.85 percentage points**
- Relative lift: **+120.9%**

### Decision Rule
If p-value < α (0.05), reject H0 and conclude the difference in conversion rate is
statistically significant (unlikely to be due to random chance alone).

### Result & Interpretation
**p = 0.0011 < 0.05 → Reject H0.** The Treatment group's paid conversion rate is
statistically significantly higher than Control's, with a wide margin (the 95% CI does
not cross zero, and the lower bound of +1.56pp is itself a meaningful business result).
This is strong evidence that the new onboarding and activation campaign genuinely
improves conversion — not a result of random sampling noise.

Evidence of this test output is captured in
[`../screenshots/hypothesis_test_output.png`](../screenshots/hypothesis_test_output.png).

## 3. Supporting Funnel-Stage Tests

To understand *why* conversion improved, each upstream funnel stage was also tested
with a two-proportion z-test (α = 0.05, two-tailed):

| Metric | Control | Treatment | Z | P-value | Significant? |
|---|---|---|---|---|---|
| Landing page visit rate | 63.6% | 72.4% | 3.52 | 0.0004 | Yes |
| Trial start rate | 25.1% | 29.0% | 1.66 | 0.0970 | No (borderline) |
| Onboarding completion rate | 15.7% | 21.1% | 2.64 | 0.0083 | Yes |
| Paid conversion rate (North Star) | 3.2% | 7.0% | 3.26 | 0.0011 | Yes |

Interpretation: the improvement is not concentrated at a single funnel stage — it
compounds gradually from the top of the funnel down, with the strongest individual
effects at landing-page engagement and onboarding completion. Trial start rate shows a
positive but not-quite-significant difference at α = 0.05, suggesting this stage is a
smaller contributor to the overall lift.

## 4. Guardrail Metric Tests

These are not part of the primary hypothesis but are essential before a launch decision
(full detail and business interpretation in `outputs/recommendation_memo.md`):

| Guardrail metric | Control | Treatment | Test | Statistic | P-value | Significant? |
|---|---|---|---|---|---|---|
| Support ticket rate | 14.8% | 24.8% | Two-proportion z-test | z = 4.69 | <0.0001 | Yes — increase |
| Refund rate | 0.00% | 0.42% | Two-proportion z-test | z = 1.71 | 0.087 | No (not significant at α=0.05, but base rate is very low) |
| Avg revenue per converted user (ARPCU) | ₹1,630.10 | ₹770.41 | Welch's t-test | t = −1.84 | 0.079 | No (not significant at α=0.05, but a large practical drop) |
| Avg engagement score | 57.0 | 62.9 | Welch's t-test | t = 8.01 | <0.0001 | Yes — increase (positive guardrail signal) |
| Avg days to convert (converted users) | 8.9 days | 6.4 days | Welch's t-test | t = −2.80 | 0.0083 | Yes — decrease (positive guardrail signal) |

## 5. Interpretation Logic Connecting the Test to the Business Decision

1. The primary North Star test (paid conversion rate) is statistically significant and
   practically large — this clears the bar for "the campaign works" in isolation.
2. However, the support ticket rate increased by a statistically significant ~10
   percentage points (relative +68%), and while the ARPCU drop and refund-rate increase
   are not statistically significant at α = 0.05 given the smaller sample of converters,
   the direction and size of both are large enough to be a real business risk worth
   monitoring closely.
3. Because the guardrail picture is mixed (engagement and speed-to-convert improved, but
   support load and average revenue quality may have worsened), the test result alone
   does **not** automatically justify an unconditional full launch. The decision must
   weigh the statistically robust conversion lift against the support/revenue-quality
   risk — see `outputs/recommendation_memo.md` for the final recommendation.
