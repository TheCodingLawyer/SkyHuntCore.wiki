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
- Message appears: "+1 PIG head"
- Head goes directly to inventory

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
- All available mob heads
- Locked vs Unlocked status
- Head prices
- Custom textures

**Display:**
- **Unlocked:** White name, full color texture
- **Locked:** Gray name, grayed texture

### Head Information

Click a head to see:
- Mob name
- Sell price
- Unlock status
- How to sell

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

**Single Head:**
1. Hold head in main hand
2. Right-click in air or on block
3. Head disappears from inventory
4. Money added to balance
5. Message: "Sold 1x PIG head for $50!"

**Bulk Selling:**
1. Hold any head of desired type
2. Shift + Right-click
3. All heads of that type sold
4. Money added to balance
5. Message: "Sold 15x PIG heads for $750!"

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

Each mob head has a unique custom texture:

- High-quality mob head designs
- Matches mob appearance
- Uses Minecraft texture format
- Visible in inventory and when placed

### Texture System

**How It Works:**
1. Base64-encoded texture data
2. References Mojang texture servers
3. Applied using Paper's PlayerProfile API
4. Cached for performance

**Requirements:**
- Paper 1.18+ (for custom textures)
- Internet connection (for texture loading)
- No resource pack needed

### Fallback Textures

If custom textures fail:
- Uses generic player head
- Still functional for selling
- Check console for texture errors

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

### Configuring Prices

Edit `config.yml`:

```yaml
head-prices:
  PIG: 50.0
  COW: 75.0
  ZOMBIE: 100.0
  ENDERMAN: 500.0
```

**Pricing Guidelines:**
- Common mobs: 25-100
- Uncommon mobs: 100-500
- Rare mobs: 500-1000
- Boss mobs: 1000+

### Adding Custom Heads

Add new mob types:

```yaml
head-prices:
  POLAR_BEAR: 200.0
  DOLPHIN: 300.0
  PHANTOM: 400.0
```

**Requirements:**
- Must also add to HeadHunting mission
- Must use valid EntityType name
- Texture will use fallback if not defined

### Texture Configuration

Textures are hardcoded in plugin for quality.

To add custom textures:
1. Get base64 texture data
2. Modify HeadService.java
3. Recompile plugin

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

