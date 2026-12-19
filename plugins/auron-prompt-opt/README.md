# Auron Prompt Opt

Two commands that turn a rough request into a prompt worth running, based on
Anthropic's current guidance for Claude (reviewed 13 December 2026).

| Command | What you get |
| --- | --- |
| /opt | The optimised prompt as text, the assumptions behind it, original versus optimised with pros and cons, the top five enhancements, and four ways to continue |
| /optedit | The same, opened straight in an inline editor |

## How to use

1. Type `/opt` or `/optedit`, then your request.
2. Check the assumptions. Anything marked `[ASSUMED: ...]` is a guess, not something you said.
3. Reply with one of:
   - `run` to run the optimised prompt
   - `original` to run your request as you wrote it
   - `edit` to open the editor
   - a letter, A to E, to apply an enhancement and see the prompt again

Nothing runs until you reply.

Each reply also states the depth it chose (Light, Standard or Full, by how much is at stake) and a one line quality check for vague words, conflicting rules and anything that cannot be verified. Source material gets its own Input section, kept apart from the instructions.

## The editor

- Assumptions panel: Keep, Remove or Edit each guess.
- One box per section, each with a Hint button (hover on desktop, tap on a phone).
- Top five enhancements as tick boxes, plus a row for your own.
- Preview of the prompt as it will be sent, with assumptions highlighted.
- Buttons: Run optimised, Run original, Revise, Copy prompt.

The editor appears inline in the desktop and web app. Where it cannot be
shown inline, the same editor opens as a page and its buttons copy a
message for you to paste into the chat.

## Research report

The `docs` folder holds the research behind the plugin:

- `claude-prompt-engineering-practices.md`: the full report with sources.
- `practices-editor.html`: the same report as an interactive page. Open it in a browser to read it by section, edit it side by side with a live preview, copy it, or download the edited text.

## Keeping it current

`references/best-practices.md` holds the prompting guidance and the date it
was reviewed. To refresh it, run a research pass on Claude prompting
practices and ask for this plugin to be updated.

## Examples

1. `/opt write a project update for the steering committee on the CRM migration`
2. `/opt compare three vendors for document OCR and recommend one`
3. `/optedit draft a LinkedIn post announcing our new service`

In Claude Code the commands carry the plugin name, for example `/auron-prompt-opt:opt`.

## Install

**Claude apps (claude.ai, desktop, Cowork):** open Customize, then Plugins, then Add, then Add marketplace, and enter `auron-advisory-ch/auron-plugins`. Then add **auron-prompt-opt** from the list.

**Claude Code:**

```
claude plugin marketplace add auron-advisory-ch/auron-plugins
claude plugin install auron-prompt-opt@auron-advisory
```

## Privacy

This plugin contains instructions only. It runs no scripts, sends no data anywhere, and needs no connectors or credentials.

## Support and licence

Questions and problems: open an issue at https://github.com/auron-advisory-ch/auron-plugins or write to contact@auronadvisory.ch. Released under the MIT licence, see LICENSE. The Auron name and logo are not covered by the licence.

Made by [Auron Advisory](https://auronadvisory.ch), Zug, Switzerland.
