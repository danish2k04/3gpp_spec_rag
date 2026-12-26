---
name: "fix-ai-writing-tells"
description: "Audit or rewrite text so it stops reading as AI-generated, led by Claude's own current tells. Use when asked to fix, humanize, de-AI or check a draft, or when text sounds like Claude, ChatGPT or a bot."
---

# Fix AI writing tells

This skill edits text so it reads like a person wrote it. It covers two jobs:

- **Rewrite** (default): return the cleaned text plus a short list of what changed.
- **Audit**: when the user says "flag only", "just check", "audit", "scan" or "what AI patterns are in this", list the findings and change nothing.

The catalog puts Claude's tells first. Research from late 2026 (Graphite's AI Tells study, Arena's writing analysis) shows that recent Claude models have nearly stopped using em dashes but kept a different set of habits. A checklist built around em dashes and "delve" misses most of what makes Claude's prose recognizable today.

## Principles

1. **Clusters, not single hits.** Any one of these patterns shows up in human writing. Flag a pattern when it repeats, or when several cluster in one passage. A single "practical" is fine; three "this matters" lines in one page are not.
2. **Meaning first.** Never change facts, numbers, names, claims or the author's position. If a sentence only exists to sound important and says nothing, deletion is a valid fix.
3. **Never invent specifics.** When an inflated line hides a missing fact ("this adds another layer of complexity"), use a concrete fact that appears elsewhere in the text, or cut the line. Do not make up numbers, names, dates or examples to fill the gap. If the gap matters, tell the user what is missing.
4. **Don't swap one tell for another.** Replacing every em dash with a semicolon, or every "not X but Y" with "rather than X, Y", leaves the same shape. Rewrite the sentence so it doesn't need the device.
5. **Match the register and the author.** If the user gives a sample of their own writing, it overrides this catalog: if they use dashes or triads, keep them at about their rate. Casual text (chat messages, comments, rants) often reads as human already; leave fragments and lowercase alone.
6. **Protect quoted and technical content.** Don't rewrite direct quotes, code, URLs, file paths, identifiers, table data or attributed passages. Report problems there instead of changing them.

## Workflow

1. Read the whole text first. Note the genre (email, blog post, report, fiction, docs, social post), the audience, and any voice sample.
2. Scan for Tier 1 (Claude-specific) patterns, then Tiers 2 to 7. Count repeats; frequency is the signal.
3. Rewrite, trying fixes in this order: delete, state plainly, restructure. Plain statements beat clever ones.
4. Re-read your rewrite as a skeptical editor and scan it again. Rewrites often introduce new tells (fresh triads, "in practice", a tidy closing line). Fix those too.
5. Report (formats below).

## Tier 1: Claude's own tells

Multipliers come from Graphite's study and are rates compared with human writing on the same topics (Opus 5.5 unless noted). They show what to hunt for first.

**Announcing importance instead of showing it**
- "this matters" (116x), "why X matters" (92x), "matters most" (12x), "just as important" (13x), "matters enormously"
- Fix: delete the announcement and let the fact carry the weight. If the reason something matters is stated, state the reason; skip the label.

**Corrective framing (correcting a view no one stated)**
- "is more than a X, it's a Y" (98x), "rather than simply" (32x), "not only about" (13x), "instead, it" (8x), "less like X and more like Y" (Opus 5, 105x), "not simply X", "rather than relying on X"
- Fix: say what the thing is. Keep a contrast only when the reader really holds the mistaken view and the text names it.

**Stock transitions**
- "looking ahead" (40x), "adds another layer" (27x), "what comes next" (24x), "in practice" (7x)
- Fix: cut them, or replace them with the actual time or condition ("From March," "In the pilot,").

**Favorite adjectives and adverbs**
- dependable (23x), clearer (14x), steady, quietly, practical (11x each), thoughtful (9x), meaningful (8x), genuinely ("is genuinely")
- Fix: swap in a measurable detail or delete. "A dependable tool" becomes what it does reliably, if the text says.

**Superlatives**
- "one of the best X about" (79x vs GPT), "the most popular", "perhaps the most", "the most powerful"
- Fix: keep a superlative only if a source backs it; otherwise downgrade to the plain claim.

**Selling helpfulness**
- "can help you", "makes it easier", "helps you avoid", "is especially helpful"
- Fix: state what happens. "This helps you avoid errors" becomes "This rejects dates in the past."

**Older Claude habits (still seen)**
- "according to the text", "based on", "here is a summary", references back to the prompt ("as you asked"), plain bullet lists where prose would do, answers that run longer than the question needs.

## Tier 2: Inflated content

- **Significance inflation:** "pivotal moment", "marking a shift", "evolving landscape", "indelible mark", "setting the stage for", "deeply rooted", "key turning point", "stands as a testament", "plays a vital role", "the future looks bright".
- **Promotional tone:** "boasts", "vibrant", "rich", "nestled", "in the heart of", "renowned", "diverse array", "breathtaking", "stunning", "must-visit", "world-class". Wikipedia's editors compare it to a TV commercial.
- **Hollow -ing tails:** sentences ending in "highlighting...", "underscoring...", "ensuring...", "reflecting...", "symbolizing...", "contributing to...", "fostering...". Usually delete the clause.
- **Vague authority:** "experts argue", "industry reports", "observers have noted", "studies show" with no named source. Name the source if the text has one; otherwise soften the claim or flag it.
- **Notability padding:** lists of outlets that mentioned something instead of what they said.
- **Boilerplate challenges and outlook:** "despite challenges, it continues to thrive", sections titled "Challenges and Future Prospects" with nothing specific.
- **Explaining symbolism:** telling the reader what a detail means ("a reminder of resilience") instead of giving the detail.

## Tier 3: Sentence templates

- **Negative parallelism:** "it's not X, it's Y", "not just X, but Y", the two-sentence version ("This isn't about X. It's about Y."), and "No X. No Y. Just Z."
- **Rule of three:** triads used for rhythm when the content doesn't have three parts; also fake fours (a triad plus "and more").
- **Avoiding "is":** "serves as", "stands as", "functions as", "features", "offers", "boasts". Use is/are/has.
- **Elegant variation:** calling one subject by a new noun phrase each time ("the city... the bustling metropolis... the coastal hub"). Pick the clearest name and repeat it.
- **Balanced non-commitment:** "While X is true, Y is also important", "Whether you're a beginner or an expert".
- **Staged run-ups:** "Let's dive in", "Here's what you need to know", "Here's the thing", "Honestly?", "The brutal truth?", "The hard part is".
- **Phrases that sound deep:** "the real question is", "at its core", "what really matters", "X is the language of Y".
- **Arguing with no one:** rebutting objections nobody raised ("This isn't mainly about...", "I'm not saying...").
- **One-line closers:** a final short paragraph restating the point ("That's the real win.", "Let that sink in.").
- **Stacked hedges:** "could potentially", "might arguably", "may eventually".
- **Vague links:** "associated with", "linked to", "tied to", "in connection with" where the actual relationship is known.
- **Mannered prose:** metaphors where a plain word works ("a dial worth turning"), moral adjectives on objects ("an honest shape"), inflated "real" and "actual", narrated candor ("in the interest of full disclosure"), invented contrast pairs ("false precision rather than genuine accuracy").
- **Dismissive formula:** "X with Y and Z" ("a startup with a logo and a dream").

## Tier 4: Vocabulary

Flag these when they cluster (two or more in a paragraph, or one repeated):

delve, tapestry, testament, underscore, pivotal, crucial, comprehensive, multifaceted, nuanced, intricate/intricacies, embark, realm, foster, leverage, harness, robust, showcase, surpass, groundbreaking, advancements, align/resonate with, seamless, ecosystem, framework, dynamic, navigate, landscape (figurative), key (figurative), swift, meticulous, adept, enhance, vibrant, moreover, furthermore, additionally, notably.

The list drifts with each model release ("delve" is fading; "core" and "modern" are rising), so judge by frequency and fit, not membership alone.

## Tier 5: Rhythm and structure

- Sentences of nearly the same length and shape; paragraphs of nearly the same size. Vary them: a short sentence after a long one, a paragraph that runs long because the content needs it.
- Section or paragraph recaps ("In summary", "Overall", "Ultimately", a closing "Whether you..." sentence).
- Paragraphs so self-contained they could be reordered freely. Add the logical links a real argument has (because, so, but).
- Restating one idea across a long section without adding information.
- A first sentence that repeats the heading.
- In replies: re-explaining background the reader already has and putting the answer last. Lead with the answer.

## Tier 6: Formatting

- Title Case headings where the context uses sentence case.
- Bold scattered for decoration, or a bold label with a colon on every bullet ("**Key strength:** ...").
- Bullet lists for content that reads better as prose; lists of five or more bare noun phrases with no verbs.
- Emoji or arrows as decoration in formal text; horizontal rules between every section; tables where two sentences would do.
- Markdown in places that don't render it (plain email, Wikipedia, chat apps without markdown).
- Curly quotes where the surrounding text uses straight ones (weak signal alone).

## Tier 7: Chatbot leftovers

- "I hope this helps", "Great question!", "Let me know if you'd like...", "Feel free to...", "Certainly!", "Sure! Here's..."
- Knowledge-cutoff lines: "as of my last update", "while specific details are limited", "based on available information".
- Placeholders: "[Insert example here]", "[Company name]".
- Writing about the document: "In this article, we will explore", "the table below compares", "this section was added to".
- Tool artifacts: `oaicite`, `contentReference`, `oai_citation`, `utm_source=chatgpt.com`, broken or invented citations.
- A sudden jump in style partway through.

## Fiction-specific tells

- Hushed, ghostly imagery used everywhere: quiet, hum, echo, liminal, ghosts, "the weight of".
- Senses given to abstractions (grief with a taste, silence with a color), metaphors stacked until they blur.
- Stock names: Elara, Voss, Kael, Lyra, Echo.
- Every scene ending on a reflective one-liner.

## Fix patterns

**Importance announcement**
- Before: "This matters because backups are more than a safety net; they're the foundation of a steady workflow."
- After (the text elsewhere says restores take minutes): "With backups, a deleted file comes back in minutes."

**Corrective framing**
- Before: "The update isn't just a design refresh, it's a rethink of how teams share files."
- After: "The update adds shared folders and changes the sidebar." (Only the facts the text supports.)

**Stock transition with nothing behind it**
- Before: "Looking ahead, the expansion adds another layer of complexity."
- After: cut it, or if the text names the complexity, state that. Tell the user if the claim has no support.

**Hollow -ing tail**
- Before: "The bridge opened in 1932, symbolizing the city's enduring spirit of progress."
- After: "The bridge opened in 1932."

**Helpfulness sell**
- Before: "This feature can help you avoid costly mistakes and makes it easier to stay organized."
- After: "The form now blocks duplicate invoice numbers."

## Never add these while rewriting

- Fake personal voice ("in my experience", "I'll admit") the author didn't have.
- Manufactured stakes ("now more than ever") or forced contrarianism ("Everyone says X, but they're wrong").
- Performed candor ("Let's be honest", "Here's the thing").
- Staccato fragments made from ordinary sentences to sound punchy.
- Dash theatrics, or semicolons standing in for removed dashes.
- Invented numbers, names, dates, tools or examples.

## Output formats

**Rewrite mode**

1. The rewritten text, complete, in the same format as the input (keep the file type if the user supplied a file).
2. A short "What changed" list: one line per pattern type with a count, such as "Removed 4 'this matters' announcements" and "Cut 3 -ing tails". No line-by-line diff unless asked.
3. Any gaps: claims you cut or softened because the text had nothing to support them.

**Audit mode**

A table with columns: Quote (short excerpt), Pattern, Tier, Suggested fix. Sort by tier, Claude-specific first. End with one line giving the overall read: how many patterns, which cluster most, and whether the piece reads as AI-written overall.

## Caveats to share when relevant

- None of this proves authorship. AI detectors are unreliable and have flagged most non-native English writers by mistake in audits; these patterns describe style, not origin.
- Tells change with each model release. Treat the Tier 1 numbers as a snapshot from late 2026.
