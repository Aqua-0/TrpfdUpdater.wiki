# TRPFD Manager Docs

Short links:
- [Quickstart](./quickstart.md)
- [Mods Merger](./mods-merger.md)
- [Overlay](./overlay.md)
- [Conflicts and Summary](./conflicts-summary.md)
- [Troubleshooting](./troubleshooting.md)
- [FAQ](./faq.md)

---

## What this tool does
Builds `romfs/arc/data.trpfd` that references loose files from selected packs. Order decides winners.

---

## Core concepts
- **Mods Root**: folder with `.zip` or raw mod folders. Missing `romfs/` is auto-normalized if known roots are found.
- **Target romfs**: where merged files and the new `data.trpfd` are written.
- **Overlay**: advanced flow for `user/load/<gameid>` pack sets.
