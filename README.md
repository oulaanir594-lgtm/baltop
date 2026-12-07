# d3faultBaltop

Lightweight, async-cached **economy leaderboard** (`/baltop`) and **balance checker** (`/bal`)
for Paper / Purpur (Java 21) with Vault support.

## Features

- Smart GUI engine: `AUTO | DIALOG | CHEST` (`gui-mode` in `config.yml`)
  - **AUTO**: native Minecraft Dialog for 1.21.6+ Java clients, 54-slot chest GUI for
    older clients (via ViaVersion detection) and Bedrock (Floodgate / Geyser)
  - **DIALOG / CHEST**: force one mode globally (Dialog falls back to chest when a client can't render it)
  - Per-player toggle with `/baltop mode`
- Top 224 players: 8 pages x 28 entries, with cached player heads, rank, name and short balance (`$1.54M`)
- Navigation: previous / your rank / next (hidden when not applicable)
- `/bal [player]`: exact + short balance and global rank, offline players supported
- Async snapshot cache (default refresh: 60 s) and live updates on balance lookups
- Full MiniMessage config, small-caps + hex gradient default style
- No GUI library dependencies; all inventory interaction is cancelled (click, drag, shift-click, hotbar swap)

## Requirements

- Paper / Purpur 1.21+ (Dialog mode needs 1.21.6+), Java 21
- [Vault](https://www.spigotmc.org/resources/vault.34315/) + an economy plugin
- Optional: ViaVersion (client protocol detection), Floodgate (Bedrock detection)

## Commands

| Command | Aliases | Permission | Description |
|---|---|---|---|
| `/baltop [page]` | `/balancetop`, `/rich` | `economy.baltop` | Open the leaderboard |
| `/baltop mode [auto\|dialog\|chest]` | | `economy.baltop.mode` | Choose your GUI mode (no argument cycles) |
| `/baltop reload` | | `economy.admin` | Reload config |
| `/bal` | `/balance`, `/money` | `economy.bal` | Your balance and rank |
| `/bal <player>` | | `economy.bal.others` | Another player's balance and rank |

## Permissions

| Permission | Default |
|---|---|
| `economy.baltop` | true |
| `economy.baltop.mode` | true |
| `economy.bal` | true |
| `economy.bal.others` | true |
| `economy.admin` | op |

Note: if EssentialsX is installed, its `/bal`, `/balance` and `/money` commands may take priority.
Use `/baltop:bal` or remove the Essentials aliases.

## Building

    mvn clean package

The jar is written to `target/d3faultBaltop-<version>.jar`. Pushes to GitHub build it automatically
and upload it as a workflow artifact.

## Notes

- Heads use `PlayerProfile` textures, fetched asynchronously and cached in memory.
  On offline-mode servers players without a Mojang account show default skins.
- The Dialog API in Paper is marked experimental; mismatches with future Paper releases may need small adjustments in `ModernDialogGui`.
