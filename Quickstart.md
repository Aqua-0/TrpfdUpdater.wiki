# Quickstart

> Goal: copy selected mods to a new target `romfs` and build a unified `romfs/arc/data.trpfd`.

## 0) Pick Base TRPFD
Select any known-good `data.trpfd` from an extracted game or a mod.  
![Base TRPFD browse](https://github.com/user-attachments/assets/a8836cc0-034d-4baf-9df9-1b9a2da603c4)

## 1) Choose Mods Root
Point to a folder that holds your mods as zips or folders.  
![Choose Mods Root](https://github.com/user-attachments/assets/caafb0fa-8d19-4b40-9e63-d81833eec2c2)

Example in Explorer:  
![Mods root in Explorer](https://github.com/user-attachments/assets/baa8765d-ebe5-45f3-98c5-b0ba630d1594)

Click **Scan Mods** to index and normalize packs.  
![Scan Mods](https://github.com/user-attachments/assets/bfb41b8e-9a5f-400f-b4ea-17a0149f2af9)

## 2) Choose Target romfs
Create a new mod folder and a `romfs` inside it, then select that `romfs`.  
Example: `...\0100F43008C44000\NewMod\romfs`  
![Target romfs choose](https://github.com/user-attachments/assets/d63e22b3-0ce7-40c7-bf36-4067857e5f4e)

## 3) Copy + Build TRPFD
Tick the mods you want. Later items override earlier on the same path. Click **Copy + Build TRPFD**.  
- Copies recognized files to the target `romfs`.  
- Skips any TRPFDs inside mods.  
- Writes `romfs\arc\data.trpfd`.  
![Copy + Build TRPFD](https://github.com/user-attachments/assets/69ab78df-2d61-46d6-abb6-eb0e3c2ebb71)

## 4) Launch
Enable the new mod in your emulator and start the game.

---
