# Installation Guide

This guide will walk you through installing and setting up SkyHuntCore on your Minecraft server.

## Prerequisites

Before installing SkyHuntCore, ensure your server meets these requirements:

### Server Requirements
- **Server Software:** Paper 1.21.x (Spigot may work but Paper is recommended)
- **Java Version:** Java 21 or higher
- **RAM:** Minimum 2GB allocated (4GB+ recommended for production)

### Required Dependencies
1. **Vault** - Economy API
   - Download: [SpigotMC](https://www.spigotmc.org/resources/vault.34315/)
   - Required for head selling and economy integration

2. **Economy Plugin** - One of the following:
   - EssentialsX (recommended)
   - CMI
   - Any Vault-compatible economy plugin

### Optional Dependencies
- **WorldEdit** or **FastAsyncWorldEdit**
  - Required for custom island schematic loading
  - Without this, islands will use fallback platform generation
  - Download: [WorldEdit](https://dev.bukkit.org/projects/worldedit)

## Installation Steps

### Step 1: Install Dependencies

1. Download and install Vault
2. Download and install an economy plugin (e.g., EssentialsX)
3. (Optional) Download and install WorldEdit or FAWE
4. Start your server to generate their configurations
5. Stop the server

### Step 2: Install SkyHuntCore

1. Download the latest `SkyHuntCore-1.0.0.jar` from releases
2. Place the JAR file in your server's `plugins/` folder
3. Start the server

The plugin will automatically:
- Create the `plugins/SkyHuntCore/` folder
- Generate default `config.yml`
- Extract the default island schematic (if WorldEdit is present)
- Create the SQLite database file
- Create the void world for islands

### Step 3: Verify Installation

Check your server console for these messages:

```
[SkyHuntCore] Enabling SkyHuntCore v1.0.0
[SkyHuntCore] ═══════════════════════════════════════
[SkyHuntCore] CHECKING FOR WORLDEDIT/FAWE...
[SkyHuntCore] WorldEdit present: true
[SkyHuntCore] FAWE present: false
[SkyHuntCore] ✓ WorldEdit API detected, initializing schematic paster...
[SkyHuntCore] ✓ Schematic loaded successfully: island.schem
[SkyHuntCore] ═══════════════════════════════════════
[SkyHuntCore] Database tables created/verified.
[SkyHuntCore] SkyHuntCore enabled. Economy provider: Vault
```

If you see errors, check the [Troubleshooting](Troubleshooting) page.

### Step 4: Configure the Plugin

1. Stop the server
2. Edit `plugins/SkyHuntCore/config.yml` (see [Configuration](Configuration) guide)
3. Customize:
   - Island settings (spacing, height, world name)
   - Mission requirements per level
   - Head prices
   - Scoreboard layout
   - Messages
4. Save the file
5. Start the server

### Step 5: Test the Plugin

1. Join your server
2. Run `/island create` to create your first island
3. Check that:
   - Island generates correctly (schematic or fallback platform)
   - Scoreboard appears with your island info
   - `/island` GUI opens properly
   - Economy integration works (check balance display)

## File Structure

After installation, your plugin folder will look like this:

```
plugins/SkyHuntCore/
├── config.yml              # Main configuration file
├── island.schem            # Island schematic (if WorldEdit present)
└── data/
    └── skyhunt.db          # SQLite database
```

## World Configuration

SkyHuntCore creates a void world for islands. By default, this world is named `skyhunt`.

### Multiverse-Core Integration

If you use Multiverse-Core, the world will be automatically detected. You can customize world properties:

```bash
/mv modify set generator SkyHuntCore skyhunt
/mv modify set difficulty peaceful skyhunt
/mv modify set pvp false skyhunt
```

### World Settings

You can configure the world name in `config.yml`:

```yaml
island:
  world-name: "skyhunt"  # Change to your preferred world name
```

## Database Configuration

SkyHuntCore supports both SQLite and MySQL.

### SQLite (Default)
No additional configuration needed. Database file is created automatically at:
```
plugins/SkyHuntCore/data/skyhunt.db
```

### MySQL (Optional)
To use MySQL instead:

1. Edit `config.yml`:
```yaml
database:
  type: "mysql"
  mysql:
    host: "localhost"
    port: 3306
    database: "skyhunt"
    username: "your_username"
    password: "your_password"
```

2. Create the database:
```sql
CREATE DATABASE skyhunt CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

3. Restart the server

Tables will be created automatically on first startup.

## Permissions Setup

If you use a permissions plugin (LuckPerms, PermissionsEx, etc.), you may want to configure default permissions.

For most servers, the default permissions are sufficient:
- All players can create islands and use basic commands
- Only operators can use admin commands

See the [Permissions](Permissions) page for detailed permission nodes.

## Post-Installation

### Recommended Next Steps

1. **Test Island Creation**
   - Create a test island with `/island create`
   - Verify schematic loads correctly
   - Check scoreboard displays properly

2. **Configure Economy**
   - Adjust head prices in `config.yml`
   - Test selling heads with `/island heads`
   - Verify Vault integration works

3. **Customize Missions**
   - Review mission requirements per level
   - Adjust difficulty to match your server's pace
   - Test mission progression

4. **Setup Permissions**
   - Configure any custom permission groups
   - Test admin commands work correctly

5. **Backup Configuration**
   - Save a copy of your `config.yml`
   - Backup the database file regularly

## Updating

To update SkyHuntCore:

1. **Backup** your `config.yml` and database
2. Stop the server
3. Replace the old JAR with the new version
4. Start the server
5. Check console for any migration messages
6. Review changelog for new config options
7. Update your `config.yml` if needed

## Uninstallation

To completely remove SkyHuntCore:

1. Stop the server
2. Delete `plugins/SkyHuntCore.jar`
3. Delete `plugins/SkyHuntCore/` folder
4. Delete the island world folder (default: `skyhunt/`)
5. Remove from `bukkit.yml` worlds list if present
6. Start the server

**Warning:** This will permanently delete all player islands and data.

## Next Steps

- [Configuration Guide](Configuration) - Customize the plugin
- [Commands Reference](Commands) - Learn available commands
- [Troubleshooting](Troubleshooting) - Fix common issues

---

**Need Help?** Check the [Troubleshooting](Troubleshooting) page for common installation issues.



