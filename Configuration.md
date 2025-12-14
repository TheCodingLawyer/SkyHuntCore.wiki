# Configuration Guide

This page provides detailed information about configuring SkyHuntCore through the `config.yml` file.

## Configuration File Location

```
plugins/SkyHuntCore/config.yml
```

After making changes, either:
- Restart the server, OR
- Use `/skyhunt reload` (requires `skyhunt.admin` permission)

## Configuration Structure

The configuration is organized into several main sections:

1. [Plugin Settings](#plugin-settings)
2. [Scoreboard](#scoreboard-configuration)
3. [Island Settings](#island-settings)
4. [Database](#database-configuration)
5. [Levels & Missions](#levels-and-missions)
6. [Head Prices](#head-prices)
7. [Messages](#messages)

---

## Plugin Settings

```yaml
plugin:
  prefix: "&8[&6SkyHunt&8]"
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `prefix` | String | `&8[&6SkyHunt&8]` | Plugin prefix for messages (supports color codes) |

---

## Scoreboard Configuration

```yaml
scoreboard:
  enabled: true
  update-interval: 20
  title: "&b&l✦ SkyHunt ✦"
  layout:
    - "&7┌──────────────"
    - "&fIsland &7» &b{level}"
    - "&fProgress &7» &a{overall}%"
    - "&7"
    - "&d⚔ &fHeads &7» &e{headhunting}%"
    - "&6⛏ &fMining &7» &e{mining}%"
    - "&a☘ &fFarming &7» &e{farming}%"
    - "&7"
    - "&f$ &a{balance}"
    - "&7└──────────────"
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | Boolean | `true` | Enable/disable scoreboard |
| `update-interval` | Integer | `20` | Update frequency in ticks (20 = 1 second) |
| `title` | String | `&b&l✦ SkyHunt ✦` | Scoreboard title (supports color codes) |
| `layout` | List | See above | Scoreboard lines (max 15 lines) |

### Placeholders

Available placeholders for scoreboard layout:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{level}` | Player's current island level | `5` |
| `{overall}` | Overall mission completion percentage | `67` |
| `{headhunting}` | HeadHunting category completion | `100` |
| `{mining}` | Mining category completion | `50` |
| `{farming}` | Farming category completion | `33` |
| `{balance}` | Player's economy balance (formatted with commas) | `1,234` |

### Color Codes

Standard Minecraft color codes are supported using `&`:

- `&0-9, a-f` - Colors
- `&l` - Bold
- `&m` - Strikethrough
- `&n` - Underline
- `&o` - Italic
- `&r` - Reset

---

## Island Settings

```yaml
island:
  world-name: ""
  default-size: 100
  spacing: 1000
  height: 64
  starting-level: 1
  max-level: 10
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `world-name` | String | `""` | Name of the island world (empty = auto-create "skyhunt") |
| `default-size` | Integer | `100` | Size of fallback platform (if no schematic) |
| `spacing` | Integer | `1000` | Distance between islands in blocks |
| `height` | Integer | `64` | Y-level for island generation |
| `starting-level` | Integer | `1` | Initial island level for new players |
| `max-level` | Integer | `10` | Maximum island level |

### Island Generation

**With WorldEdit/FAWE:**
- Uses `island.schem` from plugin folder
- Schematic is automatically extracted from JAR on first run
- Custom schematics can replace the default file

**Without WorldEdit:**
- Generates a simple platform using `default-size`
- Platform consists of: Bedrock base, Stone, Dirt, Grass top layer

### Spacing Algorithm

Islands are placed using a square-spiral algorithm:
- First island at 0,0
- Subsequent islands spiral outward
- Spacing prevents overlap and ensures even distribution

---

## Database Configuration

```yaml
database:
  type: "sqlite"
  path: "plugins/SkyHuntCore/data/skyhunt.db"
  mysql:
    host: "localhost"
    port: 3306
    database: "skyhunt"
    username: "root"
    password: ""
```

### SQLite (Default)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `type` | String | `sqlite` | Database type |
| `path` | String | `plugins/SkyHuntCore/data/skyhunt.db` | Database file location |

### MySQL (Optional)

To use MySQL, set `type: "mysql"` and configure:

| Option | Type | Description |
|--------|------|-------------|
| `host` | String | MySQL server hostname |
| `port` | Integer | MySQL server port |
| `database` | String | Database name |
| `username` | String | MySQL username |
| `password` | String | MySQL password |

**Note:** Database must be created manually before switching to MySQL.

---

## Levels and Missions

Each level defines missions across three categories and unlockable content.

### Level Structure

```yaml
levels:
  1:  # Level number
    missions:
      headhunting:
        - mob: PIG
          amount: 1024
          reward-message: "&aYou can now collect and sell pig heads!"
      mining:
        - block: COBBLESTONE
          amount: 1024
        - block: COAL_ORE
          amount: 512
      farming:
        - crop: MELON
          amount: 2048
    unlocks:
      spawners:
        - PIG_SPAWNER
        - COW_SPAWNER
    levelup-message: "&aYou've reached Island Level 2!"
```

### Mission Categories

**HeadHunting**
- Requires killing specific mobs
- Unlocks ability to collect and sell that mob's head
- `reward-message` shown when mission completes

**Mining**
- Requires breaking specific blocks
- Multiple block types can be required per level
- Tracks cumulative progress

**Farming**
- Requires harvesting specific crops
- Supports all farmable items (wheat, melon, pumpkin, etc.)
- Tracks cumulative progress

### Mission Options

| Option | Type | Description |
|--------|------|-------------|
| `mob` | String | Mob type (HeadHunting only) - Use Bukkit EntityType names |
| `block` | String | Block type (Mining only) - Use Bukkit Material names |
| `crop` | String | Crop type (Farming only) - Use Bukkit Material names |
| `amount` | Integer | Required quantity to complete mission |
| `reward-message` | String | Message shown on completion (HeadHunting only) |

### Unlocks

```yaml
unlocks:
  spawners:
    - PIG_SPAWNER
    - COW_SPAWNER
```

Currently, `spawners` is the only unlock type (reserved for future features).

### Adding Custom Levels

To add more levels beyond the default 10:

1. Increment `island.max-level` in config
2. Add new level definitions following the same structure
3. Ensure progression difficulty increases appropriately

Example Level 11:

```yaml
  11:
    missions:
      headhunting:
        - mob: ENDER_DRAGON
          amount: 1
          reward-message: "&dYou defeated the Ender Dragon!"
      mining:
        - block: NETHERITE_BLOCK
          amount: 64
      farming:
        - crop: CHORUS_FRUIT
          amount: 1000
    unlocks:
      spawners:
        - ENDERMAN_SPAWNER
    levelup-message: "&5&lYou've reached the final level!"
```

---

## Head Prices

Configure how much each mob head sells for:

```yaml
head-prices:
  PIG: 50.0
  COW: 75.0
  CHICKEN: 40.0
  SHEEP: 60.0
  ZOMBIE: 100.0
  SKELETON: 125.0
  CREEPER: 150.0
  SPIDER: 110.0
  ENDERMAN: 500.0
  BLAZE: 750.0
  WITHER_SKELETON: 1000.0
```

### Pricing Guidelines

**Passive Mobs** (50-75):
- Easy to farm
- Low risk
- Common spawns

**Hostile Mobs** (100-150):
- Moderate difficulty
- Combat required
- Common in overworld

**Nether Mobs** (500-750):
- Higher difficulty
- Requires nether access
- Less common

**Boss/Rare Mobs** (1000+):
- Very difficult
- Rare spawns
- High reward

### Adding Custom Prices

Any mob with a defined price can drop heads. To add a new mob:

```yaml
head-prices:
  POLAR_BEAR: 200.0
  DOLPHIN: 300.0
  PHANTOM: 400.0
```

**Note:** Mob must also be included in a HeadHunting mission to be unlockable.

---

## Messages

Customize all player-facing messages:

```yaml
messages:
  mission-progress: "&7[&6{category}&7] &e{completed}/{required} &7({percentage}%)"
  mission-complete: "&a✓ Mission Complete: &7{mission}"
  all-missions-complete: "&a&lAll missions completed! Use /levelup to advance!"
  levelup-success: "&aIsland leveled up to Level {level}!"
  levelup-failed: "&cYou must complete all missions before leveling up!"
  head-sell-single: "&aSold 1x {mob} head for ${price}!"
  head-sell-bulk: "&aSold {amount}x {mob} heads for ${total}!"
  head-locked: "&cYou haven't unlocked {mob} heads yet!"
  head-drop: "&7+1 {mob} head"
```

### Message Placeholders

| Placeholder | Description | Used In |
|-------------|-------------|---------|
| `{category}` | Mission category name | mission-progress |
| `{completed}` | Completed amount | mission-progress |
| `{required}` | Required amount | mission-progress |
| `{percentage}` | Completion percentage | mission-progress |
| `{mission}` | Mission description | mission-complete |
| `{level}` | Island level | levelup-success |
| `{mob}` | Mob type name | head messages |
| `{price}` | Single head price | head-sell-single |
| `{amount}` | Number of heads | head-sell-bulk |
| `{total}` | Total sale value | head-sell-bulk |

---

## Example Configurations

### Casual Server (Easy Mode)

```yaml
island:
  spacing: 500  # Closer islands
  
levels:
  1:
    missions:
      headhunting:
        - mob: PIG
          amount: 100  # Reduced from 1024
      mining:
        - block: COBBLESTONE
          amount: 500  # Reduced from 1024
      farming:
        - crop: MELON
          amount: 1000  # Reduced from 2048

head-prices:
  PIG: 100.0  # Doubled prices
  COW: 150.0
```

### Hardcore Server (Hard Mode)

```yaml
island:
  spacing: 2000  # Further apart

levels:
  1:
    missions:
      headhunting:
        - mob: PIG
          amount: 5000  # Increased
      mining:
        - block: COBBLESTONE
          amount: 10000
      farming:
        - crop: MELON
          amount: 10000

head-prices:
  PIG: 25.0  # Halved prices
  COW: 37.5
```

---

## Performance Tuning

### Scoreboard Update Rate

```yaml
scoreboard:
  update-interval: 40  # Update every 2 seconds instead of 1
```

Higher values = less frequent updates = better performance.

### Database

For large servers, consider MySQL instead of SQLite:

```yaml
database:
  type: "mysql"
```

MySQL handles concurrent connections better than SQLite.

---

## Validation

After editing `config.yml`, validate your changes:

1. Check YAML syntax (use an online YAML validator)
2. Ensure all material/entity names are valid Bukkit types
3. Test with `/skyhunt reload`
4. Check console for any error messages

Common mistakes:
- Incorrect indentation (YAML is whitespace-sensitive)
- Invalid material names (case-sensitive)
- Missing colons or dashes
- Quotes around numbers

---

**Next:** [Commands Reference](Commands) | [Troubleshooting](Troubleshooting)

