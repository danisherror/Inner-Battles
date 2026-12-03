# Essays: Single Articles on Wider Questions

## Prompt for a new session

In a new session, say **"continue with the next essay from Essays.md"**. The instructions below are for Claude:

> Read this file, `Silence/index.md` (the model essay: its shape, tone, length and the checking note at the end) and the README status table. Pick the first essay in "Suggested order" below that is not marked ✅ (after that list, take the first unmarked one in the tables, top to bottom). Then:
>
> 1. **Write** `<Id>/index.md` (Id in Title-case with hyphens, e.g. `Honesty-and-white-lies`) as one generic article drawing on all six lenses together, with no per-religion sub-articles. Follow the section shape listed under "Essays" below, using `###` headings and plain, direct language, at roughly the length of Silence. Link to related existing articles with relative paths such as `../Wrath/what-it-is/modern.html`. If the subject touches self-harm, abuse or danger, include the IASP helpline link as Silence does.
> 2. **Check every quotation** against a source page before using it: Bible on Bible Gateway (state the edition it actually serves), the Gita on holy-bhagavad-gita.org, suttas through the SuttaCentral bilarasuttas API, Dhammapada on Access to Insight, and classics on MIT Classics, Wikisource or Perseus. Check research details in Crossref and read the abstract. If a page cannot be loaded, paraphrase and say so; never quote unchecked wording. End with **Sources** and a dated note saying what was checked, what was read only in abstracts, and what was not checked.
> 3. **Register it** in `sins.json` (`"kind": "essay"`, `"article": true`, a one-line `tagline`, and `related` ids of existing topics), then run `npm run render`, `npm run check`, `npm test` and `npm run lint`, and confirm every `../` link in the new page resolves to a file.
> 4. **Update the docs:** mark the essay ✅ in this file (in the table and in "Suggested order"), and add a row to the README status table.
> 5. **Stop and report** what was written and what was checked. Commit or deploy only when asked; when asked, commit on `main` with a plain message and no AI attribution (see CLAUDE.md), then `git push origin main`. The push deploys to production on Vercel; smoke-test https://seven-sins-liard.vercel.app/<Id>/ afterwards.
>
> One essay per session unless told otherwise.

Essays are single articles, like [Silence](Silence/index.md), that draw on every lens together (Modern, Hinduism, Upanishads, Christianity, Buddhism, Philosophical) rather than splitting into five topics × six lenses. Each one asks a practical question with two sides, and each follows the same shape:

1. What the traditions agree on (and where they differ)
2. The benefits
3. The drawbacks, or when it becomes harmful
4. When to do it
5. When not to
6. A short test or rule of thumb to finish
7. **Sources**, and a note saying what was checked

To add one: write `<Id>/index.md`, add an entry to `sins.json` with `"kind": "essay"` and `"article": true`, and run `npm run render`. Mark it ✅ here once it is written and its quotations have been checked.

The source ideas below are starting points from memory. Check every quotation against its page before publishing, as for Silence.

---

## 1. Speech and honesty

| Essay | The question | Tension | Possible sources |
|---|---|---|---|
| **Silence** ✅ | When should we stay silent, and when does silence do harm? | Restraint vs. duty to speak | Written 2026-12-03 |
| **Honesty and white lies** ✅ | Is it ever right to lie, or to hold back the truth? | Truth vs. kindness | Written 2026-12-03 |
| **Criticism and feedback** ✅ | When should we correct someone, and how? | Helping vs. hurting | Written 2026-12-03 |
| **Apology** ✅ | When should we apologise, and when is "sorry" empty or wrong? | Accountability vs. self-erasure | Written 2026-12-03 |
| **Promises and vows** ✅ | When should we make a promise, and is it ever right to break one? | Keeping faith vs. changed circumstances | Written 2026-12-03 |

## 2. Relationships with others

| Essay | The question | Tension | Possible sources |
|---|---|---|---|
| **Forgiveness** ✅ | When should we forgive, and does forgiving mean forgetting or reconciling? | Release vs. justice and safety | Written 2026-12-03 |
| **Saying no** ✅ | When should we refuse, and when is refusing selfish? | Boundaries vs. service | Written 2026-12-03 |
| **Helping others** ✅ | When does help help, and when does it enable or control? | Compassion vs. dependence | Written 2026-12-03 |
| **Trust** ✅ | When should we trust someone, and how far? | Openness vs. caution | Written 2026-12-03 |
| **Ending a relationship** ✅ | When should we walk away from a friendship, partner or family member? | Loyalty vs. self-protection | Written 2026-12-03 |
| **Competition** ✅ | When does competing make us better, and when does it poison us? | Striving vs. envy | Written 2026-12-03 |

## 3. The self

| Essay | The question | Tension | Possible sources |
|---|---|---|---|
| **Solitude** ✅ | When is being alone healthy, and when is it withdrawal? | Renewal vs. isolation | Written 2026-12-03 |
| **Ambition** ✅ | When is ambition good, and when is it greed or pride? | Striving vs. attachment | Written 2026-12-03 |
| **Self-care and self-denial** ✅ | When should we put ourselves first, and when should we deny ourselves? | Rest vs. discipline | Written 2026-12-03 |
| **Comparison** ✅ | Is comparing ourselves to others ever useful? | Learning vs. envy | Written 2026-12-03 |
| **Changing your mind** ✅ | When should we change our beliefs, and when should we hold firm? | Humility vs. conviction | Written 2026-12-03 |

## 4. Mind and feeling

| Essay | The question | Tension | Possible sources |
|---|---|---|---|
| **Anger** ✅ | Is anger ever right, and when should it be expressed or held back? | Righteous anger vs. wrath | Written 2026-12-03 |
| **Expressing emotions** ✅ | When should we show what we feel, and when should we contain it? | Openness vs. restraint | Written 2026-12-03 |
| **Fear** ✅ | When is fear wisdom, and when is it the enemy? | Caution vs. courage | Written 2026-12-03 |
| **Doubt** ✅ | When is doubt healthy questioning, and when does it paralyse? | Inquiry vs. indecision | Written 2026-12-03 |
| **Detachment** ✅ | When is letting go wise, and when is it avoidance or coldness? | Equanimity vs. indifference | Written 2026-12-03 |

## 5. Acting in the world

| Essay | The question | Tension | Possible sources |
|---|---|---|---|
| **Patience and waiting** ✅ | When should we wait, and when is waiting just delay? | Patience vs. procrastination | Written 2026-12-03 |
| **Obedience and rebellion** ✅ | When should we follow rules or authority, and when should we refuse? | Order vs. conscience | Written 2026-12-03 |
| **Taking risks** ✅ | When is a risk worth taking? | Boldness vs. prudence | Written 2026-12-03 |
| **Giving and generosity** ✅ | How much should we give, and when does giving go wrong? | Generosity vs. prudence | Written 2026-12-03 |
| **Rest and work** ✅ | How much should we work, and when is rest the right thing to do? | Diligence vs. overwork | Written 2026-12-03 |

---

## Suggested order

Start with the ones that link most closely to existing topics, so the related-topic links have somewhere to go:

1. **Forgiveness** ✅ (links to Resentment, Wrath)
2. **Honesty and white lies** ✅ (links to Denial and self-deception)
3. **Solitude** ✅ (links to Loneliness and isolation)
4. **Saying no** ✅ (links to Ego and validation, Burnout and apathy)
5. **Anger** ✅ (links to Wrath)
6. **Ambition** ✅ (links to Greed, Pride, Fear of failure and success)
7. **Detachment** ✅ (links to Delusion and the true self)
8. **Comparison** ✅ (links to Envy, Jealousy)

Then the rest in any order, one at a time, each checked before the next. Written so far, in table order: **Promises and vows** ✅, **Helping others** ✅, **Trust** ✅, **Ending a relationship** ✅, **Competition** ✅, **Self-care and self-denial** ✅, **Changing your mind** ✅, **Expressing emotions** ✅, **Fear** ✅, **Doubt** ✅, **Patience and waiting** ✅, **Obedience and rebellion** ✅, **Taking risks** ✅, **Giving and generosity** ✅, **Rest and work** ✅.
