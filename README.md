# STFUmod

**Battlemod, but with more control.**

STFUmod is a modified version of [Battlemod](https://github.com/Windower/Lua/tree/dev/addons/battlemod) for Final Fantasy XI, expanding its original chat-log customisation with additional filters and job-specific presets.

The goal is simple: keep the functionality that makes Battlemod useful, while giving players more control over what they see and how their battle log behaves depending on their current job.

## Features

### Battlemod functionality

STFUmod builds upon Battlemod's existing battle-log improvements, including:

- Simplified and condensed combat messages.
- Reduced repetitive battle-log spam.
- Condensed damage messages.
- Customisable message colours.
- Configurable chat filtering.
- Improved readability during busy combat encounters.

### Additional filters

STFUmod expands the filtering options available through Battlemod.

The intention is to give players greater control over which combat messages are displayed and which are filtered out.

Rather than applying one universal set of filters to every situation, filtering can be customised to suit different jobs and playstyles.

### Job-specific presets

Different jobs have different priorities.

A damage dealer may want to reduce unnecessary combat spam, while a healer may need to retain information about damage taken, status effects and other combat events.

STFUmod introduces job-specific presets to accommodate these differences.

This allows filtering configurations to be tailored to the role being played, rather than relying entirely on one global configuration.

Presets provide a starting point that can be customised to individual preferences.

## Installation

1. Download or clone the repository.
2. Place the STFUmod folder in your Windower `addons` directory.
3. Ensure the addon directory structure is preserved.
4. Load STFUmod through Windower.

Once installed, configure the addon using its supplied settings and filter files.

## Configuration

STFUmod is designed to be configurable.

The supplied configuration files allow players to customise their battle-log experience rather than being locked into a single preset.

When modifying configuration files:

- Keep a backup of your original settings.
- Make small changes and test them in-game.
- Use the supplied presets as a starting point.
- Adjust filters to suit your job and personal preferences.

Job-specific configurations are intended to make switching between jobs less cumbersome while retaining the ability to customise individual setups.

## Compatibility

- **Game:** Final Fantasy XI
- **Loader:** Windower 4
- **Base addon:** Battlemod

STFUmod is a modified Battlemod implementation. It is intended for use within the Windower addon environment.

## Credits

STFUmod is based on Battlemod, originally developed by Byrth.

Thanks to the original Battlemod contributors for creating the foundation this project builds upon.

Additional modifications, filters and job presets are maintained as part of STFUmod.

## Project

Repository: https://github.com/pochte/stfumod

---

*STFUmod — Because sometimes the battle log needs to know when to shut up.*