# Gersoft-lab — Vintage hardware preservation

HP-150, HP-IB/GPIB peripherals, DEC Rainbow 100, Smaky, IBM PCs… Emulation (MAME), tools and documentation.

## MAME contributions

| Machine / device | Status | Links |
|---|---|---|
| HP 9133V/XV & 9134XV disc drives (low-level, original controller firmware) | ✅ Merged | [PR #16431](https://github.com/mamedev/mame/pull/16431) · [source](https://github.com/mamedev/mame/blob/master/src/devices/bus/ieee488/hp9133xv.cpp) |
| Intel 8291A GPIB talker/listener fixes | ✅ Merged | [PR #16285](https://github.com/mamedev/mame/pull/16285) |
| HP 150 "Touchscreen" | 🔄 PR open | [PR #16499](https://github.com/mamedev/mame/pull/16499) · [branch](https://github.com/Gersoft-lab/mame/tree/hp150) |
| DEC Rainbow 100 | 🗓️ Planned | — |

## Tools & drivers

| Project | Description |
|---|---|
| [NI-GPIB-USB-HS](https://github.com/Gersoft-lab/NI-GPIB-USB-HS) | Patched linux-gpib drivers and docs for recent NI GPIB-USB-HS firmware quirks — validated on vintage HP AMIGO disc read + write |
| Gersoft utilities | 🗓️ Coming soon |
