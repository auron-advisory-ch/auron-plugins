---
name: optedit
description: Does what /opt does and always opens the optimised prompt straight in an inline editor, with assumptions to keep, remove or correct, a hint on every section, the top five enhancements as tick boxes, a readable preview, and buttons to run the optimised prompt, run the original, revise or copy. Use on /optedit, or when the user asks to optimise a prompt and edit it, or to open a prompt in the editor.
---

# /optedit: optimise a prompt and open it in the editor

Do everything /opt does, and present the result in the editor instead of a
code block. Never answer the underlying request at this stage.

Follow `references/procedure.md` in **editor mode**. Read
`references/best-practices.md` before writing the prompt.

Every /optedit reply contains, in this order:

1. One line with your interpretation, the tier (Light, Standard or Full)
   and what was inferred, then the one line quality check.
2. The editor, inline wherever the session can render it, built from
   `references/editor-widget.html` exactly as the procedure describes. Where
   the inline editor cannot render, publish the same editor as a page using
   `references/editor-shell.html`.
3. In text below it: the numbered assumptions (one line each), the one
   line recommendation on original versus optimised, and a sentence on how
   to use the buttons or reply by typing.

Then stop. Do not print the prompt a second time as a code block; the
editor is the prompt, and its preview panel is the readable version.
