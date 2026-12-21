Adapted from pstack by Lauren Tan (MIT). Merges its `technical-writing` and `unslop` skills, shortened for project docs.

# Writing style

Write so a tired engineer understands on the first read.

- Cut every word that does no work.
- Use the short, everyday word: "use", not "utilize".
- When a rule makes a sentence worse, fix the sentence another way or leave it alone.
- Write the real symbol, file, flag, or command name, not a synonym or a description of it.
- Don't invent jargon. Say what a named pattern means the first time.
- Be specific. Not "schema changes can cause issues" but "a column rename fails the build".

## Pick the mode first (Diátaxis)

One section, one mode. Split and link instead of mixing.

- **How-to: steps to a goal.** Assume competence. Action only. Name the section by the task. (README setup, TESTING commands.)
- **Reference: facts for lookup.** Only describe. Be dry, complete, and sure. Mirror the structure of the thing described. (DATABASE tables, APP_MAP, GLOSSARY.)
- **Explanation: understanding and why.** One bounded topic: decisions, history, constraints, alternatives. Opinion is allowed here and nowhere else. (ARCHITECTURE decisions.)
- **Tutorial: learning by doing.** Every step produces a visible result, and you say what the reader should see. Rare in project docs.

## Sentences (Google developer style)

- Talk to the reader as "you", in the present tense.
- Say who does what. Passive is fine only when the actor is unknown or beside the point.
- Write instructions as commands. Put the condition before the instruction and the common case first.
- No buzzwords, no figurative language, no "please", and never "simply", "easy", or "quickly" in a procedure.
- Link with words that say where the link goes.
- Headings carry the point, in sentence case. One h1 per page, no skipped levels.
- Numbered lists for sequences, bullets for everything else. Keep items parallel.
- Code goes in code font. UI elements go in bold.

## One thing at a time (STE)

- One instruction per sentence. One thought per sentence everywhere else.
- Split instructions longer than about 20 words and other sentences longer than about 25.
- Put the warning or condition before the step it guards.
- Give each word one meaning, and pick one word per action.

## No sentence open to two readings (Global English)

- Keep words like "only" and "not" next to the word they change.
- Break up long noun strings.
- Make every "it", "they", and "this" point at one obvious thing.
- Call each thing by one name, everywhere. In a project with a GLOSSARY, that name is the canonical term.
- Skip idioms, colloquialisms, and metaphors.

## Unslop

Scan for these patterns, then rewrite. Rule numbers are pstack's stable ids; rule 13 is left out here.

3. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring...").
5. No vague attributions ("experts believe"). Name the source or delete.
7. No AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
8. Say "is" or "has", not "serves as", "stands as", "boasts", "features".
9. No "not just X, but Y". State the point.
10. Don't force ideas into threes.
11. One name per thing. Repeat it.
12. No "from X to Y" unless X and Y sit on a real scale.
14. A colon goes before a list or an example, never mid-sentence as a connector.
15. Don't bold every proper noun or acronym.
16. No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that adds new detail is fine.
17. Sentence case headings.
18. No decorative emojis.
19. Straight quotes.
20. No chatbot phrases ("I hope this helps!", "Let me know if...").
22. No praise or agreement openers. Respond directly.
23. Cut filler. "In order to" becomes "to". Delete "it is important to note that".
24. One hedge at most: "may".
25. No generic conclusions. State specific plans or facts.
26. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word.
27. Say what it does, not how it feels. Name the mechanism or the number. Cut a sentence that could appear unchanged in another project's docs.
28. One idea per sentence. Split a sentence the reader has to reread.
29. Active voice. Name the actor unless it is unknown or doesn't matter.
30. Cut adverbs or use a stronger verb. Give the number.
31. Use the plain word: "use", not "utilize" or "leverage".
32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations in prose.

Template headings, formats and token names win over these rules: keep headings such as `## Threat surface` and tokens such as `surface`, the em dash formats (`OQ-n — question — who decides`, `AD-1 — {decision}`), the `→` in table cells and change maps, and the terse bullet style the templates ask for.
