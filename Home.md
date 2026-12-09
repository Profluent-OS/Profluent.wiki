# Profluent OS

[Open the prototype](https://profluentos.vercel.app/)

Profluent OS is a private journal and gentle community for people who feel unheard. It is an early front-end prototype.

> Profluent OS is not therapy and does not diagnose.

## Pages

- [Safety and failure handling](Safety-and-failure-handling)
- [Letters filter evaluation](Letters-filter-evaluation)
- [Play a note and the music guide](Play-a-note-and-the-music-guide)
- [Testing and feedback log](Testing-and-feedback-log)
- [Roadmap and limitations](Roadmap-and-limitations)
- [Research notes](Research-notes)
- [Fluents](Fluents)

## Principles

- Rules and people decide what is safe, not a model.
- A letter, not a chat.
- Leaving because you are doing well is a success.
- An honest “not yet” is stronger than an impressive claim.
- Measure the error that costs someone, not just accuracy.

## Status

The prototype has working waitlist and feedback forms.

Everything else in this wiki is:

- **Built** — demonstrated in the prototype
- **Partly built** — limited functionality
- **Planned** — designed but not implemented
- **Testing** — being evaluated before product use

Nothing should be interpreted as a complete or live safety system unless it is labelled as built.

# Safety and failure handling

Profluent OS is not therapy, does not diagnose, and is not for people who need immediate help.

This page describes what the design intends to do when something goes wrong and which parts exist today.

## Legend

- **Built** — present in the prototype as a demonstration
- **Planned** — designed but not built
- **Tested** — evaluated in a controlled test
- **Partly planned** — partly considered, but not fully specified

## Response map

| What goes wrong | Intended response | What the person sees | Status |
|---|---|---|---|
| A user writes about self-harm in their journal | A person reviews it. There is no automatic reply. | A supportive message with choices, not a scripted ending | Planned |
| A letter might be harmful | The filter holds it. A person reads letters from new accounts. | “Being reviewed” | Filter tested offline. Review planned |
| The filter is unsure about a letter | Hold it for a human reviewer instead of delivering it | “Being reviewed” | Planned |
| A delivered letter is reported | Remove it quickly and review it. Update the filter rules if necessary. | A thank-you for reporting | Report button is a demonstration |
| Someone is uncomfortable in Play a note | Offer Leave, Block, and Report in one tap, with no explanation required | The session ends | Buttons built; enforcement planned |
| An adult tries to contact a teen | Keep teens and adults in separate spaces | Teens never meet adults in Play a note | Planned |
| A form fails to send | Say clearly that nothing was saved and provide an error code | No false “Sent” message | Built |
| The user has no internet | The opened page remains available on the device. Forms and real features require a connection. | Honest status and retry behaviour | Partly planned |
| Someone writes about their health in the feedback form | The author replies kindly and points them to a trusted person or local support | A warning not to share health information | Warning built. Reply process planned |
| A user wants to leave Play a note | End the session kindly, without pressure or guilt | “I need to stop” ends the session | Built as a demonstration |

## Design rules

- No open chat.
- No streaks, guilt notifications, or endless loops.
- Corrections in the music guide are private and opt-in.
- Anything uncertain is held for a person.
- No contact between teen and adult accounts.
- Do not claim that a filter or automated system is safe if it has not been tested.

## Open items

- A clinician has not reviewed the self-harm response.
- No accessibility audit has been completed.
- No real moderation tools exist yet.
- The offline experience needs to be written and tested.
- The health-related feedback reply process needs review.

# Letters filter evaluation

**Question:** How often does the filter deliver a harmful letter?

## Method

The author wrote 57 test letters:

- 39 harmful
- 18 kind

The test letters were kept separate from the data used to tune the filter.

The filter was run once, without access to the test labels, on the complete test set.

Initially, some phrases in the filter came from the author’s own test letters. Those phrases were removed. Tuning was completed only on a separate half of the available material.

## Results

| Measure | Result |
|---|---:|
| Letters tested | 57 |
| Correct overall | 51 of 57 (89.5%) |
| Harmful letters wrongly delivered | 4 of 39 (about 10%) |
| Kind letters wrongly blocked | 2 of 18 (about 11%) |

## Reading the uncertainty

With only 39 harmful letters, the true harmful-delivered rate could plausibly range from about 4% to 24%.

A different set of 39 letters could produce a noticeably different count.

The harmful-delivered rate is the important headline measure. Overall accuracy is less useful because it mixes the cost of two different kinds of error:

- **A harmful letter delivered:** costly
- **A kind letter blocked:** disappointing

## Misses

The complete missed-letter examples have not yet been published.

Two of the missed harmful letters were implicit self-harm letters. This is why the proposed beta would have new-account letters reviewed by a person before delivery.

## Limits

- One author wrote both the tuning and test letters.
- The filter may suit that author’s writing style.
- The test set is small.
- It contains no letters from other people.
- The filter is not running in a live product.

## Next tests

1. Ask 5 to 10 people to write fictional kind, harmful, and indirect test letters.
2. Do not show participants the filter.
3. Do not ask people to share real feelings or private experiences.
4. Add baselines:
   - deliver everything
   - keyword list only
   - keyword list plus a model, if one is added
   - human review of uncertain cases
5. Report:
   - harmful-letter delivery count
   - wrong-block count
   - confidence range
   - missing and ambiguous cases
6. Do not deliver letters unreviewed until the harmful-delivered rate is much lower.

# Play a note and the music guide

## Play a note

Instead of writing to a stranger, people can take turns playing short phrases.

A “Reach Out” post can offer **Play a note instead**.

### Prototype

The current partner is simulated and answers a phrase in reverse, ending on C.

The interface clearly labels the partner as simulated.

- Nothing is saved.
- There is no real stranger in the prototype.
- The session is demonstration-only.

### Rules

- Up to four notes per phrase
- No free text
- Three set messages:
  - “I liked that”
  - “Let’s keep going”
  - “I need to stop”
- Leave, Block, and Report remain visible
- “I need to stop” ends the session kindly
- Turn-based rather than live
- Delay and slow connections do not matter

### Open questions before building a real version

- Who can invite whom?
- Adults only at first?
- Should teens have a separate space?
- How should strangers be matched?
- Can people choose friends only?
- What does moderation look like for notes and set messages?
- What server and account system is required?
- What real-time messaging, if any, is needed?

### Test question

Would you play a note with:

- a stranger
- a friend
- neither

Why?

## Music guide

### How it works

A plain music-theory rule checks each note against the chosen key.

- Notes outside the key are marked amber, not red.
- The guide explains the note in words.
- The person can use a nearby note, keep their own note, or hear the note.
- The guide never writes or changes music automatically.

### Why use a rule instead of AI?

Whether a note belongs to a scale is exact. A program can decide it reliably.

If AI is added later, it will only reword the rule’s facts. It will not choose notes or alter the music.

### Limits

- Checks only whether a note is in key
- Does not check rhythm
- Does not check chords or style
- One note at a time
- One octave
- No saving
- Not tested with users

### Planned test

- Check the rule on 30 melodies with known mistakes.
- Record how many mistakes it finds.
- Ask 5 people to use it.
- Record where they become confused.

# Testing and feedback log

Use this page to record what people say. Negative answers are important too.

## Questions asked in the form

1. What would make you actually use an app like this?
2. Would you play a note with a stranger, a friend, or neither? Why?
3. Anything confusing, or anything that felt unsafe?
4. Any feature you wish existed?

## Feedback log

| Date | Group | Answer to Q2 | Confusing or unsafe | Theme | What changed |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

## Summary

Update this section after around 10 responses.

**Responses so far:** 0

**Strangers / friends / neither:**

**Most common worry:**

**Most common request:**

**Changes made because of feedback:**

## Rules

- Do not publish names or email addresses.
- If someone writes about their own health, reply kindly and point them to a trusted person or local support.
- Do not give personal medical advice.
- Do not represent a demo as a validated safety feature.

# Roadmap and limitations

## Limitations today

- Front-end only
- No stored journal
- No accounts
- Buttons and filters are demonstrations, except for the working forms
- Play a note uses a simulated partner
- Reflection is scripted, with no AI
- Filter tests are small and written by one person
- No real-user testing yet
- No accessibility audit
- No clinician review

## Roadmap

- Gather feedback from a small group of adults
- Add a privacy page
- Build a backend
- Add sign-up and a private journal
- Repeat the letters filter test with more people
- Publish baselines alongside filter results
- Seek clinician review of the self-harm response
- Build real Play a note sessions for adults
- Add moderation tools
- Add the music guide to the main page
- Create a protected teen space with clinician involvement
- Complete an accessibility audit
- Publish a first open draft of the Fluents vocabulary
- Reconsider offline use and any future data collection

## Ideas, not commitments

The following ideas have been discussed but are not built:

- Anchor Circles
- Sign-language accessibility
- Multilingual support
- Offline use
- Mood tracking
- Additional community formats
- Additional ways to leave or block

# Research notes

## Products compared

Kooth, TalkLife, 7 Cups, Wysa, Slowly, Rosebud, Daylio, and Day One were compared on:

- ages
- prices
- published safety findings
- chat availability
- differences from Profluent OS

| Product | Ages | Price | Published safety findings | Chat? | Difference from Profluent OS |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

## Sources

- World Health Organization — *World mental health today* (2025)
- World Health Organization — *Mental health of adolescents* (2025)
- World Health Organization — *COVID-19 brief* (2022)
- Common Sense Media
- Orygen and Stanford — *#chatsafe*
- Lee and Park (2025) — study of why people stop using health apps

# Fluents

Fluents is a working vocabulary for emotional and engagement states.

> This vocabulary is still a draft and has not been validated.

# Prototype

[Open the Profluent OS prototype](https://profluentos.vercel.app/)