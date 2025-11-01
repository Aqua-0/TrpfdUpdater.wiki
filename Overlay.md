# Overlay

Use when you already have `user/load/<gameid>/packX/romfs/...`.

- **Base TRPFD**: seed descriptor.
- **Packs Root**: `.../user/load/<gameid>`.
- **Output Root**: where `currenttrpfd/romfs/arc/data.trpfd` is written.
- **Fix Layout (create romfs)**: wraps packs that omitted `romfs/` by moving known roots under `romfs/`.
- **Neutralize/Restore TRPFDs**: disable or restore pack-bundled TRPFDs.
- **Apply Overlay**: writes a unified TRPFD for enabled packs.

Overlay base TRPFD picker:  
![Overlay base](https://github.com/user-attachments/assets/a8836cc0-034d-4baf-9df9-1b9a2da603c4)

---
