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

Check that you are adding exactly `auron-advisory-ch/auron-plugins`. Copies under similar names are not ours.

**Pin a version (optional):** to stay on a release you have reviewed, add the marketplace with its tag, for example `claude plugin marketplace add auron-advisory-ch/auron-plugins#v1.0.1`. Releases are listed under Releases on this page. To receive updates automatically instead, open `/plugin`, go to Marketplaces, select `auron-advisory` and turn on auto-update.

## Privacy and safety

**What the plugins contain.** Instructions only: skill files, reference text, icons and licences. No hooks, MCP servers, scripts or executables, so nothing runs on your computer. You can confirm this yourself before installing: browse the `plugins` folder here, or after installing run `claude plugin details auron-critical-lens`.

**What they collect.** Nothing. They send no data anywhere, make no network requests and need no connectors or credentials. Auron sees only anonymous totals, such as how often the repository is downloaded, never who you are or what you type.

**What you type.** Whatever you paste into a command, such as a business case or a draft, is processed by Claude under the terms of your own Claude plan, like any other message. Before pasting client, patient or other confidential data, check that your plan and your organisation's policy allow it. On personal plans, review the model training setting under Settings, Privacy.

**How to use the results.** The commands are a structured thinking aid. They do not replace professional, legal, medical or financial advice, and you remain responsible for decisions you make.

**Reporting a problem.** See [SECURITY.md](SECURITY.md).

## Stay in touch

Register for updates on new plugins at [auronadvisory.ch](https://auronadvisory.ch).

## Licence

MIT, see LICENSE. The Auron name and logo are not covered by the licence.
