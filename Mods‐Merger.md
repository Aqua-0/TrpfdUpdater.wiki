# Mods Merger

## Buttons
- **Scan Mods**: re-index zips/folders under Mods Root. Detects known roots if `romfs/` missing.
- **List loose (selected)**: prints recognized files per selected pack, paths starting at `romfs/...`.
- **Conflicts**: shows collisions; later pack wins.
- **Summary**: per-pack counts (Files, Wins, Loses) and file list.
- **Copy Selected → Target**: copy only.
- **Copy + Build TRPFD**: copy and write `romfs/arc/data.trpfd`.
- **Enable All / Disable All** and **Up / Down** for order.

## Order rules
Sorted top-to-bottom. The last pack that provides a given path wins.

## What gets copied
Anything under `romfs/...`. If a pack has roots like `ik_chara`, `ui`, `system`, etc at any depth, the tool treats them as `romfs/<root>/...`. Pack-bundled TRPFDs are ignored.

---
