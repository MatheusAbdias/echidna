# Echidna

> *Named after Echidna, the Witch of Greed from Re:Zero — whose greed is for knowledge. A plugin to help you learn anything.*

A personal tutor for Claude, built on the [LearnHarness](https://github.com/amosblomqvist/learnharness) methodology — no desktop app required. Instructions are in English; Echidna answers in whatever language you write in.

## Install

In Claude Code:

```
/plugin install echidna --marketplace MatheusAbdias/echidna
```

Or download the repository as a zip, rename it to `echidna.plugin`, and add it in the Claude app.

## Skills

| Skill | How to invoke | What happens |
|---|---|---|
| `tutor` | `/tutor <topic>` or "teach me X" | **Probes** what you already understand (floor and ceiling, binary-search style), **plans** the minimal dependency tree to your goal (a mermaid map), and **teaches** one reasoning step at a time in a *predict → teach → check* cycle, repairing misses before moving on. |
| `practice` | `/practice <topic>` or "quiz me on X" | **Retrieval practice**: interleaved problems that never announce their target, recall → discrimination → composition modes, an R0–R5 hint ladder (one rung per request), and retests at the end. Also works for an exam problem you're stuck on. |
| `notebook` | `/notebook` or "what have I learned about X?" | Reads and updates the persistent record of each topic: propositions, reasoning chains, misconceptions, practice log, and items to retest. In an Obsidian vault it writes one note per topic following the vault's own template and conventions; in any other folder, `learning/<topic>.md`. |

## Getting the most out of it

- Answer **thinking out loud** — your reasoning is the main data, more than the option you pick.
- Give your **confidence** (0–100%). "I don't know" is a valid answer, distinct from a wrong one.
- Practice on a different day from the lesson: it works best once the ideas are no longer "active" in memory.
- Connect your Obsidian vault (or any working folder) so the notebook persists across conversations. In a vault, records go to the folder new notes go to, use your template, and link to your tag notes.

## Differences from the LearnHarness app

The app has its own UI (question cards with a confidence slider, a live plan map, dictation, a visual graph, note/PDF import). Here everything happens in chat: questions as text, the map as a mermaid block, the graph as Markdown. The teaching and practice doctrine is the same, adapted.

## License and credits

This plugin's instructions are an adaptation of the LearnHarness prompts and methodology docs by Amos Blomqvist, licensed under **AGPL-3.0-only**. This plugin is distributed under the same license (see `LICENSE`). If you redistribute it, keep this attribution and the license. Echidna and Re:Zero belong to their respective rights holders; the name is a fan homage.
