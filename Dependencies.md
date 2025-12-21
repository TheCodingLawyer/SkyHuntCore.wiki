# Dependencies

SkyHuntCore requires certain plugins to function properly. This page lists all dependencies and their purposes.

## Required Dependencies

These plugins MUST be installed for SkyHuntCore to work.

### Vault

**Purpose:** Economy API integration

**Download:** [SpigotMC - Vault](https://www.spigotmc.org/resources/vault.34315/)

**Version:** Latest (tested with 1.7.3)

**Why Required:**
- Provides economy integration for head selling
- Allows SkyHuntCore to work with any economy plugin
- Required for balance display in scoreboard

**Installation:**
1. Download Vault JAR
2. Place in `plugins/` folder
3. Restart server

**Verification:**
```bash
/version Vault
```

Should show: `Vault version X.X.X`

---

### Economy Plugin

**Purpose:** Actual economy implementation

**Options:**
- **EssentialsX** (Recommended)
- CMI
- iConomy
- Any Vault-compatible economy plugin

**Download:** [SpigotMC - EssentialsX](https://essentialsx.net/downloads.html)

**Why Required:**
- Vault is just an API - it needs an actual economy plugin
- Manages player balances
- Handles money transactions

**Installation (EssentialsX):**
1. Download EssentialsX JAR
2. Place in `plugins/` folder
3. Restart server
4. Configure starting balance in EssentialsX config if desired

**Verification:**
```bash
/balance
```

Should show your current balance.

---

## Optional Dependencies

These plugins enhance SkyHuntCore but are not required.

### WorldEdit

**Purpose:** Custom island schematic loading

**Download:** [Dev Bukkit - WorldEdit](https://dev.bukkit.org/projects/worldedit)

**Version:** 7.2.17 or higher

**Why Optional:**
- Enables custom island generation from schematics
- Without it, SkyHuntCore uses fallback platform generation
- Recommended for custom island designs

**Installation:**
1. Download WorldEdit JAR
2. Place in `plugins/` folder
3. Restart server
4. SkyHuntCore will automatically detect and use it

**Verification:**
Check console on server start:
```
[SkyHuntCore] ✓ WorldEdit API detected, initializing schematic paster...
[SkyHuntCore] ✓ Schematic loaded successfully: island.schem
```

**Alternative:** FastAsyncWorldEdit (FAWE)

---

### FastAsyncWorldEdit (FAWE)

**Purpose:** Faster schematic loading (alternative to WorldEdit)

**Download:** [SpigotMC - FAWE](https://www.spigotmc.org/resources/fastasyncworldedit.13932/)

**Version:** 2.9.2 or higher

**Why Optional:**
- Faster than standard WorldEdit
- Better performance for large schematics
- Async operations reduce server lag

**Installation:**
1. Download FAWE JAR
2. Place in `plugins/` folder (replaces WorldEdit)
3. Restart server

**Note:** Install EITHER WorldEdit OR FAWE, not both.

---

### Multiverse-Core

**Purpose:** Advanced world management

**Download:** [Dev Bukkit - Multiverse-Core](https://dev.bukkit.org/projects/multiverse-core)

**Why Optional:**
- Better control over island world settings
- Separate inventories per world
- Custom world properties

**Installation:**
1. Download Multiverse-Core JAR
2. Place in `plugins/` folder
3. Restart server
4. Configure island world:
```bash
/mv modify set difficulty peaceful skyhunt
/mv modify set pvp false skyhunt
```

**Not Required:** SkyHuntCore creates its own void world automatically.

---

## Dependency Matrix

| Plugin | Required | Purpose | Without It |
|--------|----------|---------|------------|
| Vault | Yes | Economy API | Plugin won't load |
| Economy Plugin | Yes | Money management | Plugin won't load |
| WorldEdit/FAWE | No | Custom islands | Uses fallback platform |
| Multiverse | No | World management | Uses default world settings |

---

## Version Compatibility

### Minecraft Versions

| Minecraft Version | SkyHuntCore | Vault | WorldEdit |
|-------------------|-------------|-------|-----------|
| 1.21.x | 1.0.0 | 1.7.3+ | 7.2.17+ |
| 1.20.x | Not tested | 1.7.3+ | 7.2.15+ |
| 1.19.x | Not tested | 1.7.3+ | 7.2.14+ |

**Recommended:** Paper 1.21.x

### Server Software

| Software | Supported | Notes |
|----------|-----------|-------|
| Paper | Yes | Recommended |
| Spigot | Yes | Some features may not work |
| Bukkit | No | Missing required APIs |
| Purpur | Yes | Paper fork |
| Pufferfish | Yes | Paper fork |

---

## Installation Order

Follow this order to avoid dependency issues:

1. **Vault** (required)
2. **Economy Plugin** (required - e.g., EssentialsX)
3. **WorldEdit or FAWE** (optional)
4. **Multiverse-Core** (optional)
5. **SkyHuntCore**

Restart server after installing all plugins.

---

## Verifying Dependencies

### Check Installed Plugins

```bash
/plugins
```

Should show (at minimum):
```
Plugins (3): Vault, EssentialsX, SkyHuntCore
```

### Check Vault Economy

```bash
/version Vault
```

Look for:
```
Vault version 1.7.3
Economy: EssentialsX Economy
```

### Check WorldEdit Detection

Check console on startup:
```
[SkyHuntCore] WorldEdit present: true
[SkyHuntCore] ✓ WorldEdit API detected
```

---

## Common Dependency Issues

### "Vault not found" Error

**Problem:**
```
[SkyHuntCore] Vault not found or no economy provider. Disabling SkyHuntCore.
```

**Solution:**
1. Install Vault
2. Install an economy plugin (EssentialsX)
3. Restart server
4. Verify with `/version Vault`

---

### "No economy provider" Error

**Problem:**
```
[SkyHuntCore] Economy provider: null
```

**Solution:**
1. Install an economy plugin (EssentialsX, CMI, etc.)
2. Ensure it loads BEFORE SkyHuntCore
3. Check `plugins/` folder load order
4. Restart server

---

### WorldEdit Not Detected

**Problem:**
```
[SkyHuntCore] WorldEdit present: false
[SkyHuntCore] Using fallback island generation
```

**Solution:**
1. Install WorldEdit or FAWE
2. Ensure correct version for your Minecraft version
3. Restart server
4. Check console for detection message

**Note:** This is not an error - plugin works without WorldEdit.

---

### Schematic Not Loading

**Problem:**
```
[SkyHuntCore] ✗ Not a valid schematic format: island.schem
```

**Solution:**
1. Ensure WorldEdit is installed
2. Check schematic file exists: `plugins/SkyHuntCore/island.schem`
3. Verify schematic is valid format (Sponge v2)
4. Try replacing with a known-good schematic
5. Restart server

---

## Recommended Plugin Combinations

### Minimal Setup (Required Only)

```
- Paper 1.21.x
- Vault
- EssentialsX
- SkyHuntCore
```

**Pros:**
- Lightweight
- Fast startup
- Easy to configure

**Cons:**
- No custom island schematics
- Basic world management

---

### Recommended Setup

```
- Paper 1.21.x
- Vault
- EssentialsX
- WorldEdit
- SkyHuntCore
```

**Pros:**
- Custom island designs
- Full feature set
- Good performance

**Cons:**
- Slightly more complex

---

### Advanced Setup

```
- Paper 1.21.x
- Vault
- EssentialsX
- FastAsyncWorldEdit
- Multiverse-Core
- SkyHuntCore
```

**Pros:**
- Best performance
- Maximum customization
- Advanced world management

**Cons:**
- More plugins to configure
- Higher complexity

---

## Economy Plugin Comparison

### EssentialsX (Recommended)

**Pros:**
- Free and open source
- Widely used and supported
- Includes many useful features
- Regular updates

**Cons:**
- Large plugin (many features you may not need)

**Download:** https://essentialsx.net/downloads.html

---

### CMI

**Pros:**
- All-in-one solution
- Powerful features
- Great performance

**Cons:**
- Premium (paid)
- Overkill for just economy

**Download:** https://www.spigotmc.org/resources/cmi.3742/

---

### iConomy

**Pros:**
- Lightweight
- Simple economy only

**Cons:**
- No longer actively maintained
- Limited features

**Not Recommended** - Use EssentialsX instead.

---

## Updating Dependencies

### Vault

Vault rarely needs updates. Current version (1.7.3) works with all modern Minecraft versions.

### Economy Plugins

Update regularly to get bug fixes and new features:

1. Download latest version
2. Stop server
3. Replace JAR in `plugins/` folder
4. Start server

### WorldEdit/FAWE

Update when changing Minecraft versions:

1. Download version matching your Minecraft version
2. Stop server
3. Replace JAR
4. Start server

**Warning:** Always backup before updating!

---

## Dependency Conflicts

### Vault Conflicts

**Problem:** Multiple economy plugins installed

**Solution:** Choose one economy plugin and remove others

### WorldEdit + FAWE

**Problem:** Both installed simultaneously

**Solution:** Remove one (keep FAWE for better performance)

### Version Mismatches

**Problem:** Plugin versions don't match Minecraft version

**Solution:** Download correct versions for your Minecraft version

---

## Support

If you have dependency issues:

1. Check this page for solutions
2. Verify all required plugins are installed
3. Check console for specific error messages
4. Ensure plugin versions match your Minecraft version
5. See [Troubleshooting](Troubleshooting) page

---

**Next:** [Installation Guide](Installation) | [Troubleshooting](Troubleshooting)



