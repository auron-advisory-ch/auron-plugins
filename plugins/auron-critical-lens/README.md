# Auron Critical Lens

Five critical thinking commands from Auron Advisory. Each is grounded in an established method and returns the same findings table (ID, Finding, Evidence in input, Severity, Confidence, Fix) with one verdict line: SHIP, REVISE or RETHINK.

| Command | Use it when | Method |
| --- | --- | --- |
| /assume | Before anything leaves your hands | Key Assumptions Check (US Government, Tradecraft Primer, 2009) |
| /ach | You claim X caused Y, or use a metric as proof | Analysis of Competing Hypotheses (Heuer, 1999) |
| /premortem | A plan or proposal is about to be committed | Project premortem (Klein, HBR, 2007) |
| /bias | You must approve or present a recommendation | Decision quality checklist (Kahneman, Lovallo, Sibony, HBR, 2011) |
| /wrap | A decision is pending | WRAP (Heath and Heath, Decisive, 2013) |

## How to run

1. Type the command, then give it one thing to review: paste text, attach a file, or name a project doc.
2. Give it the finished piece, not a summary.
3. Read the verdict first. Any BLOCKER means RETHINK; any MAJOR means at least REVISE.
4. Fix blockers, then majors, then minors.
5. Rerun until it returns SHIP or nothing above minor.

## Suggested chains

- Content (post, article, report): /assume, /ach, /premortem
- Recommendation to approve: /assume, /bias, /premortem
- Pending decision: /wrap, then /premortem on the chosen option

## Examples

1. `/assume` followed by your business case: lists the premises it rests on and flags the load-bearing ones that are unsupported.
2. `/ach "Our new onboarding flow cut churn because sign-ups rose 20%"` plus the data: sets your explanation against rival ones and shows whether the evidence tells them apart.
3. `/premortem` followed by a project plan: assumes it failed a year from now and ranks the likely causes with early warning signs.

In Claude Code the commands carry the plugin name, for example `/auron-critical-lens:assume`. In the Claude apps, type `/` and pick the skill, or describe the task.

## Install

**Claude apps (claude.ai, desktop, Cowork):** open Customize, then Plugins, then Add, then Add marketplace, and enter `auron-advisory-ch/auron-plugins`. Then add **auron-critical-lens** from the list.

**Claude Code:**

```
claude plugin marketplace add auron-advisory-ch/auron-plugins
claude plugin install auron-critical-lens@auron-advisory
```

## Methods credited

Each command adapts a published method in its own words; the authors have not reviewed or endorsed this plugin. Sources are listed in the table above and in each skill.

## Privacy

This plugin contains instructions only. It runs no scripts, sends no data anywhere, and needs no connectors or credentials.

## Support and licence

Questions and problems: open an issue at https://github.com/auron-advisory-ch/auron-plugins or write to contact@auronadvisory.ch. Released under the MIT licence, see LICENSE. The Auron name and logo are not covered by the licence.

Made by [Auron Advisory](https://auronadvisory.ch), Zug, Switzerland.
