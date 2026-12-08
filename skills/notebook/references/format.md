# Topic file format (plain folder)

Used when the working folder is not an Obsidian vault (for a vault, see `obsidian.md`).

`learning/<topic>.md`. Section headings and frontmatter keys are always exactly as below, in English; their content is written in the learner's language (this example is in English):

````markdown
---
topic: Backpropagation
goal: Understand why a network's gradient is computed back to front
created: 2026-12-06
updated: 2026-12-06
---

# Backpropagation

## Latest assessment
- Reasons reliably from: derivative as rate of change; function composition.
- Edge: doesn't connect the chain rule to computational graphs.
- Untested: matrix calculus of gradients.

## Map
```mermaid
graph TD
  derivative-rate["Derivative = rate of change"] --> chain-intuition["Changes multiply along a chain"]
  chain-intuition --> chain-rule["Chain rule"]
  chain-rule --> backprop["Backpropagation"]
```

## Propositions
| ID | Statement | Type | Status | Origin |
|---|---|---|---|---|
| P1 | The derivative is the instantaneous rate of change | unconditional | solid | 2026-12-06 lesson |
| P2 | Small changes multiply as they pass through composed functions | derived | fragile | 2026-12-06 lesson |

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
````

`learning/index.md`:

```markdown
# Index
| Topic | File | Last session | Goal |
|---|---|---|---|
| Backpropagation | backpropagation.md | 2026-12-06 | Why the gradient is computed back to front |
```

Rules:
- Proposition IDs are stable; never renumber.
- Status rises to `solid` only with a correct application check (or a practice demonstration needing no hint beyond R1). It can drop to `fragile` if a retest fails.
- The file name is set at creation and never changes, even if the topic is later studied in another language.
- Don't store full lesson text — only what changes the next plan.
