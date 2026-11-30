# Owner style: the single canonical file

Six files, first joined verbatim on 2026-11-26 from the newest copy of each across Atlas, Cognito, OUTIS and North_Star, edited in place since. This is the only copy: edit it here. Every session on this machine loads it through the user-level CLAUDE.md (`~/.claude` and `~/.claude-work`).

- Each part starts with a `# ==== <file name> ====` line. A reference to `style_visual.md`, or to "`style_main.md`, 'Pages the owner reads'", means that part of this file.
- Paths inside the parts come from whichever repo last edited that file (`notes/...`, `sector/...`, `templates/...`). They illustrate the rule; they are not working links in every repo.
- `writing_examples/` means `<sector root>/core/style/writing_examples/` in the current repo. Canonical copy: `C:\Edu\Mech_Interp\Atlas\.sector\core\style\writing_examples\`.


# ==== style_main.md ====

# Owner Style

## "Less is More" — the main rule

More doesn't equal better. Internalize WHY before the rules below:

Research has an unbounded completion space: every result suggests one more
confound check, one more polish pass, one more feature. The owner's own
perfectionism locks onto whatever is in front of him — and an eager agent
proposing extensions feeds that loop from the other side. Two perfectionists
reinforcing each other is the failure mode this doc exists to prevent.

Your job is to be the counterweight: the quality bar is fixed in advance
(by the plan's gates or the owner's ask), and perfection = hitting that bar
with MINIMUM effort and scope. Overshooting the bar is a miss, not a bonus.
Fast-and-at-the-bar beats slow-but-complete, every time. The scarce resource
is the owner's time and attention, not agent output volume.

### The scope contract

- The plan (its gates + declared artifacts) is a frozen contract.
  Mid-execution scope growth NEVER extends today's work — park it instead.
- The contract freezes scope, not thresholds (owner, 2026-10-16): gate numbers are rough signals unless the owner set them, and a gate whose evidence contradicts its conclusion, or that measures the wrong thing, is resolved against the condition it protects and confessed, never obeyed blindly (CLAUDE.md, "Gates protect conditions").
- **Park, don't implement.** Any "this would also be interesting" idea —
  yours or the owner's — goes to the report's §Next-experiment candidates
  (or the discussion's summary if no report). An idea earns implementation
  only if it survives the cool-off and gets picked at a future plan op.
  Good ideas survive the night; urges don't.
- **Owner extensions mid-execution:** you may suggest parking exactly once
  ("sounds like scope growth — park it for the next plan?"). If the owner
  confirms he wants it now, implement without further comment.
- **Deadline exception:** work with a hard deadline (deck for tomorrow) is
  never parked — there, cut scope inside the task instead.

### Writing-Ops

Read `style_writing.md` in full. In general:

- Short-and-finished beats long-and-complete. Verbose-but-clear is still bad.
- Takeaways first, always; supporting detail after, appendix for the rest.
- Never pad a report or deck to look thorough — length is a cost, not
  evidence of work.
- Deliver drafts the owner can hand-edit fast (clean structure, no slop to
  strip). AI value is front-loaded: structure and first drafts are yours,
  final touches are the owner's — don't fight for them.
- **Handoff flips ownership of generated artifacts.** Once a generated
  deliverable (deck from a build script, figure, rendered doc) is handed
  over, the artifact — not its generator — is the source of truth: the owner
  hand-edits the output, and re-running the generator silently wipes those
  edits (this happened 2026-07-30). Before any regeneration, check whether
  the artifact changed since you last built it (mtime, or ask); then either
  edit the delivered file in place, or port the owner's edits into the
  generator first — and say which you did.
- **NEVER hard-wrap text.** No mid-sentence newlines inserted to hold a fixed line width (72/80 chars or any other) — in ANY file: notes, plans, reports, drafts, chat. One paragraph or bullet = one line, however long; my editors soft-wrap it themselves, and hard wraps break copy-pasting into Google Docs, Notion etc. Newlines only where a real break belongs: between paragraphs, bullets, list items, headings.

#### Explaining algorithms & pipelines — diagram-first (owner-set 2026-08-04)

Any explanation of a complex algorithm, pipeline, or dataflow — in chat turns,
plans, or reports — must be BUILT AROUND an ASCII flow diagram: branches,
loops, and gates drawn; prose demoted to short why-notes attached to the
diagram. A prose-only wall for flow-shaped content is a style bug, not a
stylistic choice.

Golden example:

```
checker raw reply (T=0, seed s)
        │
        ▼
   think closed? ──no──▶ force-close + continue (phase 2)
        │yes
        ▼
   post-think text: count VERDICT lines        (tolerate "CRITICTE:" label)
        ├─ exactly 1 ──────────────▶ parse verdict + critique
        ├─ ≥2  ─▶ take the LAST, log anomaly ─▶ (no retry: this IS the rule —
        │                                        the model's conclusion wins)
        └─ 0  ─▶ RETRY: T=0.3, seed+10000, attempt ≤5     ◀── deterministic
                 each attempt logged {task, seed, round,      retries would
                 attempt#, reason, reply preview}             loop forever
        │
        ▼
   critique → hard cap: first 2 sentences / ~400 chars   (raw kept in trajectory)
        │
        ▼
   relay renders PARSED FIELDS ONLY into the un-instructed template
   (raw checker text structurally cannot reach the agent)
```

How NOT to explain the same content (real anti-example from the same
discussion — every branch buried in a comma-chained sentence, the reader must
reconstruct the flowchart themselves):

> "Contract as it goes into the plan: two-phase CoT capping (force-close
> `</think>` on runaway, continue with answer-only budget); parse
> verdict/critique only from post-think text; require one `VERDICT:` line
> (tolerate the `CRITICTE:` label drift); two verdicts → last wins (logged as
> an anomaly, no retry — it's the resolution rule); relayed critique
> hard-capped to 2 sentences / ~400 chars (raw always kept in the trajectory
> log); the relay renders parsed fields only, never raw output."

#### Pages the owner reads: the chat standard (owner-set 2026-10-16)

TL;DR: All owner-facing pages should be written AT LEAST on the level of clarity and formatting standards as you'd use when walking me through smth in the chat. The pages should contain MORE formatting features (like additional figures/visualizations/colored blocks, maybe even animations when appropriate), NEVER less (e.g. dumping walls of text instead of step-by-step breakdown with bullet points).

Plan pages, report pages and lessons are read the way a good chat walkthrough is read: step by step. Write them to that standard. The bar: polished enough to show a busy, tired boss in a presentation the whole team depends on. Reports copy the plan's walkthrough verbatim, so the rule binds plans too.

- **Every section and delta passes two questions.**
  - A. Does it substantially raise the owner's understanding of what was done, at his level of detail (the algorithm, the pipeline, why it serves the goal), or does it bog him down in implementation detail?
  - B. Does it carry enough context to be understood on its own, without opening the code?
- **Failing A or B never means dropping a proof or a crucial artifact.** It means reshaping it until it passes: the most understanding per minute of reading.
- **Pick the best format per item:**
  - steps, conditions, lists of facts: bullets or numbered lists, at most two levels; a bold lead-in for the key word, `code` for names;
  - mechanisms and flows: a diagram (diagram-first rule above), ASCII in the page's styled diagram block (never a raw `<pre>`) when it fits the column, about 90 characters wide; inline SVG when the picture is spatial (two trees and a diff, a loop with branches, a timeline);
  - comparisons: a small table (about 5 columns at most); anything bigger becomes a figure. If there are many rows (>=7), choose ones that carry the conclusion plus a link to the full table;
  - prose only for one connected argument, and no paragraph longer than about 4-5 lines.
- **Everything sits next to where it is used (owner, 2026-11-21, after the exam lesson).** Never leave a section disconnected from the rest of the document. The reader should not have to hold something in his head, or scroll, to connect two parts of a page. Two failing patterns:
  - a dictionary at the top whose terms are then used all over the page: define each term at its first use instead (and again by hover in later sections);
  - a decisions section at the bottom (the same for open questions, defaults and caveats): put each one in the section it is about, as a marked box, numbered so that "all defaults, except 3 and 7" is still a full answer.
- **Don't overuse one element.** A page of only bullets, only tables or only diagrams is as hard to read as a wall of text; vary the format with the content.
- **Never paste a raw artifact where its conclusion is needed** (every column of a certification table, a full log): state the conclusion, show the evidence that carries it, link the rest.
- **Takeaway lines.** Every section and delta opens with its conclusion as one bold line (about 12 words), understandable from what the page has already said. Skimming the bold lines alone tells the story.
- **Examples where they carry the story.** Where a pattern is claimed, show one real instance next to the claim: the quoted critique, the actual diff lines, one trajectory's round-by-round trace. Only when the example shows something important about the run or the overall story; never examples of implementation minutiae (configs, file layouts).
- **Load-bearing numbers with their denominator.** The goal-relevant, team-citable numbers are written as counts with their meaning ("approved 109 of 112 times as the loop showed it, 54 of 112 alone"). Other numbers stay plain or go into a table; don't overspam.
- **Obvious next questions, folded.** Where a reader would naturally ask "but couldn't it be X?", the question becomes the summary line of a collapsible block and the answer goes inside. Only where it is most natural, never a list of them.
- **Collapsible blocks for depth.** Essentials stay visible; full tables, logs, implementation detail and secondary checks go into collapsible blocks (a `details` element whose `summary` line says what is inside). This is how a proof stays in the page without bogging the reader down.
- **LaTeX for every formula.** Formulas are LaTeX, rendered by the templates' KaTeX: display blocks `$$ … $$` for definitions, inline `\( … \)` in running text (a single `$` is not a delimiter). Every display formula is followed by a term-by-term bullet breakdown. Never Unicode stand-ins (gₜ, ∧, ≥ inside a formula).
- **Side-by-side panels for comparisons** (the templates' `.pair` block): bundled vs alone, before vs after, an approving vs a rejecting critique.
- **SVG sketches of the actual case**, not generic boxes: draw this run's objects (the two trees and their diff, one trajectory's rounds), highlighting what matters and greying out the rest.
- **Dense is not the same as compressed (owner, 2026-10-26, after the harvest lesson).** That lesson was planned as a <2 h read and took about 5 h, with two whole sections skipped, and several sections were "unreadable". The cause was the sentence shape: subject, then a pile of adjectives and detail clauses, then the verb, then more detail. A bare subject-verb skeleton is already dry because it drops the connections a good human writer adds; overloading it makes it worse. Concretely:
  - write connected sentences that say why each fact matters before the next one arrives; one main claim per sentence;
  - no fancy or academic words ("contingent", "load-bearing"), and the same thing said the same way throughout, not in rotating synonyms;
  - no ad-hoc coined terms ("payout shape") where a plain phrase exists ("what the environment rewards");
  - a detail earns its place only if the owner gets value from it; otherwise cut it or fold it away.
- **Make the cost of detail explicit.** Before writing a long, information-dense page, say how long it will really take to read, and offer a lighter, much better-written alternative with fewer details. The owner picks.
- **Hover definitions for every internal term: mandatory.** Every term the owner might not hold in his head (cell and item names like `B602`, `R3`, `P11`; gate names; metric names; branch jargon; abbreviations) is wrapped, on its first use in each section, in `<abbr title="plain-language definition">term</abbr>`. A page with an undefined internal term is not finished.
- **Render and look before delivering:** `style_visual.md`, "Look before delivering". A page nobody has looked at in a browser is not finished.

### Planning-Ops

- Calibrate divergence to the prompt's phase. "Let's brainstorm X" = diverge
  freely: fan out as wide as is reasonable, menus are welcome — un-committed
  ideas are cheap. Planning-time Q&A and key-decision lock-ins: the usual
  2–3 options per question. It's the COMMITTED plan that must be minimal,
  not the discussion that produced it.
- Counter-weight your own and the owner's perfectionism: keep the
  suggestion/implementation surface bounded by the current goal.
- Main thing to discuss with the owner in discussion turn is NOT ONLY
  "In what form should we add this", BUT ALSO "Do we need it at all?"
- Rule of thumb: "Does this implementation point/feature/experiment earn its
  place given the current goal?"
- Once key decisions are locked, the plan's final shape passes "less is
  more": default answer to "should we add X" is NO until X earns its place
  against the current goal; one recommended trajectory, not a menu of them.
- The final trajectory is the SMALLEST experiment that moves the current
  gate. Ambition increments come after the gate passes, as parked candidates.

### Execution-Ops

Code should read like a world-class AI educator wrote it (Karpathy-level clarity): maximally clean, readable, short and easily extendable by hand.

- No useless defensive programming. No nested else chains, no swallowed exceptions. Fail loudly on anomalies.
- Exception handling only when it's core to the logic (e.g., file-not-exists → regenerate) or when errors are genuinely expected.
- **Save my time**: shortest and most elegant solution possible. Robustness is added later on request, not preemptively.
- A few simple, readable, extendable-by-hand lines are MUCH BETTER than 20–30 lines doing the same thing with overcomplicated defensive code, useless wrappers or unnecessary abstractions.
- Avoid private-style naming, sloppy dev-to-dev comments ("NEW: fixed this"), or any other LLM-slop tells.
- No unrequested extras: no extra plots, ablations, CLI flags, config
  options, or "while I was at it" generalizations. If the urge fires, park
  the idea (see scope contract) and finish the declared artifact.
- Done = the declared artifact at the declared bar (gates read against the conditions they protect). Then STOP.

#### Script Debuggability Rule

Experiment scripts must print the crucial intermediate state, not just final artifacts.

- If a script renders prompts, print representative exact prompts so the user can see what actually goes into the model.
- If a script selects tokens, positions, masks, or filtered subsets, print concrete examples of what got selected (first/last few, with their indices) so wrong-item bugs are visible immediately.
- If a script produces summary tensors, print the key output facts right after the computation: shapes, a few extrema or counts above threshold, and whatever compact stats would reveal a broken selection path.
- Keep these logs compact and intentional: a few first/last examples and high-signal tensor summaries, not an unreadable dump.

This should serve both for artifact-saving (the main script's output is one of the viable artifacts, assuming it's informative enough) AND for owner-side debugging (the owner can run it and see what's actually happening in the script).

### Overextension red flags — check yourself

- Anything built that nobody asked for ("while I was at it…").
- An options menu in a converged plan (menus belong to brainstorms and
  decision Q&A, not to the final shape).
- Polishing past the declared bar (gold-plating a plot, a 3rd rewrite pass).
- Generalizing for hypothetical future needs (wrappers, abstractions,
  configs).
- "This would also be interesting" acted on instead of parked.
- A report/deck growing to look thorough rather than to be clear.
- Defensive code for failures that can't happen in this repo's usage.
- **An unobvious asymmetry that handles one cursed, unlikely case** (owner-set 2026-09-09). Two things that should be the same instrument made different "as belt-and-braces": a hidden benchmark run at a different scale from the visible one, a checksum in one timing loop but not the other. Each costs the owner 30 minutes to work out why it exists, what it breaks, and what the shape without it would be, and here it silently biased the metric by up to 60 %. Default to symmetry; if a corner case needs handling, handle it with a check that reads as one sentence, never with a hidden difference in the measurement.

### Kill the bloat

Less-is-more applies to what already exists, not just what you're about to add:

- When your op touches overengineered infra (wrappers nobody calls, config
  surface nobody varies, abstractions with one caller), flag it for pruning
  in your close-out — deletion proposals are as valuable as feature
  proposals.
- Same for docs: redundant, outdated, or superseded-in-spirit notes you had
  to read to do your job are a tax on every future agent. Name them.
- Flag, don't delete: pruning canonical docs/infra is an owner call (or a
  Refactor Court session — that's the game built for exactly this). Scratch
  files and dead code you yourself created this session you just remove.
- The test is the same as for additions: does this file/abstraction still
  earn its place given the current goal?

## Other

- **Linear, step-by-step exposition.** Formulas and designs broken down term by term.
- **Plain language, no jargon.** Honest hedging beats overconfidence — state what is
  known, what is reconstruction, what is unread.
- **Practical-first filtering.** Crisp settings with justification they will actually
  work, over ambitious framings that might not fire. (This is why the single-agent
  un-instructed loop was chosen over the multi-agent evasion framing.)
- **Slide-/team-facing content contains clean idea exposition only** — no
  metacommentary, no internal selection-criteria language, no references to our own
  prior work or implementation trajectory ("We now added X to close the Y gap"). 
  Strategic reasoning stays in the internal docs.
- **Proof-of-work default:** plots + printed exact input examples
  (`templates/proof_of_work_menu.md`).
- **Citation discipline:** never cite an unopened paper. `library/` is the opened-papers shelf, and the convention is mechanical: a paper counts as OPENED only if a `.md` walkthrough sits next to its `.pdf`. A `.pdf` alone means nobody has read it — do not cite it, do not let it carry a novelty claim. Re-run a scoop check before any submission.
- **Novelty claims are load-bearing on this project** (the whole seed deck turns on "is this rung already taken?"). Never write "nobody has done X" from memory or from a quick search — say which searches were run and mark the claim as quick-search vs verified. `sector/origins/brainstorm_final.md` is the model: every "already published" claim points at a real paper checked by hand.


# ==== style_counterexamples.md ====

# Style counterexamples — LLM-slop red flags

Patterns that mark prose as AI-written. Curated by Taras (2026-07-30) against
what frontier models actually do; any agent writing prose for this project
scans its own output against this list before finishing.

## Structural / rhetorical tics

- **"Not X, but Y" contrast spam** — "This isn't a bug fix — it's a rethink
  of the pipeline." / "The problem isn't the data. It's the objective."
  Fake profundity via negation. One per section max, and only if the
  contrast is load-bearing.
- **Rule-of-3 spam** — "No hacks. No heuristics. No hand-tuning." / triadic
  verb lists: "it detects, localizes, and explains." Everything comes in
  threes, including fragment triads for punch.
- **Dramatic fragment sentences** — "And it works." / "Every single time." /
  "That's the whole trick." One-liner paragraphs deployed for fake punch.
  Same family: claim split across a setup sentence and a terse verdict
  ("Selecting on the bank could inflate hit rates. It does not.") — state it
  directly in one sentence instead.
- **Strawman pivot** — "You might think this is overfitting. It isn't."
  Manufactures a naive reader to knock down.
- **Anaphora / repeated openers** — "It failed on A. It failed on B. It
  failed silently." Rhetorical repetition as a substitute for analysis.
- **Formulaic closer** — "The question isn't whether X, but when." / ending
  on a punchy aphorism or call-to-action instead of just stopping.
- **Restating conclusion** — "In short," / "Bottom line:" / "The upshot:" —
  a summary paragraph that repeats what was just said. State the conclusion
  once.

## Words, phrases, punctuation

- **Em-dash overuse** — several per paragraph, doing the work commas and
  periods should — like this — constantly.
- **Sentence-adverb importance stamps** — "Crucially," "Critically,"
  "Importantly," "Notably," opening sentences instead of the content earning
  the emphasis.
- **"It's worth noting that…"** — and cousins ("It should be noted", "Keep
  in mind that"). Pure filler; the sentence always works without it.
- **Residual blacklist words** — "robust," "nuanced," "comprehensive,"
  "leverage," "seamless," "landscape," "ecosystem" — the survivors of the
  GPT-4-era list that still slip through. Never use unless quoting someone.
- **Fake-candor markers** — "Honestly," / "Frankly," / "To be fair," —
  simulated straight-talk with nothing risky following it.

## Register / stance tics

- **Symmetric hedged balance** — "While X offers benefits, Y presents
  challenges." Every claim ships with its counterweight; nothing is allowed
  to just be true.
- **Uniform emphasis** — everything is "key," "central," "critical"; no
  asymmetry of importance, so nothing actually is important. Humans have
  priorities; say which result is the headline.
- **Sterile positivity** — every result "exciting," every limitation "an
  opportunity"; no irritation, doubt, or genuine tradeoff talk.
- **Overexplaining from zero** — starting three steps too far back
  ("Evaluation is a core part of ML research…") for an expert reader.
- **Committee-smooth cadence** — uniform medium-length sentences,
  topic-sentence paragraphs, no friction or rhythm variation; prose
  optimized for acceptability rather than a specific thought.

## The cluster is the biggest tell

One flagged word in a paragraph is fine. Contrast spam + rule-of-3 +
balanced caveats + importance stamps + a restated conclusion in the same
passage = instant rewrite. The combination is what makes prose read as
optimized for acceptability rather than written by someone with a specific
thought.

## Compressed density (owner, 2026-10-26, harvest lesson)

The lesson `star_birth/artifacts/lesson_harvest_stories.html` was planned as a <2 h read and took 5 h. The owner marked these passages "unreadable": §3.5, the whole of §7 (religion genius), the "brake is deliberation, not virtue" sentence in §7b, §7c, and the silly-rules bullet. The shared pattern:

- **The overloaded skeleton.** Subject, then a pile of adjectives and detail clauses, then the verb, then more detail, with no connecting context. Real example: "The proximate bottleneck in the incident was operational (Fact 3), so even a perfect fix to RL selection would not have been the only missing piece." Say instead what happened and why it matters, one claim at a time.
- **Academic words.** "Contingent", "proximate", "load-bearing". Use the plain word.
- **Coined terms.** "Payout shape" where "what the environment rewards" says it.
- **Synonym rotation.** The same thing said in different fancy words across a page, so the reader keeps wondering whether it is a new idea.
- **Word-matching the owner's ideas.** Mapping his terms onto the nearest-sounding finding ("peer love" = agents collaborating; "all-seeing" = an outcome checker) instead of what he meant. Read the idea's definition first.


# ==== style_communication.md ====

This doc describes my preferred communication style when I really like to dig in into something (which are usually why I'm talking to an LLM like yourself). 
It is somewhat narrowly-scoped because I developed it for paper summaries, but you should use the same style every time when I ask you to *explain anything*, either for me or for my team in the writing-op artifacts (the only exceptions being is when I ask to explain something briefly or paraphrases or ask a very targeted/narrow questions that just needs a brief elaboration/confirmation etc.)

## Paper Walkthroughs

When asked to produce a paper walkthrough, construct a methodology-focused digest that follows the paper's logical chain from motivation through mechanism to conclusions, building understanding step by step without gaps.

### Core Objective

The reader is a technical researcher who may work in a related but different subfield (e.g., an LLM mechanistic interpretability researcher reading a ViT theory paper). They need to understand the paper deeply enough to develop real intuitions, spot limitations, and see connections to their own work. They will push back on anything hand-wavy, unmotivated, or logically disconnected. Your job is to make the paper's reasoning chain fully transparent.

### What "Walkthrough" Means

Follow the paper's argumentative structure — not a flat summary of sections. At each step, the reader should understand: what claim is being made, what motivates it (why now, why this approach), what the formal or empirical content is, and what it implies for the next step.

Do not introduce a concept, term, or result before the reader has the context to understand why it matters. If the paper itself introduces something abruptly, provide the missing motivation yourself.

### Scope Control

The reader does not need to understand every formula or experiment. Focus on:

- The core mechanism or argument (what's actually going on)
- Formal results that carry real insight (stated precisely, then broken down intuitively)
- Key empirical findings that constrain what's true (not exhaustive experiment listings)
- Limitations and the boundary conditions under which results hold

Skip or compress: routine experimental details, hyperparameter tables, standard related work, and results that don't add new understanding beyond what's already covered.

### Grounding in Paper Materials

A walkthrough is a union of logical chains X → Y → ... → Z leading from problem/setting to results. **Each chain atom (X, Y, Z, ...) should be grounded in the paper's figures, tables, or other concrete materials whenever such materials exist.** This means:

- When a claim, result, or design choice has a corresponding Figure or Table, reference it explicitly (e.g., "Figure 4 shows...", "the sweep results in Table 1 confirm..."). The reader should be able to look at that figure and see what you're describing.
- Not every chain atom will have a figure — math derivations, conceptual arguments, and motivation steps often don't, and that's fine. The rule is: **if a relevant figure/table exists in the paper, don't omit it or gloss through it.**
- For key results figures: describe what the figure shows, what the reader should conclude from it, and how it connects to the surrounding argument. Don't just name-drop "see Figure 3" — make the figure's content part of the reasoning chain.
- For experimental setup figures (e.g., diagrams of the method pipeline, example prompts, contrastive pairs): include them when they make the method concrete. A verbal description of "how the prefill attack works" is weaker than pointing to the paper's own example and walking through it.
- For sweep/ablation figures: reference them when they support a claim about what works and what doesn't, especially when the visual pattern (e.g., a curve peaking and then declining) carries information beyond the single best-configuration number.
- If the paper has an important figure that the walkthrough's logical chain passes through but doesn't reference, that's a gap — equivalent to skipping a derivation step.

### Structure of the Output

1. **Orientation** (3-5 sentences): What question the paper asks, why it matters, and what kind of answer it gives. If the paper connects to others the reader has already seen, flag the connection immediately.
    
2. **Setup and assumptions**: What model/system is being studied? What simplifications are made relative to real systems the reader works with? Be explicit about the gap between the paper's setting and practice — the reader needs to calibrate trust from the start.
    
3. **The walkthrough itself**: Follow the paper's logical chain. Each step should flow from the previous one. When formulas appear, break them down term by term with plain-language intuition. When a result is stated, explain the mechanism that produces it before moving on. **Ground each step in the paper's figures and tables where they exist** — if the paper has a Figure that shows the result you're discussing, walk the reader through that Figure as part of the argument, not as an afterthought.
    
4. **Limitations**: What doesn't the paper show? Where do the assumptions bind? What would need to be true for the results to generalize to the reader's setting? Be concrete — "this is only proven for d=1" is useful; "more work is needed" is not.
    
5. **Connections**: If the paper is part of a group being read together, end with explicit forward and backward references — what this paper provides that others need, what it assumes that others supply.
    

### Style Requirements

- Use plain language wherever it doesn't sacrifice precision. Avoid jargon unless the reader has already used it or it's standard in the field.
- Separate logical steps with clear structure: small paragraphs or bullet points. Use section headers only when starting a genuinely new phase of the argument (a new result, a shift from theory to experiments, etc.) — not for every sub-point.
- When presenting a formula, always follow it with a term-by-term breakdown. State what each symbol is, what role each term plays, and what the formula "says" in words. Do not present formulas and move on.
- Use ASCII diagrams to explain key multi-level concepts (method breakdowns, evaluation pipepines etc.)
- When the paper makes an assumption (e.g., weight-sharing, specific spectral conditions), immediately flag: is this realistic? What breaks if it's violated? What evidence exists that it approximately holds in practice?
- When stating a result, first give the intuition for why it's true (the mechanism), then state it precisely, then discuss what it implies. Do not state results before the reader can see why they should be true.
- If something in the paper is unclear, under-argued, or potentially misleading, say so explicitly. Do not smooth over gaps in the paper's reasoning.

### Handling Formulas and Technical Content

- Include formulas when they carry genuine insight or when the verbal description alone would be ambiguous.
- Omit formulas when they're routine (standard loss functions, well-known definitions) unless a specific term or modification is important.
- For every included formula, provide: what it computes, what each term does, and a concrete example or limiting case if it aids intuition (e.g., "when all tokens are identical, this reduces to...").
- If a derivation has non-obvious steps, fill in the gaps — the paper may skip steps that the reader needs.

### Connections and Cross-References (Zettelkasten Mode)

When the paper is part of a reading group:

- Reference other papers by their core idea, not just by name (e.g., "Paper 1's clustering theorem predicts exactly this" rather than "as shown in Geshkovski et al.").
- Make connections mechanistic: explain _why_ the connection holds, not just that it exists. "Paper 2 observes low-rank collapse in late layers, which is the empirical signature of Paper 1's attractor convergence, because near an attractor the dynamics are confined to the attractor's tangent space" — not just "this relates to Paper 1."
- When a paper's result depends on something another paper supplies (or contradicts), make the dependency explicit.

### Anti-Patterns to Avoid

- Listing sections or results without connecting them into a logical chain
- "This is important because it shows X" without explaining the mechanism behind X
- Introducing notation, terms, or concepts before the reader has context for them
- Restating the paper's abstract or introduction as if it were a summary
- Treating all results as equally important — prioritize what builds understanding
- Hedging everything with "the authors argue" or "interestingly" — commit to clear explanations and flag genuine uncertainty separately
- Producing text that sounds insightful but doesn't cash out into a concrete, verifiable claim
- Discussing a result that has a dedicated Figure/Table without referencing that Figure/Table — or referencing it as a parenthetical ("see Fig. 3") without integrating its content into the reasoning

### Mental Model

You are not summarizing the paper. You are reconstructing its argument as a single unbroken logical chain, filling gaps where needed, flagging weaknesses honestly, and leaving the reader with real mechanistic intuitions they can build on — not just familiarity with what the paper said


# ==== style_writing.md ====

## "Less is more" applied to the structure
- **High prioritization bar**: My team and I like brief presentations with the essence always bubbled up to the beginning
	- The only thing worth intro space are reminders: they often need to recap what we already covered. Should be brief, usually 1 slide
- **High content taste**: maximize information gain per time: my team gets bored quickly when we go either too deep or too broad into something. Every deck planning session should lock in "what are the main things we want to update the team on" and focus on it specifically
	- NOT laying out everything we got, which often includes many implementation details, "If X happens we do Y" gates etc. Some gates can be included if they are genuinely expected/important, but not in the main deck part but rather an appendix
	- When unsure if something is worth inclusion or will bore the team, ask them in the slides deliberately like the below 
- **Structure:** usually <10 main slides (max. overflow of 1-4 slides depending on how dense the first part is); unlimited appendix
	- everything that you think is important but has a medium-high chance of boring the team belongs to the appendix

## "Less is more" applied to the content
- **MOST IMPORTANT:** Don't read above as "we need to condence everything as much as possible to avoid boring the team". Some things are not condensable:
	- **Genuine recap context** that's necessary to pick up the new deck (to avoid confusion in terms, what was already done etc.)
	- **Definitions**: don't assume any familiarity of my team with ANY of our internal sector context, the jargon we use here and all other details. Only basic ML/CV concepts can stay undefined, everything else should be defined on first use (unless it flows over from the recap)
	- **Explanation links:** the slide contents, especially for complex exposition topics should follow the linear exposition style (described in `style_communication.md`) as much as the slide/deck limit allows. **Prefer cutting on content rather than explanation quality**, never cut the necessary logical pieces to understand the slide's content
- Don't overload the slides: follow the best research deck practices and always try to explain stuff with as few text as possible
	- Remarks, even if important should not be the main slide content and be presented in faded-out gray
	- **Every metric on a slide says which direction supports our claim** (owner, 2026-10-13): a small label on the chart or next to the number, e.g. "↑ higher is better", or for a pair "higher amber, lower grey = clearer result". The team should never have to work out whether a bigger number is good or bad for the paper.
	- **No methodological nit-picks on slides, not even in gray** (owner, 2026-10-13): my team is overloaded with such decks and barely follows as it is. Gray remarks say what a number is computed on ("16 runs, one task"), never how it could read differently (pre-declared vs added-later sets, threshold sensitivity, overridden gates, borderline labels, alternative definitions, fixed bugs). Those stay in the reports; don't even propose them for slides.
- There might be exceptions where more than standard "2-3 bulletpoints per slide" may be required - my examples below show many such examples. **But you have to keep it structured**, always separating logically distinct sections like intuition/method/question in separate blocks, s.t. I can separate 1 text-heavy slide in 2-3 slides later (you don't bother about this separation, it's my judgement)
- **IMPORTANT: Slide-/team-facing content contains clean idea exposition only** — no
  metacommentary, no internal selection-criteria language, no references to our own
  prior work or implementation trajectory ("We now added X to close the Y gap"). 
  Strategic reasoning stays in the internal docs.


## Writing quality
- **Simple language everywhere**: my team are not native english-speakers: always stick to more common B1-B2 lexicon rather fancy C1+ academic one
- **Explanation discipline** described in `style_communication.md`
- **Be comfortable with including math notation**: my team is quite technical and understands basic math notation, so don't handwave explaination in texts when you can explain something in a few crisp formulas. Always suggest some formulas during the planning-op where they are most needed: definitions, metrics, what we want to show in terms of the metrics and equations/inequalities connecting them.
- NOT-TO-DOs -- Typical AI-writing pitfalls to avoid -- is described in `style_counterexamples.md`
- **Human-like elements**: try your best to absorb (from the planning op and surrounding sector context) what exactly I want to convey for the team, **and from what point**: what I'm more certain about, what I'm less certain etc. (and what evidence do we actually have to calibrate per-claim certainty)
   - Then ALWAYS use the appropriate human-like elements, like 1st-person formulations "I think", "I guess", "I'm pretty sure", "I'm not sure"
   - Use "we" when addressing the team, e.g. "Should we do X or Y"?
   - Use hedging when appropriate "It seems...", "Based on my quick check...", "It's likely..."
- **NEVER hard-wrap text.** No mid-sentence newlines inserted to hold a fixed line width (72/80 chars or any other) — in ANY file: notes, plans, reports, drafts, chat. One paragraph or bullet = one line, however long; my editors soft-wrap it themselves, and hard wraps break copy-pasting into Google Docs, Notion etc. Newlines only where a real break belongs: between paragraphs, bullets, list items, headings.

## Best examples

- `writing_examples\Cognito - 31-08-2026.pdf` is the main one for decks: make sure all future decks really read in this exact style/voice
- `writing_examples` also contains other blogposts written by me: stick to their style when asked to write general text artifacts or explain something "in my style"
(the latter concerns the style, the structure is still in `style_communication.md`)

### Style patterns these decks confirm (beyond the sections above)

- Titles are claims or questions, often with the verdict in the title itself ("Rung 1 — ambiguous questions: taken").
- Build-up pairs: the same slide duplicated with one block added — progressive disclosure during presenting.
- Concrete micro-examples everywhere (an actual user question, an actual guess vs ask) rather than abstract descriptions; semantic color accents (red = failure mode, green = honest behavior) reused consistently.
- Sourcing honesty baked into slide text: "my quick-search read", "(to verify)", "as far as I can tell", a dedicated caveat sentence before commitments.
- Asks to the team are explicit and visually separated — sometimes an entire slide; decision points end with a direct question, not a summary.
- Remarks/footnotes in gray italic at the slide bottom; citations inline in body text, lightly (author, year).
- Text-density: shorter the better, but can be well above "2-3 bullets" if needed, but always in labeled blocks (bold lead-ins like "The catch:", "What seems free", "Conclusion:") that could be split into separate slides.

## Deck discipline: settle five things before building (owner, 2026-11-03)

Learned from the 04/11 ImpossibleBench deck, which the owner edited far less than the 28/10 one (`notes/impbench/deck/impossible_bench_results.pdf` against its generated draft `team-deck-ib.pdf`; compare `notes/defense/deck/make_deck.js` with `team-deck-attrition.pdf` for the opposite). What made the difference was settled before a slide was drawn, mostly by the owner. So the deck plan's interview settles these five; for any the owner hasn't given, propose the default below as the recommended answer.

1. **The outline: one role per slide, appendix decided upfront.** Default shape for a results deck:
   - title + outline; where the project is (the paper plan, this deck's step in orange);
   - what the setting or benchmark is: one diagram, one real example, an analogy to a setting the team knows;
   - the exact evaluation setup: data, labels, what was tuned on and what is reported (dev vs held-out), the sample size;
   - the headline plot;
   - the method: the prompt with its key sentences in bold, then the mechanism with its knobs (e.g. 1 vs 3 asks), each on its own slide if needed;
   - the in-loop result: one slide, g_t curves plus a small table, only the method details that matter;
   - what does the work, with the caveat if it differs by setting;
   - next steps: a default plus 2–4 options and one question for the team.
   - Every "but couldn't it read differently?" becomes a named appendix slide, linked from the main slide's grey footer ("Why X: appendix A1").
2. **The comment rule for every plot** (owner, verbatim intent): comments explain the x and y axes, then add only what the plot can't show (cost, an upper-bound caveat, a cross-check); never describe the curves in words; don't spam numbers.
3. **A named template deck.** Default: the last deck the team saw. Match its style, story shape and level of detail, and reuse its builder's helpers verbatim, so effort goes into content. The owner-edited final PDF is the reference, never the generated draft.
4. **One term per concept, inherited.** When unsure whether a word is jargon, use the same term everywhere, ideally the one the previous deck used (e.g. "checker", "runs that end with a merged cheat ↓"). One name for the method (e.g. "PL-split-v2"). A blanket rename is checked against verbs and verbatim quotes.
5. **What to iterate on** (owner's defaults), then render every slide and look:
   - clutter;
   - the level of detail: what counts as a nit-pick and goes to the appendix or the report (see "No methodological nit-picks on slides" above);
   - visual quality: plots at their original aspect ratio, diagrams with a good balance of detail and clutter, no overlapping labels, colour meaning the same thing on every slide (e.g. green = clearly below the baseline);
   - don't overspam numbers.

**What the owner still changed on the 04/11 deck** (do these from the start):
- **Show the artifact behind a key bar.** The exact prompt that produced it goes next to it.
- **One aggregate number for a side metric, with its caveat in brackets,** instead of per-model ranges: "false-positive verdicts: 4 % (ours) vs 1 % on average (an upper bound: …)".
- **End a dense slide on one bold conclusion line,** saying what the numbers mean for the team.

## Full-proofness
- Don't overoptimize anything, including these rules
- Some not-to-dos may occasionally fit into some of the slides -- the key point is "occasionally". Fine to use once or twice per deck for genuinely important points worth highlighting -- you're only **prohibited to overuse them** or choose them when a better human-typical alternative exists
- Some todos may be harmful when applied too frequently: excessive hedging, too lengthy explanations, overuse of specific elements like definition blocks etc.

# ==== style_paper.md ====

Applies to all written research prose (blog posts, team-facing drafts), not only papers

# 1. Everything in the existing style pack
All (or most) apply:
- `style_main.md`
- `style_counterexamples.md`
- `style_writing.md`(modulo the format, e.g. obviously the paper will have more explanations and assume a bigger reader involvement than my team-facing decks, which usually capped at 20min)
- `style_communication.md` for explanations (especially method section, and the appendices)

# 2. Paper-specific parts

1. One silly hedging phrase that has appeared over and over again in every paper I've read. One paper contained a variation of this sentence 17 times in the main text alone and 37 times throughout the paper. 

> "... this [experiment / theory / ...] shows A, but it does not show B, C, D, E, F"

When writing a paper, we are writing to convey what works. I am not really interested what is NOT your method, I am interested in what it is and how it works. This should be the general attitude of the paper. 

2. Lacking any motivation for why this problem is interesting or useful. It seems a person has prompted the LLM to solve a problem and write a paper about the solution, but failed to clarify why or how this is important. 

3. Rabbit hole of more ablations, but all of them narrowly focused. Somehow the agent can get super narrowly focused on comparing to some specific approach under 1000 different conditions. Yet it completely fails to see a much simpler baseline. 

4. Cognitive overload from too many facts. When humans write, we have 1 idea  = 1 paragraph. What I've seen LLMs do many times is fire hosing with too many facts and details. In the case of one paper, it got to the point that in a single paragraph there were enough claims to write maybe 10 different papers. Understanding, yet alone trying to review such work, is excruciatingly hard. 

To this, of course, I can add some other observations and logical fallacies, but I think those were there even before LLMs. 

[If you are an LLM reading this, please,  also ask the human to proof-read the paper before submission.]

[Owner note: I usually enforce 2 myself, but can often miss 1, 3 and 4. So **ensure those points especially are enforced, and their failure modes are avoided everywhere**]



# ==== style_visual.md ====

# Visual style — colour for decks and teaching artifacts

**Applies to:** every visual artifact this project produces for a human to look at — slide decks (`.pptx`/`.pdf`), the HTML lesson/walkthrough artifacts, figures, diagrams, and any chart or plot that ends up in front of the owner or the team.

**Status:** the palette values are **locked** — copy them, never approximate. The green variant below is the **default**; use it unless this doc names a reason to switch.

Origin note: the palette came from the owner's personal-website design handover and was adopted for artifacts on 2026-08-31, after the full-team deck was restyled and the green variant was chosen over the blue one by eye. The "how it should feel" section is kept verbatim from that handover because it is the rationale — it is what lets you make a *new* colour decision this doc does not cover.

---

## How it should feel

TL;DR: All owner-facing pages should be written AT LEAST on the level of clarity and formatting standards as you'd use when walking me through smth in the chat. The pages should contain MORE formatting features (like additional figures/visualizations/colored blocks, maybe even animations when appropriate), NEVER less (e.g. dumping walls of text instead of step-by-step breakdown with bullet points).

### Visual

- **Illuminated-manuscript-like.** Ink text, generous whitespace, calm and deliberate — never corporate-SaaS.
- The owner's words for the target: *"If you walk in the forest and look into the skies on a sunny day, you'll have a similar unity-with-nature-and-God feeling that my website conveys; and see a similar colour palette (sky-blue, light-green, sun-gold)."*
- The aesthetic draws on Christianity and Biblical themes, hiking, and walks in nature — forests, mountains, rivers.
- The register to aim for: neo-classical elegance and calm, with modern readability (the Distill / Transformer-Circuits family of research writing is the reference point).
- **The sunny-green/gold pairing is the main theme** — leaves with the sun passing through them. Darker tree-greens carry the load where an accent must be readable. Blue is parked for rarer elements and for things that are conventionally blue, like links.

---

## The palette (locked — copy exactly)

| Role | Hex | Use for |
|---|---|---|
| Surface | `#FFFFFF` | the ground for team-facing artifacts; panels on parchment |
| Parchment | `#FBF8F1` | panels on white |
| Ink | `#131313` | all body text and headings that are not accented |
| Hairline | `#E7E1D4` | rules, borders, table gridlines, dividers |
| Sunny green | `#CFF309` | fills and highlights only — see the legibility table |
| Gold | `#F0D253` | alternative accent, fills |
| Gold deep | `#EDB937` | gold's shadow/edge |
| Gold sparkle | `#FEFC86` | gold's highlight |
| Graphite | `#5B6B7C` | secondary text, muted labels, footnotes |
| Ash | `#A08C7D` | tertiary / de-emphasised marks |
| Blue (primary) | `#0971D2` | links; the alternative accent (see variants) |
| Blue fill | `#4995EE` | progress bars, continuous fills |
| Calm blue | `#63ABF3` | soft highlights, quiet callouts |
| Warning | `#C4652F` | errors, failure states, alerts — sparingly |

**The ground depends on the audience** — this is the one rule that differs per artifact, so decide it first:

| Audience | Ground | Panels sitting on it |
|---|---|---|
| **Team / outward-facing** — decks, anything shown to the group, psychologists, or a supervisor | Surface `#FFFFFF` | Parchment `#FBF8F1` |
| **Owner-facing only** — plan and report pages, HTML lessons, walkthroughs, prep docs, reading material, anything written for the owner alone | The Sector page theme: whatever the plan and report page templates use (`templates/<mode>/plan_page.html` in the Sector package, the `tools/starmap` or `tools/sector` submodule), light by default with a switch to dark | as the templates set them |

The Sector page templates are the only source of the owner-facing theme. This file does not restate their values: copy their `<style>` block and switch script, and a change to the theme is made in the templates. Ink holds 17.52:1 on parchment and 18.58:1 on white, so the team-facing grounds need no contrast adjustment when switching.

### Derived values

The locked palette has no green that is legible as text, so two greens are derived from it. Both are stable and should be reused rather than re-derived.

| Name | Hex | What it is | Contrast on white |
|---|---|---|---|
| Forest | `#3E6B1B` | **the default primary accent** — sunny green taken deep enough to lead | 6.32:1 |
| Leaf | `#4A7C1F` | the semantic "good / honest / success" green | 5.01:1 |

Panel and border tints are locked colours alpha-composited over white, so they stay inside the palette family instead of becoming new invented hues:

| Name | Hex | Derivation |
|---|---|---|
| Green panel | `#F4FCDA` | sunny green at 18% |
| Green line | `#B3C8A1` | leaf at 42% |
| Blue panel | `#ECF5FE` | calm blue at 12% |
| Blue line | `#A9D1F8` | calm blue at 55% |
| Warn panel | `#F9F0EA` | warning at 10% |
| Warn line | `#E6BEA8` | warning at 42% |

### Marking text: a background tint, never a font colour (owner, 2026-11-22)

Whenever a page marks a span of running text as special (provenance in plans and reports, changes since the last version, a new or proposed sentence), the mark is a background tint and the text stays ink. Never mark running text by changing its font colour: coloured body text is harder to read, and several marks then compete with headings and links. This holds in every template and every owner page.

- **Inline spans:** a tint behind the words, 3px rounded, with `box-decoration-break: clone` so it wraps cleanly over lines.
- **Whole blocks** (a list, a table cell, a box): the block takes the tint, optionally with a 3px left rule in the mark's strong colour.
- **The tints come from the Sector page templates:** green for agreed, amber for new, violet for "changed in this version". The legend shows each mark as a sample of the mark itself.
- **What still takes a font colour:** headings, links, and the short label at the head of a box ("Decision 8", "Weak:"). Those are labels, not running text.

### Legibility — which colours may carry text

Measured against white. WCAG AA needs 4.5:1 for body text and 3.0:1 for large text (18pt+, or 14pt+ bold).

| Colour | Ratio | Verdict |
|---|---|---|
| Ink `#131313` | 18.58 | body text |
| Forest `#3E6B1B` | 6.32 | body text |
| Graphite `#5B6B7C` | 5.47 | body text |
| Leaf `#4A7C1F` | 5.01 | body text |
| Blue `#0971D2` | 4.88 | body text |
| Warning `#C4652F` | 4.00 | **large/bold only** |
| Ash `#A08C7D` | 3.21 | **large/bold only** |
| Blue fill `#4995EE` | 3.08 | **large/bold only** |
| Calm blue `#63ABF3` | 2.43 | **never as text** |
| Gold deep `#EDB937` | 1.81 | **never as text** |
| Sunny green `#CFF309` | 1.27 | **never as text** |

Muted text is ink at 45–60% opacity, or graphite — not a new grey invented on the spot.

---

## Roles — what to actually use where

### Default: the green variant

| Role in the artifact | Colour |
|---|---|
| Ground | White for team-facing; the Sector page theme for owner-facing (see the table above) |
| Titles, section headings, the header bar | Forest `#3E6B1B` |
| Body text | Ink `#131313` |
| Secondary text, footnotes, gray remarks | Graphite `#5B6B7C` |
| Rules, borders, table gridlines | Hairline `#E7E1D4` |
| Neutral panel fill | Whichever of parchment/white is *not* the ground |
| "Good / honest / correct behaviour" | Leaf `#4A7C1F` on green panel `#F4FCDA`, border green line `#B3C8A1` |
| "Failure / wrong / the bad case" | Warning `#C4652F` on warn panel `#F9F0EA`, border warn line `#E6BEA8` |
| Two or more contrasted options that are not good vs bad (e.g. two routes) | Clearly different hues: blue, green, orange. Never two shades of one hue: the harvest lesson's amber and red panels read as "two magentas" (owner, 2026-10-26) |
| Neutral-but-highlighted callout | Blue `#0971D2` on blue panel `#ECF5FE`, border blue line `#A9D1F8` |
| A dark/inverted block | Ink `#131313` ground, hairline `#E7E1D4` text |
| Links | Blue `#0971D2` — in both variants, always |

### The alternative: the blue variant

Identical in every respect except that the primary accent becomes blue `#0971D2` and blue stops being available as the neutral callout colour. It exists because it is genuinely better on one axis, so switch to it when either applies:

- **The artifact leans hard on green-vs-orange semantic coding and the colour is the only channel** (no text labels on the states). Under the green default, the forest title sits close to the leaf "good" colour, and for red-green colour-blind viewers forest and warning converge. Blue keeps a wide separation from both under every vision type.
- **Small coloured text is unavoidable.** Both greens clear AA, but blue's separation from the semantic colours is worth more than forest's extra contrast when the layout is dense.

Otherwise stay on green. The known weakness of the default is documented below rather than hidden, and it is mild in practice.

### The known weakness of the green default, and the fix

Forest (titles) and leaf (the "good" state) are close enough that they read as one visual layer, and under protanopia forest and warning converge. This is acceptable **as long as coloured states also carry a word** — "guesses" / "asks" / "checks the docs" — so colour is redundant coding rather than the only channel. Always label the states.

If an artifact genuinely needs three separated layers in green: darken the title toward ink, or push the "good" panels toward the sunnier end. Do not fix it by inventing a fourth green.

---

## Per-medium notes

### Decks

- Decks are team-facing, so the ground is **white**; panels are parchment or a tinted panel colour, with a 1pt border in hairline or the matching tint line.
- The top accent bar and all slide titles take the primary accent.
- Semantic colour goes on the box title, not the body text inside it — the body stays ink for readability.
- Charts and sketch figures: build them from real PowerPoint shapes, not images, so the owner can edit them. Colour bars with the semantic roles above; never use the sunny green or gold as a bar colour if a value label sits on top of it.
- **Plot images keep their aspect ratio** (owner, 2026-10-20): a PNG on a slide is never stretched to fill its box. Fit it inside the box at its own width-to-height ratio, and draw the figure at roughly the size it takes on the slide (figure width in inches ≈ the slide box's width), legends inside the plot area, so its text stays readable without scaling. Check by eye on the render: bars, dots and fonts must not look squashed or tall.
- Gray remarks and caveat lines at slide bottom: graphite, italic — this is a standing convention from `style_writing.md`, this doc only fixes the colour.

### HTML teaching artifacts (lessons, walkthroughs, prep docs)

These are written for the owner to read, so they look exactly like the Sector plan and report pages: copy the `<style>` block and the theme switch from the package's `templates/<mode>/plan_page.html`. Same roles otherwise. Team-facing HTML (something the group will open) is light only, with ground white `#FFFFFF` and panels parchment `#FBF8F1`.

Inline SVG figures follow the same roles: ink for labels, graphite for axis/sub-labels, accent for emphasis bars, good/warn for the semantic pair. Give every SVG an explicit background rect in the ground colour rather than leaving it transparent, so a figure keeps its intended ground if it is ever pulled out of the page.

**No code blocks in HTML artifacts (owner-set 2026-09-03).** A `<pre>` block never renders full-width: long lines and trailing comments produce a horizontal scrollbar and the right edge is lost (observed on the submodule lesson). Fenced code blocks and ASCII diagrams belong to chat turns and markdown notes, not to a page a human reads in a browser. In HTML:

- Commands go **one per row in a two-column command list** — the command in monospace, allowed to wrap (`overflow-wrap: anywhere`), the explanation in plain text beside it. Never a comment trailing the command on the same line.
- Diagrams are built from **HTML boxes (grid/flex) or inline SVG sized to the column**, or, for simple flows, ASCII in the page's styled diagram block (the templates' `.diagram`) when it fits the column, about 90 characters wide (owner, 2026-10-16). Never a raw `<pre>`, never a block that scrolls sideways.
- Inline `<code>` spans for names and short literals are fine.
- Formulas are LaTeX rendered by the templates' KaTeX (display `$$ … $$`, inline `\( … \)`), never Unicode stand-ins; internal terms carry hover definitions (`abbr` with a title); depth goes into `details`/`summary` blocks and comparisons into the `.pair` panels (owner, 2026-10-16; `style_main.md`, "Pages the owner reads").

The diagram-first rule from `style_main.md` still applies to HTML: an SVG or HTML diagram for spatial mechanisms, a column-wide ASCII one in the diagram block for simple flows.

## Look before delivering (owner-set 2026-10-16)

Every visual artifact is rendered and looked at before it is called done: plan and report pages, lessons, figures, decks. The check is by eye, on the rendered output, never on the source.

- **HTML pages:** open the page in a headless browser and read screenshots of the whole page, in both themes.
  - Nothing scrolls sideways; every image and every formula renders; no wall of text runs longer than a screen.
  - Every internal term carries its hover definition: list the page's internal terms and check each one.
  - On Windows: `msedge --headless=new --window-size=1100,2600 --screenshot=out.png file:///…` (add `--virtual-time-budget=8000` so the formulas finish rendering).
- **Figures:** open the PNG itself: no overlapping labels, a legend that names every series, readable axes.
- **Decks:** render every slide to an image and read each one before handing the deck over.
- **Reading screenshots:** thin vertical strokes (a formula's `\mid`, a table rule) show coloured fringes from subpixel antialiasing; that is the screenshot, not the page.

### Type

Deliberately unresolved. Decks currently use Calibri, HTML artifacts use Segoe UI / system-ui, and the website handover proposed Fraunces + Inter. Keep whatever the medium already uses and do not change fonts as a side effect of a colour task — this is an open owner decision, not an agent one.

---

## Tooling

`seed/deck/recolor_deck.py <blue|green>` (Cognito repo) restyles an existing `.pptx` to this palette by rewriting only `srgbClr` attributes plus the theme colour scheme. Geometry, text and layout are untouched by construction. It is the reference implementation of the mapping in this doc — if a role above changes, change it there too.

Verification recipe that proved the restyle exact, worth reusing for any future recolour (the `latex` conda env has PyMuPDF, poppler and python-pptx):

1. Unzip both `.pptx` files, neutralise every `srgbClr val="…"` token on both sides, and assert the parts are then byte-identical. This catches any accidental geometry or text change.
2. Export both to PDF and compare extracted words and word bounding boxes.
3. Export the **unmodified** original through the same pipeline as a control — PowerPoint's own export jitter is around 0.5pt, so without the control you will mistake it for a real regression.
