---
name: notebook
description: >
  This skill should be used to read or update the learner's persistent learning record — when a
  tutor or practice session starts or ends, or when the user asks, in any language, "what have
  I learned about X", "my notebook", "save what I learned", "what should I review", "/notebook",
  "o que eu já aprendi sobre X", "o que preciso revisar". Stores a per-topic knowledge graph of
  propositions and reasoning chains, misconceptions caught, practice evidence, and items to retest,
  as Markdown files — as notes in the learner's Obsidian vault when one is connected.
metadata:
  version: "0.3.0"
  based-on: "LearnHarness (github.com/amosblomqvist/learnharness), AGPL-3.0"
---

# Notebook — the learning record

Keep a per-topic record that survives across sessions, inspired by the LearnHarness knowledge graph: **propositions** (nodes) and **reasoning chains** (premises that *jointly* imply a conclusion), linked to the sessions they came from, plus the practice evidence gathered on them.

Request or topic passed with the command, if any: $ARGUMENTS

**Language**: write entries and reply in the learner's language. The section headings of the record are fixed and always in English (`## Propositions`, `## To retest`, …), so any session in any language can find them; only their content follows the learner's language.

## Where it lives

Pick the first that applies:

1. **Obsidian vault** — the working folder (or a folder the learner names) contains `.obsidian/`. The record is one note per topic, written in the vault's own note standard. Follow `references/obsidian.md` exactly.
2. **Plain folder** — any other writable folder: a `learning/` folder with one file per topic, `learning/<topic-in-kebab-case>.md`, and `learning/index.md`. Follow `references/format.md`.
3. **No writable folder** (e.g. a chat with no connected folder): deliver the record in the vault format of `references/obsidian.md` as a downloadable file or in the chat, and say in one line that with the vault connected it would be saved automatically.

## Find the topic's record (identity)

A topic has exactly one record. Before reading or creating one:
- Search the record location for an existing record on the same topic — by title or file name, and by content (records contain the heading `## Reasoning chains`). A topic studied in another language, or under a broader or narrower name, is still the same record if its goal overlaps.
- If one exists, use it — never create a second file for the same topic. If two candidates fit equally, ask the learner which one.
- The record's title and file name are set once, at creation, and never change afterwards.

## Read (session start)

- Read the topic's record and skim records on neighboring topics.
- Extract: previous goal, propositions marked solid, misconceptions, "to retest" items, practice evidence, latest map.
- **Two different kinds of evidence**: the session log and practice log record what the learner actually answered; the proposition list is a map of domain knowledge met in lessons — **not** a mastery assessment. A proposition being present doesn't prove they understood or retained it; absence doesn't prove ignorance. Ground interpretations in dated evidence rather than turning one answer into a permanent judgment.
- Recorded confidence is self-reported, not an objective score.
- In a vault, notes the learner wrote themselves on the topic (without the record sections) are prior material: read them as evidence of what they have met, never as proof of mastery.

## Write (session end)

Update the topic's record — never delete history, only append or update status:
1. New propositions with a stable ID (`P12`), short statement, type (unconditional truth / derived), status (`solid` = demonstrated on an application check; `fragile` = hesitant or hinted correct answer; `untested`), and origin (date and session kind).
2. New chains: `P3 + P5 ⇒ P8`, with one line on why.
3. Misconceptions detected, with the wrong model named and whether it was repaired.
4. Items to retest (for the next practice); remove an item only when a retest passes, and say so in the log.
5. After a practice session, one practice-log line per problem: date, the propositions it exercised, mode (recall / discrimination / composition), highest hint rung used (R0–R5), outcome, the miss class if any, and the model solution in one or two lines.
6. A session-log entry: date, kind (`lesson`/`practice`), goal, what changed, notable evidence (a short quote of their reasoning when revealing).
7. The latest mermaid map.

Show the learner a two- or three-line summary of what was recorded, and where — not the whole note.

## Learner queries

"What have I learned about X?", "what should I review?": answer from the records, separating what was demonstrated (session and practice logs) from what was merely seen, and suggest the next action (a new lesson on the next map node, or practice on the to-retest items).
