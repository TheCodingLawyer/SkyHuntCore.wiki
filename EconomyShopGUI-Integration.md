# EconomyShopGUI Integration Guide

Complete guide for integrating SkyHuntCore with EconomyShopGUI to create level-gated spawner shops and item requirements.

---

## Overview

**EconomyShopGUI** is a powerful shop plugin that supports placeholder-based requirements. This makes it perfect for creating progression-based shops that unlock as players level up their islands.

### What You Can Do

- **Level-Gated Items**: Unlock spawners/items at specific island levels
- **Progressive Shops**: Create tiered shops that grow with player progress
- **Multiple Requirements**: Combine level, missions, and economy checks
- **Custom Messages**: Show helpful error messages with required levels

---

## Prerequisites

### Required Plugins

1. **SkyHuntCore 1.0.1+**
2. **PlaceholderAPI** - [Download](https://www.spigotmc.org/resources/placeholderapi.6245/)
3. **EconomyShopGUI** - [Free](https://www.spigotmc.org/resources/economyshopgui.69927/) or [Premium](https://www.spigotmc.org/resources/economyshopgui-premium.69926/)
4. **Economy Plugin** (EssentialsX, CMI, etc.)
5. **WildStacker** (optional, for spawner commands)

### Installation Order

1. Install PlaceholderAPI
2. Install Economy plugin
3. Install SkyHuntCore
4. Install EconomyShopGUI
5. Install WildStacker (if using spawners)
6. Restart server

### Verification

```bash
# Check PlaceholderAPI expansion
/papi list

# Test placeholder
/papi parse me %skyhunt_island_level%

# Check EconomyShopGUI loaded
/plugins
```

---

## Basic Setup

### 1. Create Shop File

Create a new shop file in `plugins/EconomyShopGUI/shops/`:

```
plugins/EconomyShopGUI/shops/spawners.yml
```

### 2. Shop Header

```yaml
shop:
  name: "&6&lSpawner Shop"
  command: spawners
  description: "Buy spawners using island levels!"
  size: 54
  items:
    # Items go here
```

### 3. Add Level-Gated Item

```yaml
    pig_spawner:
      material: SPAWNER
      spawnertype: PIG
      slot: 10
      buy: 5000
      sell: -1
      display_name: "&ePig Spawner"
      lore:
        - "&7Price: &a$5,000"
        - "&7Required Level: &b1"
        - ""
        - "&aClick to purchase!"
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=1::&cYou need Island Level 1!'
      buy-commands:
        - "ws give %player% spawner pig 1"
```

---

## Requirement Syntax

### Format

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_placeholder%<operator><value>::<error_message>'
```

### Components

| Component | Description | Example |
|-----------|-------------|---------|
| `PLACEHOLDER::` | Required prefix | `PLACEHOLDER::` |
| `%skyhunt_placeholder%` | Any SkyHunt placeholder | `%skyhunt_island_level%` |
| `<operator>` | Comparison operator | `>=`, `<=`, `==`, `!=`, `>`, `<` |
| `<value>` | Value to compare | `5`, `true`, `100` |
| `::` | Separator | `::` |
| `<error_message>` | Error shown to player | `&cLevel 5 required!` |

### Supported Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `>=` | Greater than or equal | `%skyhunt_island_level%>=5` |
| `<=` | Less than or equal | `%skyhunt_island_level%<=3` |
| `>` | Greater than | `%skyhunt_overall_progress%>50` |
| `<` | Less than | `%skyhunt_unlocked_heads%<10` |
| `==` | Equal to | `%skyhunt_can_levelup%==true` |
| `!=` | Not equal to | `%skyhunt_has_island%!=false` |

---

## Common Patterns

### 1. Simple Level Requirement

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=5::&cRequires Island Level 5!'
```

### 2. Level with Custom Message

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=8::&cYou need Island Level 8!\n&cYour level: %skyhunt_island_level%'
```

### 3. Multiple Requirements

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=10::&cMax level required!'
  - 'PLACEHOLDER::%skyhunt_headhunting_progress%>=100::&cComplete all HeadHunting missions!'
  - 'MONEY::1000000::&cYou need $1,000,000!'
```

### 4. Mission Progress Check

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_mining_progress%>=50::&cComplete 50% of Mining missions!'
```

### 5. Head Collection Check

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_unlocked_heads%>=10::&cUnlock 10 mob heads first!'
```

---

## Complete Spawner Shop Example

See [examples/spawners.yml](../examples/spawners.yml) for a full implementation!

**Features:**
- **16 Spawners** from Level 1-10
- **4 Tiers**: Passive, Hostile, Nether, Boss
- **Progressive Unlocking**: Higher levels unlock better spawners
- **Balanced Pricing**: 5K to 250K coins
- **Custom Textures**: Uses player heads for visual appeal
- **Organized Layout**: Grouped by tier

### Quick Example (3 Spawners)

```yaml
shop:
  name: "&6&lSpawner Shop"
  command: spawners
  size: 54
  items:
    # === LEVEL 1 (Starter) ===
    pig_spawner:
      material: SPAWNER
      spawnertype: PIG
      slot: 10
      buy: 5000
      sell: -1
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=1::&cRequires Island Level 1'
      buy-commands:
        - "ws give %player% spawner pig 1"
    
    # === LEVEL 5 (Mid Game) ===
    zombie_spawner:
      material: SPAWNER
      spawnertype: ZOMBIE
      slot: 20
      buy: 25000
      sell: -1
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=5::&cRequires Island Level 5'
      buy-commands:
        - "ws give %player% spawner zombie 1"
    
    # === LEVEL 10 (End Game) ===
    blaze_spawner:
      material: SPAWNER
      spawnertype: BLAZE
      slot: 30
      buy: 150000
      sell: -1
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=10::&cRequires Island Level 10!'
      buy-commands:
        - "ws give %player% spawner blaze 1"
```

---

## Advanced Configurations

### Dynamic Lore with Placeholders

```yaml
lore:
  - "&7Your Island: &b%skyhunt_island_level%"
  - "&7Required: &b5"
  - ""
  - "&7Progress: &a%skyhunt_overall_progress%%"
  - "&7Status: &f%skyhunt_overall_progress_bar%"
```

### Conditional Display

**Show/Hide items based on level:**

```yaml
view-requirement:
  type: PLACEHOLDER
  placeholder: '%skyhunt_island_level%'
  value: '>=5'
  deny-message: '&cUnlock at Level 5'
```

### Price Scaling

```yaml
# Early game - cheaper
pig_spawner:
  buy: 5000

# Mid game - moderate
zombie_spawner:
  buy: 25000

# Late game - expensive
blaze_spawner:
  buy: 150000

# End game - very expensive
wither_skeleton_spawner:
  buy: 250000
```

### Combined Requirements

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=8::&cLevel 8 required!'
  - 'PLACEHOLDER::%skyhunt_headhunting_progress%==100::&cComplete HeadHunting!'
  - 'MONEY::100000::&cNeed $100,000!'
  - 'PERMISSION::shop.vip::&cVIP rank required!'
```

---

## Shop Categories

### 1. Spawners Shop (Level-Based)

**Purpose:** Progressive spawner unlocking

```yaml
shop:
  name: "&6Spawner Shop"
  command: spawners
```

**Tiers:**
- **Level 1-3:** Passive mobs (Pig, Cow, Chicken, Sheep)
- **Level 4-6:** Hostile mobs (Zombie, Skeleton, Creeper, Spider)
- **Level 7-9:** Nether mobs (Blaze, Piglin, Magma Cube, Wither Skeleton)
- **Level 10:** Boss tier (Enderman, Ghast, Shulker, Evoker)

### 2. Items Shop (Progress-Based)

**Purpose:** Unlock items based on mission progress

```yaml
shop:
  name: "&aItem Shop"
  command: items
  items:
    diamond_sword:
      requirements:
        - 'PLACEHOLDER::%skyhunt_mining_progress%>=50::&cComplete 50% Mining!'
```

### 3. VIP Shop (Multi-Requirement)

**Purpose:** High-tier items with multiple requirements

```yaml
shop:
  name: "&5VIP Shop"
  command: vipshop
  items:
    nether_star:
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=10::&cMax level!'
        - 'PLACEHOLDER::%skyhunt_overall_progress%==100::&cAll missions!'
        - 'PERMISSION::shop.vip::&cVIP only!'
```

---

## Pricing Guidelines

### Spawner Pricing Strategy

**Formula:** `base_price × difficulty_multiplier × level_multiplier`

**Base Prices:**
- Passive mobs: 5,000 - 10,000
- Hostile mobs: 15,000 - 30,000
- Nether mobs: 50,000 - 150,000
- Boss tier: 100,000 - 300,000

**Example Pricing:**

| Spawner | Level | Price | Reasoning |
|---------|-------|-------|-----------|
| Pig | 1 | 5,000 | Starter, easy access |
| Cow | 2 | 7,500 | Early game upgrade |
| Zombie | 4 | 20,000 | First hostile |
| Blaze | 8 | 150,000 | Powerful nether mob |
| Wither Skeleton | 9 | 250,000 | End-game content |

### Balance Considerations

**Economy Scale:**
- Match your server's economy
- Consider head selling profits
- Balance with other income sources

**Player Progression:**
- Early levels should be affordable
- Mid-game requires grinding
- Late-game should feel rewarding

**Competition:**
- Don't undercut other shops
- Premium should feel valuable
- Free players can still progress

---

## Troubleshooting

### Requirement Not Working

**Problem:** Players can buy despite not meeting requirements

**Check:**
1. Placeholder syntax is correct
2. Using `PLACEHOLDER::` prefix
3. Operator is valid (`>=`, not `=>`)
4. Error message after `::`

**Correct Format:**
```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=5::&cLevel 5 required!'
```

### Placeholder Shows as Text

**Problem:** `%skyhunt_island_level%` appears literally

**Solutions:**
1. Install PlaceholderAPI
2. Check `/papi list` for SkyHunt
3. Restart server
4. Use `/papi parse me %skyhunt_island_level%` to test

### Spawner Commands Not Working

**Problem:** Buy command doesn't give spawner

**For WildStacker:**
```yaml
buy-commands:
  - "ws give %player% spawner pig 1"
```

**For SilkSpawners:**
```yaml
buy-commands:
  - "silkspawners give %player% pig 1"
```

**For EpicSpawners:**
```yaml
buy-commands:
  - "es give %player% pig 1"
```

### Wrong Value Showing

**Problem:** Placeholder returns incorrect value

**Debug:**
```bash
/papi parse YourName %skyhunt_island_level%
/skyhunt debug
```

---

## Best Practices

### 1. Clear Communication

**Good Lore:**
```yaml
lore:
  - "&7Island Level: &b%skyhunt_island_level%/5"
  - "&7Required: &bLevel 5"
  - ""
  - "&c✗ Locked"
```

**Bad Lore:**
```yaml
lore:
  - "Need level 5"
```

### 2. Progressive Unlocking

**Good:** Spread spawners across all levels
```yaml
# Level 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
# Each level unlocks 1-2 new spawners
```

**Bad:** All spawners at level 10
```yaml
# Nothing until level 10, then everything
```

### 3. Visual Organization

**Good:** Group by tier, use slots strategically
```yaml
# Passive: Slots 10-16
# Hostile: Slots 19-25
# Nether: Slots 28-34
# Boss: Slots 37-43
```

**Bad:** Random placement
```yaml
# No organization, hard to navigate
```

### 4. Balanced Pricing

**Good:** Prices scale with difficulty and level
```yaml
# Pig: 5K, Cow: 7.5K, Zombie: 20K, Blaze: 150K
```

**Bad:** All same price or extreme gaps
```yaml
# All 10K, or Pig: 100, Blaze: 10M
```

---

## Example Shops

### Basic Shop (5 Spawners)

```yaml
shop:
  name: "&6Basic Spawners"
  command: basicspawners
  size: 27
  items:
    pig:
      material: SPAWNER
      spawnertype: PIG
      slot: 10
      buy: 5000
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=1::&cLevel 1 required!'
      buy-commands:
        - "ws give %player% spawner pig 1"
    
    cow:
      material: SPAWNER
      spawnertype: COW
      slot: 12
      buy: 7500
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=2::&cLevel 2 required!'
      buy-commands:
        - "ws give %player% spawner cow 1"
```

### Advanced Shop (16 Spawners)

See [examples/spawners.yml](../examples/spawners.yml)

---

## Integration Checklist

Before going live with your shop:

- [ ] PlaceholderAPI installed and working
- [ ] SkyHuntCore placeholders registered (`/papi list`)
- [ ] Test placeholder: `/papi parse me %skyhunt_island_level%`
- [ ] EconomyShopGUI shop file created
- [ ] Requirement syntax verified (with `PLACEHOLDER::`)
- [ ] Error messages are clear and helpful
- [ ] Spawner commands tested (WildStacker/SilkSpawners)
- [ ] Prices balanced for your economy
- [ ] Layout organized and user-friendly
- [ ] Tested on non-op player account
- [ ] Confirmed requirements block purchases
- [ ] Verified spawners are given correctly

---

## Additional Resources

### Links

- **EconomyShopGUI Wiki:** [https://wiki.gpplugins.com/economyshopgui/](https://wiki.gpplugins.com/economyshopgui/)
- **PlaceholderAPI Wiki:** [https://wiki.placeholderapi.com/](https://wiki.placeholderapi.com/)
- **SkyHuntCore Placeholders:** [PlaceholderAPI.md](PlaceholderAPI)

### Example Files

- **Full Spawner Shop:** [examples/spawners.yml](../examples/spawners.yml)
- **Config Template:** [Configuration.md](Configuration)

### Support

- **EconomyShopGUI Discord:** Join for shop help
- **SkyHuntCore Issues:** GitHub for placeholder bugs

---

**Next:** [PlaceholderAPI Reference](PlaceholderAPI) | [Configuration Guide](Configuration)

