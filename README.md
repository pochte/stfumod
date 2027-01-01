# STFUmod

**Battlemod, but with more control.**

STFUmod is a mod of Windower 4's official **Battlemod** addon for *Final Fantasy XI*, built to silence chat noise, surface the alerts that actually matter, and keep per-job filter presets.

## What's Different from Original Battlemod

- **Commands & branding:** Uses `//stfu` and `//stfumod` (and `@lua u stfumod` on unload) instead of `bm`/`battlemod`, and prints `STFUmod` filter-load notices.
- **Party debuff alerts (`0x076`):** Reads the incoming party status-icon packet and prints `[DEBUFF] <Name>: <Buffs>` in chat when playing **WHM**, **SCH**, **RDM**, or **GEO** (resetting tracked state on zone change).
- **WS miss callout:** Prints a loud alert in chat whenever your own weaponskill misses (message `188`), regardless of filters.
- **Quick Draw feedback:** Reports landed, no-effect, or missed shots for your own Quick Draw abilities (IDs `125`–`132`).
- **Other people's Trust gagging:** `check_filter` drops actions from Trusts that aren't yours (checked via party leadership in `is_other_trust`).
- **Skillchain & WS filter overrides:** `check_filter` and `parse_action_packet` support `show_sc` (keeping skillchains visible even when a category is filtered, such as alliance skillchains in `data/filters/filters.xml`) and `show_ws` (keeping weaponskills/monster TP moves visible when damage is filtered).
- **Job-specific filter presets:** Ships `data/filters/filters.xml` plus per-job overrides (`BLM`, `BLU`, `BRD`, `BST`, `COR`, `DNC`, `DRG`, `DRK`, `GEO`, `MNK`, `NIN`, `PLD`, `PUP`, `RDM`, `RNG`, `RUN`, `SAM`, `SCH`, `SMN`, `THF`, `WAR`, `WHM`).
- **Extra `battlemod.lua` copy:** The repository currently includes an unmodified `battlemod.lua` alongside `stfumod.lua` (check whether you want to keep it or remove it to avoid confusion).

## Commands

All Battlemod toggles and utilities work under `//stfu` / `//stfumod`:

- **Toggles:** `simplify`, `condensetargets` (`targetnumber`, `condensetargetname`, `oxford`, `commamode`), `condensedamage` (`swingnumber`, `sumdamage`, `condensecrits`), `cancelmulti`, `showownernames`, `crafting`, `showblocks`, `showguards`, `showcritws`, `showrollinfo`
- **Utilities:** `colortest`, `reload`, `unload`, `help`

## Installation

1. Clone or copy `stfumod` into your Windower 4 `addons/` directory.
2. Make sure upstream `battlemod` is unloaded so both addons don't fight over the battle log.
3. Adjust `data/settings.xml`, `data/colors.xml`, and `data/filters/filters-<JOB>.xml` as needed.
4. Load with `//lua load stfumod` (or `//stfu reload` after editing XML files).

## File Layout

- `stfumod.lua` — Main entry point, `//stfu` commands, `0x029`/`0x030`/`0x06F` handling, and `0x076` party debuff alerts
- `parse_action_packet.lua` — Action packet parsing, condensation, WS miss & Quick Draw callouts, `show_ws` handling
- `generic_helpers.lua` — Filter checks (`show_sc`, other-Trust suppression), formatting, and pluralization helpers
- `statics.lua` — Message tables, default settings/colors/filters, and fallback `default_filter_table`
- `data/` — `settings.xml`, `colors.xml`, and `filters/` (`filters.xml` + per-job XML presets)
- `battlemod.lua` — Reference copy of the upstream Battlemod entry point

## Credits

- Based on Windower's **Battlemod** (Byrth, SnickySnacks, Kenshi).
- STFUmod changes and job presets by **Ulli** (`pochte`).

## Project

Repository: https://github.com/pochte/stfumod

---

*STFUmod — Because sometimes the battle log needs to know when to shut up.*
