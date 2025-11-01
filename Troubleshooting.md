# Troubleshooting

**No files detected**
- Click **Scan Mods**.
- Check the zip/folder contains `romfs/...` or known roots at some depth.

**Game won’t boot the merged mod**
- Ensure `romfs\arc\data.trpfd` exists in the target.
- Confirm the emulator is loading that target mod.

**Unexpected overrides**
- Use **Conflicts** or **Summary**.
- Reorder packs with Up/Down.

**Pack contains its own TRPFD**
- It is skipped in Mods Merger.
- In Overlay, use **Neutralize pack TRPFDs**.

**Slow scanning on huge zips**
- Unzip heavy packs first.
- Keep only needed folders under Mods Root.

---