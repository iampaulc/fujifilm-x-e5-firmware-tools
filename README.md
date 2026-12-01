# fujifilm-x-e5-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-E5** (`FWUP0036.DAT`, v1.18).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-E5** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0036.DAT` (v1.18, 110.56 MB) |
| **Container Type** | Type 8 |
| **Support Status** | **READ-ONLY (ECDSA P-256 72B)** |
| **SHA-256** | `0982ffa51332e148134df378ecd3e485e798eeb4ce91738509bfa0b6629e1e52` |
| **Decompiled Functions** | **3** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15fb874` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x11a02bc.bin` | `0x11a02bc` | 64-bit | `0x2d80000` | `0x2dc4fa4` | 1 | `decompiled/stream_03_0x11a02bc.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0036.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0036.DAT
node open-camera-firmware.mjs unpack FWUP0036.DAT unpacked/
```
