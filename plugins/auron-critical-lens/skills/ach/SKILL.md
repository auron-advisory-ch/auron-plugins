---
name: ach
description: Tests a causal or explanatory claim with Analysis of Competing Hypotheses. Sets the author's explanation against rivals, scores the same evidence against each, and reports whether the evidence actually discriminates. Use on /ach, or when the user asks "does this prove it", "what else could explain this", "is this causation", or presents a metric as proof.
---

# /ach: Analysis of Competing Hypotheses

Method: Richards J. Heuer Jr., *Psychology of Intelligence Analysis* (CIA Center for the Study of Intelligence, 1999), chapter 8.

**Use when:** the input claims X caused Y, or uses a metric as proof.
**Example:** `/ach "The new support bot cut costs because the resolution rate reached 84%"` plus the source.
**Watch for:** evidence that fits every hypothesis proves nothing. Get the discriminating evidence before publishing.

## Steps

1. Identify the claim under test as H1, the input's explanation. If the user names no claim, take the causal claim the input's conclusion depends on most.
2. Generate at least three rival hypotheses that could produce the same observations: measurement artefact, selection effect, reverse causation, a third factor, or a different mechanism. Each rival must be plausible for this input, not generic.
3. List each evidence item the input offers for H1.
4. Score each item against each hypothesis: C (consistent), I (inconsistent), N (not applicable). Show a compact matrix.
5. Evidence consistent with every hypothesis has no diagnostic value. Say so.
6. Judge by inconsistencies, not consistencies. The surviving hypothesis has the fewest I scores, not the most C scores.
7. Findings: non-diagnostic evidence behind a headline claim (BLOCKER if it is the only support), rivals the input never rules out, and the single piece of evidence that would discriminate. The Fix names that evidence.

Output: H1 and rivals in one short paragraph, the matrix, the findings table, then the verdict line. ID prefix: C.

Apply the output standard in `references/standard.md` exactly: table columns, severity, confidence, verdict rules and behaviour rules.
