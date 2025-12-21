# Island Generation

Guide to how islands are created, placed, and customized in SkyHuntCore.

## Overview

SkyHuntCore generates islands in a dedicated void world using either custom schematics (with WorldEdit) or a fallback platform generator. Islands are automatically placed using a spiral algorithm to ensure even spacing.

---

## Generation Methods

### Method 1: Schematic-Based (Recommended)

**Requirements:**
- WorldEdit or FastAsyncWorldEdit installed
- Valid schematic file in plugin folder

**Process:**
1. Plugin extracts `island.schem` from JAR
2. WorldEdit loads schematic on startup
3. When player creates island, schematic is pasted
4. Island appears exactly as designed

**Advantages:**
- Custom island designs
- Consistent appearance
- Professional look
- Full control over layout

**Console Output:**
```
[SkyHuntCore] ✓ WorldEdit API detected
[SkyHuntCore] ✓ Schematic loaded successfully: island.schem
[SkyHuntCore] PASTING SCHEMATIC at 0,64,0
[SkyHuntCore] ✓ SCHEMATIC PASTED SUCCESSFULLY!
```

### Method 2: Fallback Platform

**When Used:**
- WorldEdit not installed
- Schematic file missing or invalid
- Schematic loading fails

**Process:**
1. Plugin detects no schematic available
2. Generates simple platform
3. Uses configured size from config

**Platform Structure:**
```
Layer 1 (Y=63): Bedrock
Layer 2 (Y=64): Stone
Layer 3 (Y=65): Dirt
Layer 4 (Y=66): Grass Block
```

**Size:** Configurable in `config.yml` (default: 100x100)

**Console Output:**
```
[SkyHuntCore] ✗ WorldEdit not found, using fallback
[SkyHuntCore] Creating 100x100 platform
[SkyHuntCore] Generated fallback island at 0,64,0
```

---

## Island Placement

### Spiral Algorithm

Islands are placed using a square-spiral pattern:

```
        [5]
    [4] [2] [6]
[9] [3] [1] [7] [10]
    [8] ... ...
```

**Benefits:**
- Even distribution
- No overlap
- Predictable spacing
- Efficient world usage

### Spacing Configuration

```yaml
island:
  spacing: 1000  # Distance between islands in blocks
```

**Recommendations:**
- **Small servers (1-20 players):** 500-750 blocks
- **Medium servers (20-100 players):** 1000-1500 blocks
- **Large servers (100+ players):** 2000+ blocks

**Considerations:**
- Larger spacing = more world size
- Smaller spacing = easier to reach neighbors
- Balance based on server goals

### Height Configuration

```yaml
island:
  height: 64  # Y-level for island generation
```

**Recommendations:**
- **Default:** 64 (sea level)
- **High islands:** 100-128 (more dramatic)
- **Low islands:** 32-48 (closer to void)

**Note:** Affects fall distance and building space.

---

## Void World

### World Creation

SkyHuntCore creates a dedicated void world:

**Default Name:** `skyhunt`

**Properties:**
- No terrain generation
- Empty void
- No natural spawning
- No structures

**Configuration:**
```yaml
island:
  world-name: "skyhunt"  # Change to custom name
```

### World Generator

Uses custom `VoidWorldGenerator`:
- Generates completely empty chunks
- No blocks placed naturally
- Optimized for performance
- Minimal world file size

### World Management

**With Multiverse:**
```bash
/mv list  # Shows all worlds including skyhunt
/mv tp skyhunt  # Teleport to island world
/mv modify set difficulty peaceful skyhunt
/mv modify set pvp false skyhunt
```

**Without Multiverse:**
- World created automatically
- Uses Bukkit's default world system
- Managed by SkyHuntCore

---

## Custom Schematics

### Using Custom Schematics

**Step 1: Create Schematic**
1. Build your island in WorldEdit
2. Select the island with WorldEdit wand
3. Copy: `//copy`
4. Save: `//schem save island`

**Step 2: Export Schematic**
1. Find schematic in WorldEdit folder
2. Usually: `plugins/WorldEdit/schematics/island.schem`
3. Copy the file

**Step 3: Install in SkyHuntCore**
1. Stop server
2. Replace `plugins/SkyHuntCore/island.schem`
3. Start server
4. Check console for successful load

### Schematic Requirements

**Format:**
- Sponge Schematic v2 (`.schem`)
- Created with WorldEdit 7.2+
- Valid NBT structure

**Size Recommendations:**
- **Small:** 20x20x20 blocks
- **Medium:** 40x40x40 blocks
- **Large:** 60x60x60 blocks

**Avoid:**
- Extremely large schematics (100x100+)
- Complex redstone (may not work)
- Entities (may not paste correctly)

### Schematic Centering

Schematics are automatically centered:
- Horizontal center at island coordinates
- Vertical center at configured height
- Offset calculated automatically

**Example:**
```
Schematic: 60x40x60
Island Location: 0,64,0
Paste Location: -30,44,-30
Result: Centered at 0,64,0
```

---

## Island Configuration

### Basic Settings

```yaml
island:
  world-name: "skyhunt"
  default-size: 100
  spacing: 1000
  height: 64
  starting-level: 1
  max-level: 10
```

### Size Setting

**For Schematic:**
- Ignored (schematic size used)
- Only affects fallback

**For Fallback:**
- Sets platform dimensions
- Measured in blocks
- Square platform (size × size)

### Advanced Settings

**Void Protection:**
```yaml
island:
  void-teleport-y-threshold: 0
  void-teleport-back-to-home: true
```

- Teleports players who fall below Y=0
- Returns to island home location
- Prevents void deaths

---

## Island Features

### Home Location

Each island has a home point:
- Set automatically on creation
- Center of island
- 5 blocks above generation height
- Used for `/island home`

**Calculation:**
```
Home X: Island X + 0
Home Y: Island Height + 5
Home Z: Island Z + 0
```

### Island Boundaries

**No Physical Boundaries:**
- Players can walk between islands
- No invisible walls
- No border blocks

**Recommended:**
- Use WorldGuard for protection (separate plugin)
- Or rely on spacing for separation
- Or implement custom protection

---

## Generation Process

### Step-by-Step

**When player runs `/island create`:**

1. **Check Eligibility**
   - Player doesn't already have island
   - Has permission

2. **Calculate Position**
   - Find next available spot in spiral
   - Apply spacing configuration
   - Mark coordinates as used

3. **Generate Island**
   - If schematic loaded: Paste schematic
   - If no schematic: Generate fallback platform
   - Set home location

4. **Initialize Data**
   - Create database entry
   - Set starting level
   - Initialize missions
   - Enable scoreboard

5. **Teleport Player**
   - Move to home location
   - Send welcome message
   - Show island level

**Total Time:** < 1 second (async operation)

---

## Performance Considerations

### Schematic Loading

**On Startup:**
- Schematic loaded once into memory
- Cached for all island creations
- No disk I/O per island

**Per Island:**
- Paste operation is async
- Doesn't block main thread
- Minimal lag impact

### Fallback Generation

**Performance:**
- Very fast (simple block placement)
- Synchronous operation
- Negligible lag

**Optimization:**
- Smaller size = faster generation
- Bedrock layer prevents void falls

### World Size

**Considerations:**
- More islands = larger world folder
- Larger spacing = more chunks loaded
- Regular world backups recommended

**Optimization:**
- Use smaller spacing if possible
- Regular world trimming
- Optimize chunk loading

---

## Troubleshooting

### Schematic Not Loading

**Console Shows:**
```
[SkyHuntCore] ✗ Not a valid schematic format
```

**Solutions:**
1. Ensure WorldEdit installed
2. Check schematic file exists
3. Verify schematic format (Sponge v2)
4. Try re-creating schematic
5. Check file permissions

### Island Generates in Wrong World

**Problem:**
- Island appears in overworld
- Not in void world

**Solutions:**
1. Check `world-name` in config
2. Verify void world exists
3. Delete and recreate world
4. Check Multiverse configuration

### Islands Overlap

**Problem:**
- Islands too close together
- Can see neighbor's island

**Solutions:**
1. Increase `spacing` in config
2. Regenerate world
3. Manually relocate islands (database edit)

### Fallback Used Instead of Schematic

**Console Shows:**
```
[SkyHuntCore] Using fallback island generation
```

**Solutions:**
1. Install WorldEdit
2. Check schematic file present
3. Verify schematic format
4. Check console for load errors

---

## Custom Generation Examples

### Small Starter Island

```yaml
island:
  default-size: 20
  spacing: 500
  height: 64
```

**Use Case:**
- Skyblock challenge
- Limited resources
- Compact islands

### Large Creative Islands

```yaml
island:
  default-size: 200
  spacing: 2000
  height: 100
```

**Use Case:**
- Creative building
- Lots of space
- Separated islands

### High-Altitude Islands

```yaml
island:
  height: 128
  spacing: 1000
```

**Use Case:**
- Dramatic views
- Long fall distance
- Sky-high theme

---

## Best Practices

### Schematic Design

**Include:**
- Starting platform (safe spawn)
- Basic resources (chest, crafting table)
- Tree or sapling
- Water source
- Aesthetic features

**Avoid:**
- Overly complex redstone
- Too many entities
- Extremely large size
- Unbalanced resources

### Configuration

**Balance:**
- Spacing vs world size
- Height vs building space
- Size vs generation time

**Testing:**
- Test schematic before deployment
- Verify centering correct
- Check resource balance
- Ensure safe spawn point

### Maintenance

**Regular Tasks:**
- Backup world folder
- Monitor world size
- Check for generation errors
- Update schematics as needed

---

**Next:** [Configuration Guide](Configuration) | [Troubleshooting](Troubleshooting)



