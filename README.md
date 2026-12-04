[![Banner](https://github.com/user-attachments/assets/1bd905c9-dd81-4444-b71e-944e8f4086ea)](https://thenextlvl.net/docs/protect)

<p align="center">
  <a href="https://thenextlvl.net/discord"><img src="https://tr7zw.github.io/uikit/social_buttons_icon/Discord-Button-64.png" alt="Discord"></a>
  <a href="https://modrinth.com/project/YNoH2pBx"><img src="https://tr7zw.github.io/uikit/social_buttons_icon/Modrinth-Button-64.png" alt="Modrinth"></a>
  <a href="https://github.com/TheNextLvl-net/protect"><img src="https://tr7zw.github.io/uikit/social_buttons_icon/Github-Button-64.png" alt="GitHub"></a>
</p>

<p align="center">
  <a href="https://github.com/LeoGoettlinger/protect-2/releases/latest"><img src="https://img.shields.io/github/v/release/LeoGoettlinger/protect-2?label=version&logo=github" alt="Latest version"></a>
  <a href="https://modrinth.com/project/YNoH2pBx"><img src="https://img.shields.io/modrinth/dt/YNoH2pBx?logo=modrinth&color=00AF5C" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/minecraft-1.21.4%20%E2%80%93%2026.3-62B47A" alt="Minecraft 1.21.4 – 26.3">
  <img src="https://img.shields.io/badge/folia-supported-blue" alt="Folia supported">
  <a href="https://github.com/LeoGoettlinger/protect-2/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/LeoGoettlinger/protect-2/build.yml?branch=main&logo=github" alt="Build status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License: GPL-3.0"></a>
</p>

# Protect

**A lightweight, modern area protection plugin for Paper – built as an API-first alternative to WorldGuard.**

Select a region with FastAsyncWorldEdit, turn it into an area with one command, and control exactly what may
happen inside it: building, PvP, explosions, mob spawning, redstone, fluid flow, entering and leaving, and much
more. Every world is protected by a global area, areas can inherit flags from parents, and other plugins can
hook into everything through a clean service API.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Commands](#commands)
- [Flags](#flags)
- [Permissions](#permissions)
- [Developer API](#developer-api)
- [Building from source](#building-from-source)
- [Support & contributing](#support--contributing)

## Features

- 🗺️ **Many area types** – cuboid, cylinder, ellipsoid and *grouped* areas (several regions acting as one),
  plus a global area for every world.
- 🚩 **50+ flags** – from `destroy`, `place` and `explosions` to `liquid_flow`, `redstone`, `gravity`, weather,
  time, greetings and titles.
- 🛡️ **One-command protection** – `/area protect <area>` applies a safe preset to every protection flag at once.
- 🧬 **Inheritance & priorities** – areas inherit unset flags from their parent; overlapping areas are resolved by
  priority.
- 👥 **Owners & members** – trusted players ignore the protection flags of their own area.
- 💾 **Schematics** – save an area's contents and restore them later, e.g. to reset an arena.
- 🧩 **Integrations** – Nexo furniture flags (`furniture_break`, `furniture_place`, `furniture_interact`).
- ⚡ **Modern platform** – Paper & Folia, Brigadier commands with tab completion, translations (English & German).
- 🔌 **API-first** – services, events and a flag registry so other plugins can register their own flags.

## Requirements

| Requirement | Version |
|---|---|
| Server | [Paper](https://papermc.io/downloads/paper) or [Folia](https://papermc.io/software/folia) |
| Minecraft | 1.21.4 – 1.21.11, 26.1 – 26.3 |
| Java | 25 or newer |
| [FastAsyncWorldEdit](https://modrinth.com/plugin/fastasyncworldedit) | Required – used to select regions |
| [Nexo](https://nexomc.com) | Optional – enables furniture flags |

## Installation

1. Download the `protect-…jar` file from the
   [latest GitHub release](https://github.com/LeoGoettlinger/protect-2/releases/latest).<br>
   Development builds are available as the `protect` artifact of each
   [GitHub Actions run](https://github.com/LeoGoettlinger/protect-2/actions/workflows/build.yml).
2. Put the JAR – together with **FastAsyncWorldEdit** – into your server's `plugins` folder.
3. Restart the server. Areas are stored per world in `<world>/data/areas`.

## Quick start

```text
//wand                                   Get the selection wand (FastAsyncWorldEdit)
                                         Left-/right-click two corners of your region
/area create spawn                       Create the area "spawn" from your selection
/area protect spawn                      Apply the protection preset to all protection flags
/area flag set protect:player_attack_player false spawn
                                         Disable PvP in the area
/area flag set protect:greetings "<green>Welcome to <area>, <player>!" spawn
                                         Greet everyone who enters
/area members add spawn Notch            Allow Notch to build despite the protection
/area info spawn                         Show type, owner, members, priority and flags
```

> [!TIP]
> Use `//sel cyl` or `//sel ellipsoid` before `/area create` to create cylinder or ellipsoid areas. Run
> `/area create <name> <priority>` to set the priority right away.

The global area of a world is called `@<world>` (e.g. `@world`). Change its flags to protect the whole world:

```text
/area flag set protect:explosions false @world
```

## Commands

All commands start with `/area`. Arguments in `<angle brackets>` are required, those in `[square brackets]` are
optional. If you omit an optional `[area]`, the area at your current location is used.

| Command | Description |
|---|---|
| `/area create <name> [priority]` | Create an area from your WorldEdit selection |
| `/area delete <area>` | Delete an area |
| `/area redefine <area>` | Replace an area's region with your current selection |
| `/area select <area>` | Load an area's region into your WorldEdit selection |
| `/area teleport <area>` | Teleport to an area |
| `/area info [area]` | Show details about an area |
| `/area list` | List all areas |
| `/area priority <area> <priority>` | Set the priority of an area |
| `/area protect <area> [remove]` | Apply (or remove) the protection preset |
| `/area flag set <flag> <value> [area]` | Set a flag |
| `/area flag reset <flag> [area]` | Reset a flag to the inherited/default value |
| `/area flag info <flag> [area]` | Show a flag's value in an area |
| `/area flag list [plugin]` | List all registered flags |
| `/area members add <area> <players>` | Add members |
| `/area members remove <area> <player>` | Remove a member |
| `/area members list <area>` | List the members |
| `/area owner set <area> <player>` | Set the owner |
| `/area owner remove <area>` | Remove the owner |
| `/area parent set <area> <parent>` | Inherit unset flags from another area |
| `/area parent remove <area>` | Remove the parent |
| `/area group create <area>` | Convert an area into a grouped area |
| `/area group add <group> [name]` | Add your selection as a new region to a group |
| `/area group redefine <group> <region>` | Replace one region of a group with your selection |
| `/area group remove <group> <region>` | Remove a region from a group |
| `/area group select <group> <region>` | Load one region of a group into your selection |
| `/area group list [group]` | List groups or the regions of a group |
| `/area group delete <group>` | Delete a grouped area |
| `/area schematic save <area>` | Save the area's contents as a schematic |
| `/area schematic load <area>` | Paste the saved schematic back into the area |
| `/area schematic delete <area>` | Delete the saved schematic |

## Flags

Flags are identified by a namespaced key – Protect's own flags use `protect:`, e.g. `protect:destroy`. Flags that
are not set on an area are taken from its parent, otherwise from their default value. Text flags support
[MiniMessage](https://docs.advntr.dev/minimessage/format.html) and the placeholders `<player>` and `<area>`.

**Protection flags** – allowed (`true`) by default and set to `false` by `/area protect`:

<details>
<summary>Show all protection flags</summary>

| Flag | Controls |
|---|---|
| `destroy` / `place` | Breaking / placing blocks |
| `interact` / `physical_interact` | Using blocks / stepping on pressure plates, tripwires, … |
| `entity_interact` / `armor_stand_manipulate` | Interacting with entities / armor stands |
| `entity_shear` / `crop_trample` | Shearing entities / trampling farmland |
| `player_attack_player` | PvP |
| `player_attack_entity` / `entity_attack_player` / `entity_attack_entity` | Combat between players and entities |
| `knockback` / `collisions` | Knockback / entity collisions |
| `explosions` | Blocks (and decorations like cushions) destroyed by explosions |
| `player_item_drop` | Players dropping items |
| `entity_break_door` / `sheep_eat_grass` | Mob griefing |
| `block_burning` / `block_igniting` | Fire burning / igniting blocks |
| `block_spread` / `block_growth` / `block_forming` / `block_fading` | Natural block changes |
| `block_fertilize` / `block_absorb` / `block_drying` / `block_moisturising` | Bone meal, sponges, drying, farmland |
| `leaves_decay` | Leaf decay |
| `cauldron_evaporation` / `natural_cauldron_fill` / `cauldron_extinguish_entity` | Cauldron behaviour |

</details>

**Other flags:**

<details>
<summary>Show all other flags</summary>

| Flag | Default | Controls |
|---|---|---|
| `enter` / `leave` | `true` | Whether players may enter / leave the area |
| `damage` / `hunger` | `true` | Whether players take damage / get hungry |
| `natural_entity_spawn` | `true` | Natural mob spawning |
| `entity_item_drop` / `entity_item_pickup` | `true` | Entities dropping / picking up items |
| `liquid_flow` / `redstone` | `true` | Flowing water and lava / redstone signals |
| `physics` / `gravity` | `true` | Block physics updates / falling blocks like sand and gravel |
| `game_events` | `true` | Blocks reacting to game events (e.g. sculk sensors) |
| `shoot` | `true` | Shooting projectiles |
| `notify_failed_interactions` | `false` | Tell players when an action is blocked |
| `greetings` / `greetings_actionbar` / `greetings_title` | – | Message on entering the area |
| `farewell` / `farewell_actionbar` / `farewell_title` | – | Message on leaving the area |
| `time` | – | Fixed client-side time (ticks) |
| `weather` | – | Fixed client-side weather (`clear` / `downfall`) |

Titles can contain a subtitle, separated by `<newline>` or `<br>`.

</details>

### Who ignores protection flags?

A blocked action is still allowed if one of these applies:

1. The player is the **owner** or a **member** of the area.
2. The player has the permission `protect.area.<area>.<flag>`, e.g. `protect.area.spawn.protect:place`.
3. The player has the matching `protect.bypass.*` permission **and** is in creative or spectator mode.

## Permissions

| Permission | Description |
|---|---|
| `protect.admin` | All commands plus `protect.bypass.admin` |
| `protect.bypass.admin` | All bypass permissions (only active in creative/spectator mode) |
| `protect.bypass.<action>` | Bypass a single restriction: `attack`, `destroy`, `enter`, `entity-interact`, `entity-shear`, `interact`, `knockback`, `leave`, `physical-interact`, `place`, `trample` |
| `protect.command.area.<command>` | Use a single command, e.g. `protect.command.area.create` or `protect.command.area.flag.set` |
| `protect.commands.area.<group>` | All sub-commands of `flag`, `group`, `members`, `owner`, `parent` or `schematic` |
| `protect.area.<area>.<flag>` | Ignore one flag in one area |

`/area select` and `/area group select` use WorldEdit's `worldedit.selection.pos` permission.

## Developer API

The API is published to the TheNextLvl repository:

```kotlin
repositories {
    maven("https://repo.thenextlvl.net/releases")
}

dependencies {
    compileOnly("net.thenextlvl:protect:3.4.1")
}
```

> [!NOTE]
> `3.4.1` is the latest API version published by the original project. The API of this fork (3.5.0, Minecraft
> 26.3) is not published to a Maven repository yet – its classes are the same, apart from the updated
> `module-info.java`.

Add Protect as a dependency in your `paper-plugin.yml` (or `plugin.yml`) and get the services from Bukkit's
`ServicesManager`:

```java
var services = getServer().getServicesManager();
var areas = services.load(AreaProvider.class);
var protection = services.load(ProtectionService.class);
var flags = services.load(FlagRegistry.class);

// Register your own flag – it immediately works with /area flag
Flag<Boolean> fly = flags.register(this, "fly", true);

// Look up the area at a location and read a flag (respects parents and defaults)
Area area = areas.getArea(player.getLocation());
boolean canFly = area.getFlag(fly);

// Use Protect's own rules
if (!protection.canPlace(player, block.getLocation())) {
    // blocked
}
```

Available services: `AreaProvider`, `AreaService` (create/delete areas), `ProtectionService` and `FlagRegistry`.
Events such as `AreaCreateEvent`, `AreaFlagChangeEvent`, `PlayerAreaEnterEvent` and `PlayerAreaLeaveEvent` live
in `net.thenextlvl.protect.area.event`.

## Building from source

You need **JDK 25**.

```bash
git clone https://github.com/LeoGoettlinger/protect-2.git
cd protect-2
./gradlew shadowJar
```

The plugin JAR is written to `plugin/build/libs/`.

## Support & contributing

- Questions or problems? Join the [Discord](https://thenextlvl.net/discord) or read the
  [documentation](https://thenextlvl.net/docs/protect).
- Found a bug or have an idea? Open an issue or a pull request.

Protect is licensed under the [GNU General Public License v3.0](LICENSE).

---

[![Usage](https://faststats.dev/embed/default:e83e80f8-a7bf-48f9-9fc6-ad6db96caa84:servers-and-players?w=1012)](https://faststats.dev/project/protect)
