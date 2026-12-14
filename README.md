# Lusana Tidy

**An agent that tidies your Mac's Downloads and Desktop, logs every move, and never deletes a thing on its own.**

**Who it's for:** sound engineers, video editors, designers and anyone whose Downloads folder is full of installers, exports, stems and "final (2).mov", and who doesn't trust a clean-up tool near their project files.

Lusana Tidy sorts loose files into Audio, Video, Images, Documents, Installers and Archives, moves existing folders whole into Projects, and tidies old screenshots off the Desktop. It finds old installer versions, true duplicates (checked by checksum), zips that are already extracted, and heavy raw media worth archiving, and proposes them. Nothing leaves your Mac: removals go to a `_to_delete` folder you empty yourself, and every run writes an undo script.

Part of the **Lusana** family of agents, each named for the job it does. Tidy keeps files organised.

## Why

Clean-up tools treat a folder of multitrack stems as duplicates and a two-day-old export as clutter. For creative work, that's a disaster.

- **No permanent deletes.** Ever. `_to_delete/` is yours to empty.
- **Project folders are off limits.** They move whole; nothing inside is touched.
- **Active work stays put.** Anything changed in the last 7 days is left alone.
- **Duplicates by checksum,** not by name or size.
- **Every move is undoable.** A log and an `undo` script per run.

## How it works

```mermaid
flowchart LR
    S[Scan Downloads and Desktop<br/>sizes before] --> M[Move loose files by type<br/>folders whole into Projects]
    M --> L[(Log + undo script)]
    S --> C[Space checks<br/>old installers, duplicates,<br/>extracted zips, heavy media]
    C --> P[Proposal with sizes]
    P --> Y{Your yes}
    Y --> D[_to_delete/<br/>you empty it]
    L --> R[Report<br/>before and after, space to reclaim]
```

| Part | File | What it does |
|---|---|---|
| Playbook | `PLAYBOOK.md` | The rules, folder layout and checks the agent follows |
| Claude Code agent | `.claude/agents/lusana-tidy.md` | Lets Claude Code hand a clean-up to Lusana Tidy |
| Claude skill | `skill/SKILL.md` | The same playbook as an Agent Skill for Claude apps |

## Use it

**With Claude Code on your Mac:** copy `.claude/agents/lusana-tidy.md` and `PLAYBOOK.md` into a folder, open Claude Code there, and ask "Tidy my Downloads". Say "undo" to put everything back.

**With the Claude apps:** zip the `skill/` folder and add it as a skill, and give Claude access to your Downloads and Desktop folders.

**With another AI:** paste `PLAYBOOK.md` into its instructions and give it a shell.

## Rules the agent follows

- Never deletes permanently.
- Never reorganises inside a project folder.
- Leaves anything changed in the last 7 days.
- Asks before sending anything to `_to_delete`, with sizes.
- Logs every move and writes an undo script.

## Notes

- Built by Nkosana Mvinjelwa ([Studio44 Cape Town](https://linktr.ee/mvinjelwankosana)), with Claude as a pair programmer. It started as the agent that keeps my own audio and video downloads in order.
- More agents from the same family are on my profile: [github.com/mvinjelwankosana-ai](https://github.com/mvinjelwankosana-ai). Follow along if they're useful to you.

## License

MIT
