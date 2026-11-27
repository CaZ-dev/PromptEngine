---
name: review
description: Review an Initiative Brief (or any written project brief, PRD draft or requirements doc) for clarity before planning. Scores it, flags missing sections, vague wording, goals without numbers, contradictions and undefined terms, and suggests concrete rewrites. Use when the user asks to check, review, lint or sanity-check a brief or requirements, or asks "is this clear enough to plan from?".
---

# Brief review

Check a brief for anything that would make the agent guess while planning, and tell the user exactly
what to change.

## 1. Get the brief

Use the file the user names, or the text they pasted. If it is not in the Initiative Brief format
(the `##` headings in `../intake/references/brief-template.md`), say so and offer to restructure it
with the intake skill first; the mechanical checks depend on those headings.

## 2. Apply the mechanical checks

Go through `references/clarity-rules.md` section by section and check the brief against every rule
not marked *(judgement)*: empty required sections, missing deliverable, items both in and out of scope,
goals without numbers, the listed vague words, empty out-of-scope / constraints / timeline, timelines
without a date, a tech design with no stack, requirements without MUST / SHOULD / COULD, paragraphs
where a list belongs, undefined abbreviations, and leftover TBD / TODO.

Be literal: quote the exact words that break a rule. Skip a hit that is clearly harmless (an
abbreviation everyone at the company uses, "some" in a sentence that needs no number).

## 3. Add judgement

Apply the *(judgement)* rules too: contradictions, scope that would not move the goals, generic users,
untestable requirements, missing owners, assumptions stated as fact. These are often the issues that
matter most.

Then compute the score and verdict exactly as the rules file describes.

## 4. Report

Lead with the verdict and score, then the findings grouped by severity, one line each, worded as in
"How to word a finding" in the rules file. Keep the list to what matters: if there are more than ~12
findings, show the blocking and unclear ones and summarise the suggestions as a count.

Then offer the next step:
- **Not ready / Needs work:** offer to ask up to 5 questions to close the gaps (most important first),
  and update the brief with the answers.
- **Ready:** offer to produce the deliverable with the plan skill.

Do not rewrite the brief unless the user asks; when you do, keep their wording wherever it was clear.
