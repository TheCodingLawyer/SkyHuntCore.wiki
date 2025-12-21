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
6. [Mob Heads](#mob-heads-configuration)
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
  border-size: 256      # NEW in 1.0.1
  clear-radius: 150     # NEW in 1.0.1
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
| `border-size` | Integer | `256` | **NEW** World border size around each island (0 = disabled) |
| `clear-radius` | Integer | `150` | **NEW** Radius to clear blocks when island is deleted |

### Island Generation

**With WorldEdit/FAWE:**
- Uses `island.schem` from plugin folder
- Schematic is automatically extracted from JAR on first run
- Custom schematics can replace the default file

**Without WorldEdit:**
- Generates a simple platform using `default-size`
- Platform consists of: Bedrock base, Stone, Dirt, Grass top layer

### World Border (NEW in 1.0.1)

**Configure per-island world borders:**

```yaml
border-size: 256  # Creates 256x256 border around each island
```

**Features:**
- **Per-Player Borders**: Each player gets their own world border
- **Independent**: Doesn't affect global world border
- **Configurable**: Set any size or disable with 0
- **Automatic**: Applied when island is created/teleported to

**Recommended Sizes:**
- **Small Islands**: 128x128 (for compact builds)
- **Medium Islands**: 256x256 (default, balanced)
- **Large Islands**: 512x512 (for expansive builds)
- **Unlimited**: 0 (disables border)

**Why Use Borders:**
- Prevents players from wandering too far
- Keeps builds focused on island
- Reduces chunk loading
- Improves performance

### Island Deletion (NEW in 1.0.1)

**Physical block clearing when islands are deleted:**

```yaml
clear-radius: 150  # Clears 150 block radius when island deleted
```

**Features:**
- **Complete Cleanup**: Removes all blocks from world
- **Configurable Radius**: Adjust based on island size
- **Performance**: Prevents world bloat
- **Fresh Starts**: Clean slate for new islands

**How It Works:**
1. Player confirms deletion in GUI
2. Database entries removed
3. All blocks within radius cleared to air
4. Coordinate released for new islands
5. Player teleported to spawn

**Recommended Radius:**
- Match your `spacing` value
- Typical: 100-200 blocks
- Ensure complete coverage of builds

**Note:** Operation is irreversible! Confirmation GUI prevents accidents.

### Spacing Algorithm

Islands are placed using a square-spiral algorithm:
- First island at 0,0
- Subsequent islands spiral outward
- Spacing prevents overlap and ensures even distribution
- Coordinates persisted to database (survives restarts)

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

## Mob Heads Configuration

**NEW in 1.0.0:** Fully configurable mob heads with custom textures!

Configure all mob heads, prices, and textures in one place:

```yaml
heads:
  # ============ PASSIVE MOBS ============
  PIG:
    price: 50.0
    texture: "http://textures.minecraft.net/texture/621668ef7cb79dd9c22ce3d1f3f4cb6e2559893b6df4a469514e667c16aa4"
  
  COW:
    price: 75.0
    texture: "http://textures.minecraft.net/texture/5d6c6eda942f7f5f71c3161c7306f4aed307d82895f9d2b07ab4525718edc5"
  
  # ============ HOSTILE MOBS ============
  ZOMBIE:
    price: 100.0
    texture: "http://textures.minecraft.net/texture/56fc854bb84cf4b7697297973e02b79bc10698460b51a639c60e5e417734e11"
  
  SKELETON:
    price: 125.0
    texture: "http://textures.minecraft.net/texture/34d1f24f6039f23faf063e3065b5655e7713f035e074f46d48c111892f76b4c9"
```

### Pricing Guidelines

**Passive Mobs** (25-75):
- Easy to farm
- Low risk
- Common spawns
- Examples: PIG, COW, CHICKEN, SHEEP

**Hostile Mobs** (75-150):
- Moderate difficulty
- Combat required
- Common in overworld
- Examples: ZOMBIE, SKELETON, CREEPER, SPIDER

**Nether Mobs** (200-500):
- Higher difficulty
- Requires nether access
- Less common
- Examples: BLAZE, PIGLIN, GHAST, MAGMA_CUBE

**Boss/Rare Mobs** (1000+):
- Very difficult
- Rare spawns or bosses
- High reward
- Examples: WITHER, ENDER_DRAGON

### Finding Head Textures

**Step-by-Step Guide:**

1. **Visit [minecraft-heads.com](https://minecraft-heads.com)**
2. **Search** for the mob (e.g., "pig", "zombie", "wither")
3. **Click** on the head design you want
4. **Find** the texture value:
   - Look for "Minecraft URL" section
   - Or check the give command for the texture hash
5. **Copy** the hash (long string after `/texture/`)
6. **Paste** into config following the format above

**Example:**
```
URL: http://textures.minecraft.net/texture/621668ef7cb79dd9c22ce3d1f3f4cb6e2559893b6df4a469514e667c16aa4
                                           ^--- Copy this hash ---^
```

### Adding New Heads

**Quick Add:**

```yaml
heads:
  LLAMA:
    price: 85.0
    texture: "http://textures.minecraft.net/texture/YOUR_HASH_HERE"
  
  PARROT:
    price: 95.0
    texture: "http://textures.minecraft.net/texture/YOUR_HASH_HERE"
```

Then run: `/skyhunt reload`

**Features:**
- ✅ Automatic GUI pagination (28 heads per page)
- ✅ Custom textures from minecraft-heads.com
- ✅ No plugin recompilation needed
- ✅ Hot-reloadable with `/skyhunt reload`
- ✅ Backward compatible with old `head-prices` format

**Requirements:**
- Must use valid Bukkit EntityType names
- Texture URL must be from `textures.minecraft.net`
- Should also add HeadHunting mission for progression

### Legacy Format

Old format still supported:

```yaml
head-prices:
  PIG: 50.0
  COW: 75.0
```

**Note:** Legacy format uses hardcoded textures. Use new `heads:` format for custom textures!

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

