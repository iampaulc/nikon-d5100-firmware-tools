# Nikon D5100 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (25343 functions)** for the **Nikon D5100** (`D5100_0102.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D5100_0102.bin` (11.25 MB)
- **SHA-256**: `a45aab6367c2f0864828b89501a620cde1f5f12c089b379b7e53135343fa98b6`
- **Modules**: `a640m010201.bin`, `b640101b.bin`
- **Ghidra 12.2 Decompilation**: **25343 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D5100_0102.bin
node open-camera-firmware.mjs unpack D5100_0102.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D5100_0102_mod.bin --brand nikon
```
