# Missions System

Complete guide to the mission progression system in SkyHuntCore.

## Overview

The mission system is the core progression mechanic in SkyHuntCore. Players complete missions across three categories to level up their islands and unlock new content.

### Mission Categories

1. **HeadHunting** - Kill specific mobs
2. **Mining** - Break specific blocks
3. **Farming** - Harvest specific crops

All three categories must be completed to advance to the next island level.

---

## How Missions Work

### Viewing Missions

Open the missions GUI:
```bash
/island missions
```

The GUI displays:
- Three books representing each category
- Current progress for each mission
- Completion status (checkmark when done)
- Level-up indicator in center

### Mission Progress

Progress is tracked automatically:
- **HeadHunting:** Kill mobs to gain progress
- **Mining:** Break blocks to gain progress
- **Farming:** Harvest crops to gain progress

Progress is saved immediately and persists across server restarts.

### Completing Missions

When a mission reaches its required amount:
- Checkmark appears next to mission
- Completion message sent to player
- For HeadHunting: Unlocks ability to collect that mob's head

### Leveling Up

When all missions in all three categories are complete:
1. Center indicator turns green
2. Message: "All missions completed! Use /levelup to advance!"
3. Use `/levelup` command
4. Island advances to next level
5. Mission progress resets for new level

---

## HeadHunting Missions

### Purpose

Kill specific mobs to unlock their heads for collection and selling.

### How It Works

1. View required mob in missions GUI
2. Kill that mob type
3. Progress increases by 1 per kill
4. When complete, you can now collect that mob's head
5. Heads drop randomly when killing unlocked mobs

### Example Mission

```yaml
headhunting:
  - mob: PIG
    amount: 1024
    reward-message: "&aYou can now collect and sell pig heads!"
```

**Requirements:**
- Kill 1024 pigs
- Progress: 0/1024 → 1024/1024

**Reward:**
- Pig heads now drop when killing pigs
- Can sell pig heads for money

### Head Drops

After unlocking a mob head:
- Small chance to drop when killing that mob
- Head is a player skull with custom texture
- Right-click to sell one
- Shift+right-click to sell all of that type

### Mob Types

Common mobs in missions:
- **Passive:** PIG, COW, CHICKEN, SHEEP
- **Hostile:** ZOMBIE, SKELETON, CREEPER, SPIDER
- **Nether:** BLAZE, WITHER_SKELETON, PIGLIN
- **End:** ENDERMAN, SHULKER

---

## Mining Missions

### Purpose

Break specific blocks to demonstrate resource gathering.

### How It Works

1. View required blocks in missions GUI
2. Break those block types
3. Progress increases by 1 per block
4. Multiple block types can be required per level

### Example Mission

```yaml
mining:
  - block: COBBLESTONE
    amount: 1024
  - block: COAL_ORE
    amount: 512
  - block: IRON_ORE
    amount: 256
```

**Requirements:**
- Break 1024 cobblestone
- Break 512 coal ore
- Break 256 iron ore

**All must be completed** to finish mining category.

### Block Types

Common blocks in missions:
- **Basic:** COBBLESTONE, STONE, DIRT
- **Ores:** COAL_ORE, IRON_ORE, GOLD_ORE, DIAMOND_ORE
- **Nether:** NETHERRACK, NETHER_QUARTZ_ORE
- **End:** END_STONE

### Tips

- Use Fortune pickaxe (still counts as 1 block)
- Silk Touch doesn't affect progress
- Breaking placed blocks counts
- Natural generation and player-placed both count

---

## Farming Missions

### Purpose

Harvest crops to demonstrate food production capability.

### How It Works

1. View required crops in missions GUI
2. Harvest those crop types
3. Progress increases by 1 per harvest
4. Multiple crop types can be required per level

### Example Mission

```yaml
farming:
  - crop: MELON
    amount: 2048
  - crop: WHEAT
    amount: 4096
  - crop: CARROT
    amount: 2048
```

**Requirements:**
- Harvest 2048 melon blocks
- Harvest 4096 wheat
- Harvest 2048 carrots

### Crop Types

Common crops in missions:
- **Basic:** WHEAT, CARROT, POTATO
- **Fruits:** MELON, PUMPKIN
- **Advanced:** BEETROOT, SUGAR_CANE, BAMBOO
- **Nether:** NETHER_WART

### Harvesting Rules

**Counts as Progress:**
- Breaking fully grown crops
- Using right-click harvest (wheat, carrots, etc.)
- Breaking melon/pumpkin blocks

**Does NOT Count:**
- Breaking immature crops
- Breaking farmland
- Picking up items

### Tips

- Build automatic farms for efficiency
- Use Fortune hoe for wheat (still counts as 1)
- Melon farms are fastest for high amounts
- Villager trading doesn't count

---

## Mission Progression

### Level Structure

Each island level has unique missions with increasing difficulty:

**Level 1 (Easy):**
- Common mobs (pigs, cows)
- Basic blocks (cobblestone, coal)
- Simple crops (melons)

**Level 5 (Medium):**
- Hostile mobs (zombies, skeletons)
- Valuable ores (iron, gold)
- Multiple crop types

**Level 10 (Hard):**
- Rare mobs (endermen, blazes)
- Rare ores (diamonds, netherite)
- Large quantities

### Difficulty Scaling

As you progress:
- Required amounts increase
- More mission types per category
- Rarer/harder mobs and blocks
- Better rewards (higher head prices)

### Example Progression

**Level 1:**
```
HeadHunting: 1 mob × 1024 kills
Mining: 3 blocks × 256-1024 each
Farming: 1 crop × 2048 harvests
```

**Level 5:**
```
HeadHunting: 2 mobs × 2048 kills each
Mining: 4 blocks × 512-2048 each
Farming: 3 crops × 4096 harvests each
```

**Level 10:**
```
HeadHunting: 3 mobs × 5000 kills each
Mining: 5 blocks × 1000-5000 each
Farming: 4 crops × 10000 harvests each
```

---

## Mission Tracking

### Real-Time Updates

Progress is tracked in real-time:
- Scoreboard shows percentage completion
- Missions GUI shows exact numbers
- Updates immediately on action

### Scoreboard Display

```
┌──────────────
Island » 5
Progress » 67%

⚔ Heads » 100%
⛏ Mining » 50%
☘ Farming » 33%

$ 1,234
└──────────────
```

**Percentages:**
- Per-category completion
- Overall average of all three

### Progress Persistence

- Saved to database immediately
- Persists across server restarts
- Survives plugin reloads
- Not lost on death

---

## Mission Commands

### Player Commands

**View Missions:**
```bash
/island missions
```

**Check Overall Progress:**
```bash
/island info
```

**Level Up:**
```bash
/levelup
```

### Admin Commands

**Give Mission Progress:**
```bash
/skyhunt givexp <player> <category> <mission> <amount>
```

Examples:
```bash
/skyhunt givexp Steve headhunting PIG 1000
/skyhunt givexp Alex mining COBBLESTONE 500
/skyhunt givexp Bob farming WHEAT 2000
```

**Reset Missions:**
```bash
/skyhunt resetmissions <player>
```

**Set Level (Resets Missions):**
```bash
/skyhunt setlevel <player> <level>
```

---

## Mission Strategies

### Efficient Progression

**HeadHunting:**
- Build mob grinders for passive mobs
- Use looting sword for better rates
- AFK at spawner for overnight progress

**Mining:**
- Strip mine for ores
- Use Efficiency pickaxe
- Beacon with Haste for speed

**Farming:**
- Build automatic farms
- Use bone meal for quick growth
- Villagers for trading (if counts)

### Parallel Progress

Work on all three categories simultaneously:
- Mine while waiting for crops to grow
- Hunt mobs while exploring for ores
- Harvest crops between mining sessions

### Time Management

**Fastest Categories:**
- Mining (with good tools)
- Farming (with automatic farms)

**Slowest Categories:**
- HeadHunting (depends on mob spawns)

Focus extra time on slower categories.

---

## Mission Rewards

### Per-Mission Rewards

**HeadHunting:**
- Unlock mob head collection
- Ability to sell heads for money
- Custom reward message per mob

**Mining/Farming:**
- No direct rewards
- Contributes to level-up

### Level-Up Rewards

When leveling up:
- Access to next level's missions
- New mob heads to unlock
- Spawner unlocks (future feature)
- Custom level-up message

### Economic Benefits

**Head Selling:**
- Passive mobs: 50-75 per head
- Hostile mobs: 100-150 per head
- Nether mobs: 500-750 per head
- Rare mobs: 1000+ per head

**Income Potential:**
- Level 1: ~50-75 per kill
- Level 5: ~100-500 per kill
- Level 10: ~500-1000+ per kill

---

## Mission Configuration

Missions are fully configurable in `config.yml`.

### Adding Custom Missions

```yaml
levels:
  1:
    missions:
      headhunting:
        - mob: POLAR_BEAR
          amount: 500
          reward-message: "&bYou can now hunt polar bears!"
      mining:
        - block: OBSIDIAN
          amount: 100
      farming:
        - crop: CHORUS_FRUIT
          amount: 1000
```

### Adjusting Difficulty

**Make Easier:**
- Reduce `amount` values
- Use common mobs/blocks/crops
- Fewer mission types per category

**Make Harder:**
- Increase `amount` values
- Use rare mobs/blocks/crops
- More mission types per category

### Custom Level Progression

Add levels beyond 10:

```yaml
island:
  max-level: 15  # Increase max

levels:
  11:
    missions:
      # Define level 11 missions
  12:
    missions:
      # Define level 12 missions
```

---

## Mission Tips

### General Tips

1. **Check Progress Often** - Use `/island missions` regularly
2. **Focus One Category** - Complete one at a time
3. **Use Efficient Tools** - Enchanted tools speed up progress
4. **Build Farms** - Automatic farms for passive progress
5. **Plan Ahead** - Know what next level requires

### Category-Specific Tips

**HeadHunting:**
- Build mob farms early
- Use looting enchantment
- AFK at grinders overnight

**Mining:**
- Use Efficiency V + Haste II
- Strip mine at Y=11 for ores
- Beacon for large projects

**Farming:**
- Automatic farms are essential
- Bone meal for quick harvests
- Multiple farm types for variety

---

**Next:** [Head System](Head-System) | [Commands](Commands)



