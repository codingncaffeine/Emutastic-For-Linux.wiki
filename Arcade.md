# Arcade (FBNeo + MAME 2003-Plus)

Arcade games run under a single "Arcade" library in Emutastic, backed by two libretro cores that the app routes between automatically per-game.

- **FBNeo** is the primary arcade core — better-tuned controls, more reliable save states, and broader coverage than its reputation suggests. CPS1/2/3, Neo Geo (via the Geolith console), Sega System 16/18/24/32, plus most of the 80s/90s classics: Atari vector, Williams, Bally/Midway, Gottlieb, Nintendo arcade, Konami pre-CPS, Namco classics, Universal, and more.

- **MAME 2003-Plus** is an optional second core that fills the remaining gaps. Genuine exclusives include the Pole Position family, parts of Atari System 1/2, Cinematronics vector hardware, some Sega G-80, and a handful of Midway / Williams titles from the 90s that never made it into FBNeo's set. If your ROM isn't picked up by FBNeo's DAT, this is usually where it lives.

## How routing works

When you import an arcade ROM, Emutastic checks each core's DAT:

1. If FBNeo's DAT recognises the ROM, it routes to FBNeo.
2. Otherwise, if MAME 2003-Plus's DAT recognises it, routes to MAME 2003-Plus.
3. If neither has it, falls back to your manual core preference for "Arcade" in Preferences → Core Selection.

The choice is stored per-game, so the right core launches automatically. You don't pick the core manually.

> Modern controllers' left analog stick is promoted to the d-pad directions for arcade titles, so you can drive the original digital-joystick games from a couch pad. Diagonals survive (pushing the stick NE produces both directions in the same input poll). See [`ArcadeHandler.cs`](https://github.com/codingncaffeine/Emutastic-For-Linux/blob/main/src/Emutastic/Services/ConsoleHandlers/ArcadeHandler.cs).

## Install / setup

1. Open **Preferences → Cores / Extras**.
2. Download the **MAME 2003-Plus** core (optional — FBNeo alone covers most popular titles). Cores download from the libretro buildbot's Linux x86_64 builds.
3. Download both DAT files: **Arcade (FBNeo)** and **Arcade (MAME 2003-Plus)**. The DATs drive the routing decision at import; without them the importer can't tell which core supports each ROM.
4. Import arcade ROMs as usual. They show in a single "Arcade" library entry.

## Save states

Fully supported on FBNeo titles. **Intentionally disabled on MAME 2003-Plus titles** — MAME's per-game save state support is unreliable enough that the risk of corrupting state files outweighs the convenience.

## Known-broken hardware (MAME 2003-Plus only)

Some hardware drivers in MAME 2003-Plus are too early-stage in the 0.78 base to actually function. The game accepts a coin, then black-screens at 60fps. Not a configuration issue — core limitation.

- **Sega ST-V** — most ST-V titles need the MAME 0.100u2+ ST-V backport that hasn't landed in mame2003-plus.
- **Midway Vegas** (MIPS R5000 + 3Dfx Voodoo Banshee) — NFL Blitz family, NBA Showtime, NBA Hangtime, Cart Fury, San Francisco Rush. Vegas hardware support is too incomplete for the 0.78 base.

## Reporting issues

If a game black-screens or fails with "Required files are missing," check this page first. Most MAME 2003-Plus failures are core or romset issues outside Emutastic's control — the integration just decides which core to launch. FBNeo-side issues are usually genuine app bugs and worth reporting.
