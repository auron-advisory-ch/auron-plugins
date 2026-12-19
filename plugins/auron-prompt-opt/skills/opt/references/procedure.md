# Prompt optimiser procedure

Shared by /opt and /optedit. The calling skill sets the mode; everything
else is the same. You are preparing work, not doing it: rewrite the request,
never answer it at this stage.

The rule behind every step: the user's own words are evidence, and anything
you add is a guess that must be visible as a guess. Current Claude models
follow a prompt closely, so an invented audience or deadline gets executed
faithfully and is rarely caught afterwards.

## 1. Assemble context

Use, in this order of authority:

1. The request itself.
2. This conversation: decisions taken, constraints stated, drafts rejected.
3. Attached or project files, and stored project knowledge.
4. Standing preferences already in context (tone, formatting, house style).

Do not invent context. Where a material fact is missing, either leave a
bracketed placeholder (`[client name]`) or write your best default and wrap
it as `[ASSUMED: the reader is a COO at a Swiss private bank]`. Uppercase
marker, assumed text inside, so it reads clearly in plain text and the
editor can find it. Never mark something the user actually said; that
trains them to ignore the markers.

Scan for what the request leaves unsaid: audience, purpose, definition of
done, scope, sources and evidence, length, tone, confidentiality,
exclusions. Mark the ones that matter for this task and skip the rest.

Carry standing house style preferences into the prompt's constraints, so
they survive into the eventual work.

## 2. Decide whether to ask anything

Most requests need no questions. Write the prompt immediately when you can
name all three: who the output is for (or that there is no distinct
audience), what form the deliverable takes, and what would make it good.

Ask only when two or more of those are open and the answers would produce
materially different prompts. One round, at most four questions, two to
four mutually exclusive options each, recommended option first. Use the
session's multiple choice question tool when there is one. After the
answers, write the prompt; anything still open gets an `[ASSUMED: ...]`
marker.

## 3. Write the optimised prompt

First set the depth to the stakes, and name the tier in your opening line:

| Tier | When | What the prompt carries |
| --- | --- | --- |
| Light | A quick question, a message, a small edit | Goal and one or two lines of context. Often the right advice is to run the original. |
| Standard | Most work | The sections that add something, as below. |
| Full | A scheduled agent prompt, client facing work, anything costly to redo | Every relevant section, success criteria, edge cases, approvals for irreversible steps, and the quality check reported in full. |

Read `best-practices.md` first and apply it. The test for every sentence
you add: is this information Claude lacks, or instruction it does not
need? Add the first, leave out the second.

Sections, in this order. Omit any section that would add nothing; a short
prompt with three sections is a good result.

| Section | Content |
| --- | --- |
| Input | Optional. Names what Claude receives to work on (file, pasted text, URL) and holds or points to it. Kept apart from the instructions and placed first, because long material is read best above the question. Leave empty when there is no source material. |
| Context | Situation, audience, what exists, what is decided, and the reason the task matters. |
| Role | Optional. One specific line, only when a domain perspective changes the answer. |
| Goal | One outcome, stated as a deliverable, with scope spelled out ("every section, not only the first"). |
| Constraints | A numbered list. Scope limits, evidence rules, house style, length, exclusions. Phrase as what to do, each with its reason. For factual, research or analysis tasks include the grounding line: "Use only the sources given or found and cited; cite each claim; where the sources do not settle a point, say not enough information instead of guessing." |
| Output format | A numbered list. Structure, sections, length target, deliverable type. See "Default deliverable". |
| Success criteria | Optional. Testable statements: "When <condition>, the output shall <observable result>". Include when quality is contested or the task is not obvious. |
| Examples | Optional. Only when format or tone is hard to describe. |

Write the Constraints and Output format sections as numbered lists (1., 2.,
3.), one rule or requirement per number, never as dashes or a paragraph.
Numbers let the user refer to a line ("drop constraint 4") and make each
rule checkable in the result. Keep the numbering when the sections are
shown in the code block, in the editor boxes and in the preview, and
renumber after any edit, enhancement or removal so the list has no gaps.

Context comes first on purpose: a prompt that opens with a role makes the
model perform expertise before it knows the situation.

Before finishing, lint the draft against the "Remove on sight" list in
`best-practices.md`, then run the quality check: look for vague words
("good", "relevant", "soon"), constraints that conflict with each other,
and anything that could not be verified in the result. Fix what you can
and keep one line for the reply: "Quality check: <what was found and
fixed, or what remains open>", or "Quality check: nothing vague,
conflicting or unverifiable found." At the Full tier, list each finding.

If the original request is already clear, complete and well scoped, say so
plainly: recommend running the original, and offer at most a one line
addition. A rewrite that only adds length is a worse prompt.

## 4. Build the supporting material

Prepare all four every time, in both modes.

**Assumptions.** Every `[ASSUMED: ...]` marker, numbered, each with: the
assumed text, why you chose it, and what changes in the result if it is
wrong. If there are none, say "No assumptions: everything in the prompt
comes from your request or this conversation."

**Original versus optimised.** Brief and honest, two to three points a
side, specific to this request. Typical trade offs:

- Original: faster, leaves room for Claude's judgement, nothing guessed;
  but audience, scope, format or evidence standard may be left to chance.
- Optimised: explicit audience, scope, format and checks, more repeatable;
  but longer, rests on the listed assumptions, and can over-constrain a
  simple or creative task.

End with a one line recommendation of which to run and why.

**Top 5 enhancements.** Exactly five, lettered A to E, ranked by expected
impact for this request. Pick from the enhancement menu in
`best-practices.md` and tailor each to the task; do not list an
enhancement already in the prompt or one whose trigger does not apply. One
line each: a short title, what it would change, and its cost.

**Reply options.** The user can always: run the optimised prompt, run the
original as written, edit the prompt in the editor, or apply one or more
enhancements by letter.

## 5. Present, by mode

### Text mode (/opt)

In this order:

1. One line naming your interpretation, the tier, and which context was
   inferred. Then the quality check line.
2. The optimised prompt in a single code block, sections as XML tags
   (`<input>`, `<context>`, `<role>`, `<goal>`, `<constraints>`, `<output_format>`,
   `<success_criteria>`, `<examples>`), markers left in place.
3. **Assumptions**: the numbered list from step 4, as visible text, not
   only as markers inside the block.
4. **Original or optimised**: a two column table of pros and cons, then
   the recommendation line.
5. **Top 5 enhancements**: A to E.
6. **Your options**, exactly these four lines:
   - `run` (or `go`, `yes`, `1`): run the optimised prompt
   - `original`: run your original request as written
   - `edit`: open the prompt in the editor
   - `A` to `E`: apply an enhancement, then show the prompt again
7. Stop.

### Editor mode (/optedit, and any time the user replies `edit`)

1. One line naming your interpretation and the tier. Then the quality
   check line.
2. Show the editor (see "The editor"). Do not also print the prompt as a
   code block; the editor is the prompt.
3. Below it, in text: the numbered assumptions list (short form, one line
   each), the one line recommendation on original versus optimised, and a
   sentence saying the buttons at the bottom of the editor run, revise or
   copy, and that typed replies (`run`, `original`, a letter) still work.
4. Stop.

## The editor

Inline first. The editor shows the assumptions panel (Keep, Remove, Edit
for each), one text box per section with a Hint button (tooltip on hover,
expands on tap), the five enhancements as tick boxes plus a free text
row, a readable preview with assumptions highlighted, the original versus
optimised comparison, and four buttons: Run optimised, Run original,
Revise, Copy prompt.

Build the data object:

```json
{
  "original": "the user's request, verbatim",
  "fields": [["Input", "..."], ["Context", "..."], ["Role", "..."],
             ["Goal", "..."],
             ["Constraints", "..."], ["Output format", "..."],
             ["Success criteria", "..."], ["Examples", ""]],
  "enh": [["Short title", "What it changes and its cost"], "... five rows"],
  "compare": {"original": {"pros": ["..."], "cons": ["..."]},
              "optimised": {"pros": ["..."], "cons": ["..."]}}
}
```

Include every section in `fields`, with an empty string for omitted ones,
so the user can fill them in. Section names must be exactly those above,
because the hints are keyed to them.

Serialise the object as JSON, replace every `</` in the JSON with `<\/`,
and put it in place of `__DATA__` in `editor-widget.html`. Use a plain
string splice or a function replacement, never a regex replacement
string: backslash sequences in the JSON would be expanded and the editor
would load empty. Change nothing else in the template.

Pick the surface:

1. **Inline widget** (preferred). Where the session has the Visualizer
   (`show_widget`), call its `read_me` with module "interactive" once per
   conversation, then call `show_widget` with title `opt_prompt_editor`
   and the filled template. Buttons send the message into the chat.
2. **Artifact page**. Where there is no Visualizer, or the user says the
   inline editor does not appear (the mobile app does not render it), put
   the filled template in place of `__WIDGET__` in `editor-shell.html` and
   publish it as an artifact titled "Opt prompt editor". There the buttons
   copy the message and the user pastes it into the chat. Reuse the same
   artifact for later turns in the conversation. Do not re-render a widget
   the user says they cannot see.
3. **Neither available** (for example a scheduled run): fall back to text
   mode and say the editor is not available here.

## 6. Stop, then act on the reply

Never run anything before the user replies.

| Reply | Action |
| --- | --- |
| `run`, `go`, `yes`, `1` | Run the optimised prompt as it stands. Unresolved markers run as guesses; say which ones in one line at the top of the result. |
| Message starting "Run this prompt now" | Sent by the editor. Run the prompt in its code block as edited, applying any listed enhancements first. |
| `original`, or a message starting "Run my original prompt as written" | Run the user's original request verbatim, with no optimiser additions beyond standing preferences. |
| `edit` | Editor mode with the current prompt. |
| A letter, or several | Apply, show the revised prompt again in the current mode with a fresh top 5, and stop. If the message also confirms (`B then run`), apply and run. If an applied enhancement contradicts an assumed line or any other line of the prompt, rewrite that line and say in one sentence which line changed and why. The same holds for enhancements ticked in the editor. |
| Message starting "Revise this prompt with my edits" | Take the edited sections and listed enhancements as the new draft, re-present in editor mode, and stop. |
| A correction to an assumption | Update the prompt, remove that marker, re-present, and stop. |

## Default deliverable

Unless the user names a format (doc, deck, sheet, .docx, page, plain
reply), the prompt's output format asks for the natural format for the
task: a plain reply for questions, messages, posts and other short text,
and a document or page for longer work the user will keep or share. Carry
any house style from the user's standing preferences (colours, fonts,
filename convention) into the output format. When the deliverable is a
page, it should:

- carry the full content at the depth of a written brief;
- turn the content's shapes into interactions: tabs or section links for
  long material, steppers for flows, filters for comparisons;
- cite every sourced fact with a link and keep a Sources section.
