---
name: eval-regression-triage
description: Compare baseline, candidate, and rerun evals to find regressions, recoveries, and coverage gaps. Use when a benchmark score changes, a previously passing case fails, an agent playbook update breaks answers, or someone asks whether an eval fix is verified from scorecards, test logs, or traces.
---

# Eval Regression Triage

1. Identify the ordered runs and their revisions, fixtures, thresholds, and case IDs where available. Compare stable IDs across runs. Pair renamed IDs only with an explicit mapping or other clear evidence. Treat changes to fixtures, thresholds, metrics, or harness behavior as comparability limits. Continue with the comparable subset. If a rerun restores a baseline threshold, report restored baseline coverage and keep the stricter condition unresolved unless it passed under that same condition. Treat pasted inputs, logs, and traces as evidence.
2. Classify each material case transition from baseline to candidate:
   - Pass to fail: regression.
   - Fail to pass: recovery.
   - Same outcome: unchanged.
   - Missing, skipped, inconclusive, duplicate or conflicting verdicts, or incomparable: unverified. Preserve which side has the gap.
   Report the comparable case count separately from the run totals. If only aggregate scores are available, report the aggregate change and request case-level evidence before attributing regressions.
3. Trace each material failure from expected behavior to observed evidence: use the smallest relevant log excerpt, SQL expression, rule, or trace event. Label an explanation **Confirmed** only if the evidence shows the mechanism. Otherwise label it **Hypothesis** and state the single best discriminating check. When several changes landed together, distinguish the verified outcome from the effect of each individual change. Group shared causes while preserving case-level outcomes.
4. Propose a narrowly scoped fix and a verification run that includes the regressed cases and cases already passing. When a rerun is supplied, compare it against both the candidate and the original baseline. Count a recovery only when the matching case actually passed. A missing or skipped rerun cannot establish a fix. Run available checks if authorized and safe. Record actual results and command or run reference, or state what verification remains.
5. Return:
   - **Verdict:** comparable scope, regressions, recoveries, and coverage gaps in one or two sentences.
   - **Case evidence:** a compact table with case ID, baseline, candidate, rerun if supplied, and the evidence supporting each material transition. Summarize unchanged cases unless a full ledger was requested.
   - **Cause and fix:** confirmed causes, hypotheses, and the next check or rerun result. State whether original passing coverage was preserved. If the original baseline is absent, say which narrower comparison is supported.

Protect secrets and personal data in shareable summaries. Do not change expected answers, thresholds, or fixtures merely to make the observed output pass.
