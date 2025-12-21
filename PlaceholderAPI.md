# PlaceholderAPI Integration

**NEW in 1.0.1:** Complete PlaceholderAPI support for shop requirements and display plugins!

## Overview

SkyHuntCore now includes a comprehensive PlaceholderAPI expansion, allowing you to use island data in other plugins like EconomyShopGUI, DeluxeMenus, FeatherBoard, and more.

---

## Installation

### Requirements

- **PlaceholderAPI** plugin installed on your server
- **SkyHuntCore 1.0.1+**

### Setup

1. Install PlaceholderAPI from [SpigotMC](https://www.spigotmc.org/resources/placeholderapi.6245/)
2. Install SkyHuntCore
3. Restart server
4. Expansion registers automatically!

### Verification

Check if the expansion is registered:

```bash
/papi list
```

Look for **SkyHunt** in the list.

Test a placeholder:

```bash
/papi parse me %skyhunt_island_level%
```

---

## Available Placeholders

### Island Information

| Placeholder | Description | Example Output | Notes |
|-------------|-------------|----------------|-------|
| `%skyhunt_island_level%` | Current island level | `5` | Returns empty if no island |
| `%skyhunt_island_level_formatted%` | Formatted island level | `Level 5` | Includes "Level" prefix |
| `%skyhunt_max_level%` | Maximum island level | `10` | From config.yml |
| `%skyhunt_has_island%` | Whether player has island | `true` or `false` | Boolean value |

### Mission Progress

| Placeholder | Description | Example Output | Notes |
|-------------|-------------|----------------|-------|
| `%skyhunt_overall_progress%` | Overall completion % | `67` | Percentage (0-100) |
| `%skyhunt_overall_progress_bar%` | Visual progress bar | `█████░░░░░` | 10-character bar |
| `%skyhunt_headhunting_progress%` | HeadHunting completion % | `100` | Percentage (0-100) |
| `%skyhunt_mining_progress%` | Mining completion % | `50` | Percentage (0-100) |
| `%skyhunt_farming_progress%` | Farming completion % | `33` | Percentage (0-100) |
| `%skyhunt_can_levelup%` | Ready to level up? | `true` or `false` | All missions complete? |

### Head Collection

| Placeholder | Description | Example Output | Notes |
|-------------|-------------|----------------|-------|
| `%skyhunt_unlocked_heads%` | Number of unlocked heads | `8` | Count of unlocked |
| `%skyhunt_total_heads%` | Total available heads | `15` | From config.yml |
| `%skyhunt_heads_percent%` | Collection completion % | `53` | Percentage (0-100) |

---

## Usage Examples

### EconomyShopGUI Integration

**Level-Gated Spawners:**

```yaml
shop:
  name: "&6Spawner Shop"
  items:
    horse_spawner:
      material: SPAWNER
      spawnertype: HORSE
      buy: 5000
      sell: -1
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=5::&cYou need Island Level 5!\n&cYour level: %skyhunt_island_level%'
      buy-commands:
        - "ws give %player% spawner horse 1"
```

**Progressive Unlock System:**

```yaml
    pig_spawner:
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=1::&cRequires Island Level 1'
    
    cow_spawner:
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=2::&cRequires Island Level 2'
    
    blaze_spawner:
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=8::&cRequires Island Level 8'
```

**Multiple Requirements:**

```yaml
    wither_skeleton_spawner:
      requirements:
        - 'PLACEHOLDER::%skyhunt_island_level%>=10::&cRequires Island Level 10'
        - 'PLACEHOLDER::%skyhunt_headhunting_progress%>=100::&cComplete all HeadHunting missions!'
        - 'MONEY::1000000::&cYou need $1,000,000 to purchase this!'
```

See [examples/spawners.yml](../examples/spawners.yml) for a complete shop configuration with 16 spawner types!

### DeluxeMenus Integration

**Island Status Menu:**

```yaml
menu_title: '&6Island Status'
size: 27

items:
  island_info:
    material: GRASS_BLOCK
    slot: 13
    display_name: '&eYour Island'
    lore:
      - '&7Level: &b%skyhunt_island_level%'
      - '&7Progress: &a%skyhunt_overall_progress%%'
      - ''
      - '&dHeadHunting: &e%skyhunt_headhunting_progress%%'
      - '&6Mining: &e%skyhunt_mining_progress%%'
      - '&aFarming: &e%skyhunt_farming_progress%%'
      - ''
      - '%skyhunt_overall_progress_bar%'
```

### FeatherBoard Scoreboard

**Custom Scoreboard:**

```yaml
boards:
  skyhunt:
    title:
      text: '&b&lSKYHUNT'
    lines:
      - '&7&m          &r'
      - '&fIsland: &b%skyhunt_island_level%'
      - '&fProgress: &a%skyhunt_overall_progress%%'
      - '&7'
      - '&d⚔ HeadHunting: &e%skyhunt_headhunting_progress%%'
      - '&6⛏ Mining: &e%skyhunt_mining_progress%%'
      - '&a☘ Farming: &e%skyhunt_farming_progress%%'
      - '&7&m          &r'
```

### BossBarAPI Integration

**Progress Boss Bar:**

```yaml
bars:
  island_progress:
    message: '&bIsland Progress: %skyhunt_overall_progress%% | Level %skyhunt_island_level%'
    progress: '%skyhunt_overall_progress%'
    color: BLUE
    style: SOLID
```

### Chat Formatting (DeluxeChat/ChatControl)

**Level-Based Prefix:**

```yaml
formats:
  level_1:
    priority: 1
    prefix: '&7[Lvl %skyhunt_island_level%] '
    requirements:
      - '%skyhunt_has_island% == true'
  
  max_level:
    priority: 10
    prefix: '&6&l[MAX] '
    requirements:
      - '%skyhunt_island_level% >= 10'
```

---

## Operator Reference

For plugins using placeholder comparisons (like EconomyShopGUI), SkyHuntCore supports all standard operators:

| Operator | Description | Example |
|----------|-------------|---------|
| `>=` | Greater than or equal | `%skyhunt_island_level%>=5` |
| `<=` | Less than or equal | `%skyhunt_island_level%<=3` |
| `>` | Greater than | `%skyhunt_overall_progress%>50` |
| `<` | Less than | `%skyhunt_island_level%<10` |
| `==` | Equal to | `%skyhunt_can_levelup%==true` |
| `!=` | Not equal to | `%skyhunt_has_island%!=false` |

---

## Common Use Cases

### Shop Plugin Requirements

**Unlock items based on island progress:**

```yaml
# EconomyShopGUI
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=5::&cLevel 5 required!'

# ShopGUIPlus
requirements:
  skyhunt_level:
    type: placeholder
    placeholder: '%skyhunt_island_level%'
    value: 5
    deny-message: '&cLevel 5 required!'
```

### Permission Groups (LuckPerms)

**Auto-promote based on level:**

Use a plugin like AutoRank with PlaceholderAPI support:

```yaml
ranks:
  novice_islander:
    requirements:
      - 'placeholder %skyhunt_island_level% >= 3'
    rank_change: 'novice_islander'
  
  expert_islander:
    requirements:
      - 'placeholder %skyhunt_island_level% >= 7'
    rank_change: 'expert_islander'
```

### Custom Rewards

**Give rewards at milestones:**

Use CommandPrompter or similar:

```yaml
prompts:
  level_5_reward:
    permission: 'custom.level5reward'
    prompt: 'Congratulations on Level 5!'
    requirements:
      - '%skyhunt_island_level% >= 5'
    commands:
      - 'give %player% diamond 64'
      - 'eco give %player% 10000'
```

---

## Formatting Tips

### Progress Bars

The `%skyhunt_overall_progress_bar%` placeholder returns a visual bar:

```
█████░░░░░  (50% progress)
██████████  (100% progress)
███░░░░░░░  (30% progress)
```

Use in:
- Scoreboard lines
- Chat messages
- Menu lore
- Title/subtitle displays

### Color Coding

Add color to placeholder values:

```yaml
lore:
  - '&fLevel: &b%skyhunt_island_level%'  # Blue level
  - '&fProgress: &a%skyhunt_overall_progress%%'  # Green progress
```

### Conditional Display

Show different text based on values:

```yaml
# DeluxeMenus conditional lore
lore:
  - '<show if="%skyhunt_can_levelup% == true">&a✓ Ready to level up!</show>'
  - '<show if="%skyhunt_can_levelup% == false">&c✗ Complete missions first</show>'
```

---

## Troubleshooting

### Placeholder Shows as Text

**Problem:** `%skyhunt_island_level%` appears literally in chat/menus

**Solutions:**
1. Ensure PlaceholderAPI is installed
2. Check `/papi list` for SkyHunt expansion
3. Restart server after installing
4. Verify plugin using placeholders supports PAPI

### Placeholder Returns Empty

**Problem:** Placeholder shows nothing

**Possible Causes:**
- Player doesn't have an island yet
- Placeholder is misspelled
- Player is offline

**Test:**
```bash
/papi parse YourName %skyhunt_island_level%
```

### Wrong Value Showing

**Problem:** Level shows 0 or wrong number

**Check:**
1. Player has created island (`/island create`)
2. Database connection is working
3. No errors in console

**Debug:**
```bash
/skyhunt debug
```

### Requirement Not Working

**Problem:** Shop requirement not blocking purchase

**EconomyShopGUI Syntax:**
```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=5::&cError message here'
```

**Must Include:**
- `PLACEHOLDER::` prefix
- Exact placeholder name
- Operator (`>=`, `<=`, etc.)
- Value to compare
- `::` separator
- Error message

---

## Advanced Examples

### Complete Spawner Shop

See [examples/spawners.yml](../examples/spawners.yml) for a full implementation featuring:

- **16 Progressive Spawners** from Level 1-10
- **Passive Mobs** (Level 1-3): Pig, Cow, Chicken, Sheep
- **Hostile Mobs** (Level 4-6): Zombie, Skeleton, Creeper, Spider
- **Nether Mobs** (Level 7-9): Blaze, Piglin, Magma Cube, Wither Skeleton
- **Boss Tier** (Level 10): Enderman, Ghast, Shulker, Evoker
- **Balanced Pricing**: 5K-250K coins
- **Custom Error Messages**: Shows required level
- **WildStacker Integration**: Uses `ws give` commands

### Permission-Based Access

Combine level with permissions:

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=8::&cLevel 8 required!'
  - 'PERMISSION::shop.premium::&cPremium rank required!'
```

### Multiple Placeholder Checks

```yaml
requirements:
  - 'PLACEHOLDER::%skyhunt_island_level%>=10::&cMax level required!'
  - 'PLACEHOLDER::%skyhunt_headhunting_progress%==100::&cComplete all HeadHunting!'
  - 'PLACEHOLDER::%skyhunt_unlocked_heads%>=15::&cUnlock all 15 heads!'
```

---

## Plugin Compatibility

### Confirmed Working

✅ **EconomyShopGUI** - Shop requirements (tested)
✅ **DeluxeMenus** - Custom menus with placeholders
✅ **FeatherBoard** - Scoreboard display
✅ **ChatControl** - Chat formatting
✅ **DeluxeChat** - Chat formatting
✅ **BossBarAPI** - Boss bar display
✅ **CommandPrompter** - Conditional commands
✅ **AutoRank** - Rank progression

### Should Work (Not Tested)

- ShopGUIPlus
- BossShopPro
- ChestCommands
- ConditionalEvents
- Any plugin supporting PlaceholderAPI

### Not Compatible

- Plugins without PlaceholderAPI support
- Bedrock edition plugins

---

## API Information

### For Plugin Developers

**Access SkyHunt data programmatically:**

```java
import me.clip.placeholderapi.PlaceholderAPI;

// Get island level
String level = PlaceholderAPI.setPlaceholders(player, "%skyhunt_island_level%");

// Check if can level up
String canLevelUp = PlaceholderAPI.setPlaceholders(player, "%skyhunt_can_levelup%");
```

**Expansion Details:**
- **Identifier:** `skyhunt`
- **Author:** SkyHunt Team
- **Version:** 1.0.1
- **Persistent:** Yes (survives reloads)

---

## Future Placeholders

**Planned for future releases:**

- `%skyhunt_next_level_cost%` - XP cost for next level
- `%skyhunt_time_on_island%` - Playtime on island
- `%skyhunt_current_mission%` - Next incomplete mission
- `%skyhunt_head_value_<mob>%` - Specific head price
- `%skyhunt_mission_progress_<category>_<level>%` - Specific mission progress

**Request new placeholders:** Open an issue on GitHub!

---

## Support

### Getting Help

1. Check [Troubleshooting](Troubleshooting) page
2. Verify PlaceholderAPI installation
3. Test placeholders with `/papi parse`
4. Check console for errors

### Useful Commands

```bash
# List all expansions
/papi list

# Test placeholder
/papi parse me %skyhunt_island_level%

# Reload PlaceholderAPI
/papi reload

# Debug plugin
/skyhunt debug
```

---

**Next:** [EconomyShopGUI Integration](EconomyShopGUI-Integration) | [Configuration](Configuration)

