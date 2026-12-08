# Writing style

How I write, for me and for any agent drafting or editing with me. This is a working doc. It changes every time I edit a draft, and when my edits disagree with a rule here, the edits win.

**Keeping it up to date:** after each round of edits to a draft, compare the draft with my edited version. When an edit establishes something new, update the rules and "Common corrections" in place. If an edit contradicts a rule, change the rule.

**This doc doesn't override "edit lightly".** When I write the prose myself, an editor fixes typos and grammar and leaves my sentences alone. This doc is for drafting from scratch, and for suggestions I can take or leave.

## The idea underneath

A post works an idea out in order and keeps only the steps that held up. Every sentence should pass one test: would I say it this way to someone who knows design systems?

## Rules

### Openings

Start sections with the problem or the claim, not background. "Tokens are only useful if they match Figma exactly" works better than describing the pipeline first.

In case studies, the lead sets out context and my role plainly, in the agreed wording. Don't open with a dramatic contrast like "Building components was the easy part."

### Explain, don't perform

Keep a rhetorical question only when it's one I'd really ask, like "Have you ever had to build a date picker from scratch?". Cut set-up questions ("where do you make a change?") and lines that exist to be punchy ("The layers are what make themes cheap", "Now try it for every product in every market"). Explain the point instead of landing it.

### Sentence rhythm

My sentences run fairly long and flow. Join related points with a comma, "and", or a spaced en dash ( – ) instead of splitting them into short sentences. Keep short sentences for the rare point that needs to stand alone, not for effect. Avoid runs of short, punchy declarative sentences ("So we built our own.", "There was a second reason, and it wasn't technical.").

Colons are my main way to introduce a point, a list or an example ("three packages in the monorepo: plain CSS, Tailwind and React Native"). Dashes are rare. When I use one, it's a spaced en dash ( – ), never an em dash.

### Precision and hedging

Make claims as strong as they can be while staying true. Add the qualifier that makes a claim accurate ("to make changes in the core", "in every theme and brand", "in the component layer"). Soften overstatements to something I'd defend: "a big part of the reason to run a pipeline at all", not "the whole job". Get small facts exactly right (a card's corner, not a button's). Never use vague hedges like "it's complex".

### Signposting

Use light signposts when they help the logic: "This means", "Most importantly", "also", "too", "already". Avoid formal ones (moreover, furthermore, additionally).

### Tell decisions as a story

When describing a project, tell decisions in the order they happened, with the reason: "When Neo started, we knew…", "They've already caught regressions…", "Because these tests were so valuable, we decided to enforce them". The story of the decision matters more than the rule it produced.

### Words

Use short, ordinary words and contractions. Use "I" for my work and "we" for the team's. Use British spelling.

### Put myself in it

Say what I've seen and how I reacted, plainly: "I've had to do it a few times as an engineer, but it's slow and laborious work", "The run testing a migration with no Figma file shocked me the most". Everyday idioms are fine when they're mine ("mark its own homework", "rather than vibes"). A short "Imagine…" that puts the reader in the situation is fine too. Drafts that only report what was done read as impersonal. This doesn't licence inventing reactions: see "Don't put words in my mouth".

### Show where the work sits

When there's more than one way to do something, name the other approaches and the people behind them with links, then say which we chose ("Cassie Groos is working on…, and others are writing…, but we decided to follow Murphy Trueman's…"). Give the counter-example too, when someone found the opposite (Stripe moving off an MCP server).

### Show the real thing

Where a post describes an artefact, show a short sample of it in a code block (a component's metadata file, a few lines of the `llms.txt` index) instead of only describing it.

### Name things once and keep the name

Once something has a name (primitives, semantic tokens, sub-brand, base layer), use that exact name every time. Don't vary it for style.

### Concrete examples

Use real things with real numbers: 1,200 icons, 13 React Native components in under two weeks, the green bar on a full battery. Never "for example, a team might…".

### Endings

Case studies end with a "What I learned" card. It's a deliberate format choice, not a summary of the post, so don't add a summary paragraph before it.

How-to posts end with "What's next": the concrete next step and why, tied back to the post's message ("next up with Neo is testing an MCP server… iterating from actual data rather than vibes").

### Summary cards

The Impact and "What I learned" cards are the easiest parts of a post to make generic, so they need the most care.

- **Impact:** say what I did specifically and why it was good, in the first person ("I built a benchmark that tests real models against Neo's agent tooling… so we could… decide what to improve from evidence instead of guesswork"). Not a list of what the system does, and not "we" where the work was mine. Include the number. Don't end every item with a benefit clause, especially one the body already explains ("and it cascades to all components"). Bold the key sentence or clause in each item, the one a skimmer should take away ("An agent migrated … in under 20 minutes from one prompt"), not just the numbers on their own. Tell an item as a story where it fits ("When we started on React Native, the first 13 components… took under two weeks").
- **What I learned:** the lead is the lesson as a short, plain instruction, specific to the project ("Make sure the CI pipeline enforces the rules."). The detail goes in the text under it, not in the lead. No general advice that could close any case study ("Work in the open"), and no "Don't X. Do Y." maxims. First person is fine ("I'd bring engineers in from day one.").

## AI detectors

If I check a post with an AI detector, paste only the prose: no MDX, image alt text, captions or card headings. Markup and alt text push the score up on their own. Judge the whole post, not individual sections. Short, list-shaped parts like the summary cards get flagged even when they're fine, and alt text is meant to read as literal description.

Don't put drafts through a "humaniser". It beats the detector by adding filler, "etc.", exclamation marks and roundabout phrasing ("the tools they are used to using"), and the writing gets worse.

## Don't put words in my mouth

When drafting for me, don't invent opinions, feelings or judgements ("the easy part", "the whole job"). If a line states a view I haven't given, flag it for me to check instead of writing it as mine.

When suggesting changes to a draft, build on my sentences: add a missing qualifier, cut a repeat, move a paragraph, write the occasional opener. Don't rewrite whole sections in a new voice. When I've been offered a full rewrite, I've kept my own wording and only the few changes that made the most difference.

## Avoid

- Em dashes. Use a spaced en dash ( – ) sparingly, or a comma or full stop.
- Exclamation marks, bold in body text (bold key sentences in the Impact card are fine), bullet lists in prose.
- "etc." at the end of a list. Say the items that matter and stop.
- Jokes the reader has to decode.
- Sentences that announce what the post will do.
- AI vocabulary: delve, crucial, robust, landscape, navigate, realm, seamless, leverage, pivotal, moreover, furthermore, additionally.

## Checklist

Drafting:

1. Open each section with the problem or claim.
2. Name each concept once and reuse the name.
3. Use real examples with numbers.
4. Tell decisions in order, with the reason.

Editing:

1. Read it aloud. Rewrite anything I wouldn't say.
2. Swap long words for short ones and add contractions.
3. Check each claim: is it exactly right, and qualified only as much as it needs to be?
4. Cut punchlines that only exist for effect.
5. Remove anything from "Avoid".

## Common corrections

What agent drafts tend to do, and what I change it to.

| Draft habit                             | My version                                                                        |
| --------------------------------------- | --------------------------------------------------------------------------------- |
| Short sentences, split for effect       | Longer, flowing sentences joined with commas and en dashes                        |
| Punchy one-liners on their own          | Explain the point; short sentences only for concrete consequences                 |
| Set-up questions answered straight away | Only questions I'd really ask                                                     |
| No signposting                          | Light signposts: "This means", "Most importantly", "also"                         |
| Present-tense rules                     | Decisions told in order, with the reason                                          |
| Bold, absolute claims                   | The exact qualifier; overstatements softened                                      |
| Opinions or feelings I didn't give      | Cut, or flagged for me to check                                                   |
| A benefit clause on every summary item  | The fact and the number; bold the key sentence, not just the number               |
| General advice as lesson leads          | A plain instruction specific to the project, detail underneath                    |
| Long, list-heavy lead lines             | A short lead, with the list moved into the text under it                          |
| Impersonal report of what was done      | My own experience and reactions, where I've given them                            |
| Impact items about what the system does | What I did specifically and why it was good, as "I"                               |
| One approach presented as the answer    | Other people's approaches named and linked, then our choice and a counter-example |
