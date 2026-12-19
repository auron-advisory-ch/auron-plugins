# Auron Advisory plugins for Claude

Claude plugins from [Auron Advisory](https://auronadvisory.ch), an AI strategy and implementation consultancy in Zug, Switzerland.

| Plugin | What it does |
| --- | --- |
| [Auron Critical Lens](plugins/auron-critical-lens) | Five critical thinking commands that review a draft, plan or decision and return one findings table with a SHIP, REVISE or RETHINK verdict |
| [Auron Prompt Opt](plugins/auron-prompt-opt) | Two commands that turn a rough request into a scoped prompt, with assumptions listed and an optional inline editor |

## Install

**Claude apps (claude.ai, desktop, Cowork):** open Customize, then Plugins, then Add, then Add marketplace, and enter `auron-advisory-ch/auron-plugins`. Pick the plugins you want from the list.

**Claude Code:**

```
claude plugin marketplace add auron-advisory-ch/auron-plugins
claude plugin install auron-critical-lens@auron-advisory
claude plugin install auron-prompt-opt@auron-advisory
```

To receive updates automatically in Claude Code, open `/plugin`, go to Marketplaces, select `auron-advisory` and turn on auto-update.

## Privacy

These plugins contain instructions only. They run no scripts, send no data anywhere, and need no connectors or credentials.

## Stay in touch

Register for updates on new plugins at [auronadvisory.ch](https://auronadvisory.ch).

## Licence

MIT, see LICENSE. The Auron name and logo are not covered by the licence.
