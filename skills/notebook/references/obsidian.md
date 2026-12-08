# Obsidian vault format

Use this when the record lives in an Obsidian vault (a folder containing `.obsidian/`). The record is an ordinary note of the vault: same folder, same template, same header lines and the same tag links the learner uses in the notes they write by hand. Echidna's learning record goes in the note's body, between the title and `# References`.

## Discover the vault's conventions first

Read these before writing, every time (the learner may have changed them):

- **Notes folder**: `.obsidian/app.json` → if `newFileLocation` is `"folder"`, use `newFileFolderPath` (e.g. `5 - Atomic Notes`). Otherwise use the folder where most hand-written notes live; vault root as a last resort.
- **Template**: `.obsidian/templates.json` → `folder` (e.g. `4 - Templates`). Use the template named `Full Note` if present, else the only template there. If there is no template, use the default skeleton below.
- **Tags folder**: a top-level folder whose name contains `Tags` (e.g. `2 - Tags`). It holds one note per tag, often empty, that serve as link targets.
- **Existing notes**: open two or three recent notes in the notes folder to confirm how the header lines are filled in (date format, `Status` values, how several tags are separated).

Never touch `.obsidian/` or the templates. If the vault is a git repository, don't commit or push unless the learner asks: their own backup (e.g. the Obsidian Git plugin) handles that.

## Default skeleton

This is the learner's `Full Note` template; follow the actual template file when it differs:

```markdown
{{date}} {{time}}

Status:

Tags:

# {{Title}}

# References
```

Fill it as Obsidian's core Templates plugin would:
- `{{date}}` → `YYYY-MM-DD`, `{{time}}` → `HH:mm`, in the learner's local time, at creation. This first line is the creation timestamp: never change it afterwards.
- `{{Title}}` / `{{title}}` → the note's title.
- No YAML frontmatter: the header lines above are the metadata. Don't add properties the template doesn't have.

## Title and file name

- The file name is the title plus `.md` — spaces and capitals kept, not kebab-case: `5 - Atomic Notes/Backpropagation.md`.
- Title in the language the learner studies the topic in, short and specific, in the vault's style: a plain subject (`Renda Fixa`, `Bitcoin Transactions`), or `AREA - Subject` when the subject belongs to a broader area the vault already prefixes this way (`AWS - IAM`, `AWS - EC2`).
- Leave out characters Obsidian can't link: `\ / : * ? " < > | # ^ [ ]`.
- If a note with that name exists and isn't this topic's record, pick a more specific title; never overwrite.

## Header lines

- **Status**: `Doing` while the goal isn't reached, or anything is still in `## To retest`. `Complete` once an application check on the goal itself passed and every proposition on the goal's path is `solid` with nothing left to retest. A failed retest or a new goal puts it back to `Doing`. Use no other values.
- **Tags**: wikilinks to notes in the tags folder, separated by spaces, e.g. `Tags: [[AI]] [[HTTP]]`. Prefer an existing tag note that fits the subject; use one or two tags at most. If none fits, create the tag note as an empty file in the tags folder, with a short broad name in the style of the existing ones (`AI`, `DDD`, `Investments`). Don't use `#tags`.

## Body

Under the `# Title` heading, in this order (headings exactly as written, always in English; content in the learner's language):

````markdown
## Goal
<one line: what the learner wants to be able to reason about>

## Latest assessment
- Reasons reliably from: …
- Edge: …
- Untested: …

## Map
```mermaid
graph TD
  derivative-rate["Derivative = rate of change"] --> chain-rule["Chain rule"]
  chain-rule --> backprop["Backpropagation"]
```

## Propositions
### <map node or sub-area>
- **P1** — The derivative is the instantaneous rate of change. *(unconditional · solid · 2026-12-06 lesson)*
- **P2** — Small changes multiply as they pass through composed functions. *(derived · fragile · 2026-12-06 lesson)*

## Reasoning chains
- P1 + P2 ⇒ P3 — the output's change with respect to the input is the product of the local changes.

## Misconceptions
- 2026-12-06 — Thought gradients "add up" along a composition (additive model). Repaired: yes.

## To retest
- P2 in a fresh surface (physical example, not numeric).

## Practice log
- 2026-12-08 · P2, P3 · composition · R1 · correct · Solution: multiply the local derivatives from output back to input.

## Session log
- 2026-12-06 · lesson · goal: chain rule → backprop. Reached P3; application check correct at 80%. Quote: "so each layer only needs to know its own derivative?"

# References
- [[Designing Data-Intensive Applications by Martin Kleppmann]]
- https://example.org/article-the-learner-shared
````

Style, matching the learner's hand-written notes:
- Bullet lists rather than tables; `###` sub-headings to group propositions by map node; **bold** for the key term or the proposition ID.
- Statement text is the learner-readable fact itself, so the note still reads as a study note when opened on its own.
- Proposition IDs are stable; never renumber. A status change edits the parenthesis in place and gets a line in the session or practice log.
- `# References` stays last: sources the learner attached or referenced, as wikilinks when the source has a note in the vault (e.g. under `1 - Source Material`), otherwise plain URLs. Leave it empty if there are none.
- Link related records with `[[Title]]` where a proposition depends on another topic's record.
- Don't store full lesson text — only what changes the next plan.

## Notes the learner wrote themselves

If the vault already has a hand-written note on the topic (no `## Reasoning chains` heading), don't edit it. Read it as prior material, create the record as its own note, and link the hand-written note under `# References`. Add the record's sections to that note instead only if the learner asks.

## Finding records

There is no index file in a vault. To list records, search the notes folder for notes containing `## Reasoning chains`; the title, `Status` and the last session-log line give the overview.
