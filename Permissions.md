# Permissions Reference

Complete reference for all permission nodes in SkyHuntCore.

## Permission Structure

SkyHuntCore uses a hierarchical permission system with wildcard support.

### Wildcard Permissions

| Permission | Description | Includes |
|------------|-------------|----------|
| `skyhunt.*` | All permissions | Everything below |
| `skyhunt.island.*` | All island permissions | All player commands |
| `skyhunt.admin.*` | All admin permissions | All admin commands |

---

## Player Permissions

These permissions are granted to all players by default.

### Island Management

| Permission | Default | Description |
|------------|---------|-------------|
| `skyhunt.island` | true | Access to basic island commands |
| `skyhunt.island.create` | true | Create a new island |
| `skyhunt.island.missions` | true | View missions GUI |
| `skyhunt.island.levelup` | true | Use `/levelup` command |
| `skyhunt.island.heads` | true | View heads collection GUI |

### Head Trading

| Permission | Default | Description |
|------------|---------|-------------|
| `skyhunt.heads.sell` | true | Ability to sell mob heads |

---

## Admin Permissions

These permissions are restricted to operators by default.

### General Admin

| Permission | Default | Description |
|------------|---------|-------------|
| `skyhunt.admin` | op | Access to all admin commands |
| `skyhunt.admin.reload` | op | Reload plugin configuration |
| `skyhunt.admin.debug` | op | View debug information |

### Player Management

| Permission | Default | Description |
|------------|---------|-------------|
| `skyhunt.admin.setlevel` | op | Set player's island level |
| `skyhunt.admin.addlevel` | op | Add levels to player's island |
| `skyhunt.admin.resetlevel` | op | Reset player's island level to 1 |
| `skyhunt.admin.givexp` | op | Give mission progress to player |
| `skyhunt.admin.resetmissions` | op | Reset player's mission progress |
| `skyhunt.admin.unlockhead` | op | Manually unlock heads for player |

---

## Permission Examples

### LuckPerms

#### Give All Player Permissions
```bash
/lp group default permission set skyhunt.island.* true
```

#### Give Specific Admin Permission
```bash
/lp user AdminName permission set skyhunt.admin.reload true
```

#### Create Moderator Role
```bash
/lp creategroup moderator
/lp group moderator permission set skyhunt.admin.setlevel true
/lp group moderator permission set skyhunt.admin.givexp true
/lp group moderator permission set skyhunt.admin.debug true
/lp user ModName parent add moderator
```

### PermissionsEx

#### Give All Player Permissions
```bash
/pex group default add skyhunt.island.*
```

#### Give Admin Permissions
```bash
/pex user AdminName add skyhunt.admin.*
```

---

## Default Permission Groups

### Regular Players

**Recommended Permissions:**
```yaml
skyhunt.island.*
skyhunt.heads.sell
```

**Grants Access To:**
- Create islands
- View missions and progress
- Level up islands
- View and sell heads
- Teleport home

**Does NOT Grant:**
- Admin commands
- Modifying other players' data
- Reloading configuration

### Moderators

**Recommended Permissions:**
```yaml
skyhunt.island.*
skyhunt.heads.sell
skyhunt.admin.debug
skyhunt.admin.givexp
skyhunt.admin.unlockhead
```

**Grants Access To:**
- All player commands
- Debug information
- Help players with stuck missions
- Unlock heads for testing

**Does NOT Grant:**
- Changing island levels
- Resetting player data
- Reloading configuration

### Administrators

**Recommended Permissions:**
```yaml
skyhunt.*
```

**Grants Access To:**
- Everything (full control)

---

## Permission Inheritance

SkyHuntCore respects permission plugin inheritance:

```
skyhunt.*
  └─ skyhunt.island.*
      ├─ skyhunt.island
      ├─ skyhunt.island.create
      ├─ skyhunt.island.missions
      ├─ skyhunt.island.levelup
      └─ skyhunt.island.heads
  └─ skyhunt.heads.sell
  └─ skyhunt.admin.*
      ├─ skyhunt.admin
      ├─ skyhunt.admin.reload
      ├─ skyhunt.admin.setlevel
      ├─ skyhunt.admin.addlevel
      ├─ skyhunt.admin.resetlevel
      ├─ skyhunt.admin.givexp
      ├─ skyhunt.admin.resetmissions
      ├─ skyhunt.admin.unlockhead
      └─ skyhunt.admin.debug
```

---

## Permission Negation

To explicitly deny a permission:

### LuckPerms
```bash
/lp group default permission set skyhunt.island.create false
```

### PermissionsEx
```bash
/pex group default add -skyhunt.island.create
```

This prevents players from creating islands while still allowing other island commands.

---

## Custom Permission Setups

### VIP Players (Bonus Permissions)

Give VIP players instant mission completion:

```bash
/lp group vip permission set skyhunt.admin.givexp true
```

Then VIPs can use:
```bash
/skyhunt givexp @s headhunting PIG 9999
```

### Island Creation Restriction

Prevent new players from creating islands immediately:

```bash
/lp group default permission set skyhunt.island.create false
/lp group verified permission set skyhunt.island.create true
```

Players must be promoted to "verified" group first.

### Head Selling Restriction

Create a premium feature for head selling:

```bash
/lp group default permission set skyhunt.heads.sell false
/lp group premium permission set skyhunt.heads.sell true
```

Only premium players can sell heads for money.

---

## Permission Checking

### In-Game

Players can check their permissions:

```bash
/lp user PlayerName permission info
```

### Console

Check if a player has a specific permission:

```bash
/lp user PlayerName permission check skyhunt.island.create
```

---

## Troubleshooting Permissions

### Player Can't Use Commands

**Check:**
1. Does player have `skyhunt.island` permission?
2. Is permission plugin configured correctly?
3. Try giving `skyhunt.*` temporarily to test

**Solution:**
```bash
/lp user PlayerName permission set skyhunt.island.* true
```

### Admin Commands Not Working

**Check:**
1. Is player an operator? (`/op PlayerName`)
2. Does player have `skyhunt.admin` permission?
3. Check console for permission errors

**Solution:**
```bash
/lp user AdminName permission set skyhunt.admin.* true
```

### Permission Changes Not Taking Effect

**Try:**
1. Have player rejoin the server
2. Reload permission plugin: `/lp sync`
3. Reload SkyHuntCore: `/skyhunt reload`

---

## Permission Plugin Compatibility

SkyHuntCore is compatible with:

- **LuckPerms** (Recommended)
- **PermissionsEx** (PEX)
- **GroupManager**
- **bPermissions**
- **zPermissions**
- Any Vault-compatible permission plugin

### Recommended: LuckPerms

LuckPerms is the most modern and actively maintained permission plugin.

**Installation:**
1. Download from [SpigotMC](https://www.spigotmc.org/resources/luckperms.28140/)
2. Place in `plugins/` folder
3. Restart server
4. Configure permissions using `/lp` commands

---

## Default Behavior (No Permission Plugin)

If no permission plugin is installed:

**All Players:**
- Can use all island commands
- Can create islands
- Can sell heads

**Operators Only:**
- Can use admin commands
- Can modify other players' data

This uses Bukkit's default permission system.

---

## Security Best Practices

### 1. Restrict Admin Commands

Only give `skyhunt.admin.*` to trusted staff:

```bash
/lp group admin permission set skyhunt.admin.* true
```

### 2. Separate Moderator Permissions

Don't give full admin access to moderators:

```bash
/lp group moderator permission set skyhunt.admin.debug true
/lp group moderator permission set skyhunt.admin.givexp true
```

### 3. Use Permission Inheritance

Set up group hierarchy:

```
default → vip → moderator → admin
```

Each group inherits permissions from the previous.

### 4. Audit Permissions Regularly

Check who has admin access:

```bash
/lp search skyhunt.admin.*
```

### 5. Log Admin Actions

Enable logging in your permission plugin to track admin command usage.

---

## Permission-Based Features

### Island Creation Limits

You can implement island creation limits using permissions:

1. Remove `skyhunt.island.create` from default group
2. Create timed permission groups (hourly, daily, etc.)
3. Use permission plugin's timed permissions feature

### Economy Integration

Combine with economy plugins:

- Charge for island creation
- Require payment for head selling permission
- VIP ranks with better head prices (requires custom plugin)

---

## Quick Reference Table

| Action | Required Permission | Default |
|--------|-------------------|---------|
| Create island | `skyhunt.island.create` | All players |
| View missions | `skyhunt.island.missions` | All players |
| Level up | `skyhunt.island.levelup` | All players |
| Sell heads | `skyhunt.heads.sell` | All players |
| Reload config | `skyhunt.admin.reload` | Operators |
| Set player level | `skyhunt.admin.setlevel` | Operators |
| Give mission XP | `skyhunt.admin.givexp` | Operators |
| Unlock heads | `skyhunt.admin.unlockhead` | Operators |
| View debug info | `skyhunt.admin.debug` | Operators |

---

**Next:** [Commands Reference](Commands) | [Troubleshooting](Troubleshooting)



