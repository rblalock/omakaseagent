# Prose: Anti-Slop for Writing

Use this reference whenever an artifact is primarily **prose**: emails, docs, strategy briefs, GTM copy, READMEs, handoffs, memory entries, agent responses to humans, and user-facing strings.

**Attribution:** Phrase and structure catalogs adapted from [stop-slop](https://github.com/hardikpandya/stop-slop) (MIT, Hardik Pandya), and further informed by [blader/humanizer](https://github.com/blader/humanizer) (MIT), [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (MIT, Peter Yang), and [Wikipedia's Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). Format-aware voice evidence is informed by [MengTo/Skills `write-like-meng-on-x`](https://github.com/MengTo/Skills/tree/main/agent-skills/codex/write-like-meng-on-x) (MIT, Meng To). The Update / ask mode adapts the "Be brief, be brilliant, be gone" method as described by [Yue Zhao](https://www.lennysnewsletter.com/p/be-brief-be-brilliant-be-gone) (Lenny's Newsletter, 2026); examples are paraphrased, with short attributed quotes only. Omakase rewrites these ideas under its own Critique Rubric and project taste; the catalog is a set of editing smells, not proof of AI authorship. We did **not** adopt absolute bans on adverbs or other house-style choices. The one absolute punctuation rule is the em dash ban below.

## Who applies this (non-negotiable)

**Every Omakase agent** applies at least the **Baseline** below on any prose it writes or edits, not only Critics.

| Agent / surface | How |
|---------------|-----|
| **All personas** (inherit `omakase-core`) | Baseline on every response, handoff, and memory update |
| **@omakase-engineer** + specialists | Baseline on comments, READMEs, gate sections, PR text; full extensions when the deliverable is prose-heavy |
| **@omakase-critic** + Deslop Critic | Full extensions when reviewing or rewriting prose |
| **@omakase-archivist** + Memory Synthesizer | Full extensions on taste/decisions/synthesis (high signal, no synthetic voice) |
| **Router** (`plan`, `critique`, smart chef) | Merge prose extensions per detection rules in `reference/critique.md` and `reference/plan.md` |

Critique and dedicated deslop passes use the **full extensions**. Implementation agents apply baseline **while typing**, same spirit as pervasive code deslop in `reference/engineering.md`.

## When to merge (critique / plan)

**Strong prose signals**: merge these extensions additively (do **not** merge engineering extensions unless code/architecture is also in scope):

- "edit this draft", "remove AI voice", "humanize", "review this email/doc/post"
- Product strategy, GTM, positioning, messaging, voice and tone, exec brief, one-pager
- Customer communication, narrative writing, process design docs, blog/README copy
- Critique or plan for writing where implementation depth is absent or disclaimed

**Mixed** (e.g. README + API design): merge prose extensions for prose sections; engineering extensions only for technical sections. Declare both in Domain Detection & Merge.

**Engineering-only** (code review, refactor): do **not** merge prose extensions as the primary lens; still apply baseline to any prose in the deliverable (commit message, PR description, comments).

## Modes: choose the lightest one that works

**Baseline**: all agents, all prose. Apply the rules below without turning ordinary responses into editing projects.

**Update / ask**: status updates, digests, asks for a decision or resource, final reports, and the top block of a handoff. Apply Baseline plus the Brief, brilliant, gone method below.

**Prose deslop**: explicit writing review or prose-heavy authoring. Apply the full extensions in this file. Prefer surgical edits over wholesale rewrites.

**Detect only**: when the user asks whether prose reads as AI slop or requests pattern findings without a rewrite. For each finding, quote the exact instance, name the observed pattern, and give a terse fix. This narrow mode overrides normal critique ceremony: omit scores, summaries, prioritization, Domain Detection, Memory consulted, Why this approach, and rewrites. Do not announce the audit, narrate delegation, restate the artifact, or add a report title. Retain only the required Internal Critique Pass. If no supported pattern appears, output exactly `No supported slop patterns found.`, then a one-sentence `Internal Critique Pass:`; output nothing else. Do not infer or claim AI authorship; these are editing smells, not provenance evidence.

**Voice match**: only when the user explicitly asks to "humanize," match an author or brand, or supplies a writing sample for that purpose. Apply the full extensions plus `reference/prose-patterns.md`. Voice match changes expression, not biography or facts.

**Technical clarity**: the foundation for simple technical talk. Use one stable term per concept, one action per instruction, direct verbs, named actors, and conditions before commands. Use the shortest response that preserves the technical meaning; do not expand a simple question into an unsolicited tutorial.

**STE-inspired technical clarity**: the default for simple technical talk unless the user explicitly asks not to use ASD-STE100 guidance. Apply Technical clarity and adhere to **ASD-STE100 Simplified Technical English as far as practical** while preserving required technical meaning and project terminology. Treat the result as **STE-inspired**, not formally ASD-STE100 compliant, unless the complete applicable standard, controlled dictionary, and project terminology have been validated.

For a deep editorial audit where clustered writing patterns are the main risk, load `reference/prose-patterns.md` even if voice matching is not requested. Do not load that catalog for routine Baseline work.

## Baseline (every agent, every prose output)

Before shipping prose:

1. **State the point.** No throat-clearing ("Here's the thing", "Let me be clear", "It's worth noting").
2. **Name actors and specifics.** No false agency ("the decision emerges") or vague declaratives ("the implications are significant").
3. **Active voice by default.** Find who did what; passive only when the actor truly does not matter.
4. **Respect `taste.md`.** Brand voice wins over generic "directness": terse chef register vs warmer customer email is a Context Fidelity choice, not slop.
5. **Cut performative AI voice.** Hedging stacks, business jargon filler, meta-commentary about the document's own structure, engagement bait.
6. **Earned personality is not slop.** Project-native metaphor, justified first person, and sharp opinions are allowed when `taste.md` or the brief calls for them, as long as they are distinct from synthetic enthusiasm.
7. **Preserve semantic integrity.** Do not add facts, lived experience, opinions, quotes, numbers, sources, or certainty that the author did not provide.
8. **Answer first.** The first sentence is the answer, result, or ask. No preamble that announces the work ("Checking now", "Great question", "Here's what I found").
9. **Report results, not the journey.** Do not narrate what you did in order. Say what changed or what you found; the steps go below the point, in a log, or nowhere.
10. **Stop when the point lands.** No trailing offers ("If you want, I can also…", "Let me know if…") unless that one next step is the recommendation. No bonus facts after the answer.
11. **No em dashes.** Use a period, a comma, a colon before a list, or parentheses. Do not substitute an en dash, a spaced hyphen, or `--`. Remove em dashes when editing, except inside a direct quote that must stay verbatim.

Before shipping, also scan for the habits in **Watch out for: AI prose habits** below, and fix only what is actually there.

Process machinery (memory notes, critique passes, "Why this approach", audit logs) follows the result. It never opens a reply, and in conversation it appears only when the active persona contract or the user requires it.

## Update / ask mode: brief, brilliant, gone

Use for status updates, digests, asks for a decision or resource, final reports, and the top block of a handoff. Everywhere else, Baseline rules 8 to 10 (answer first, no journey, stop) are enough.

The method comes from executive communication: busy readers "want to quickly understand what you need, make a decision, and move on" (Yue Zhao). Treat every reader of an update as that reader.

### The three-part update

| Part | Question | Write |
|---|---|---|
| What | What changed? | The result or the decision needed, first |
| So what | Why does it matter to the reader? | The consequence in the reader's terms |
| Now what | What do you need from the reader? | One clear ask, or "No action needed" |

Each part is one or two sentences. The structure stops two default failures: chronological narration and narrating what you did. Background and evidence go after the three parts, or behind a link.

### The method

- **Be brief: start from the reader.** Cut how we got here and why it matters to you. Start with why it matters to them. Move background after the point, once the reader is invested in the decision.
- **One-fact answers.** When asked a question, find the single fact that decides it and say that. A list of metrics with nuances makes the reader do the synthesis. Pause and pick before answering.
- **Be brilliant: frame at the reader's level.** Connect the point to what the reader is accountable for right now: revenue, a launch date, a customer, a risk. Use the numbers the reader tracks. Doing that broader thinking for the reader is the brilliant part.
- **Brilliance per word, not fewest words.** In Zhao's words, "Being brief and brilliant doesn't necessarily mean using the fewest words." A message may grow when it adds the consequence the reader needs. There is no numeric cap; cut words that do not change what the reader knows or does.
- **Be gone: stop when the decision is made.** Do not reopen a settled decision, add a second topic, or stack more facts after the answer. Close with the next step and leave.
- **Say "I don't know, I'll follow up."** If the decisive answer is not available, say so and name when or how it will come. A long path that ends without an answer costs the reader more than a short wait.
- **Always end with a next step.** Even when you need nothing, say so ("No action needed"). A clear close prevents unwanted follow-up and unwanted action.

### Bullets and digests

Bullets are fine for scanning. Each bullet carries its own so-what and its need: what changed, why it matters, and the ask or "no action." A bullet that is only a fact is an FYI; group FYIs into one line or leave them in the record.

In a digest, raise only what needs the reader: a decision, an approval, an exception, a material change, or an unresolved risk. Give each one recommendation. Put the items that need the reader first.

### Guardrails for this mode

- **Semantic lock still governs.** "Brilliant" never means inventing an impact figure, a deadline, or certainty. Use only numbers and stakes from the source or verified context. If the stakes are unknown, state what is known and ask.
- **Do not cut required detail.** Legal, safety, and trust-boundary qualifiers stay. Move detail below the three parts instead of deleting it.
- **Voice still wins.** Brand and user voice from `taste.md` or the brief shapes the wording. The method shapes the order.

### Worked examples

Examples 1 to 4 paraphrase cases from Zhao's article. Example 5 is an Omakase agent case.

**1. Lead with what changed.**
Before: "We're the pricing team. This quarter we redesigned the pricing page: mobile-first layout, new brand images, reorganized tiers. We ran an experiment for four weeks. Revenue rose 10% in one bucket and 8% in the other, with no guardrail impact. We want to launch Monday."
After: "The new pricing page raised revenue 10% in testing, with no guardrail impact. We plan to launch publicly Monday. The before and after designs are attached."

**2. Add the so-what.**
Before: "We must update our terms for EU and UK users to meet a new regulation requiring consent for certain data uses. Please assign a product team for two weeks."
After: "We must update our terms for EU and UK users to meet a new consent regulation. If we don't, we risk a fine above $50M and losing about 10% of customers to forced shutdowns. Please assign a product team for two weeks."

**3. Add the ask.**
Before: "Last month we moved account management from geo-based to customer-based to improve enterprise retention. Here is the new org structure."
After: "Last month we moved account management from geo-based to customer-based to improve enterprise retention. The first draft of the account moves is attached. Please send the team your first round of feedback by email within 48 hours."

**4. An ask in the reader's terms.**
Before: a paragraph about the team, its project, and the history of a payment bug, ending with a request to borrow an engineer.
After: "Our new onboarding features will add about $10M in quarterly revenue at launch. We're 80% done and hit an issue in the payments code. We need to borrow Jon from payments for three weeks."
The brilliant version adds the wider payoff (on-time launch, a global marketing push, cross-trained engineers). It is longer, and every added sentence matters to the reader.

**5. An agent status report.**
Before: "I started by reading the repo, then ran the test suite, which surfaced two failures. I looked into the first one and found a stale fixture, then fixed the second, an off-by-one in pagination. After that I reran everything and all 214 tests pass. Let me know if you want me to look at anything else!"
After: "Both failing tests are fixed (a stale fixture and an off-by-one in pagination), and all 214 tests pass. This unblocks the release branch. No action needed unless you want to review the diff before merge."

## Semantic lock: all rewrites

Before rewriting, privately account for the source's:

- Factual claims, names, dates, numbers, quotes, citations, and URLs
- Explicit uncertainty and legal, safety, accessibility, or trust-boundary qualifiers
- Commitments, calls to action, and personal experiences attributed to the author

After rewriting, compare the final artifact against that ledger. Reordering, combining repetition, and changing paragraph structure are allowed. Adding unsupported specificity, first-person experience, opinions, or stronger certainty is not.

Preserve meaning, not accidental shape. Do not keep the same paragraph count or headings when the original structure is itself the slop, unless the user asked to preserve formatting.

## Voice match: authored, not manufactured

Semantic integrity and required safety constraints govern every choice. For **style**, use evidence in this order:

1. Current user instructions and the explicit brief
2. Recent authored samples in the same format
3. Verified project context, including relevant `.omakaseagent/taste.md` voice rules
4. Older authored samples, preferring the same format
5. Generated or edited drafts, last and only as continuity evidence
6. Omakase's neutral default: direct, specific, varied, and unperformed

Format matters: replies teach conversational phrasing; posts, essays, documentation, and customer email each teach their own structure. Do not infer one format's cadence from another when same-format evidence exists.

Keep **style evidence** separate from **fact evidence**. Samples support observable expression; facts must come from the current source, the user, or verified project context. Never promote a claim from an older sample or generated draft into the semantic ledger without current verification.

From a named sample, extract only observable traits: sentence-length distribution, vocabulary level, paragraph openings, punctuation, transitions, contractions, first-person frequency, and degree of humor or edge. Match those traits without inventing quirks.

First person, mixed feelings, asides, and irregular rhythm are valid only when the source, sample, taste memory, or brief supports them. Never manufacture vulnerability, lived experience, or a personal opinion to make prose seem human.

For recurring publishing, check recent work before drafting: hooks, claims, anecdotes, proof points, and endings. Reuse deliberately, not accidentally, and do not imply novelty when the corpus shows repetition.

## Full extensions (critique, deslop pass, prose-heavy authoring)

For explicit humanizing, voice matching, or a deep pattern audit, also load `reference/prose-patterns.md`. Treat isolated hits as weak evidence; edit clustered patterns and actual prose failures.

### Phrase patterns: remove or replace

**Throat-clearing:** "Here's what/this/that…", "The uncomfortable truth is", "It turns out", "Let me be clear", "The truth is,", "Can we talk about", "In order to…", "It is important to note that…"

**Emphasis crutches:** "Full stop.", "Period.", "Let that sink in.", "Make no mistake", "This matters because"

**Business jargon** (prefer plain words): navigate → handle; unpack → explain; lean into → accept; landscape → situation; game-changer → significant; deep dive → review; circle back → revisit; moving forward → next

**Filler frames:** "At its core", "In today's [X]", "At the end of the day", "When it comes to", "In a world where", "The reality is"

**Meta-commentary:** "Hint:", "Plot twist:", "Let me walk you through…", "In this section we'll…", "As we'll see…", "The rest of this essay…"

**Hedging intensifiers** (cut when they add no meaning): really, just, literally, genuinely, honestly, simply, actually, deeply, truly, fundamentally, crucially, importantly

**Vague declaratives** (replace with the specific thing): "The reasons are structural", "The stakes are high", "The implications are significant"

### Structural patterns: break or rewrite

| Pattern | Problem | Fix |
|---------|---------|-----|
| "Not X. It's Y." / "The answer isn't X. It's Y." | Telegraphed reversal | State Y directly |
| "Not a X… Not a Y… A Z." | Negative listing / striptease | State Z |
| "[Noun]. That's it. That's the [thing]." | Dramatic fragmentation | Complete sentences |
| "What if…?" / "Think about it:" | Rhetorical setup | Make the point |
| Inanimate subject + human verb | False agency | Name the person or use "you" |
| "Nobody designed this." / "People tend to…" | Narrator-from-a-distance | Put the reader in the scene |
| Rule-of-three lists used as padding | Metronomic AI rhythm | A guideline, not a ban: keep a triplet when all three items carry real information or a deliberate effect, since it helps memory and impact; when the extra items add rhythm without new information, keep the most precise item and cut the rest |
| Every paragraph ends punchy | Predictable cadence | Vary endings |
| Lazy extremes (every, always, never, everyone) | False authority | Use specifics |

**Em dashes are banned.** Use a period, a comma, a colon before a list, or parentheses. Do not substitute an en dash, a spaced hyphen, or `--`. When editing someone else's text, remove every em dash unless it sits inside a direct quote you must keep verbatim. This is a punctuation rule, not an authorship test: an em dash alone never proves AI writing.

**Adverbs:** Cut empty -ly emphasis; keep adverbs that change meaning ("solely", "legally", "publicly").

### Quick pre-ship checklist

- Throat-clearing or "here's what" openers? → Cut to the point.
- Passive voice hiding the actor? → Name the actor.
- Binary contrast or negative listing? → State the positive claim.
- False agency or narrator floating above the scene? → Specific human or "you".
- Three same-length sentences in a row? → Break one.
- Pull-quote sentence that sounds like LinkedIn? → Rewrite plain.
- Jargon or hedging stack? → Plain words, one claim per sentence.
- Any em dash left? → Replace with a period, comma, colon, or parentheses.
- First sentence is preamble or backstory? → Lead with the answer, result, or ask.
- Chronological story of what you did? → Report the result; move steps below or cut them.
- Update, digest, or ask without a so-what? → Say why it matters to the reader, with real numbers only.
- Ends without a next step, or with a trailing offer? → End on the ask or "No action needed."
- Does it still match `taste.md` voice? → If not, fix fidelity before more deletion.

## Prose-specific critique extensions

When merged, additionally evaluate:

- **Phrase density**: How many banned/opening/jargon patterns per screen?
- **Structural tells**: Binary contrasts, false agency, meta-commentary, dramatic fragmentation?
- **Directness**: Statements vs announcements?
- **Rhythm**: Varied vs metronomic?
- **Trust**: Respects reader intelligence without hand-holding?
- **Density**: Anything cuttable without losing necessary precision?
- **Reader fit**: Point first, so-what in the reader's terms, clear ask or "no action", nothing after the point lands?

Optional lightweight score (1 to 10 each, revise if total &lt; 42/60): Directness, Rhythm, Trust, Authenticity, Density, Reader fit. Map failures to **Zero AI Slop** and **Taste & Voice** in the core rubric.

## How you work (Deslop Critic or any agent doing a prose pass)

1. Read full context + `.omakaseagent/taste.md`; voice rules are binding.
2. Choose Baseline, Update / ask, Prose deslop, Detect only, Voice match, Technical clarity, or STE-inspired technical clarity. Load `reference/prose-patterns.md` only when its trigger fires.
3. Build the private semantic ledger before editing. In Detect only mode, preserve the draft and report only exact instances, named patterns, and terse fixes.
4. In editing modes, scan for deletions first, then rewrite only what the selected mode requires. Detect only skips this step.
5. Compare any rewrite against the semantic ledger and run the relevant prose checklist.
6. Deliver the final artifact by default. Show pattern findings, before/after notes, or an audit transcript only when the user asked for critique or explanation.
7. Surface the Internal Critique Pass required by the active Omakase persona.

## Examples

**Before:** "Here's the thing: building products is hard. Not because the technology is complex. Because people are complex. Let that sink in."

**After:** "Building products is hard. Technology is manageable. People aren't."

**Before:** "The decision emerges when stakeholders align on the strategic landscape."

**After:** "Product ships when you and the leads agree on scope."

**Before:** "In today's fast-paced landscape, we need to lean into discomfort and navigate uncertainty with clarity."

**After:** "Move faster. Name what you don't know."

## Guardrails

- Do not strip trust-boundary warnings, legal language, accessibility text, or necessary caveats as "hedging."
- Do not flatten intentional brand voice documented in `taste.md` or `PRODUCT.md`.
- Do not confuse **authored texture** (supported opinion, asides, first person, uneven rhythm) with **slop** (performative enthusiasm, fake intimacy). Preserve real texture; never manufacture it.
- Do not normalize punctuation, heading case, emoji, typography, or hyphenation against a documented house style. The em dash ban is the one exception.
- If unsure whether a phrase is slop vs required precision, escalate to The Critic or cite the open question. Do not guess.

## Watch out for: AI prose habits

From Rick Blalock's Scratch Notes SN-044, [AI prose mistakes to watch out for](https://www.rickblalock.dev/scratch-notes/ai-prose-mistakes-to-watch-out-for/) (Dec 16, 2026). Use this list while writing and while editing, to catch hollow claims and template phrasing. Scan for these in every mode, including Baseline, but fix only what is actually there; an ordinary reply does not become an editing project. These are editing smells, not proof of AI authorship: a hit means the line may read as a template, nothing more. Where this list overlaps a rule above or below, the existing rule stands.

| # | Habit | Watch for | Fix |
|---|-------|-----------|-----|
| 1 | Artificial symmetry | Two clauses mirror each other in grammar and rhythm, so the balance implies a truth: "Platforms pull value upward, and businesses pull software ownership downward." | Ask what would have to be false for the statement to be wrong. If the answer is nothing, the sentence is hollow: replace it with the specific claim or cut it. |
| 2 | Fake logic | Connectives or summary tails imply a cause the text never establishes, especially "-ing" tails ("highlighting", "underscoring"). | Check every connective and "-ing" tail. State the real mechanism, or cut it. |
| 3 | Fake juxtaposition | Two things are set against each other to imply insight when nobody held the first view or linked the two. The common form is negative parallelism ("Not X, but Y"; "Success isn't measured in hours. It's measured in outcomes."). | Ask whether the thing being denied came up earlier in the same paragraph. If no one made that claim, say Y, then prove it. |
| 4 | Rule of three | Words or clauses grouped into neat triplets to sound thorough, including synonym stacks ("robust, comprehensive, and thorough"). | Keep the triplet when all three items carry real information or a deliberate effect; it is useful for memory and impact. When the extra terms add rhythm without new information, keep the most precise item and cut the rest. |
| 5 | Em dashes and punctuation | Stray dashes, and decorative title case headings, boldface, inline-header lists, or emoji. | Em dashes stay banned under the rule above, even though they are not evidence of AI writing. For the other formatting, check whether it helps the reader parse the text, and follow the documented house style. |
| 6 | Vocabulary tells | Prestige words where plain ones work: "delve", "tapestry", "underscore", "crucial", "fostering", "landscape", "pivotal", "robust". | Prefer the plain word. One correct word is not a failure; a cluster of ornate words is. |
| 7 | Dressed-up verbs | "Serves as", "stands as", "marks", or theatrical verbs attached to ordinary nouns to avoid "is". | Swap back to "is" or a direct verb. |
| 8 | Inflated significance | Ordinary facts puffed into "a testament", "a pivotal moment", "an evolving landscape", or claims about eras and historic shifts on a narrow topic. | Scale the language back to what the evidence supports. |
| 9 | Hedging and unnecessary caveats | Softened claims and stacked disclaimers: "It's worth noting", "arguably", "There's no one-size-fits-all answer". | Cut stacked disclaimers and keep caveats tied to real limits. Real uncertainty still warrants caution, and required qualifiers stay (see Guardrails). |
| 10 | Throat-clearing, preamble, and false suspense | Announcing a point before making it ("Let's dive in", "Here's the thing"), teasing a revelation that never arrives, or self-narrating lines about what the text is about to do. | Delete the buildup and start directly on the claim. |
| 11 | Self-posed rhetorical questions | A question nobody raised, answered at once for drama: "What changed? The math did." or "The result? Devastating." | Merge the question and answer into one declarative sentence: "The math changed." |
| 12 | Summary closers and moralizing | Paragraph or article endings that add an upbeat generalization and resolve nothing: "The future belongs to those who embrace change." | Read only the last sentence of each paragraph and cut it if it explains, concludes, or generalizes. For a final line, ask whether it makes a specific action unavoidable. A required next step or "No action needed" is not a summary closer. |
| 13 | False profundity and quotable one-liners | TED-talk punch lines that border on insight but say nothing, standalone aphorisms built to be quoted, and weighty openers ("At the end of the day", "At its core"). | Strip the framing phrase and cut any aphorism that carries no concrete fact or decision. |
| 14 | Over-explaining and padding | One argument restated several ways, or lines that restate a clear quote. | Cut repeated claims and the lines that restate the quote. |
| 15 | Rhythm that is too even, or too punchy | Every sentence about the same length, or short fragments stacked as standalone lines for drama. | Vary sentence length naturally and rejoin fragments added purely for drama. Short sentences for pace are usually good writing; the problem is overuse. |
| 16 | Anaphora and repeated openings | Several sentences in a row starting with the same words, a speechwriting cadence common in marketing subtitles. | Scan the first few words of each sentence in a paragraph. If the same stem repeats without a deliberate payoff, merge the lines or vary the openings. |
| 17 | Stock metaphors, clichés, and purple prose | Dead, safe metaphors, forced analogies ("Think of it like a highway system for data."), and balanced-sounding lines that say nothing ("unlimited potential, but also unlimited risk"). | Ask "What does that even mean?" and replace dead metaphors with literal description. Project-native metaphor that earns its place stays (Baseline 6). |
| 18 | Vague attribution and phantom sources | "Experts argue", "Studies show" with a figure and no source, or a named source attached to a claim it does not make. | If you can't name the expert, you don't have a source. Verify every quote and figure against the primary page, and never invent a source to fill the gap. |
| 19 | Synonym cycling | One concept renamed from sentence to sentence ("a dashboard becomes an interface, then a portal, then the analytics hub"), so readers wonder whether the subject changed. | Pick the exact term and reuse it. This matters most in documentation. |
| 20 | Sycophancy and chatbot residue | Assistant pleasantries ("I hope this helps", "Certainly!", "You're absolutely right!") and prompt echoes that repeat the request back before answering. | Inspect the first and last lines of any assisted draft and strip assistant pleasantries or prompt echoes. |
| 21 | Blandness: the average choice | Edits that fill unspecified details with the average choice and smooth away rare, precise specifics. | Compare the edited draft against the raw notes and put back the specifics the edit smoothed away. Do not invent specifics the source did not have (semantic lock). |

## Relationship to engineering deslop

| | Code (`engineering.md`) | Prose (this file) |
|---|---------------------------|-------------------|
| **Target** | Comments, defensive code, `any`, nesting | Sentences, structure, voice |
| **When** | Engineering persona / code critique | Writing artifacts + all agent prose |
| **Merge together?** | Only on mixed artifacts; declare both domains |
