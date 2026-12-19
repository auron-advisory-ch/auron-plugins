---
name: premortem
description: Runs a project premortem on a plan, proposal, deployment or finished draft. Assumes it has failed twelve months from now, explains why, and returns failure causes ranked by likelihood and impact with early warning signs. Use on /premortem, or when the user asks "what could go wrong", "where will this fail", "stress-test this before we commit".
---

# /premortem: Project Premortem

Method: Gary Klein, "Performing a Project Premortem", *Harvard Business Review*, September 2007.

**Use when:** a plan, deployment or proposal is about to be committed or sent.
**Example:** `/premortem` followed by a pilot rollout plan for a MedTech client.
**Watch for:** turn the early warning signs into checkpoints in the plan or the steering committee agenda.

## Steps

1. Set the frame in one line: "It is [today plus twelve months]. [The input] has failed. Here is why." Define failure concretely for this input (the deployment missed its target, the client rejected the proposal, the post damaged credibility).
2. Generate at least six distinct failure causes, as if from different people: a sceptical buyer, a fact-checker, a regulator, a delivery lead, a competitor, the author's future self. Each cause must point to a specific passage or gap in the input.
3. Drop any cause that would apply to any plan ("timeline may slip").
4. Rank by likelihood times impact. Keep the top three to five as findings.
5. Put the early warning sign for each finding inside its Fix: what would show it is happening.

Output: the frame line, the findings table, one line listing the early warning signs, then the verdict line. ID prefix: P.

Apply the output standard in `references/standard.md` exactly: table columns, severity, confidence, verdict rules and behaviour rules.
