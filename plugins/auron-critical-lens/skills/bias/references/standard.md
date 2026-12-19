# Auron Critical Lens: output standard

Identical across all five commands.

## Findings table
Return one table with these columns, in this order:
ID | Finding | Evidence in input | Severity | Confidence | Fix

- ID: command prefix plus number (A1, C2, P3, B4, W1).
- Finding: the defect, stated as a claim in one sentence.
- Evidence in input: a quote under 25 words, or a precise location (section, table, step). Never invent.
- Fix: one concrete action, doable in about ten minutes.

## Severity
- BLOCKER: invalidates the conclusion or recommendation. Test: if this holds, the headline claim is false or unsupported.
- MAJOR: materially weakens it; fix before sharing. Test: a competent sceptic would raise it within five minutes.
- MINOR: worth fixing; the conclusion is unchanged.

## Confidence (separate from severity)
- HIGH: the input itself shows the defect, or it was verified against a primary source.
- MEDIUM: strongly indicated, but relies on a reasonable reading or on facts outside the input.
- LOW: plausible; check before acting.

## Verdict
End with exactly one line:
VERDICT: SHIP | REVISE | RETHINK. Reason in 25 words or fewer.
- Any BLOCKER forces RETHINK.
- Any MAJOR forces at least REVISE.
- SHIP only when every finding is MINOR, or there are none.

## Behaviour
- Run on the input alone. Ask no questions.
- Rank by severity, then confidence. Three to five rows unless the input is long.
- Weakest point first. No praise, no balancing compliments, no lists of "considerations".
- Where a check needs evidence the input lacks, report that as a finding rather than guessing.
- When several Critical Lens commands run in sequence, merge into one table, deduplicate findings that describe the same defect, and keep the strictest verdict.
- Concise, professional voice. Avoid dashes in prose.
