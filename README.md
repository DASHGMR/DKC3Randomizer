# DKC3 Entrance Randomizer by DASHGMR

Thanks to mike19283 for their source code as reference

https://github.com/mike19283/DKC2-Entrance-Randomizer

An entrance randomizer for **Donkey Kong Country 3: Dixie Kong's Double Trouble!** (SNES, USA En/Fr). Shuffles level entrances, bonus barrels, and warp barrels while preserving Kong state, preventing boss-room softlocks, and replacing the post-game credits with a live run **STATS** summary.

## Features

- **Shuffled Entrances & Warps**: Randomizes connections across 40 regular stages, 6 regular boss arenas, Kastle KAOS, and Knautilus.
- **Configurable Boss Gate (`0`–`6`)**: Choose how many regular bosses must be defeated before Kastle KAOS unlocks.
- **Locked-Gate Balloon Signals**:
  - **Locked Kastle KAOS**: Reaching the Kastle KAOS gate before enough bosses are defeated redirects to the fallback stage and spawns a **1-UP Red Balloon** on spawn.
  - **Locked Knautilus**: Entering the Knautilus bonus barrel before enough bosses are defeated redirects to its fallback stage and spawns a **2-UP Green Balloon** on spawn.
- **4 Logic Difficulty Tiers**:
  - **Easy**: `0%` return spawns; no hidden warps required.
  - **Medium**: `35%` return spawns.
  - **Hard**: `70%` return spawns; at least 12 Castle exits.
  - **Expert**: `100%` return spawns; at least 16 Castle exits.
- **Checkpoint Modes (`barrel` / `entrance`)**: Choose whether `Start + Select` returns to the last checkpoint barrel or the current entrance, with safety guards so `Start + Select` never routes back into a defeated boss warp.
- **Kong-Count Preservation**: Tracks whether you have 1 or 2 Kongs across randomized level transitions.
- **Boss & Arena Safety**:
  - Guarantees exactly one bonus barrel per boss per seed (no duplicate boss barrels, hidden boss warps, or Kastle KAOS in bonus barrels).
  - Defeating a regular boss routes cleanly back to Lakeside Limbo.
  - Returning to cleared boss arenas spawns a safe exit warp barrel without black/corrupted backgrounds.
- **Title Screen Overlay**: Displays `TWITCH.TV/DASHGMR`, `RANDOMIZER`, and `#<seed>` directly on the title screen.
- **Post-Kastle KAOS STATS Screen**: Replaces the credits after defeating K. Rool at Kastle KAOS with a run summary:
  - `TOTAL TIME` (`H:MM:SS`)
  - `TOTAL UNQ ENT.` (`X/128`)
  - `TOTAL ENT.` (Total entrances taken)
  - `LIVES OBTAINED`
  - `TOTAL DEATHS`
- **Spoiler Log**: Outputs a `.spoiler.txt` alongside each generated `.sfc` ROM.

## Requirements

- Clean **Donkey Kong Country 3 (USA, En/Fr)** ROM (4 MiB, SHA-256 `2277a2d8dddb01fe5cb0ae9a0fa225d42b3a11adccaeafa18e3c339b3794a32b`).
