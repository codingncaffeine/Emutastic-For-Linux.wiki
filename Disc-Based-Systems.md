# Disc-Based Systems

## Supported Formats

| Format | Systems |
|---|---|
| `.cue` | Sega CD, Saturn, PS1, TurboGrafx-CD, 3DO |
| `.chd` | Sega CD, Saturn, PS1, TurboGrafx-CD, 3DO, Dreamcast, Philips CD-i |
| `.gdi` | Dreamcast |
| `.cdi` | Dreamcast |
| `.iso` | PSP, GameCube, 3DO |

> **Linux status:** GameCube and Dreamcast are currently hidden from the Linux UI pending performance validation (the cores integrate and run but aren't selectable yet — see [[GameCube]] and [[Dreamcast]]). Their disc formats are listed above for reference.

## Region Auto-Detection

Region is detected from No-Intro/Redump filename conventions (e.g. `(USA)`, `(Japan)`, `(Europe)`) to select the correct BIOS for systems that require region-specific BIOS files (Sega CD, Saturn, PS1).

## CHD Import

For ambiguous formats (`.chd`, `.iso`, `.cue`), the import system:
1. Computes SHA1 of the file
2. Looks up against Redump DAT files in the DATs folder under your data root (`~/.local/share/Emutastic/DATs/`, or `PortableData/DATs/` in portable mode). Download these in Preferences → Cores / Extras.
3. If matched → console is set automatically
4. If no match → shows a console picker for manual assignment

## Multi-Disc Games

Drop a folder containing a multi-disc set (e.g. `MyGame (USA) (Disc 1).cue` through `(Disc 3).cue` plus their `.bin` sidecars) and Emutastic writes a single `.m3u` playlist next to the files, then imports only the playlist — the library gets one entry per game, not one per disc. Hand-authored `.m3u` files in the same folder are honored as-is.

In-game disk swap is bound to **L3 + Start** by default and rebindable in Preferences → Controls → Disk Swap. See [[Disk Swapping]] for the full per-console behavior.
