---
name: person-interview
description: Use when someone wants posts written in their name and there is no byline/person.md yet, when they ask to be interviewed about their work, or when they want to add facts, stories or off-limits topics to their person file.
license: Apache-2.0
---

# Person interview

## Overview

Every other byline skill writes from one file: `byline/person.md` in the person's working folder. It
holds what the person actually said about their work: facts with a number, a name, a date or an
event, and stories in their own words. This skill fills that file through a short first interview of
four questions, and adds to it later.

The file is only as good as its specifics. A post built on "I help companies grow" reads like anyone's;
a post built on "In March we cut onboarding from 14 days to 3 for a 40-person clinic" reads like theirs.

## Rules for the whole interview

- **One question per message.** Never stack two questions, and never send the list of questions ahead.
- **The person's language.** Talk in the language they write in, and save facts and stories in that
  language. Section headings and field names in the file stay in English, exactly as in the template.
- **Record only what the person said.** No rounding up ("about 30" stays "about 30"), no titles or
  results they did not state, no context from general knowledge, no guessing a company's size or field.
  If something is unclear, use the one follow-up for it; otherwise leave it out.
- **At most one follow-up per question.** An answer with no number, name, date or event gets one
  follow-up that asks for the specific ("Which client was that, or what changed in numbers?"). Whatever
  the second answer is, move on. Never a second follow-up on the same question. If the answer is
  still vague, save it as an `S` entry only if it is a case told as a sequence of events; otherwise
  save nothing from it.
- **Private means off limits.** If at any point the person asks to keep something private or out of
  posts, do not put it in a fact or story; add it to the off-limits list at once, by name (see
  "Off limits" under "Turning answers into entries").
- **"Skip" is a fine answer.** Move to the next question without comment.

## Start: is there a file already?

Look for `byline/person.md` in the working folder.

- **It exists:** go to "Adding to an existing file" below.
- **It does not exist:** run the first interview.

## The first interview: four questions

The first interview asks four questions before the first post. Everything else waits for later (see
"More questions, for later").

### The opening message

Before question 1, in the same message and in the person's language, say in one or two sentences:
there are four questions; "skip" works for any of them; or they can paste a few facts about their work
instead and you will work from those. Then ask question 1. Nothing else goes into that message.

### The four questions, in this order

Ask each in your own words, in the person's language, one per message.

| # | Intent | What to listen for |
|---|---|---|
| 1 | What you do and for whom, told through one recent concrete case | Role, the kind of client, one real situation |
| 2 | A result you can put a number or a name on | The number, the unit, the time frame, who it was for |
| 3 | Who should read the posts | Audience: the people whose opinion or decision matters to the person |
| 4 | What must never be mentioned in a post: a client, an employer, a number, a topic | Each item, by the name they use |

Apply the one-follow-up rule to questions 1 and 2 only. Questions 3 and 4 get no follow-up, except
the single ask for the name of an off-limits item (see "Off limits" under "Turning answers into
entries") and the ask about an entry that mentions an off-limits item (below).

If the answer to question 3 also says what the posts are for, that is the Goal.

Off limits: each item becomes one `X` entry. "Private means off limits" covers what the person flags
while answering, which is never recorded. This paragraph covers an item named at question 4 that an
entry you already recorded mentions: keep that entry and ask whether to remove it; remove it only if
they say yes. If several entries are involved, ask about them in one message.

### If they paste facts instead of answering

The pasted text is their answer to questions 1 and 2. Turn it into entries by the rules in "Turning
answers into entries", with no follow-up, then ask questions 3 and 4.

### Basics that are not asked for

- **Language:** the language the person writes to you in, as a language code (`en`, `ru`, `de`, ...),
  unless they said the posts will be in another language.
- **Channels:** the channels the person named in their request or answers, from this list:
  `linkedin, x, threads, telegram, newsletter`. If they name another place, say that byline writes for
  these five and record those that apply. If they named none, leave `Channels` empty and do not ask.
- **Goal:** record it only if the person said what the posts are for. Otherwise leave it empty and do
  not ask.
- **Name and Role:** fill them in from what the person says along the way (Role usually comes from
  question 1, and is what they said they do, without a pronoun). If the name never comes up, leave the
  field empty and mention it at the review.

An empty basic is fine: the skill that needs it asks for it.

## Turning answers into entries

- **In the first person.** Write every fact, story and off-limits entry the way the person said it,
  in the first person ("I", "we"). Never add their name, or "he", "she" or "they" for them.
- **Fact (`F`):** one sentence that carries a number, a name, a date or an event, as the person said
  it. One answer can give several facts. A statement with none of these is not a fact: do not save it
  as `F`.
- **Story (`S`):** two to six sentences, kept close to the person's own words. Use it for answers to
  the later questions A, B and C and for any case told as a sequence of events. Trim filler; do not
  polish or add.
- **Off limits (`X`):** one line per item, in the person's own words and with the name they used (a
  client, an employer, a product). The other skills recognise the item in a draft by that name, so a
  description without the name is not enough: "a logistics client" is a description, the name is what
  that client is called. If they gave no name, ask for it once; if they will not
  give it, save their wording and tell them the entry cannot be matched by name.
- Ids start at `F1`, `S1`, `X1` and count up in the order you record them.

## Saving

1. Create the folder `byline/` in the working folder if it is missing.
2. Write `byline/person.md` in exactly this format (the comment line included):

```markdown
# Person file
<!-- byline person file, format 1. Edit it by hand whenever you like. -->

## Basics
- Name:
- Role:
- Goal:
- Audience:
- Channels:
- Language:

## Facts
- F1: one sentence with a number, a name, a date or an event

## Stories
- S1: two to six sentences in the person's own words

## Off limits
- X1: a topic, client, number or employer never to mention
```

   The `F1`, `S1` and `X1` lines above are examples of the shape. Replace the example entries with
   the person's real ones; delete an example line if there is nothing to put in its place. Never
   save an example line as an entry. `Channels` is a comma list such as `linkedin, newsletter`. A
   section with nothing in it keeps its heading and has no entries.
3. Show the whole file to the person.
4. Ask whether anything is wrong or missing, and fix what they point out.
5. Tell them the file is plain text at `byline/person.md` and they can edit it by hand at any time.
6. Tell them, as a statement and not a question, that there are three more questions (a mistake or a
   belief they dropped, something people in their field get wrong, the story of why they do this
   work), that answers to them give posts more to stand on, and that they can ask for them at any
   time. Do not ask them now unless the person says so.

## More questions, for later

| # | Intent | What to listen for |
|---|---|---|
| A | A mistake you made, or a belief you dropped, and what changed your mind | The old belief, the event that changed it |
| B | Something people in your field get wrong, and what you saw that shows it | The claim and the case behind it |
| C | The story you tell when someone asks why you do this work | The story in their words |
| D | What the posts are for (only when `Goal` is empty) | Goal: for example, find clients for a consultancy, get hired as a CTO, build an audience for a book |

Ask them only when:

- the person asks for more questions or a longer interview; or
- another skill sent the person here because the file lacks a kind of material. Then ask only the
  question that fits what is missing.

Never ask them as part of the first interview unless the person asked for it. If the person asks for a
full or long interview at the start, run the first four questions, save and show the file, then go on
to these.

Ask each in your own words, in the person's language, one per message. The one-follow-up rule
applies. Append new entries by the rules in "Adding to an existing file".

## Adding to an existing file

1. Read `byline/person.md`. If it has no `## Facts` section or does not follow the format above, do
   not rewrite it silently: say what is missing or different and ask whether to repair it. A repair
   keeps every existing entry and id as it is.
2. Summarise it in one line ("You: Role, writing for Audience on Channels, 6 facts, 2 stories, 1
   off-limits item"), leaving out any field that is empty.
3. If another skill sent the person here for a specific kind of fact, skip the open question and ask
   the one that fits what is missing (as in "More questions, for later"). Otherwise ask what they want
   to add: a new result, a story, an off-limits item, a change to the basics, or answers to the
   questions under "More questions, for later".
4. Ask for it with the same rules (one question per message, one follow-up for specifics).
5. Append new entries after the last one in their section. A new id is the highest existing number in
   that section plus one. Never renumber, never reuse an id, never reorder.
6. Change or delete an existing entry only when the person asks for that entry by name or content.
7. Show the changed lines, then the path, and remind them they can edit the file by hand.

## Example (invented person)

> Agent: Four questions; "skip" works for any, or paste a few facts instead. What did you do for a
> client recently? Pick one case.
> Person: I help small clinics with their booking systems.
> Agent: Which clinic was the last one?
> Person: A dental practice in Leeds, in September. No-shows went from 22% to 9% after we added SMS reminders.

Saved as `- F1: In September a dental practice in Leeds went from 22% to 9% no-shows after we added SMS
reminders.` Role: helps small clinics with booking systems. The first answer alone would not have
made a fact.

## Common mistakes

- Asking two questions in one message.
- Starting without saying how many questions there are.
- Asking for the language, the channel or the goal in the first interview instead of taking them from
  what the person wrote or leaving them empty.
- Going on to the later questions when the person did not ask for them.
- A second follow-up after a vague answer. One, then move on.
- Writing "over 20%" when they said "22%", or "a leading clinic" when they said "a dental practice".
- Saving a general opinion as a fact. Facts carry a number, a name, a date or an event.
- Translating the person's answers into English, or translating the headings out of English.
- Renumbering ids after adding or removing entries. Other skills cite ids in drafts and angle cards.
- Overwriting an existing file instead of reading it and appending.
