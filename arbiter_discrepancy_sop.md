# Two-Tier Quality Control & Arbitration SOP

## Workflow Architecture
1. **Tier-1 Blind Dual Annotation:** Every calibration sample is graded independently by two domain specialists who cannot see each other's scores.
2. **Automated Agreement Gate:**
   - Exact Match -> Routed to `CONSENSUS_PASS`.
   - 1-Point Discrepancy or Higher -> Escalated automatically to Tier-2 Senior Arbiter.
3. **Tier-2 Senior Arbitration:**
   - Senior Arbiter reviews both rationales against the rubric without bias toward reviewer seniority.
   - Issues the final `senior_arbiter_gold` label and logs the root cause (Rubric Ambiguity vs. Reviewer Error).
4. **Weekly Drift Calibration:**
   - Any domain dropping below **Cohen's Kappa 0.85** triggers a 30-minute calibration sync and rubric addendum before the next production batch ships.
