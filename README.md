# Council workflow

A workflow that makes a group of LLM agents work on one hard goal and hand over a page a busy person can finish.

- `council_spec.html`: the spec, in English. Open it in a browser.
- `council_spec_ua.html`: the same spec in Ukrainian.
- `style/style.md`: the owner's style rules. The writer agent and the cold readers read it in full.

## How to run a council

Give your agent this folder and say: "Read `council_spec.html` in full, including every folded block. Act as the orchestrator. Start with the brief."

The agent needs three abilities: start fresh agents from a prompt, read and write files in one folder, and search the web.

Version 1.0, frozen 2026-11-30.
