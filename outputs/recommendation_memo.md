# Recommendation Memo — New Onboarding & Activation Campaign

**To:** Leadership / Product & Growth Team
**From:** Business Analytics
**Re:** Should the new onboarding and activation campaign (Treatment) be launched to all users?

---

## 1. Executive Summary

The new onboarding and activation campaign (Treatment) produced a statistically
significant, large improvement in 30-day paid conversion rate — more than doubling it
versus the existing experience (Control): **7.04% vs 3.19%** (p = 0.0011). Upstream
funnel metrics (landing page visits, onboarding completion) and engagement/speed-to-
convert also improved significantly. However, the support ticket rate rose sharply and
significantly (24.8% vs 14.8%, p < 0.0001), and average revenue per converted user fell
by roughly half (₹770 vs ₹1,630, not statistically significant at α = 0.05 but
practically large). Total revenue across all users was still modestly higher in
Treatment (+₹2,658, +7.4%) because the much larger number of converters offset the
lower per-converter value. **Recommendation: Launch to all users, conditional on
immediate support-capacity scale-up and a defined post-launch guardrail monitoring
window** (details in Section 9).

## 2. North Star Metric

**30-Day Paid Conversion Rate** — the percentage of signed-up users who become paying
customers within 30 days of signup.

- **Why this is the main success metric:** the campaign's stated objective is to improve
  user conversion and early engagement; paid conversion is the most direct, monetizable
  expression of "conversion" and the metric leadership's launch decision should hinge on.
- **Why other metrics are supporting, not North Star:** landing page visits, trial
  starts, and onboarding completion are necessary *steps toward* conversion, not the
  business outcome itself — a user can complete every step and still not pay. Engagement
  score and days-to-convert describe *how* conversion happens, which is valuable context
  but not the decision-driving number.
- **Connection to business growth:** as a subscription product, every additional paying
  user is incremental recurring revenue; conversion rate compounds directly into MRR
  growth and customer base size.
- **Risk of optimizing it blindly:** a team chasing conversion rate alone could ship
  experiences that pressure or rush users into paying, generating low-quality
  conversions that churn quickly, demand more support, or request refunds — exactly the
  pattern partially visible in this experiment's guardrail metrics (see Section 6).

## 3. KPI Tree

See [`kpi_tree.png`](kpi_tree.png) (full resolution) and
[`../screenshots/kpi_tree_preview.png`](../screenshots/kpi_tree_preview.png).

The tree decomposes the North Star into three primary drivers, each with two
sub-drivers, plus four guardrail metrics monitored alongside:

- **Acquisition & Activation Funnel** → landing page visit rate, trial start rate
- **Onboarding Quality** → onboarding completion rate, engagement score during onboarding
- **Conversion Velocity & Efficiency** → trial-to-paid conversion rate, average days to convert
- **Guardrails** → refund rate, support ticket rate, revenue per converted user (revenue
  quality), segment-level decline

## 4. Experiment Result Summary

| Metric | Control | Treatment | Abs. Diff | Relative Lift |
|---|---|---|---|---|
| Users | 690 | 710 | +20 | — |
| Landing page visit rate | 63.6% | 72.4% | +8.8pp | +13.8% |
| Trial start rate | 25.1% | 29.0% | +3.9pp | +15.7% |
| Onboarding completion rate | 15.7% | 21.1% | +5.5pp | +35.0% |
| **Paid conversion rate** | **3.19%** | **7.04%** | **+3.85pp** | **+120.9%** |
| ARPU (all users) | ₹51.97 | ₹54.25 | +₹2.28 | +4.4% |
| ARPCU (converted users) | ₹1,630.10 | ₹770.41 | −₹859.69 | −52.7% |
| Refund rate | 0.00% | 0.42% | +0.42pp | — |
| Support ticket rate | 14.8% | 24.8% | +10.0pp | +67.7% |
| Avg engagement score | 57.0 | 62.9 | +5.9 | +10.4% |
| Avg days to convert | 8.9 days | 6.4 days | −2.5 days | −27.8% |

Full detail, including formulas, is in
[`../outputs/experiment_summary.xlsx`](../outputs/experiment_summary.xlsx); a visual
extract is in [`../screenshots/summary_metrics.png`](../screenshots/summary_metrics.png).

## 5. Hypothesis Test Interpretation

A two-proportion z-test on the North Star metric rejected the null hypothesis of no
difference (z = 3.264, **p = 0.0011**, two-tailed, α = 0.05). The 95% confidence
interval for the lift is [+1.56pp, +6.15pp] — entirely above zero, meaning even the most
conservative plausible estimate of the effect is still a meaningful, real improvement.
This is one of the clearer statistically significant results an A/B test of this size
could produce. Full methodology and supporting funnel-stage tests are documented in
[`../analysis/hypothesis_test_notes.md`](../analysis/hypothesis_test_notes.md) and
[`../screenshots/hypothesis_test_output.png`](../screenshots/hypothesis_test_output.png).

## 6. Guardrail Analysis

| Guardrail | Result | Risk Level |
|---|---|---|
| Support ticket rate | +10.0pp, statistically significant (p < 0.0001) | **High** — nearly 1 in 4 Treatment users generated a support ticket, a real operational cost |
| Revenue per converted user (ARPCU) | −52.7%, not significant at α=0.05 (p = 0.079) but large in magnitude, likely underpowered (only 22 vs 50 converters) | **Medium** — needs more data before ruling out a true revenue-quality decline |
| Refund rate | +0.42pp, not statistically significant (p = 0.087), base rate is near-zero in both groups | **Low** — directionally worse but the absolute numbers (0 vs 3 refunds) are too small to draw a firm conclusion yet |
| Engagement score | +10.4%, statistically significant (p < 0.0001), in the *favorable* direction | **Not a risk** — supports the idea that conversions are genuine, not just rushed |
| Days to convert | −27.8%, statistically significant (p = 0.008), in the *favorable* direction | **Not a risk** — faster conversion alongside higher quality engagement is a positive combination |

**Does any guardrail metric create real risk?** Yes — the support ticket rate increase
is the clearest, statistically confirmed risk and should be treated as a cost of the
new experience that must be planned for (likely additional support headcount or a
self-serve help improvement). The ARPCU decline is a softer, not-yet-confirmed signal
that deserves continued monitoring rather than blocking launch outright, since total
revenue across the full user base still rose (+₹2,658, +7.4%) — the extra converters
more than compensated for lower revenue per converter at this sample size.

## 7. Segment-Level Insight

Full breakdown in `outputs/experiment_summary.xlsx` (By Region / By Device Type / By
Plan Type sheets) and `analysis/experiment_analysis.xlsx` (Segment Distribution sheet).

- The conversion lift is **broad-based**: every region, device type, plan type, and
  traffic source showed higher conversion in Treatment than Control. There is no
  segment where the campaign clearly underperforms on the North Star metric.
- The support-ticket increase is also **broad-based** (every segment saw a meaningful
  rise), which suggests the cause is structural to the new onboarding flow itself
  (e.g., more steps, more decision points) rather than a problem isolated to one
  audience that could simply be excluded from launch.
- **Free-plan users** saw the largest relative conversion gain (3.06% → 9.29%),
  suggesting the campaign is particularly effective at activating users who start on the
  free tier.
- **Referral traffic** showed the strongest combined lift in both conversion (2.47% →
  10.99%) and revenue per user (₹33 → ₹103), making it a standout channel worth amplifying.
- **Email traffic** showed the largest support-ticket increase (16.4% → 33.9%),
  warranting a closer look at the Treatment onboarding copy/flow shown to email-acquired
  users specifically.

Because risk and benefit are both broad-based rather than segment-isolated, **"launch
only for selected segment" is not the best-supported recommendation** — there isn't a
clean way to capture the upside while avoiding the downside by carving out a segment.

## 8. Final Recommendation

### **Launch — to all users — conditional on guardrail mitigation and monitoring.**

The North Star result is statistically robust, large, and consistent across every
segment examined. The most significant guardrail concern (support tickets) is an
operational cost that can be actively managed rather than a sign the product experience
is broken, and the positive guardrails (engagement, speed-to-convert) suggest the
conversions are genuine rather than artificially inflated. The unresolved question
(ARPCU/revenue quality) is statistically inconclusive with the current sample and should
continue to be tracked, not used to block a launch that is otherwise well supported.

## 9. Risks and Limitations

- **Underpowered guardrail tests:** only 72 total converted users (22 Control, 50
  Treatment) means the ARPCU and refund-rate comparisons have limited statistical power;
  what looks like "not significant" could become significant with more data.
- **Support cost not quantified in this dataset:** we cannot calculate a precise
  ROI trade-off between extra revenue and extra support cost without a cost-per-ticket
  figure from Finance/Support Ops.
- **30-day window only:** the data does not show long-term retention or churn, so we
  cannot yet confirm whether Treatment-acquired customers stay subscribed as long as
  Control-acquired customers.
- **Engagement score is self-reported/internal:** its calculation methodology was not
  provided in the source data and is taken at face value.

## 10. Next Steps

1. Scale up support team capacity (or ship self-serve help improvements) ahead of full
   rollout to absorb the higher ticket volume.
2. Run a 60-day follow-up read specifically on ARPCU, refund rate, and 60/90-day
   retention once more Treatment converters have accumulated, to confirm whether the
   revenue-quality signal is real.
3. Investigate the Email-channel onboarding flow specifically, given its outsized
   support-ticket increase relative to other channels.
4. Set automatic guardrail alert thresholds (e.g., refund rate beyond X%, support rate
   beyond Y%) so the team can react quickly if guardrails deteriorate further post-launch.
