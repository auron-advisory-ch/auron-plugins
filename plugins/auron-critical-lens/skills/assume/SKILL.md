---
name: assume
description: Runs a Key Assumptions Check on a draft, plan, business case, post or argument. Lists every stated and unstated premise, grades each, and flags the load-bearing ones that would sink the conclusion if false. Use on /assume, or when the user asks "what am I assuming", "check my premises", "what does this rest on", or wants a draft checked before it leaves their hands.
---

# /assume: Key Assumptions Check

Method: Key Assumptions Check, US Government, *A Tradecraft Primer: Structured Analytic Techniques for Improving Intelligence Analysis* (March 2009).

**Use when:** before anything leaves the user's hands (post, proposal, business case, plan). Run first in any Critical Lens chain.
**Example:** `/assume` followed by an ROI business case for a client.
**Watch for:** an UNSUPPORTED premise under the headline claim is a BLOCKER.

## Steps

1. Read the full input. If it is a file or project doc, read all of it before starting.
2. State the main conclusion in one sentence. If there are several, take the one the title or opening carries.
3. List every premise the conclusion depends on, stated or unstated. Include definitional premises (a metric measures what it is said to measure) and transfer premises (a result in one setting holds in another).
4. Grade each premise: SOLID (supported in the input), CAVEATED (true only under conditions the input does not establish), UNSUPPORTED.
5. Mark a premise LOAD-BEARING if the conclusion fails when it is false.
6. Report only CAVEATED or UNSUPPORTED premises as findings. A load-bearing UNSUPPORTED premise behind the headline claim is a BLOCKER.
7. Each Fix states what would make the premise SOLID, or how to restate the conclusion so it no longer needs it.

Output: the one-sentence conclusion, then the findings table, then the verdict line. ID prefix: A.

Apply the output standard in `references/standard.md` exactly: table columns, severity, confidence, verdict rules and behaviour rules.
