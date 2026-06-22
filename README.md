# KPI Framework, Business Experiment Analysis & Decision Recommendation

## 1. Business Context

A subscription-based digital product company launched a new onboarding and activation
campaign aimed at improving user conversion and early engagement. Users were randomly
split into a **Control** group (existing onboarding experience) and a **Treatment**
group (new campaign experience). Leadership needs a data-backed decision on whether to
launch the Treatment experience to all users.

**Business problem statement**
- **Decision to be made:** whether to launch the new onboarding/activation campaign to
  100% of users, reject it, launch it only for a specific segment, or continue testing.
- **Who it impacts:** all new users going through signup and onboarding, the support
  team (who absorb any change in ticket volume), and the finance/growth team (who track
  conversion-driven revenue).
- **Metric that should improve:** 30-day paid conversion rate (the chosen North Star
  metric — see Section 3).
- **Risks to monitor:** refund rate, support ticket rate, and revenue per converted user
  (revenue quality) — a higher conversion rate that comes with more refunds, more
  support load, or lower-value customers would not be a clean win.
- **Evidence required before recommending:** a statistically valid comparison of Control
  vs Treatment on the North Star metric, a check of guardrail metrics, and a
  segment-level view to see whether the effect (and any risk) is broad-based or
  concentrated.

This is summarized in [`outputs/recommendation_memo.md`](outputs/recommendation_memo.md).

## 2. Dataset Description

`data/campaign_experiment_data.xlsx` contains two sheets:
- **experiment_data** — 1,408 raw user-level records with signup date, experiment group
  (Control/Treatment), segment attributes (region, device type, traffic source, plan
  type), funnel flags (visited landing page, started trial, completed onboarding,
  converted to paid), and outcome metrics (revenue, support tickets, refund requested,
  days to convert, engagement score).
- **business_context** — a reference sheet defining each field and explicitly noting the
  guardrail caution: *"A better conversion rate may still be risky if refunds, support
  tickets, or low-quality revenue increase."*

## 3. North Star Metric Selected

**30-Day Paid Conversion Rate** — see full justification in
[`outputs/recommendation_memo.md`](outputs/recommendation_memo.md#2-north-star-metric).
In short: it is the most direct, monetizable measure of the campaign's stated goal
(improving conversion), while funnel and engagement metrics are supporting indicators of
*how* that outcome happens rather than the outcome itself.

## 4. KPI Tree Summary

`outputs/kpi_tree.png` (preview also at `screenshots/kpi_tree_preview.png`) breaks the
North Star into:
- **Acquisition & Activation Funnel** (landing page visit rate, trial start rate)
- **Onboarding Quality** (onboarding completion rate, engagement score during onboarding)
- **Conversion Velocity & Efficiency** (trial-to-paid conversion rate, average days to convert)
- **Guardrail metrics**: refund rate, support ticket rate, revenue per converted user,
  segment-level decline

## 5. Experiment Analysis Approach

Performed in `analysis/experiment_analysis.xlsx`:
1. **Missing values** — `device_type` (18 missing) and `traffic_source` (24 missing)
   filled as `"Unknown"`; `engagement_score` (14 missing) filled with the
   Control/Treatment group median; `days_to_convert` is legitimately blank for
   non-converted users (1,336 records) and required no fix.
2. **Group counts** — 690 Control / 710 Treatment after cleaning (well-balanced).
3. **Duplicate user IDs** — 8 user_ids were found duplicated; all 8 were exact full-row
   duplicates and were removed, leaving 1,400 clean records.
4. **Invalid binary values** — all five binary flag columns
   (`visited_landing_page`, `started_trial`, `completed_onboarding`,
   `converted_to_paid`, `refund_requested`) contained only valid 0/1 values; no invalid
   entries found.
5. **Outliers in revenue** — using the IQR method on revenue among converted users, 4
   values exceeded the upper bound (₹2,340.63); these were flagged
   (`revenue_outlier_flag`) but retained, since they represent legitimate high-value
   Premium-plan conversions rather than data errors.
6. **Segment distribution across groups** — region, device type, traffic source, and
   plan type are all well-balanced between Control and Treatment (within ~1-3
   percentage points on every category), confirming randomization was not confounded by
   segment mix.

`outputs/experiment_summary.xlsx` then computes the full Control vs Treatment comparison
(all formulas, recalculated and verified with zero errors) plus segment breakdowns by
region, device type, and plan type.

## 6. Hypothesis Test Summary

Two-proportion z-test on the North Star metric: **z = 3.264, p = 0.0011** (two-tailed,
α = 0.05) → reject H0. Treatment's conversion rate (7.04%) is significantly higher than
Control's (3.19%), a +120.9% relative lift with a 95% CI of [+1.56pp, +6.15pp]. Full
write-up: [`analysis/hypothesis_test_notes.md`](analysis/hypothesis_test_notes.md);
evidence: [`screenshots/hypothesis_test_output.png`](screenshots/hypothesis_test_output.png).

## 7. Guardrail Metrics Considered

- **Support ticket rate**: 14.8% → 24.8%, statistically significant increase (p < 0.0001) — the clearest real risk.
- **Refund rate**: 0.00% → 0.42%, not statistically significant (p = 0.087), very low base rate.
- **Revenue per converted user (ARPCU)**: ₹1,630 → ₹770, a large drop but not statistically significant (p = 0.079) given only 72 total converters.
- **Engagement score**: 57.0 → 62.9, significantly higher (p < 0.0001) — a favorable guardrail signal.
- **Days to convert**: 8.9 → 6.4 days, significantly faster (p = 0.0083) — also favorable.
- **Segment-level decline**: none found — the conversion lift (and the support-ticket increase) are both broad-based across region, device, plan type, and traffic source.

Full analysis: [`outputs/recommendation_memo.md`](outputs/recommendation_memo.md#6-guardrail-analysis).

## 8. Final Recommendation

**Launch to all users, conditional on support-capacity scale-up and a defined
post-launch guardrail monitoring window** (ARPCU, refund rate, and the Email-channel
support spike specifically). See
[`outputs/recommendation_memo.md`](outputs/recommendation_memo.md#8-final-recommendation)
for full reasoning, risks, and next steps.

## 9. Assumptions and Limitations

- Guardrail tests on ARPCU and refund rate are likely underpowered (only 72 converters
  total) — "not statistically significant" should not be read as "no risk," and both
  should continue to be monitored post-launch.
- Support ticket cost was not quantified in this dataset, so a precise ROI trade-off
  between extra revenue and extra support load could not be calculated.
- The dataset only covers a 30-day outcome window; long-term retention/churn was not
  available and is a key open question before declaring full long-term success.
- IQR-flagged revenue outliers were retained as legitimate high-value conversions, not
  treated as data errors, since there was no evidence they were invalid.

## 10. Screenshots

| File | Shows |
|---|---|
| `screenshots/summary_metrics.png` | Control vs Treatment summary table |
| `screenshots/hypothesis_test_output.png` | Hypothesis test inputs, statistic, p-value, decision |
| `screenshots/kpi_tree_preview.png` | KPI tree image |

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```
