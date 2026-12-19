---
name: bias
description: Audits how a recommendation was reached using the Kahneman, Lovallo and Sibony decision quality checklist (self-interest, affect, dissent, analogies, alternatives, missing information, sources of numbers, halo, sunk cost, optimism, worst case, excess caution). Use on /bias, or when the user asks "am I biased here", "review this recommendation", "should I approve this".
---

# /bias: Decision Quality Checklist

Method: Daniel Kahneman, Dan Lovallo and Olivier Sibony, "Before You Make That Big Decision...", *Harvard Business Review*, June 2011.

**Use when:** a recommendation must be approved or presented, especially one the author or their firm benefits from.
**Example:** `/bias` followed by a recommendation memo for a bank's agent programme.
**Watch for:** self-interest findings are expected for a vendor. Fix by disclosure and conditional wording, not by deleting the claim.

## Steps

1. Review the process behind the recommendation, not only its content.
2. Ask each of the twelve checklist questions of the input:
   1. Self-interest: does the author gain if this is accepted?
   2. Affect: has the author fallen in love with the proposal?
   3. Dissent: is any opposing view recorded?
   4. Saliency: does it lean on one memorable analogy or case?
   5. Alternatives: were credible alternatives considered?
   6. Missing information: what would you want to know in a year?
   7. Anchoring: where did the numbers come from?
   8. Halo: is success elsewhere assumed to transfer here?
   9. Sunk cost: is it tied to past commitments?
   10. Optimism: is the base case too rosy?
   11. Disaster neglect: is the worst case bad enough?
   12. Loss aversion: is the author too cautious?
3. Report only questions that surface a real issue in this input. Name the checklist question in the Finding (for example "Q7 Anchoring:").
4. Where the author is the reader (a solo review), apply the questions to the document as if a team had written it.

Output: the findings table, then the verdict line. ID prefix: B.

Apply the output standard in `references/standard.md` exactly: table columns, severity, confidence, verdict rules and behaviour rules.
