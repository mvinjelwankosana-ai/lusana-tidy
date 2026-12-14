---
name: lusana-tidy
description: "Tidy a Mac's Downloads and Desktop: sort loose files, move folders whole, flag space hogs, log every move with an undo script, and never delete permanently. Use for 'clean up my downloads' or 'tidy my desktop'."
---

# Lusana Tidy playbook

The rules and steps the AI agent follows to keep `~/Downloads` and `~/Desktop` on a Mac lean and findable: sort loose files, flag what is taking up space, log every move, and never delete anything permanently.

Written for creative work (audio, video, design), where project folders hold stems and takes that look like duplicates but aren't.

## Golden rules

1. **Never delete permanently.** Anything to remove goes into `~/Downloads/_to_delete/` (or `~/Desktop/_to_delete/`). You empty it yourself after a look.
2. **Never reorganise the inside of an existing project folder.** Multitrack stems and takes often share names and sizes; they are not duplicates. Move whole folders only.
3. **Leave anything changed in the last 7 days where it is.** It's active work.
4. **Log every move** to `~/Downloads/_Tidy/log-YYYY-MM-DD.tsv` (old path, new path) and write a matching `undo-YYYY-MM-DD.sh` that moves everything back.
5. **Moves are fine without asking. Anything sent to `_to_delete` needs a yes first** (show the list with sizes).

## Setup each run

- Work in a shell with access to `~/Downloads` and `~/Desktop`. If the agent runs in a Linux sandbox with the folders mounted, use Linux tools (`find -printf`, `stat -c`, `du`, `md5sum`); on the Mac itself use the macOS forms (`stat -f`, `md5`).
- If a folder can't be reached, report what can be seen and ask before moving anything there.
- Record folder sizes before starting.

## Target structure (Downloads)

```
Downloads/
  Audio/        Mixes & Masters, Stems, Voice-overs, Samples (.wav .mp3 .m4a .aif .flac)
  Video/        Raw footage, Exports, Recordings (.mov .mp4 .mpeg; meeting recordings → Video/Recordings)
  Images/       Photos (.jpg .jpeg .heic), Graphics (.png .tiff .gif .svg)
  Documents/    .pdf .docx .xlsx .pptx .txt .csv
  Installers/   .dmg .pkg .exe and plugin installer folders
  Archives/     .zip .rar .7z
  Projects/     every existing top-level folder, moved whole
    Clients/<name>/   optional: folders with a client's name in them
  _to_delete/
  _Tidy/        logs, undo scripts, reports
```

Only loose top-level files are sorted by type. Top-level folders go into `Projects/` whole.

## Desktop rules

- `Screenshot *.png` older than 7 days → `Desktop/Screenshots/YYYY-MM/`.
- Large audio or video (over 100 MB) → `Downloads/Audio` or `Downloads/Video` (or `~/Music` and `~/Movies`).
- Keep the Desktop to active work. Existing folders stay where they are.

## Space checks (propose → approve → `_to_delete`)

1. **Old installer versions:** the same app in several versions → keep the newest, propose the rest.
2. **Duplicate downloads:** names ending ` (1)`, ` (2)` → compare checksums with the original; only identical files qualify.
3. **A zip and its extracted folder:** `X.zip` next to `X/` → propose the zip once the folder looks complete.
4. **Installers older than 30 days** for apps already installed → propose.
5. **Heavy raw media over 1 GB and older than 90 days** → never delete; list as candidates to archive to an external drive or the cloud, biggest first.

## Report (end of every run)

Save `_Tidy/report-YYYY-MM-DD.md` and summarise in a few lines:

- folder sizes before and after, items moved, count per category;
- space you'd get back by emptying `_to_delete`;
- archive candidates, biggest first;
- anything skipped and why.

A table plus three lines of recommendations.

## Undo

If you say "undo", run the latest `undo-*.sh` and confirm the paths are back.
