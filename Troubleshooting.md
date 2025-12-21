# Troubleshooting

Common issues and solutions for SkyHuntCore.

## Quick Diagnostics

Before troubleshooting specific issues, run these checks:

### 1. Check Plugin Status
```bash
/plugins
```
SkyHuntCore should be **green**. If red, check console for errors.

### 2. Check Dependencies
```bash
/version Vault
/version EssentialsX
/version WorldEdit
```
Ensure all required plugins are loaded.

### 3. Run Debug Command
```bash
/skyhunt debug
```
Shows plugin status, database connection, and configuration.

### 4. Check Console Logs
Look for errors in console:
```
[ERROR]: Could not pass event...
[SEVERE]: Exception in thread...
```

---

## Common Issues

### Plugin Won't Load

**Symptoms:**
- SkyHuntCore shows as red in `/plugins`
- Error in console on startup
- Commands don't work

**Possible Causes & Solutions:**

#### 1. Missing Vault
```
[SkyHuntCore] Vault not found or no economy provider. Disabling SkyHuntCore.
```

**Solution:**
1. Install Vault from [SpigotMC](https://www.spigotmc.org/resources/vault.34315/)
2. Install an economy plugin (EssentialsX recommended)
3. Restart server

#### 2. Missing Economy Plugin
```
[SkyHuntCore] Economy provider: null
```

**Solution:**
1. Install EssentialsX or another economy plugin
2. Ensure it loads before SkyHuntCore
3. Restart server

#### 3. Wrong Minecraft Version
```
[ERROR]: Could not load 'plugins/SkyHuntCore-1.0.0.jar'
java.lang.UnsupportedClassVersionError
```

**Solution:**
- SkyHuntCore requires Minecraft 1.21.x
- Update your server to 1.21.x
- Or wait for a compatible version

#### 4. Wrong Java Version
```
UnsupportedClassVersionError: version 65
```

**Solution:**
- SkyHuntCore requires Java 21
- Update your Java installation
- Check with: `java -version`

---

### Island Creation Issues

#### Island Not Generating

**Symptoms:**
- `/island create` runs but no island appears
- Player falls into void
- No blocks placed

**Solutions:**

1. **Check WorldEdit Installation**
```bash
/version WorldEdit
```
If not installed, plugin uses fallback generation.

2. **Verify Schematic File**
Check `plugins/SkyHuntCore/island.schem` exists and is valid.

3. **Check Console for Errors**
```
[SkyHuntCore] ✗ Schematic failed to load
[SkyHuntCore] Using fallback island generation
```

4. **Test Fallback Generation**
Temporarily remove WorldEdit to test if fallback works.

5. **Check World Exists**
```bash
/mv list
```
Look for `skyhunt` world.

#### Island Generates in Wrong Location

**Symptoms:**
- Island spawns in overworld instead of void world
- Multiple islands overlap

**Solutions:**

1. **Check Config**
```yaml
island:
  world-name: "skyhunt"  # Should not be empty
```

2. **Verify World Type**
```bash
/mv info skyhunt
```
Should show generator: `VoidWorldGenerator`

3. **Regenerate World**
```bash
/mv delete skyhunt
/mv create skyhunt NORMAL -g SkyHuntCore
```

#### Can't Create Island (Already Exists)

**Symptoms:**
```
[SkyHunt] You already have an island!
```

**Solutions:**

1. **Check Island Data**
```bash
/skyhunt debug
```
Shows if player has island in database.

2. **Reset Island (Admin)**
```bash
/skyhunt resetlevel PlayerName
```

3. **Manual Database Reset**
Stop server, delete player entry from database, restart.

---

### Mission & Progression Issues

#### Missions Not Tracking

**Symptoms:**
- Kill mobs but progress doesn't increase
- Break blocks but mining progress stays 0
- Scoreboard doesn't update

**Solutions:**

1. **Check Island Created**
Missions only track after `/island create`.

2. **Verify Mission Configuration**
```yaml
levels:
  1:
    missions:
      headhunting:
        - mob: PIG  # Must match EntityType name exactly
```

3. **Check Mob Type Names**
Use correct Bukkit EntityType names (case-sensitive):
- `PIG` not `pig`
- `ZOMBIE` not `zombie`

4. **Test with Admin Command**
```bash
/skyhunt givexp @s headhunting PIG 100
```

5. **Check Database Connection**
```bash
/skyhunt debug
```
Look for "Database: connected"

#### Can't Level Up

**Symptoms:**
```
[SkyHunt] You must complete all missions before leveling up!
```

**Solutions:**

1. **Check All Missions Complete**
```bash
/island missions
```
All three categories must be 100%.

2. **Verify Progress in Database**
```bash
/skyhunt debug
```

3. **Force Complete (Admin)**
```bash
/skyhunt givexp PlayerName headhunting PIG 99999
/skyhunt givexp PlayerName mining COBBLESTONE 99999
/skyhunt givexp PlayerName farming WHEAT 99999
```

4. **Check Max Level**
```yaml
island:
  max-level: 10  # Can't level up beyond this
```

---

### Head System Issues

#### Heads Not Dropping

**Symptoms:**
- Kill mobs but no head drops
- Message doesn't appear

**Solutions:**

1. **Check Head Unlocked**
```bash
/island heads
```
Head must be white (unlocked), not gray.

2. **Complete HeadHunting Mission**
Heads only drop after completing their mission.

3. **Manually Unlock (Admin)**
```bash
/skyhunt unlockhead PlayerName PIG
```

4. **Check Head Prices Configured**
```yaml
head-prices:
  PIG: 50.0  # Must have a price
```

#### Can't Sell Heads

**Symptoms:**
- Right-click with head does nothing
- No money received

**Solutions:**

1. **Check Permission**
```bash
/lp user PlayerName permission check skyhunt.heads.sell
```

2. **Verify Economy Working**
```bash
/balance
```
Should show current balance.

3. **Check Head is Valid**
Must be a SkyHuntCore head (has mob type data).

4. **Test Economy**
```bash
/eco give PlayerName 100
/balance
```

#### Head Textures Not Showing

**Symptoms:**
- Heads appear as Steve heads
- No custom textures

**Solutions:**

1. **Check Server Version**
Custom textures require Paper 1.18+.

2. **Verify Texture Data**
Check console for:
```
[SkyHuntCore] Invalid texture URL for PIG
```

3. **Check Internet Connection**
Server must be able to reach Mojang texture servers.

4. **Use Resource Pack**
Alternative: Create a resource pack with custom head textures.

---

### Scoreboard Issues

#### Scoreboard Not Showing

**Symptoms:**
- No scoreboard visible
- Scoreboard disappears

**Solutions:**

1. **Check Config**
```yaml
scoreboard:
  enabled: true  # Must be true
```

2. **Verify Island Created**
Scoreboard only shows after `/island create`.

3. **Check for Conflicts**
Other plugins may override scoreboard.

4. **Reload Plugin**
```bash
/skyhunt reload
```

5. **Rejoin Server**
Scoreboard initializes on join.

#### Red Numbers on Scoreboard

**Symptoms:**
- Numbers appear on right side of scoreboard
- Looks messy

**Solutions:**

1. **Requires Paper**
Number hiding only works on Paper servers.

2. **Check Paper Version**
```bash
/version
```
Should show "Paper" not "Spigot".

3. **Update Paper**
Older Paper versions may not support number hiding.

#### Scoreboard Not Updating

**Symptoms:**
- Progress doesn't change
- Balance stays same

**Solutions:**

1. **Check Update Interval**
```yaml
scoreboard:
  update-interval: 20  # Lower = more frequent
```

2. **Verify Mission Tracking**
Complete a mission and wait for update.

3. **Force Update**
Rejoin server or use `/island home`.

---

### GUI Issues

#### GUI Won't Open

**Symptoms:**
- `/island` does nothing
- Click buttons but nothing happens

**Solutions:**

1. **Check Console for Errors**
```
[ERROR]: Could not pass event InventoryClickEvent
```

2. **Verify Island Exists**
Must create island first with `/island create`.

3. **Check for Plugin Conflicts**
Other inventory plugins may interfere.

4. **Test with Clean Server**
Disable other plugins temporarily.

#### GUI Buttons Don't Work

**Symptoms:**
- Click but nothing happens
- Wrong GUI opens

**Solutions:**

1. **Check Item in Hand**
Some GUIs require empty hand.

2. **Verify Permissions**
```bash
/lp user PlayerName permission check skyhunt.island.missions
```

3. **Look for Console Errors**
May indicate command execution failure.

---

### Database Issues

#### Database Connection Failed

**Symptoms:**
```
[SkyHuntCore] Database connection failed
[ERROR]: Could not connect to database
```

**Solutions:**

**For SQLite:**
1. Check file permissions on `plugins/SkyHuntCore/data/`
2. Ensure folder is writable
3. Delete `skyhunt.db` and restart (creates new)

**For MySQL:**
1. Verify MySQL server running
2. Check credentials in config
3. Test connection manually
4. Ensure database exists

#### Data Not Saving

**Symptoms:**
- Progress lost on restart
- Island resets

**Solutions:**

1. **Check Database Type**
```yaml
database:
  type: "sqlite"  # or "mysql"
```

2. **Verify Database File**
Check `plugins/SkyHuntCore/data/skyhunt.db` exists.

3. **Check File Permissions**
Server must have write access.

4. **Enable Debug Logging**
Check console for save errors.

5. **Backup and Recreate**
```bash
# Backup
cp plugins/SkyHuntCore/data/skyhunt.db skyhunt.db.backup
# Delete and restart
rm plugins/SkyHuntCore/data/skyhunt.db
```

---

### Performance Issues

#### Server Lag

**Symptoms:**
- TPS drops when players use plugin
- Slow command execution

**Solutions:**

1. **Increase Scoreboard Update Interval**
```yaml
scoreboard:
  update-interval: 40  # Update less frequently
```

2. **Use MySQL Instead of SQLite**
Better for multiple concurrent users.

3. **Use FAWE Instead of WorldEdit**
Faster schematic loading.

4. **Reduce Island Spacing**
```yaml
island:
  spacing: 500  # Smaller = less world loaded
```

5. **Optimize Java Flags**
Use Aikar's flags for better performance.

#### High Memory Usage

**Symptoms:**
- Server uses lots of RAM
- Out of memory errors

**Solutions:**

1. **Allocate More RAM**
```bash
java -Xmx4G -Xms4G -jar server.jar
```

2. **Clear Unused Islands**
Manually delete old island data from database.

3. **Use MySQL**
Offloads data storage from server memory.

---

## Error Messages

### NoSuchMethodError

```
java.lang.NoSuchMethodError: 'com.mojang.authlib.properties.PropertyMap'
```

**Cause:** Incompatible authlib version

**Solution:** Update to SkyHuntCore 1.0.0+ (uses Paper API)

### ClassNotFoundException

```
java.lang.ClassNotFoundException: com.sk89q.worldedit.WorldEdit
```

**Cause:** WorldEdit not installed (not an error)

**Solution:** Install WorldEdit or ignore (plugin works without it)

### NullPointerException

```
java.lang.NullPointerException
    at org.skyhunt.core.service.IslandService.getIsland
```

**Cause:** Player has no island data

**Solution:** Create island with `/island create`

---

## Getting Help

If you can't solve your issue:

### 1. Gather Information

- Server version (`/version`)
- Plugin version (`/plugins`)
- Full error from console
- Steps to reproduce

### 2. Check Documentation

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Commands Reference](Commands)

### 3. Search for Similar Issues

Check if others have reported the same problem.

### 4. Create Detailed Report

Include:
- Minecraft version
- Server software (Paper/Spigot)
- SkyHuntCore version
- Installed plugins
- Full error log
- Config file (if relevant)

---

## Prevention Tips

### Regular Backups

Backup these files regularly:
```
plugins/SkyHuntCore/config.yml
plugins/SkyHuntCore/data/skyhunt.db
```

### Keep Plugins Updated

- Update SkyHuntCore when new versions release
- Update dependencies (Vault, EssentialsX, WorldEdit)
- Update server software

### Test Before Production

- Test configuration changes on test server
- Verify plugin updates before deploying
- Keep backup of working configuration

### Monitor Console

- Check console regularly for warnings
- Address errors promptly
- Enable debug mode if issues persist

---

**Need More Help?** Review the [Installation](Installation) and [Configuration](Configuration) guides.



