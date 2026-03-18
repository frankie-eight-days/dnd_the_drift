# The Drift — Solo Campaign Engine

A complete system for running solo D&D 5e campaigns with an AI Dungeon Master. Built for deep, consequence-driven narratives with real stakes, real romance, and real failure. Currently configured for **The Drift**, a gritty sci-fi campaign set in the frontier systems of human-colonized space.

## Quick Start

1. Start the server: `./play.sh` or `python3 -m http.server`
2. Open `http://localhost:8000/hub.html` in your browser
3. Start a new Claude Code conversation in this directory

## File Structure

```
├── CLAUDE.md              # DM brain — all rules, protocols, and behaviors
├── hub.html               # AUBREY interface (ship's bridge console)
├── play.sh                # Launch script
├── engine/dice.sh         # Silent dice roller (d4-d100, modifiers, advantage)
├── docs/
│   ├── campaign_outline.md    # Your story (DM eyes only)
│   ├── npc_roster.md          # Your NPCs (DM eyes only)
│   ├── homebrew_drift.md      # Ship systems, Drift navigation, spacer skills, crew loyalty
│   ├── rules_reference.md     # D&D 5e quick reference (Fighter/Battlemaster)
│   └── loot_tables.md         # 100 sci-fi loot items
├── character_sheet.md     # Player character (updated during play)
├── ship_sheet.md          # Ship status, modules, crew manifest
├── world_state.md         # Living world tracker (systems, factions, conditions)
├── quest_log.md           # Active/completed/failed quests
├── npc_relationships.md   # NPC attitudes and history
├── consequence_ledger.md  # Pending consequences with timers
├── session_journal.md     # Session-by-session narrative log
└── assets/                # Maps, schematics, character visuals
```

## How It Works

The DM (Claude) reads `CLAUDE.md` as its operating manual. Every rule — from how to present choices, to when to offer ship upgrades and crew recruitment, to how explicit intimate scenes should be — is defined there. The DM rolls dice silently, tracks consequences, manages NPCs, updates the AUBREY dashboard in real-time, and runs the Drift.

## AUBREY Dashboard

AUBREY is the ship's AI — a decommissioned military AI with a dry personality. The hub is AUBREY's bridge interface, a single-file HTML dashboard that auto-syncs every 30 seconds when served over HTTP. It shows:
- Ship's log (scene beats)
- Active missions, crew & contacts, faction standings
- Tactical display (consequence clocks, Drift exposure)
- Comms array (incoming NPC messages)
- Interstellar news feed
- Ship's chronometer
- Bridge audio (ambient mood)

### Hub Theming

To reskin the hub for a different campaign:
1. Change `HUB_CONFIG` in the `<script>` block (title, boot sequence)
2. Change `data-title` on the `.title` element
3. Change CSS variables in `:root` (colors, fonts)
4. Toggle visual effects (scanlines, star field, vignette) by commenting CSS
5. Change the Google Fonts `<link>`

## Key Design Principles

- **Player drives.** Numbered choices + freeform. The DM never speaks for the player.
- **Time belongs to the player.** The DM never advances the clock without consent.
- **Stakes are real.** Nat 1 = catastrophe. The player can die. Quests can fail permanently.
- **Romance is earned.** 2+ non-obvious romantic interests per campaign. Full intimate scenes, no fade to black.
- **Consequences cascade.** Every major action is logged and tracked. The world remembers.
- **The world moves.** Factions advance, NPCs act independently, events happen off-screen.
- **Crew matters.** Recruitment, loyalty, and personal quests are the primary progression system.
- **The Drift watches.** FTL travel has a psychological cost. The central mystery unfolds through play.

## Setting Up a New Campaign

This engine is designed to be reskinnable. To create a different campaign:

1. **Write your campaign** in `docs/campaign_outline.md` — use the template
2. **Create your NPCs** in `docs/npc_roster.md` — minimum 10, diverse factions
3. **Write your homebrew** — replace `docs/homebrew_drift.md` with your campaign's unique systems
4. **Customize CLAUDE.md** — fill in campaign name, setting, player details, tone
5. **Reskin the hub** — change theme colors, fonts, boot sequence
6. **Play** — the engine handles everything else
