# Fujifilm X-E5 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (3 functions)** for the **Fujifilm X-E5** (Unknown, Type 8) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (ECDSA P-256 72B)**
- **Firmware Tested**: `FWUP0036.DAT` (v1.18, 110.56 MB)
- **SHA-256**: `0982ffa51332e148134df378ecd3e485e798eeb4ce91738509bfa0b6629e1e52`
- **Ghidra 12.2 Decompilation**: **3 functions** exported across 3 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (3 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15fb874` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x11a02bc.bin` | `0x11a02bc` | 64-bit | `0x2d80000` | `0x2dc4fa4` | 1 | `decompiled/stream_03_0x11a02bc.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0036.DAT
node open-camera-firmware.mjs unpack FWUP0036.DAT unpacked/
```
