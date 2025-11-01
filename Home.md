# TRPFD Manager Docs

Short links:
- [Quickstart](./Quickstart)
- [Mods Merger](./Mods-Merger)
- [Overlay](./Overlay)
- [Conflicts and Summary](./Conflicts-Summary)
- [Troubleshooting](./Troubleshooting)

---

## What this tool does
Builds `romfs/arc/data.trpfd` that references loose files from selected packs. Order decides winners.

---

## Core concepts
- **Mods Root**: folder with `.zip` or raw mod folders. Missing `romfs/` is auto-normalized if known roots are found.
- **Target romfs**: where merged files and the new `data.trpfd` are written.
- **Overlay**: advanced flow for `user/load/<gameid>` pack sets.
