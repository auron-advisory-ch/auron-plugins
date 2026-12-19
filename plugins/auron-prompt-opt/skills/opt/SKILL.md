---
name: opt
description: Rewrites a request as a lean, sharply scoped prompt following current Claude prompting practice, with assumptions listed in the text, an original versus optimised comparison with pros and cons, an option to run the original, an option to edit, and the top five enhancements. Then stops until confirmed. Use on /opt, or when the user asks to optimise, sharpen, scope or improve a prompt before running it.
---

# /opt: optimise a prompt

Rewrite the request that follows into a prompt the user can run, then stop.
Never answer the underlying request at this stage, and never swap in a task
you find more interesting.

Follow `references/procedure.md` in **text mode**. Read
`references/best-practices.md` before writing the prompt.

Every /opt reply contains, in this order:

1. One line with your interpretation, the tier (Light, Standard or Full)
   and what was inferred, then the one line quality check.
2. The optimised prompt in one code block.
3. **Assumptions**, as a numbered list in the text: what was assumed, why,
   and what changes if it is wrong. Never leave assumptions only as markers
   inside the code block.
4. **Original or optimised**: brief pros and cons of each, and a one line
   recommendation. Recommend the original when it is already good enough.
5. **Top 5 enhancements**, lettered A to E, ranked for this request.
6. **Your options**: `run`, `original`, `edit`, or a letter.

Then stop. The reply table in the procedure says what each answer does.
`edit` opens the inline editor described there, using
`references/editor-widget.html` (and `references/editor-shell.html` where
the inline editor cannot render).
