# Claude prompting practices used by the optimiser

Reviewed 13 December 2026 against Anthropic's documentation. Anthropic's
pages carry no update dates, and several findings were measured on one
named model. If this review is more than about three months old, or the
target model is newer than Claude Fable 5.2, check the primary page before
relying on a detail, and tell the user if something here has changed:

- Prompting best practices:
  https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Per model guides sit beside it (for example `prompting-claude-fable-5-2`).
- Reduce hallucinations, Effort, and adaptive thinking pages in the same docs.
- Engineering posts at https://www.anthropic.com/engineering

## The direction: leaner prompts, more facts

Current Claude models do what is asked, closely, and no more. Anthropic's
2026 guidance moves toward shorter prompts that state facts and reasons,
and away from technique for its own sake. An optimiser earns its place by
supplying missing facts (goal, audience, definition of done, scope,
format), not by adding structure.

## What still works

- **Be explicit and give the reason.** Write for a capable new colleague
  with no background. A rule with its reason generalises better than a
  bare rule.
- **State scope.** Literal models stop where the wording stops. Write
  "every section, not only the first", and say when to go beyond the ask.
- **Role.** One specific line helps when a domain perspective changes the
  answer. Elaborate personas over-constrain.
- **XML tags.** Use them to separate instructions, context, examples and
  pasted material. On a short single purpose prompt they are overhead.
- **Examples.** Three to five varied examples in `<example>` tags when
  format or tone is hard to describe. Claude copies examples closely, so
  include only what should be imitated. (Anthropic's own sources differ on
  how much to lean on examples for the newest models; treat them as
  optional.)
- **Long material first.** For roughly 20k tokens and above, put documents
  at the top in `<document>` tags and the question at the end, and ask
  for the relevant quotes first.
- **Positive format instructions.** Say what to produce, not what to
  avoid. The reply tends to mirror the style of the prompt. Control length
  in the prompt; the effort setting does not reliably shorten replies.
- **Grounding.** Give permission to say "not enough information", ask for
  a citation per claim, and restrict to supplied sources when accuracy
  matters.
- **Definition of done.** For coding, data and agentic work, give a check
  that can be run and ask for the evidence.
- **Approvals.** Name the specific actions that need confirmation and the
  routine ones that do not, instead of a vague "be careful".

## Remove on sight

| Legacy habit | Why it now hurts | Replace with |
| --- | --- | --- |
| CRITICAL, MUST, ALL CAPS emphasis | Over-application and overtriggering | A plain conditional plus its reason |
| Bare "never" rules | Fable 5.2 treats them as absolute | The rule with its scope and reason |
| "Think step by step", `<thinking>` tags, "explain your reasoning" | Thinking is built in; Fable models can refuse reasoning extraction | Nothing in the prompt; suggest a higher effort setting instead |
| "Don't be lazy", "be thorough", "think hard" | Causes over-work | A stated scope and definition of done |
| "If in doubt, use the tool" | Overtriggering | "Use the tool when <condition>" |
| Prefilled assistant turn | Returns an error on Claude 4.6 and later | A format instruction, output tags or structured outputs |
| Long enumerated rule lists | Degrade output on the Claude 5 generation | A short instruction with its reason |
| Negative format rules ("no markdown") | Weaker than positive ones | "Write in flowing paragraphs" |

## Enhancement menu

Pick the five with the highest expected impact for the request. Offer one
only when its trigger applies, and state its cost.

| Enhancement | Offer when | Cost or risk |
| --- | --- | --- |
| Confirm or correct an assumption | Any marker rests on a guess that changes the result | One reply from the user |
| Name the audience and purpose | Reader or use is unstated | None if known; a guess if not |
| Grounding rules (cite each claim, allow "not found") | Sources or research are involved | Longer answer |
| Definition of done with a runnable check | Coding, data, agentic work | Needs a real test to exist |
| Tighter scope | Request could sprawl | May cut something wanted |
| Examples, two to five, tagged | Format or tone is hard to describe | Output mirrors them closely |
| Stated length and structure | Deliverable shape matters | Can truncate depth |
| Higher or lower effort setting | Hard reasoning, or speed matters | A setting, not prompt wording; more tokens and time |
| Approval boundaries and progress updates | Tool using or long running work | More output |
| XML structure | Prompt mixes instructions with pasted material | Overhead on short prompts |
| One line role | Domain lens changes the answer | Personas over-constrain |
| Split into steps | Intermediate results need inspection | More turns |
| Independent review pass | High stakes output | A second run |
| Shorten the prompt | Draft carries instructions Claude does not need | None; often the best option |

## Original versus optimised

A longer prompt is not automatically better. Anthropic reports removing
most of a production system prompt for its newest models with no measured
loss, and advises testing each addition. Be candid in the comparison: when
the original is clear and the task is simple or creative, recommend the
original.

Source report: "Claude prompt engineering practices", 13 December 2026.
