# Database Management

Guide to database configuration, management, and maintenance for SkyHuntCore.

## Overview

SkyHuntCore stores all player data, island information, mission progress, and unlocked heads in a database. The plugin supports both SQLite (default) and MySQL.

---

## Database Types

### SQLite (Default)

**File-based database stored locally.**

**Advantages:**
- No setup required
- Works out of the box
- No external dependencies
- Easy to backup (single file)
- Perfect for small-medium servers

**Disadvantages:**
- Limited concurrent connections
- Not ideal for large servers (100+ players)
- Single point of failure

**File Location:**
```
plugins/SkyHuntCore/data/skyhunt.db
```

**Configuration:**
```yaml
database:
  type: "sqlite"
  path: "plugins/SkyHuntCore/data/skyhunt.db"
```

### MySQL

**External database server.**

**Advantages:**
- Better performance for large servers
- Handles many concurrent connections
- Can be hosted remotely
- Professional database management
- Backup and replication support

**Disadvantages:**
- Requires MySQL server
- More complex setup
- Additional maintenance
- Potential network latency

**Configuration:**
```yaml
database:
  type: "mysql"
  mysql:
    host: "localhost"
    port: 3306
    database: "skyhunt"
    username: "skyhunt_user"
    password: "secure_password"
```

---

## Database Schema

### Tables

SkyHuntCore uses three main tables:

#### 1. players

Stores island and player data.

**Columns:**
- `player_id` (UUID) - Player's unique ID
- `island_level` (INTEGER) - Current island level
- `island_x` (INTEGER) - Island X coordinate
- `island_z` (INTEGER) - Island Z coordinate
- `home_x` (DOUBLE) - Home X coordinate
- `home_y` (DOUBLE) - Home Y coordinate
- `home_z` (DOUBLE) - Home Z coordinate
- `home_yaw` (FLOAT) - Home yaw rotation
- `home_pitch` (FLOAT) - Home pitch rotation
- `last_login` (BIGINT) - Last login timestamp

#### 2. mission_progress

Tracks mission completion progress.

**Columns:**
- `player_id` (UUID) - Player's unique ID
- `mission_id` (TEXT) - Mission identifier
- `progress` (BIGINT) - Current progress amount
- `completed` (BOOLEAN) - Completion status

**Mission ID Format:**
```
{level}_{category}_{type}
Example: 1_headhunting_PIG
Example: 2_mining_COBBLESTONE
```

#### 3. unlocked_heads

Stores which heads each player has unlocked.

**Columns:**
- `player_id` (UUID) - Player's unique ID
- `mob_type` (TEXT) - Mob type name

**Example Entries:**
```
UUID-1234 | PIG
UUID-1234 | COW
UUID-5678 | ZOMBIE
```

---

## SQLite Setup

### Default Configuration

No setup required! Plugin creates database automatically.

**First Startup:**
```
[SkyHuntCore] Database type: sqlite
[SkyHuntCore] Database tables created/verified.
```

### Custom Location

To use a different location:

```yaml
database:
  type: "sqlite"
  path: "/custom/path/database.db"
```

**Note:** Ensure server has write permissions to the path.

### Backup SQLite

**Manual Backup:**
```bash
cp plugins/SkyHuntCore/data/skyhunt.db skyhunt_backup_$(date +%Y%m%d).db
```

**Automated Backup Script:**
```bash
#!/bin/bash
# backup-skyhunt.sh
BACKUP_DIR="/backups/skyhunt"
DATE=$(date +%Y%m%d_%H%M%S)
cp plugins/SkyHuntCore/data/skyhunt.db "$BACKUP_DIR/skyhunt_$DATE.db"
```

**Restore Backup:**
```bash
# Stop server first!
cp skyhunt_backup_20250101.db plugins/SkyHuntCore/data/skyhunt.db
# Start server
```

---

## MySQL Setup

### Step 1: Create Database

Log into MySQL:
```bash
mysql -u root -p
```

Create database:
```sql
CREATE DATABASE skyhunt CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Create user:
```sql
CREATE USER 'skyhunt_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON skyhunt.* TO 'skyhunt_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Step 2: Configure Plugin

Edit `config.yml`:
```yaml
database:
  type: "mysql"
  mysql:
    host: "localhost"
    port: 3306
    database: "skyhunt"
    username: "skyhunt_user"
    password: "secure_password"
```

### Step 3: Restart Server

```bash
# Stop server
# Start server
```

**Verify:**
```
[SkyHuntCore] Database type: mysql
[SkyHuntCore] Database tables created/verified.
```

### MySQL Backup

**Using mysqldump:**
```bash
mysqldump -u skyhunt_user -p skyhunt > skyhunt_backup_$(date +%Y%m%d).sql
```

**Automated Backup:**
```bash
#!/bin/bash
# mysql-backup.sh
BACKUP_DIR="/backups/skyhunt"
DATE=$(date +%Y%m%d_%H%M%S)
mysqldump -u skyhunt_user -pPASSWORD skyhunt > "$BACKUP_DIR/skyhunt_$DATE.sql"
```

**Restore Backup:**
```bash
mysql -u skyhunt_user -p skyhunt < skyhunt_backup_20250101.sql
```

---

## Migrating Between Databases

### SQLite to MySQL

**Step 1: Export SQLite Data**
```bash
sqlite3 plugins/SkyHuntCore/data/skyhunt.db .dump > skyhunt_export.sql
```

**Step 2: Convert SQL Format**
Edit `skyhunt_export.sql`:
- Remove SQLite-specific syntax
- Adjust data types if needed
- Fix any incompatibilities

**Step 3: Import to MySQL**
```bash
mysql -u skyhunt_user -p skyhunt < skyhunt_export.sql
```

**Step 4: Update Config**
Change `type` to `mysql` in config.yml

**Step 5: Restart Server**

### MySQL to SQLite

**Step 1: Export MySQL Data**
```bash
mysqldump -u skyhunt_user -p --compatible=ansi skyhunt > skyhunt_export.sql
```

**Step 2: Convert SQL Format**
Edit `skyhunt_export.sql`:
- Remove MySQL-specific syntax
- Adjust for SQLite compatibility

**Step 3: Import to SQLite**
```bash
sqlite3 new_skyhunt.db < skyhunt_export.sql
```

**Step 4: Replace Database File**
```bash
cp new_skyhunt.db plugins/SkyHuntCore/data/skyhunt.db
```

**Step 5: Update Config**
Change `type` to `sqlite` in config.yml

**Step 6: Restart Server**

---

## Database Maintenance

### Regular Tasks

**Daily:**
- Monitor database size
- Check for errors in console

**Weekly:**
- Backup database
- Verify data integrity

**Monthly:**
- Optimize database
- Clean old/unused data
- Review backup retention

### Optimizing SQLite

**Vacuum Database:**
```bash
sqlite3 plugins/SkyHuntCore/data/skyhunt.db "VACUUM;"
```

**Analyze Database:**
```bash
sqlite3 plugins/SkyHuntCore/data/skyhunt.db "ANALYZE;"
```

**Check Integrity:**
```bash
sqlite3 plugins/SkyHuntCore/data/skyhunt.db "PRAGMA integrity_check;"
```

### Optimizing MySQL

**Optimize Tables:**
```sql
USE skyhunt;
OPTIMIZE TABLE players;
OPTIMIZE TABLE mission_progress;
OPTIMIZE TABLE unlocked_heads;
```

**Analyze Tables:**
```sql
ANALYZE TABLE players;
ANALYZE TABLE mission_progress;
ANALYZE TABLE unlocked_heads;
```

**Check Tables:**
```sql
CHECK TABLE players;
CHECK TABLE mission_progress;
CHECK TABLE unlocked_heads;
```

---

## Troubleshooting

### Database Connection Failed

**SQLite:**
```
[ERROR]: Could not connect to database
```

**Solutions:**
1. Check file permissions
2. Verify path exists
3. Ensure folder is writable
4. Check disk space

**MySQL:**
```
[ERROR]: Communications link failure
```

**Solutions:**
1. Verify MySQL server running
2. Check credentials in config
3. Test connection manually
4. Check firewall settings
5. Verify user permissions

### Data Not Saving

**Symptoms:**
- Progress lost on restart
- Island resets

**Solutions:**
1. Check console for save errors
2. Verify database connection
3. Check file/table permissions
4. Test with `/skyhunt debug`

### Corrupted Database

**SQLite:**
```bash
# Backup first!
cp skyhunt.db skyhunt.db.corrupt

# Try to recover
sqlite3 skyhunt.db ".recover" | sqlite3 skyhunt_recovered.db

# If recovery fails, restore from backup
cp skyhunt_backup.db skyhunt.db
```

**MySQL:**
```sql
# Try to repair
REPAIR TABLE players;
REPAIR TABLE mission_progress;
REPAIR TABLE unlocked_heads;

# If repair fails, restore from backup
```

### Duplicate Entries

**Check for Duplicates:**
```sql
-- SQLite
SELECT player_id, COUNT(*) FROM players GROUP BY player_id HAVING COUNT(*) > 1;

-- MySQL
SELECT player_id, COUNT(*) FROM players GROUP BY player_id HAVING COUNT(*) > 1;
```

**Remove Duplicates:**
```sql
-- Backup first!
-- Then manually delete duplicate rows
DELETE FROM players WHERE rowid NOT IN (
    SELECT MIN(rowid) FROM players GROUP BY player_id
);
```

---

## Manual Database Queries

### Viewing Data

**All Players:**
```sql
SELECT * FROM players;
```

**Specific Player:**
```sql
SELECT * FROM players WHERE player_id = 'UUID-HERE';
```

**Mission Progress:**
```sql
SELECT * FROM mission_progress WHERE player_id = 'UUID-HERE';
```

**Unlocked Heads:**
```sql
SELECT * FROM unlocked_heads WHERE player_id = 'UUID-HERE';
```

### Modifying Data

**Warning:** Always backup before manual modifications!

**Set Island Level:**
```sql
UPDATE players SET island_level = 5 WHERE player_id = 'UUID-HERE';
```

**Reset Missions:**
```sql
DELETE FROM mission_progress WHERE player_id = 'UUID-HERE';
```

**Unlock Head:**
```sql
INSERT INTO unlocked_heads (player_id, mob_type) VALUES ('UUID-HERE', 'PIG');
```

**Delete Player:**
```sql
DELETE FROM players WHERE player_id = 'UUID-HERE';
DELETE FROM mission_progress WHERE player_id = 'UUID-HERE';
DELETE FROM unlocked_heads WHERE player_id = 'UUID-HERE';
```

---

## Performance Tips

### For SQLite

**Optimize Configuration:**
```yaml
database:
  type: "sqlite"
  path: "plugins/SkyHuntCore/data/skyhunt.db"
```

**Server-Side:**
- Use SSD for database file
- Regular VACUUM operations
- Keep database file size reasonable

### For MySQL

**Optimize Configuration:**
```yaml
database:
  type: "mysql"
  mysql:
    host: "localhost"  # Local is faster
    port: 3306
```

**MySQL Server Settings:**
```ini
# my.cnf
[mysqld]
innodb_buffer_pool_size = 1G
innodb_flush_log_at_trx_commit = 2
innodb_flush_method = O_DIRECT
```

**Connection Pooling:**
- Plugin uses connection pooling automatically
- No additional configuration needed

---

## Security

### SQLite Security

**File Permissions:**
```bash
chmod 600 plugins/SkyHuntCore/data/skyhunt.db
chown minecraft:minecraft plugins/SkyHuntCore/data/skyhunt.db
```

**Backup Security:**
- Store backups securely
- Encrypt sensitive backups
- Limit access to database file

### MySQL Security

**Strong Passwords:**
```sql
ALTER USER 'skyhunt_user'@'localhost' IDENTIFIED BY 'VerySecurePassword123!';
```

**Limited Permissions:**
```sql
-- Only grant necessary permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON skyhunt.* TO 'skyhunt_user'@'localhost';
```

**Network Security:**
- Use localhost when possible
- Firewall MySQL port (3306)
- Use SSL for remote connections

---

## Best Practices

### Backup Strategy

**3-2-1 Rule:**
- 3 copies of data
- 2 different storage types
- 1 offsite backup

**Backup Schedule:**
- Daily: Automated backups
- Weekly: Manual verification
- Monthly: Offsite backup

### Monitoring

**Check Regularly:**
- Database size growth
- Query performance
- Connection errors
- Data integrity

**Set Up Alerts:**
- Disk space warnings
- Connection failures
- Backup failures

### Documentation

**Keep Records:**
- Database schema changes
- Migration procedures
- Backup locations
- Recovery procedures

---

**Next:** [Configuration Guide](Configuration) | [Troubleshooting](Troubleshooting)



