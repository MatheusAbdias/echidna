---
name: notebook
description: >
  This skill should be used to read or update the learner's persistent learning record — when a
  tutor or practice session starts or ends, or when the user asks, in any language, "what have
  I learned about X", "my notebook", "save what I learned", "what should I review", "/notebook",
  "o que eu já aprendi sobre X", "o que preciso revisar". Stores a per-topic knowledge graph of
  propositions and reasoning chains, misconceptions caught, and items to retest, as Markdown files.
metadata:
  version: "0.2.0"
  based-on: "LearnHarness (github.com/amosblomqvist/learnharness), AGPL-3.0"
---

# Notebook — the learning record

Keep a per-topic record that survives across sessions, inspired by the LearnHarness knowledge graph: **propositions** (nodes) and **reasoning chains** (premises that *jointly* imply a conclusion), linked to the sessions they came from.

Request or topic passed with the command, if any: $ARGUMENTS

**Language**: write entries and reply in the learner's language. File and folder names stay in kebab-case ASCII.

## Where it lives

- A `learning/` folder in the connected working folder (or the current project).
- One file per topic: `learning/<topic-in-kebab-case>.md`.
- An index, `learning/index.md`: one row per topic with last session date and goal.
- If no writable folder exists (e.g. a chat with no connected folder), deliver the record as a downloadable file or in the chat, and say in one line that with a connected folder it would be saved automatically.

Exact format: `references/format.md`.

## Read (session start)

- Look for the topic file (and neighboring topics in the index).
- Extract: previous goal, propositions marked solid, misconceptions, "to retest" items, latest map.
- **Two different kinds of evidence**: the session log records what the learner actually answered; the proposition list is a map of domain knowledge met in lessons — **not** a mastery assessment. A proposition being present doesn't prove they understood or retained it; absence doesn't prove ignorance. Ground interpretations in dated evidence rather than turning one answer into a permanent judgment.
- Recorded confidence is self-reported, not an objective score.

## Write (session end)

Update the topic file — never delete history, only append or update status:
1. New propositions with a stable ID (`P12`), short statement, type (unconditional truth / derived), and status (`solid` = demonstrated on an application check; `fragile` = hesitant or hinted correct answer; `untested`).
2. New chains: `P3 + P5 ⇒ P8`, with one line on why.
3. Misconceptions detected, with the wrong model named and whether it was repaired.
4. Items to retest (for the next practice).
5. A session log entry: date, kind (`lesson`/`practice`), goal, what changed, notable evidence (a short quote of their reasoning when revealing).
6. The latest mermaid map.

Show the learner a two- or three-line summary of what was recorded — not the whole file.

## Learner queries

"What have I learned about X?", "what should I review?": answer from the files, separating what was demonstrated from what was merely seen, and suggest the next action (a new lesson on the next map node, or practice on the to-retest items).
