# Eval Regression Triage

Compare baseline, candidate, and rerun results by case ID before making a release decision. The skill identifies regressions, verifies recoveries, and flags coverage gaps that a single score can hide.

## Install and run

1. Clone this repository or download it as a ZIP.
2. Copy the [eval-regression-triage folder](eval-regression-triage/) into your agent runtime’s skills directory, or import its [SKILL.md](eval-regression-triage/SKILL.md) through the runtime’s skill importer. For a manual run, attach the file and ask the assistant to follow its instructions.
3. In a fresh session, provide baseline and candidate results with stable case IDs. Include the rerun, revisions, thresholds, and relevant trace excerpts when available.

Try: “Use Eval Regression Triage to compare these runs. Which failures are regressions, which fixes are verified, and what should we rerun before release?”

## Example from the flight analytics eval

In a sanitized six-case slice of a flight analytics eval, four baseline passes failed in the candidate and passed in the rerun. The other two stayed green. Case labels below are anonymized.

| Cases | Baseline | Candidate | Rerun |
| --- | --- | --- | --- |
| F01–F04 | Pass | Fail | Pass |
| F05–F06 | Pass | Pass | Pass |

**Expected verdict:** Four regressions recovered. Both previously unaffected cases stayed green. Original passing coverage was restored for this slice. Root cause requires the relevant SQL or trace evidence.

## Validation

Forward tests covered a flight analytics regression and recovery, a marketplace rerun with an absent original baseline, a planner with changed walking thresholds, and a stress case with missing and conflicting results. The threshold test led to an explicit rule: restoring a passing baseline threshold leaves the stricter condition unverified.
