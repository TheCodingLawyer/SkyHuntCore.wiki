# Changelog

All notable changes to SkyHuntCore are documented here.

---

## [1.0.1] - December 21, 2025

### 🎉 Major New Features

#### PlaceholderAPI Integration
- **12+ Placeholders** for island level, progress, missions, and head collection
- **Shop Requirements**: Use `%skyhunt_island_level%` with EconomyShopGUI
- **Display Plugins**: Compatible with DeluxeMenus, FeatherBoard, BossBarAPI, etc.
- **Progress Bars**: Visual progress tracking with `%skyhunt_overall_progress_bar%`
- **Full Documentation**: See [PlaceholderAPI.md](PlaceholderAPI) for complete reference

#### EconomyShopGUI Integration
- **Level-Gated Spawner Shops**: Unlock spawners based on island level
- **Requirement System**: `PLACEHOLDER::%skyhunt_island_level%>=5::Error message`
- **Example Shop**: 16 spawner types with progressive unlocking
- **Custom Error Messages**: Show players what level they need
- **Full Guide**: See [EconomyShopGUI-Integration.md](EconomyShopGUI-Integration)

### ✨ Improvements

#### World Borders
- **Configurable Borders**: Set per-island world borders (default 256x256)
- **Per-Player**: Each player has their own independent border
- **Performance**: Reduces chunk loading and wandering
- **Disable Option**: Set `border-size: 0` to disable
- **Config Setting**: `island.border-size` in config.yml

#### Physical Island Deletion
- **Block Clearing**: Islands are physically removed from world upon deletion
- **Configurable Radius**: Set clear radius (default 150 blocks)
- **Performance**: Prevents world bloat and regenerates coordinates
- **Confirmation**: GUI confirmation prevents accidental deletion
- **Config Setting**: `island.clear-radius` in config.yml

#### Stackable Mob Heads
- **Stack to 64**: Mob heads now stack like normal items
- **Storage Efficiency**: Thousands of heads in single chest
- **Bulk Selling**: Sell entire stacks with shift+right-click
- **Automatic**: No configuration needed, works immediately
- **Consistent UUIDs**: Each mob type uses deterministic UUID

#### Silent Head Drops
- **No Chat Spam**: Head drops no longer show "+1 mob head" message
- **Cleaner Chat**: Only shows when head is first unlocked
- **Bulk Farming**: Farm mobs without flooding chat
- **Quality of Life**: Focus on important messages

### 🐛 Bug Fixes

#### Critical Fixes
- **Island Persistence**: Fixed islands disappearing after server restart
  - Islands at (0,0) now properly tracked
  - All coordinates persisted to database correctly
  - `island_created` flag used for queries
- **Mission Progress**: Fixed quest tracking for player-placed blocks
  - Metadata tracking prevents abuse
  - Melon/pumpkin/cobblestone farms no longer exploit missions
  - Only naturally-spawned blocks count for progress

#### Minor Fixes
- **Coordinate Message**: Removed coordinate display when island created
  - Players no longer see "Coordinates: X, Z" message
  - Cleaner experience, coordinates not needed
- **Database Loading**: Fixed (0,0) coordinate exclusion in queries
  - First island at (0,0) now loads properly
  - No more void spawns after restart
- **Coordinate Marking**: All coordinates including (0,0) tracked correctly
  - Generator marks all coordinates as used
  - Prevents duplicate island assignments

### 📦 Dependencies

#### New Dependencies
- **PlaceholderAPI 2.11.6** (optional, for placeholder support)
- **EconomyShopGUI-API 1.9.0** (optional, already compatible)

#### Soft Dependencies
- Added `PlaceholderAPI` to plugin.yml
- Added `EconomyShopGUI` and `EconomyShopGUI-Premium` to plugin.yml

### 📚 Documentation

#### New Wiki Pages
- **[PlaceholderAPI.md](PlaceholderAPI)**: Complete placeholder reference
  - All 12+ placeholders documented
  - Usage examples for multiple plugins
  - Troubleshooting section
  - Operator reference
- **[EconomyShopGUI-Integration.md](EconomyShopGUI-Integration)**: Shop integration guide
  - Step-by-step setup
  - Complete spawner shop example
  - Requirement syntax reference
  - Pricing guidelines

#### Updated Wiki Pages
- **[Home.md](Home)**: Added PlaceholderAPI section and v1.0.1 features
- **[Configuration.md](Configuration)**: Added `border-size` and `clear-radius` settings
- **[Head-System.md](Head-System)**: Documented stackable heads and silent drops

#### Example Files
- **examples/spawners.yml**: Complete 16-spawner shop configuration
  - Progressive unlocking from Level 1-10
  - Balanced pricing (5K-250K)
  - Custom error messages
  - WildStacker integration

### ⚙️ Configuration Changes

#### New Config Options
```yaml
island:
  border-size: 256      # Per-island world border size (0 = disabled)
  clear-radius: 150     # Block clear radius for island deletion
```

#### Backwards Compatible
- All existing configs work without changes
- New options use sensible defaults
- No migration needed

### 🔧 Technical Changes

#### Code Improvements
- **Thread Safety**: Island save operations run on main thread
- **Cache Keys**: Fixed mission progress cache key generation
- **Type Safety**: Improved PersistentDataContainer type handling
- **Error Handling**: Better exception handling in IslandService

#### Performance
- **Reduced Queries**: Optimized database coordinate loading
- **Better Caching**: Improved PlayerProfile caching for heads
- **Efficient Clearing**: Async-safe island block clearing

### 📝 Notes

#### Breaking Changes
- **None!** Fully backwards compatible with 1.0.0

#### Known Issues
- None at this time

#### Upgrade Instructions
1. Stop server
2. Replace old SkyHuntCore JAR with v1.0.1
3. (Optional) Install PlaceholderAPI for new features
4. Start server
5. Config automatically updates with new options

---

## [1.0.0] - December 2025

### Initial Release

#### Core Features
- **Single-Owner Islands**: Each player gets their own island
- **Mission System**: Three categories (HeadHunting, Mining, Farming)
- **Head Collection**: Custom-textured mob heads
- **Economy Integration**: Vault support for head selling
- **Real-Time Scoreboard**: Live progress tracking
- **Modern GUIs**: Inventory-based interfaces
- **Admin Commands**: Full administration toolkit

#### Island System
- WorldEdit/FAWE schematic support
- Fallback platform generation
- Spiral coordinate algorithm
- Configurable spacing and height
- 10 progressive levels

#### Mission System
- Configurable missions per level
- Three categories with independent progress
- Real-time tracking
- Visual GUIs with progress bars
- Completion rewards

#### Head System
- Custom mob head textures
- Unlock via HeadHunting missions
- Sell for economy currency
- Configurable prices
- Auto-paginated GUI

#### Database Support
- SQLite (default)
- MySQL (optional)
- Persistent storage
- Mission progress tracking
- Head unlock tracking

#### Commands
- `/island create` - Create new island
- `/island home` - Teleport to island
- `/island missions` - View mission progress
- `/island info` - View island information
- `/island heads` - View head collection
- `/levelup` - Advance to next level
- `/skyhunt reload` - Reload configuration
- Admin commands for management

#### Permissions
- Granular permission system
- Default permissions for players
- Admin permissions for operators
- Full permission documentation

---

**Legend:**
- 🎉 Major Features
- ✨ Improvements
- 🐛 Bug Fixes
- 📦 Dependencies
- 📚 Documentation
- ⚙️ Configuration
- 🔧 Technical
- 📝 Notes

