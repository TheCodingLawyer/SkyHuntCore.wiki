# SkyHuntCore Wiki

Welcome to the official documentation for **SkyHuntCore** - a custom Skyblock plugin with a unique HeadHunting progression system.

## Quick Navigation

### Getting Started
- [Installation](Installation) - How to install and set up SkyHuntCore
- [Configuration](Configuration) - Detailed configuration guide
- [Dependencies](Dependencies) - Required and optional plugins
- [Changelog](Changelog) - **NEW** Version history and updates

### Usage
- [Commands](Commands) - Complete command reference
- [Permissions](Permissions) - Permission nodes and defaults
- [Missions System](Missions) - Understanding the mission progression

### Advanced
- [Head System](Head-System) - How the HeadHunting mechanic works
- [Island Generation](Island-Generation) - Customizing island creation
- [Database](Database) - Database configuration and management
- [PlaceholderAPI](PlaceholderAPI) - **NEW** Placeholder integration guide
- [EconomyShopGUI Integration](EconomyShopGUI-Integration) - **NEW** Shop requirement setup
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## About SkyHuntCore

SkyHuntCore is a Skyblock plugin featuring a unique progression system based on collecting mob heads. Players create islands, complete missions across three categories (HeadHunting, Mining, and Farming), and level up their islands to unlock new content.

### Key Features

**Single-Owner Islands**
- Each player gets their own island in a void world
- Customizable island generation using WorldEdit schematics
- Automatic island placement with spiral spacing algorithm
- **NEW:** Configurable world borders (256x256 default)
- **NEW:** Physical island deletion with block clearing

**Mission System**
- Three mission categories: HeadHunting, Mining, and Farming
- Progressive difficulty across 10 island levels
- Real-time progress tracking with visual GUIs

**HeadHunting Mechanic**
- Collect custom-textured mob heads from kills
- Unlock heads by completing missions
- Sell heads for in-game currency via Vault integration
- Fully configurable heads with custom textures from config
- Auto-paginated GUI supports unlimited heads
- **NEW:** Stackable heads (up to 64 per slot)
- **NEW:** Silent drops (no chat spam after unlock)

**Economy Integration**
- Full Vault support for economy transactions
- Configurable head prices per mob type
- Bulk selling support for efficient trading

**Real-Time Scoreboard**
- Displays island level and mission progress
- Shows player balance and completion percentages
- Configurable layout with custom placeholders

**Modern GUI System**
- Clean, intuitive inventory-based interfaces
- Island management, mission tracking, and head collection
- Full navigation with back buttons

**PlaceholderAPI Integration** (NEW in 1.0.1)
- 12+ placeholders for island level, progress, missions, heads
- Compatible with EconomyShopGUI, DeluxeMenus, FeatherBoard, etc.
- Level-gated spawner shops with requirement system
- Progress bars, completion checks, collection tracking

### Server Requirements

- **Minecraft Version:** 1.21.x (Paper recommended)
- **Java Version:** 21 or higher
- **Required Plugins:** Vault + Economy plugin (e.g., EssentialsX)
- **Optional Plugins:** 
  - WorldEdit or FastAsyncWorldEdit (for custom island schematics)
  - PlaceholderAPI (for shop requirements and display plugins)
  - EconomyShopGUI (for level-gated spawner shops)

### Support

For issues, feature requests, or questions:
- Check the [Troubleshooting](Troubleshooting) page
- Review [Common Issues](Troubleshooting#common-issues)
- Ensure all [Dependencies](Dependencies) are properly installed

## Quick Start

1. Install [Dependencies](Dependencies) (Vault + Economy plugin)
2. Download SkyHuntCore JAR
3. Place in `plugins/` folder
4. Start server to generate default configuration
5. Configure `config.yml` to your preferences
6. Restart server
7. Players can use `/island create` to begin

For detailed setup instructions, see the [Installation](Installation) page.

---

**Version:** 1.0.1  
**Minecraft Compatibility:** 1.21.x  
**Last Updated:** December 21, 2025
