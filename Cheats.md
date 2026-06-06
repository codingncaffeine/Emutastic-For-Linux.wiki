# Cheats

Emutastic has per-game cheat support with two parallel handling paths:

- **Core-handled** — Game Genie / GameShark / etc. codes are forwarded to the libretro core via `retro_cheat_set`. The core knows the format and applies them.
- **Frontend-handled** — Action Replay / PAR codes (`XXXXXX:XXXX` form) are parsed by Emutastic and written directly to the system's work RAM after every frame. This bypasses cores like `genesis_plus_gx` whose `retro_cheat_set` is unreliable for AR codes.

The split is automatic — you don't need to think about which path a cheat uses.

## Where to manage cheats

Per-game cheats can be managed from two places:

- **In-game overlay** — open the cog menu and choose **Cheats**. Each row has a pill-style toggle; click it to flip a cheat on/off live, without leaving the game. The game runs in a separate game-host process, so adding or editing a cheat's code opens the editor dialog back in the library window (the toggles work in-overlay; the full editor lives cross-process in the library).
- **Library** — click a game to open its detail card, then `⋯ → Cheats…`. Same toggles and editor; changes apply the next time you start the game (no live core to apply against).

Cheats are re-applied automatically after state loads (some cores wipe their cheat table on `retro_unserialize`, so we re-push them).

## Cheats database

The community libretro cheats database is one click away from Preferences → Cores / Extras → **Cheats Database** — a single ~37 MB download from the libretro buildbot covering 25+ systems. Once installed, every game's cheats menu gets an **⇩ Import from database…** button.

How matching works:
1. **Exact filename match** first — `MyGame (USA, Europe).z64` ↔ `MyGame (USA, Europe).cht`
2. **Region-stripped prefix match** as a fallback — `MyGame (Japan).cht` for `MyGame (USA).z64` etc.

Imported cheats are **all disabled by default** — toggle on the ones you actually want.

> [!IMPORTANT]
> Cheats are address-specific. **A USA cheat applied to a Japan ROM (or vice versa) usually won't work and may glitch the game**, because different ROM revisions store data at different memory addresses. If a database cheat misbehaves, check whether your ROM matches the region of the cheats imported.

## Storage

Cheats are saved per-game to `[DataRoot]/Cheats/{Console}/{GameId}.json` (so they follow the game even if the rom file is renamed). On Linux `[DataRoot]` is `~/.local/share/Emutastic/`. Deleting a game from the library does **not** delete its cheats.

The downloaded database lives at `[DataRoot]/CheatsDatabase/{Console}/`. In portable mode both land under `PortableData/`.

## Code formats by system

Emutastic shows the expected format in the dialog hint when adding a cheat manually. Common cases:

| Format | Systems |
|---|---|
| Game Genie | NES, SNES, Game Boy / GBC, Genesis, Master System |
| GameShark | GBA, NDS, N64, PlayStation |
| Action Replay / PAR (`XXXXXX:XXXX`) | Genesis, Sega CD, 32X, Saturn, others |
| Raw `address:value` (mednafen) | PlayStation, TG16/CD, NeoGeo Pocket, Virtual Boy, Saturn (mednafen), Dreamcast, Atari 2600 |

## ROM-patching cheats (Genesis-family limitation)

Some database cheats target ROM addresses (under `0xFF0000` on Genesis) — these need to *patch the cartridge bytes* rather than overwrite RAM. Examples include "permanent invincibility" and similar engine modifications. Emutastic skips frontend application for these on Genesis-family systems to avoid corrupting unrelated RAM. The cheats stay in your list and toggle freely, but they won't visibly do anything when enabled. Use the RAM-targeted equivalents (lives, rings, position, etc.) where available.

## Cores without cheat support

Cores that stub `retro_cheat_set` hide the Cheats menu entirely so you don't waste time entering codes that won't apply:

- **PSP** (PPSSPP) — PPSSPP uses its own CWCheat `.ini` files in the System folder, that's a separate flow
- **3DS** (Azahar)
- **Vectrex** (vecx)
- **3DO** (opera)
- **Philips CD-i** (same_cdi)
- **Neo Geo** (geolith)
- **ColecoVision** (gearcoleco)

If you're on one of these systems and the Cheats menu doesn't appear, that's why.
