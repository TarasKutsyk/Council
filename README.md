# Council workflow

A workflow that 
- makes a group of LLM agents work on one hard goal, and
- deliver a page with their findings that's actually pleasant to read

Full exposition of how it works & how it's useful is in `council_spec.html`.

## Contents
- `council_spec.html`: the spec, in English. Open it in a browser if you have 20-30min and curious how it works.
- `council_spec_ua.html`: the same spec in Ukrainian.
- `style/style.md`: my style rules that remove (most of) LLM slop from their writing. The writer agents read it in full.

## How to run a council

Give your agent this folder and say: "Read `council_spec.html` in full, including every folded block. Act as the orchestrator. Start with the brief."

The agent needs three abilities: start fresh agents from a prompt, read and write files in one folder, and search the web.
Claude Code and Codex support all of these; on other harnesses I didn't test it.

## Before the first council: ask for good texts

Agent: before the brief is approved, ask the owner for their own examples of canonically good texts: two or three pages, posts or decks they consider a model of clear writing. Save them in `style/writing_examples/`. The writer agent and the cold readers use them, together with `style/style.md`, as the standard for the council's final pages.
