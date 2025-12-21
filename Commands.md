# Commands Reference

Complete reference for all SkyHuntCore commands, including usage, permissions, and examples.

## Command Overview

| Command | Aliases | Description | Permission |
|---------|---------|-------------|------------|
| `/island` | `/is` | Main island command | `skyhunt.island` |
| `/levelup` | `/rankup` | Level up your island | `skyhunt.island.levelup` |
| `/skyhunt` | None | Admin commands | `skyhunt.admin` |

---

## Player Commands

### `/island` (Main Command)

Opens the Island Management GUI.

**Usage:**
```
/island
/is
```

**Permission:** `skyhunt.island` (default: true)

**Description:**
Opens an inventory GUI with options to:
- View island information
- Access missions GUI
- View unlocked heads
- Teleport home

---

### `/island create`

Creates a new island for the player.

**Usage:**
```
/island create
/is create
```

**Permission:** `skyhunt.island.create` (default: true)

**Description:**
- Generates a new island in the void world
- Places the player at the island spawn point
- Initializes island data and scoreboard
- Can only be used once per player

**Example Output:**
```
[SkyHunt] Creating your island...
[SkyHunt] Teleported to your island. Level: 1
```

**Notes:**
- Island location is automatically assigned using spiral placement
- If WorldEdit is installed, uses the island schematic
- Otherwise, generates a fallback platform

---

### `/island home`

Teleports the player to their island home.

**Usage:**
```
/island home
/is home
```

**Permission:** `skyhunt.island` (default: true)

**Description:**
- Teleports player to their island spawn point
- Shows current island level
- Only works if player has created an island

**Example Output:**
```
[SkyHunt] Teleported to your island. Level: 5
```

---

### `/island missions`

Opens the Missions GUI.

**Usage:**
```
/island missions
/is missions
```

**Permission:** `skyhunt.island.missions` (default: true)

**Description:**
Opens an inventory GUI showing:
- Current mission progress for all three categories
- Completion status for each mission
- Level-up readiness indicator

**GUI Layout:**
- HeadHunting missions (left book)
- Mining missions (middle book)
- Farming missions (right book)
- Level-up indicator (center)
- Back button (bottom)

---

### `/island heads`

Opens the Heads Collection GUI.

**Usage:**
```
/island heads
/is heads
```

**Permission:** `skyhunt.island.heads` (default: true)

**Description:**
Opens an inventory GUI showing:
- All mob heads in the game
- Locked vs unlocked status
- Head prices
- Click to view selling instructions

**Head Display:**
- Unlocked heads: White name, full texture
- Locked heads: Gray name, grayed texture

---

### `/island info`

Displays detailed island information.

**Usage:**
```
/island info
/is info
```

**Permission:** `skyhunt.island` (default: true)

**Description:**
Shows:
- Island level
- Island coordinates
- Mission completion status
- Overall progress percentage

---

### `/levelup`

Levels up your island to the next tier.

**Usage:**
```
/levelup
/rankup
```

**Permission:** `skyhunt.island.levelup` (default: true)

**Description:**
- Advances island to next level
- Requires all current level missions to be complete
- Resets mission progress for new level
- Unlocks new content (spawners, heads, etc.)

**Example Output (Success):**
```
[SkyHunt] Island leveled up to Level 6!
[SkyHunt] You've reached Island Level 6!
```

**Example Output (Failed):**
```
[SkyHunt] You must complete all missions before leveling up!
```

**Notes:**
- Cannot level up beyond `max-level` in config
- All three mission categories must be 100% complete
- Mission progress is reset after leveling up

---

## Admin Commands

All admin commands require the `skyhunt.admin` permission (default: op).

### `/skyhunt reload`

Reloads the plugin configuration.

**Usage:**
```
/skyhunt reload
```

**Permission:** `skyhunt.admin.reload`

**Description:**
- Reloads `config.yml` from disk
- Applies changes without restarting server
- Does not reload database connections

**Example Output:**
```
[SkyHunt] Configuration reloaded successfully!
```

**Notes:**
- Players may need to rejoin for scoreboard changes
- Database type changes require full restart

---

### `/skyhunt setlevel <player> <level>`

Sets a player's island level.

**Usage:**
```
/skyhunt setlevel PlayerName 5
```

**Permission:** `skyhunt.admin.setlevel`

**Arguments:**
- `<player>` - Target player name (must be online)
- `<level>` - New island level (1 to max-level)

**Description:**
- Directly sets player's island level
- Resets mission progress for new level
- Updates scoreboard immediately

**Example Output:**
```
[SkyHunt] Set PlayerName's island level to 5
```

---

### `/skyhunt addlevel <player> <amount>`

Adds levels to a player's island.

**Usage:**
```
/skyhunt addlevel PlayerName 3
```

**Permission:** `skyhunt.admin.addlevel`

**Arguments:**
- `<player>` - Target player name (must be online)
- `<amount>` - Number of levels to add

**Description:**
- Adds specified levels to current level
- Cannot exceed max-level
- Resets missions for new level

**Example Output:**
```
[SkyHunt] Added 3 levels to PlayerName's island (now level 8)
```

---

### `/skyhunt resetlevel <player>`

Resets a player's island level to 1.

**Usage:**
```
/skyhunt resetlevel PlayerName
```

**Permission:** `skyhunt.admin.resetlevel`

**Arguments:**
- `<player>` - Target player name (must be online)

**Description:**
- Sets island level back to 1
- Resets all mission progress
- Clears all unlocked heads

**Example Output:**
```
[SkyHunt] Reset PlayerName's island level to 1
```

**Warning:** This action cannot be undone!

---

### `/skyhunt givexp <player> <category> <mission> <amount>`

Gives mission progress to a player.

**Usage:**
```
/skyhunt givexp PlayerName headhunting PIG 500
/skyhunt givexp PlayerName mining COBBLESTONE 1000
/skyhunt givexp PlayerName farming WHEAT 2000
```

**Permission:** `skyhunt.admin.givexp`

**Arguments:**
- `<player>` - Target player name (must be online)
- `<category>` - Mission category: `headhunting`, `mining`, or `farming`
- `<mission>` - Mission identifier (mob/block/crop name)
- `<amount>` - Progress amount to add

**Description:**
- Adds progress to specific mission
- Can complete missions instantly
- Updates scoreboard in real-time

**Example Output:**
```
[SkyHunt] Added 500 progress to PlayerName's PIG mission
```

---

### `/skyhunt resetmissions <player>`

Resets all mission progress for a player.

**Usage:**
```
/skyhunt resetmissions PlayerName
```

**Permission:** `skyhunt.admin.resetmissions`

**Arguments:**
- `<player>` - Target player name (must be online)

**Description:**
- Resets progress for all missions at current level
- Does not change island level
- Does not remove unlocked heads

**Example Output:**
```
[SkyHunt] Reset all missions for PlayerName
```

---

### `/skyhunt unlockhead <player> <mob>`

Manually unlocks a head for a player.

**Usage:**
```
/skyhunt unlockhead PlayerName PIG
/skyhunt unlockhead PlayerName ZOMBIE
```

**Permission:** `skyhunt.admin.unlockhead`

**Arguments:**
- `<player>` - Target player name (must be online)
- `<mob>` - Mob type (use Bukkit EntityType names)

**Description:**
- Unlocks specified mob head
- Allows player to collect and sell that head
- Bypasses mission requirements

**Example Output:**
```
[SkyHunt] Unlocked PIG heads for PlayerName
```

**Example Output (Already Unlocked):**
```
[SkyHunt] PIG heads are already unlocked for PlayerName
```

---

### `/skyhunt debug`

Displays debug information.

**Usage:**
```
/skyhunt debug
```

**Permission:** `skyhunt.admin.debug`

**Description:**
Shows:
- Plugin version
- Loaded configuration status
- Database connection status
- WorldEdit/FAWE detection
- Economy provider
- Active players with islands
- Total islands created

**Example Output:**
```
=== SkyHuntCore Debug Info ===
Version: 1.0.0
Config Loaded: true
Database: SQLite (connected)
WorldEdit: true (schematic loaded)
Economy: Vault (EssentialsX)
Active Islands: 15
Total Players: 23
```

---

## Tab Completion

All commands support tab completion for:

### `/island` Subcommands
- `create`
- `home`
- `missions`
- `heads`
- `info`

### `/skyhunt` Subcommands
- `reload`
- `setlevel`
- `addlevel`
- `resetlevel`
- `givexp`
- `resetmissions`
- `unlockhead`
- `debug`

### Player Names
- All admin commands auto-complete online player names

### Mission Categories
- `/skyhunt givexp` auto-completes: `headhunting`, `mining`, `farming`

### Mob Types
- `/skyhunt unlockhead` auto-completes all configured mob types

---

## Command Aliases

| Full Command | Aliases |
|--------------|---------|
| `/island` | `/is` |
| `/levelup` | `/rankup` |

No aliases for `/skyhunt` (admin command).

---

## Permission Hierarchy

```
skyhunt.*
├── skyhunt.island.*
│   ├── skyhunt.island (default: true)
│   ├── skyhunt.island.create (default: true)
│   ├── skyhunt.island.missions (default: true)
│   ├── skyhunt.island.levelup (default: true)
│   └── skyhunt.island.heads (default: true)
├── skyhunt.heads.sell (default: true)
└── skyhunt.admin.*
    ├── skyhunt.admin (default: op)
    ├── skyhunt.admin.reload (default: op)
    ├── skyhunt.admin.setlevel (default: op)
    ├── skyhunt.admin.addlevel (default: op)
    ├── skyhunt.admin.resetlevel (default: op)
    ├── skyhunt.admin.givexp (default: op)
    ├── skyhunt.admin.resetmissions (default: op)
    ├── skyhunt.admin.unlockhead (default: op)
    └── skyhunt.admin.debug (default: op)
```

See [Permissions](Permissions) page for detailed permission information.

---

## Common Command Workflows

### New Player Setup
```bash
/island create          # Create island
/island missions        # Check missions
# Complete missions by playing
/levelup                # Advance to level 2
```

### Selling Heads
```bash
/island heads           # View unlocked heads
# Right-click with head in hand to sell one
# Shift+right-click to sell all of that type
```

### Admin Testing
```bash
/skyhunt setlevel PlayerName 5     # Set to level 5
/skyhunt givexp PlayerName headhunting PIG 9999  # Complete mission
/skyhunt unlockhead PlayerName ZOMBIE  # Unlock head
```

---

**Next:** [Permissions Reference](Permissions) | [Troubleshooting](Troubleshooting)



