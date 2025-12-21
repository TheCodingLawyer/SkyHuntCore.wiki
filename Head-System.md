# Head System

Complete guide to the HeadHunting mechanic and mob head collection system.

## Overview

The Head System is a unique feature of SkyHuntCore where players collect custom-textured mob heads by completing missions and killing mobs. Heads can be sold for in-game currency through the Vault economy integration.

---

## How It Works

### 1. Unlock Heads

Complete HeadHunting missions to unlock mob heads:

```bash
/island missions
```

Find the HeadHunting category (left book) and complete the required kills.

**Example:**
```
Mission: Kill 1024 Pigs
Progress: 523/1024 (51%)
```

When complete:
```
✓ Mission Complete: PIG
You can now collect and sell pig heads!
```

### 2. Collect Heads

After unlocking, heads drop randomly when killing that mob type:

- Small drop chance per kill
- Head is a player skull with custom mob texture
- **Silent drops** (no chat spam) - NEW in 1.0.1
- Head goes directly to inventory
- **Heads stack automatically** for easy storage

### 3. Sell Heads

Sell heads for money using two methods:

**Sell One:**
- Hold head in hand
- Right-click
- Sells 1 head for configured price

**Sell All:**
- Hold head in hand
- Shift + Right-click
- Sells all heads of that type in inventory

---

## Viewing Heads

### Heads GUI

Open the heads collection interface:

```bash
/island heads
```

The GUI shows:
- All available mob heads (automatically paginated)
- Locked vs Unlocked status
- Current inventory count
- Head prices with value calculations
- Custom textures loaded from config

**Display:**
- **Unlocked:** Green name, full color texture
- **Locked:** Gray name, darkened texture

**Pagination:**
- 28 heads per page (4 rows × 7 columns)
- Navigation arrows to browse pages
- Supports unlimited heads from config

### Head Information

Hover over a head to see:
- Mob name (formatted)
- Unlock status (✓ or ✗)
- Sell price per head
- How many you own
- Total value of owned heads
- Selling instructions

---

## Head Drops

### Drop Mechanics

**Drop Chance:**
- Not guaranteed on every kill
- Random chance (configurable by server)
- Independent of looting enchantment

**Drop Conditions:**
- Must have unlocked that mob's head
- Must kill the mob (not natural death)
- Works in any world
- Works with mob grinders

**What Drops:**
- Player skull item
- Custom texture matching mob
- Persistent data identifying mob type
- Lore showing sell price
- **NEW in 1.0.1:** Heads are stackable! (up to 64)

### Stackable Heads (NEW in 1.0.1)

**Mob heads now stack automatically!**

**Benefits:**
- **Less Inventory Space**: 64 heads in 1 slot
- **Easier Storage**: Single chest holds thousands
- **Bulk Selling**: Sell entire stacks instantly
- **Better Organization**: Cleaner inventory management

**How It Works:**
- Each mob type uses consistent UUID
- Heads of same type automatically stack
- Works with chest storage
- Compatible with hoppers
- No configuration needed

**Example:**
```
Before: 10 pig heads = 10 inventory slots
Now: 10 pig heads = 1 inventory slot (stack of 10)
```

### Increasing Drops

**Methods:**
- Kill more mobs (more chances)
- Build mob grinders
- AFK at spawners
- Use mob farm designs

**Does NOT Increase Drops:**
- Looting enchantment
- Luck potions
- Better weapons

---

## Selling Heads

### Sell Prices

Each mob type has a configured price:

**Passive Mobs (50-75):**
- PIG: 50
- COW: 75
- CHICKEN: 40
- SHEEP: 60

**Hostile Mobs (100-150):**
- ZOMBIE: 100
- SKELETON: 125
- CREEPER: 150
- SPIDER: 110

**Nether Mobs (500-750):**
- BLAZE: 750
- WITHER_SKELETON: 1000
- PIGLIN: 600

**Rare Mobs (1000+):**
- ENDERMAN: 500
- ENDER_DRAGON: 5000

### Selling Process

**Action Bar Guide:**
When holding a mob head, an action bar appears showing:
```
⚡ 15x Pig Head | Right-Click sell 1 | Shift+Right-Click sell ALL (15) ⚡
```

**Single Head:**
1. Hold head in main hand
2. Right-click in air or on block
3. Head disappears from inventory
4. Money added to balance
5. Message: "Sold 1x Pig head for $50!"

**Bulk Selling (ALL):**
1. Hold any head of desired type
2. Shift + Right-click
3. **ALL heads of that type from entire inventory** sold
4. Money added to balance
5. Message: "Sold 15x Pig heads for $750!"

**Note:** Heads GUI is display-only. To sell, hold the head in your hand!

### Selling Requirements

**Must Have:**
- Unlocked that mob's head
- Permission: `skyhunt.heads.sell`
- Valid economy plugin (Vault)
- Sufficient inventory space cleared

**Cannot Sell:**
- Locked heads (gray in GUI)
- Non-SkyHuntCore heads
- Heads from other plugins

---

## Head Textures

### Custom Textures

Each mob head has a unique custom texture fully configurable in `config.yml`:

- High-quality mob head designs from minecraft-heads.com
- Matches mob appearance
- Direct Mojang texture server URLs
- Visible in inventory and when placed

### Configuring Textures

**In config.yml:**
```yaml
heads:
  PIG:
    price: 50.0
    texture: "http://textures.minecraft.net/texture/621668ef7cb79dd9c22ce3d1f3f4cb6e2559893b6df4a469514e667c16aa4"
```

**Finding Textures:**
1. Visit [minecraft-heads.com](https://minecraft-heads.com)
2. Search for the mob (e.g., "skeleton", "wither")
3. Click on the head you want
4. Look for "Minecraft URL" or texture value
5. Copy the hash after `/texture/`
6. Paste into config.yml

**Alternative Sources:**
- [freshcoal.com/heads](https://freshcoal.com/heads)
- [mineskin.org](https://mineskin.org)

### Texture System

**How It Works:**
1. Loaded from config.yml on startup
2. References Mojang texture servers via direct URLs
3. Applied using Paper's PlayerProfile API
4. No resource pack needed

**Requirements:**
- Paper 1.18+ (for custom textures)
- Valid texture URLs from Mojang servers
- Internet connection (for texture loading)

### Adding New Heads

Simply edit config.yml:
```yaml
heads:
  LLAMA:
    price: 85.0
    texture: "http://textures.minecraft.net/texture/YOUR_HASH_HERE"
```

Then reload: `/skyhunt reload`

**The head will automatically:**
- Appear in the Heads GUI
- Be sellable by players
- Have the custom texture
- Support pagination

---

## Head Collection

### Collection Progress

Track your head collection:

```bash
/island heads
```

Shows:
- Total heads unlocked
- Total heads available
- Which mobs still locked

### Completion Goals

**Casual Players:**
- Unlock all passive mob heads
- Focus on profitable heads

**Completionists:**
- Unlock every mob head
- Collect one of each type
- Display collection on island

### Display Options

**In Inventory:**
- Store in chests
- Organize by mob type
- Keep for display

**On Island:**
- Place on blocks as decoration
- Create head museum
- Show off rare heads

---

## Economy Integration

### Vault Integration

Head selling requires:
- Vault plugin installed
- Economy plugin (EssentialsX, etc.)
- Both loaded before SkyHuntCore

### Balance Display

Check balance:

```bash
/balance
```

Or view in scoreboard:
```
$ 1,234
```

### Income Strategies

**Early Game (Level 1-3):**
- Focus on passive mobs
- Build simple mob grinders
- Sell regularly for steady income

**Mid Game (Level 4-7):**
- Unlock hostile mob heads
- Build more efficient farms
- Higher prices per head

**Late Game (Level 8-10):**
- Rare mob heads
- Maximum efficiency farms
- Bulk selling for large profits

### Profit Calculations

**Example: Pig Farm**
- Pig head price: $50
- Drop rate: ~10% (example)
- 100 pigs killed = ~10 heads = $500

**Example: Enderman Farm**
- Enderman head price: $500
- Drop rate: ~10%
- 100 endermen killed = ~10 heads = $5,000

---

## Head Commands

### Player Commands

**View Heads:**
```bash
/island heads
```

**Check Unlocked:**
```bash
/island info
```

### Admin Commands

**Unlock Head:**
```bash
/skyhunt unlockhead <player> <mob>
```

Example:
```bash
/skyhunt unlockhead Steve PIG
/skyhunt unlockhead Alex ZOMBIE
```

**Check Unlocks:**
```bash
/skyhunt debug
```

---

## Head Configuration

### Configuring Heads

Edit `config.yml` using the new configurable format:

```yaml
heads:
  PIG:
    price: 50.0
    texture: "http://textures.minecraft.net/texture/621668ef7cb79dd9c22ce3d1f3f4cb6e2559893b6df4a469514e667c16aa4"
  
  COW:
    price: 75.0
    texture: "http://textures.minecraft.net/texture/5d6c6eda942f7f5f71c3161c7306f4aed307d82895f9d2b07ab4525718edc5"
```

**Pricing Guidelines:**
- Passive mobs: 25-75
- Hostile mobs: 75-150
- Nether mobs: 200-500
- Boss mobs: 1000+

**Balance Considerations:**
- Lower prices = faster sales, more grinding
- Higher prices = slower accumulation, more valuable
- Match your server's economy scale

### Adding Custom Heads

**Easy 5-Step Process:**

1. Visit [minecraft-heads.com](https://minecraft-heads.com)
2. Search for mob (e.g., "parrot", "panda")
3. Copy the texture hash from the URL
4. Add to `config.yml`:
```yaml
PARROT:
  price: 120.0
  texture: "http://textures.minecraft.net/texture/YOUR_HASH_HERE"
```
5. Reload: `/skyhunt reload`

**Requirements:**
- Must use valid Bukkit EntityType name
- Texture URL must be from Mojang servers
- Should also add HeadHunting mission for progression

**Supported Formats:**
- New format: `heads.MOB.price` and `heads.MOB.texture`
- Legacy format: `head-prices.MOB` (textures hardcoded)

### Mass Head Import

To add many heads at once:

1. Open `config.yml`
2. Find the `heads:` section
3. Copy/paste multiple head entries
4. Save file
5. Run `/skyhunt reload`
6. GUI automatically paginates!

---

## Head Strategies

### Efficient Collection

**Best Mob Farms:**
1. **Pig/Cow Farm** - Easy, passive income
2. **Zombie Spawner** - Good mid-game income
3. **Enderman Farm** - Best late-game income

**Farm Designs:**
- Use spawners when possible
- Build in spawn chunks for 24/7 operation
- AFK overnight for maximum drops

### Maximizing Profit

**Tips:**
1. Focus on high-value heads
2. Build efficient farms
3. Sell in bulk for convenience
4. Complete missions quickly to unlock

**Don't:**
- Sell heads immediately (save for bulk)
- Focus on low-value heads
- Ignore farm efficiency

### Collection Challenges

**Self-Imposed Goals:**
- Collect 100 of each head type
- Unlock all heads in one session
- Reach $1,000,000 from head sales
- Build museum with one of each

---

## Troubleshooting

### Heads Not Dropping

**Check:**
1. Head is unlocked (white in GUI)
2. Killing correct mob type
3. Not natural death
4. Check console for errors

**Solution:**
```bash
/skyhunt unlockhead @s PIG
```

### Can't Sell Heads

**Check:**
1. Permission: `skyhunt.heads.sell`
2. Economy plugin loaded
3. Vault installed
4. Head is SkyHuntCore head

**Solution:**
```bash
/lp user @s permission set skyhunt.heads.sell true
```

### Textures Not Showing

**Check:**
1. Server is Paper 1.18+
2. Internet connection working
3. Console for texture errors

**Solution:**
- Update to Paper
- Check firewall settings
- Textures are cosmetic only

---

## Head System Benefits

### Gameplay Benefits

**Progression:**
- Encourages mob killing
- Rewards exploration
- Provides clear goals

**Economy:**
- Renewable income source
- Scales with player effort
- Balanced pricing

**Collection:**
- Completionist goals
- Display options
- Trading potential

### Server Benefits

**Player Retention:**
- Long-term goals
- Continuous progression
- Rewarding gameplay

**Economy Sink:**
- Players earn money
- Spend on other features
- Balanced economy

---

**Next:** [Missions System](Missions) | [Configuration](Configuration)

