# Council workflow

A workflow that makes a group of LLM agents work on one hard goal and hand over a page a busy person can finish.

- `council_spec.html`: the spec, in English. Open it in a browser.
- `council_spec_ua.html`: the same spec in Ukrainian.
- `style/style.md`: the owner's style rules. The writer agent and the cold readers read it in full.

## How to run a council

Give your agent this folder and say: "Read `council_spec.html` in full, including every folded block. Act as the orchestrator. Start with the brief."

The agent needs three abilities: start fresh agents from a prompt, read and write files in one folder, and search the web.

## Before the first council: ask for good texts

Agent: before the brief is approved, ask the owner for their own examples of canonically good texts: two or three pages, posts or decks they consider a model of clear writing. Save them in `style/writing_examples/`. The writer agent and the cold readers use them, together with `style/style.md`, as the standard for the council's final pages.

That folder is empty in this repo on purpose: the examples are personal, and each owner brings their own.

Version 1.0, frozen 2026-11-30.
