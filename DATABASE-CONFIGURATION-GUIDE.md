# PoSMP Database Configuration Guide

**Version:** 1.3.4+  
**Last Updated:** October 2, 2025

---

## 📖 Table of Contents

- [Overview](#overview)
- [Supported Features](#supported-features)
- [Database Setup](#database-setup)
- [Configuration Methods](#configuration-methods)
  - [Method 1: Centralized Configuration](#method-1-centralized-configuration-5-features)
  - [Method 2: Individual Feature Configuration](#method-2-individual-feature-configuration-7-features)
- [Feature-Specific Data Storage](#feature-specific-data-storage)
- [Migration Guide](#migration-guide)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

---

## 🎯 Overview

PoSMP v1.3.4 introduces **comprehensive MySQL database support** for data persistence across server restarts. This allows you to:

- ✅ **Scale across multiple servers** - Share player data between lobby and game servers
- ✅ **Backup easily** - Centralized database backups instead of scattered YAML files
- ✅ **Query data** - Run SQL queries for analytics and leaderboards
- ✅ **Improve performance** - Efficient database queries with connection pooling
- ✅ **Ensure reliability** - Auto-reconnect and automatic fallback to file storage

### **Storage Options**

Each feature supports **dual storage modes**:

| Storage Type | Use Case | Performance | Complexity |
|--------------|----------|-------------|------------|
| **YAML** (Default) | Single servers, easy setup | Good | Low |
| **MySQL** | Multi-server networks, large player bases | Excellent | Medium |

**Note:** You can mix and match - use MySQL for some features and YAML for others!

---

## 🗄️ Supported Features

### **12 Features with Database Persistence**

| # | Feature | Data Stored | Tables |
|---|---------|-------------|--------|
| 1 | **Home System** | Home locations, names, descriptions | `posmp_homes` |
| 2 | **Team System** | Teams, members, settings, chat | `posmp_player_data` |
| 3 | **Stats System** | Kills, deaths, playtime, mob kills | `posmp_player_data` |
| 4 | **Crystal Currency** | Crystal balances | `posmp_player_data` |
| 5 | **AFK System** | AFK status, timestamps | `posmp_player_data` |
| 6 | **Settings System** | Player preferences, GUI settings | `posmp_player_settings` |
| 7 | **Bounty System** | Active bounties, contributions | `posmp_bounties`, `posmp_bounty_contributions` |
| 8 | **Auction System** | Auction listings with full ItemStack data | `posmp_auctions` |
| 9 | **Build/Claims** | Claim blocks, land protection | `posmp_claim_blocks` |
| 10 | **Crates System** | Physical and virtual crate keys | `posmp_crate_keys` |
| 11 | **SellGUI System** | Transaction history, player stats | `posmp_sell_history`, `posmp_player_stats` |
| 12 | **Marriage System** | Marriage partnerships, dates | `posmp_marriages` |

---

## 🚀 Database Setup

### **Step 1: Install MySQL**

**Option A: Linux (Ubuntu/Debian)**
```bash
sudo apt update
sudo apt install mysql-server
sudo mysql_secure_installation
```

**Option B: Windows**
- Download MySQL Community Server: https://dev.mysql.com/downloads/mysql/
- Run installer and follow setup wizard
- Remember your root password!

**Option C: Docker**
```bash
docker run -d \
  --name posmp-mysql \
  -e MYSQL_ROOT_PASSWORD=your_password \
  -e MYSQL_DATABASE=posmp \
  -p 3306:3306 \
  mysql:8.0
```

---

### **Step 2: Create Database**

Connect to MySQL:
```bash
mysql -u root -p
```

Create database:
```sql
CREATE DATABASE posmp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**Why utf8mb4?** Supports all Unicode characters including emojis and special symbols!

---

### **Step 3: Create Dedicated User (Recommended)**

For security, create a dedicated MySQL user instead of using root:

```sql
-- Create user (replace 'localhost' with '%' for remote connections)
CREATE USER 'posmp'@'localhost' IDENTIFIED BY 'strong_password_here';

-- Grant necessary permissions
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER ON posmp.* TO 'posmp'@'localhost';

-- Apply changes
FLUSH PRIVILEGES;

-- Exit MySQL
EXIT;
```

**Security Tips:**
- Use a strong password (16+ characters, mixed case, numbers, symbols)
- Use `localhost` for same-server connections
- Use specific IP (e.g., `'posmp'@'192.168.1.100'`) for known remote servers
- Avoid using `%` (any host) in production

---

### **Step 4: Test Connection**

Test your credentials:
```bash
mysql -u posmp -p -D posmp
```

If you see the MySQL prompt, you're ready to configure PoSMP!

---

## ⚙️ Configuration Methods

PoSMP offers **two configuration approaches** depending on which features you want to use MySQL for:

---

## Method 1: Centralized Configuration (5 Features)

**Features:** Home, Team, Stats, Crystal, AFK  
**File:** `plugins/PoSMP/config.yml`  
**Benefit:** Configure once for multiple features!

### **Configuration**

Add this section to your `config.yml`:

```yaml
# ================================
# PLAYER DATA STORAGE CONFIGURATION
# ================================
# Centralized storage for: Home, Team, Stats, Crystal, AFK features
player-data-storage:
  type: mysql  # Options: yaml, mysql
  
  # MySQL Configuration (when type: mysql)
  mysql:
    host: localhost        # MySQL server address
    port: 3306             # MySQL port (default: 3306)
    database: posmp        # Database name created in Step 2
    username: posmp        # MySQL username created in Step 3
    password: your_password_here  # MySQL password
    table-prefix: posmp_   # Prefix for all tables (prevents conflicts)
    
    # Connection Pool Settings (HikariCP)
    pool:
      maximum-pool-size: 10      # Max simultaneous connections
      minimum-idle: 2            # Minimum idle connections
      connection-timeout: 30000  # Connection timeout (ms)
      idle-timeout: 600000       # Idle connection timeout (ms)
      max-lifetime: 1800000      # Maximum connection lifetime (ms)
```

### **What Gets Stored**

#### **Table: `posmp_player_data`**
Stores core player information:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `uuid` | VARCHAR(36) | Player UUID (Primary Key) | `069a79f4-44e9-4726-...` |
| `username` | VARCHAR(16) | Player username | `Notch` |
| `team_id` | VARCHAR(50) | Team membership | `team_builders` |
| `team_role` | VARCHAR(20) | Role in team | `LEADER`, `MEMBER` |
| `crystal_balance` | DOUBLE | Crystal currency | `1250.50` |
| `first_join` | BIGINT | First join timestamp | `1696262400000` |
| `play_time_seconds` | BIGINT | Total playtime (seconds) | `86400` |
| `kills` | INT | Player kills | `42` |
| `deaths` | INT | Player deaths | `15` |
| `mob_kills` | INT | Mob kills | `1523` |
| `is_afk` | BOOLEAN | Current AFK status | `false` |
| `afk_since` | BIGINT | AFK start timestamp | `1696262400000` |

#### **Table: `posmp_homes`**
Stores player home locations:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `id` | INT | Auto-increment ID | `1` |
| `uuid` | VARCHAR(36) | Player UUID | `069a79f4-44e9-4726-...` |
| `name` | VARCHAR(50) | Home name | `base`, `farm`, `shop` |
| `world` | VARCHAR(50) | World name | `world`, `world_nether` |
| `x` | DOUBLE | X coordinate | `123.45` |
| `y` | DOUBLE | Y coordinate | `64.0` |
| `z` | DOUBLE | Z coordinate | `-789.12` |
| `yaw` | FLOAT | Camera yaw | `90.0` |
| `pitch` | FLOAT | Camera pitch | `0.0` |

---

## Method 2: Individual Feature Configuration (7 Features)

**Features:** Settings, Bounty, Auction, Build, Crates, SellGUI, Marriage  
**Files:** Individual `plugins/PoSMP/features/*.yml` files  
**Benefit:** Configure only the features you want to use MySQL for!

### **General Configuration Template**

Each feature config file has a `storage` section. Edit the respective file:

```yaml
storage:
  type: mysql  # Options: yaml, mysql, sqlite (Marriage only)
  
  # MySQL Configuration
  mysql:
    host: localhost
    port: 3306
    database: posmp
    username: posmp
    password: your_password_here
    table-prefix: posmp_
    auto-reconnect: true
    connection-timeout: 30000
```

---

## 📊 Feature-Specific Data Storage

### **1. Settings System**
**Config File:** `features/settings.yml`  
**Table:** `posmp_player_settings`

Stores player preferences and GUI settings.

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `uuid` | VARCHAR(36) | Player UUID | `069a79f4-44e9-4726-...` |
| `setting_key` | VARCHAR(100) | Setting name | `language`, `notifications` |
| `setting_value` | TEXT | Setting value | `en`, `true` |

**Example Data:**
```sql
SELECT * FROM posmp_player_settings WHERE uuid = '069a79f4-44e9-4726-...';
-- language | en
-- notifications | true
-- scoreboard_enabled | true
```

---

### **2. Bounty System**
**Config File:** `features/bounty.yml`  
**Tables:** `posmp_bounties`, `posmp_bounty_contributions`

#### **Table: `posmp_bounties`**
Active bounties on players:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `target_uuid` | VARCHAR(36) | Target player UUID | `069a79f4-44e9-4726-...` |
| `target_name` | VARCHAR(16) | Target username | `Herobrine` |
| `total_amount` | DOUBLE | Total bounty amount | `5000.00` |
| `created_at` | BIGINT | Creation timestamp | `1696262400000` |
| `expires_at` | BIGINT | Expiration timestamp | `1696348800000` |

#### **Table: `posmp_bounty_contributions`**
Individual contributions to bounties:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `id` | INT | Auto-increment ID | `1` |
| `target_uuid` | VARCHAR(36) | Target player UUID | `069a79f4-44e9-4726-...` |
| `contributor_uuid` | VARCHAR(36) | Contributing player UUID | `550e8400-e29b-41d4-...` |
| `contributor_name` | VARCHAR(16) | Contributor username | `Steve` |
| `amount` | DOUBLE | Contribution amount | `1000.00` |
| `timestamp` | BIGINT | Contribution time | `1696262400000` |

**Example Query:**
```sql
-- Top 5 bounties
SELECT target_name, total_amount 
FROM posmp_bounties 
ORDER BY total_amount DESC 
LIMIT 5;
```

---

### **3. Auction System**
**Config File:** `features/auction.yml`  
**Table:** `posmp_auctions`

Stores auction listings with **full ItemStack serialization** (NBT data included!).

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `id` | INT | Auto-increment ID | `1` |
| `seller_uuid` | VARCHAR(36) | Seller UUID | `069a79f4-44e9-4726-...` |
| `seller_name` | VARCHAR(16) | Seller username | `Steve` |
| `item_data` | LONGTEXT | Serialized ItemStack (Base64) | `rO0ABXNyABpvcmcuYnVra2l0...` |
| `price` | DOUBLE | Auction price | `500.00` |
| `created_at` | BIGINT | Creation timestamp | `1696262400000` |
| `expires_at` | BIGINT | Expiration timestamp | `1696348800000` |

**ItemStack Serialization:**
- Includes item type, amount, enchantments, lore, custom model data
- Supports all vanilla and custom items
- Base64 encoded for database storage

**Example Query:**
```sql
-- Active auctions by price
SELECT seller_name, price 
FROM posmp_auctions 
WHERE expires_at > UNIX_TIMESTAMP() * 1000
ORDER BY price ASC;
```

---

### **4. Build/Claims System**
**Config File:** `features/build.yml`  
**Table:** `posmp_claim_blocks`

Stores claim block balances:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `uuid` | VARCHAR(36) | Player UUID | `069a79f4-44e9-4726-...` |
| `claim_blocks` | INT | Available claim blocks | `1000` |
| `bonus_blocks` | INT | Bonus blocks from perks | `500` |

---

### **5. Crates System**
**Config File:** `features/crates.yml`  
**Table:** `posmp_crate_keys`

Stores both physical and virtual crate keys:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `uuid` | VARCHAR(36) | Player UUID | `069a79f4-44e9-4726-...` |
| `crate_type` | VARCHAR(50) | Crate name | `epic`, `legendary`, `vote` |
| `key_count` | INT | Number of keys | `5` |

**Example Query:**
```sql
-- Players with most legendary keys
SELECT p.username, c.key_count 
FROM posmp_crate_keys c
JOIN posmp_player_data p ON c.uuid = p.uuid
WHERE c.crate_type = 'legendary'
ORDER BY c.key_count DESC
LIMIT 10;
```

---

### **6. SellGUI System**
**Config File:** `features/sellgui.yml`  
**Tables:** `posmp_sell_history`, `posmp_player_stats`

#### **Table: `posmp_sell_history`**
Detailed transaction history (individual items sold):

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `id` | INT | Auto-increment ID | `1` |
| `uuid` | VARCHAR(36) | Player UUID | `069a79f4-44e9-4726-...` |
| `transaction_id` | VARCHAR(100) | Transaction group ID | `069a79f4_1696262400000` |
| `item_type` | VARCHAR(50) | Item material | `DIAMOND`, `WHEAT` |
| `item_amount` | INT | Quantity sold | `64` |
| `item_value` | DOUBLE | Total value earned | `128.00` |
| `category` | VARCHAR(50) | Item category | `ores`, `crops`, `mob_drops` |
| `timestamp` | VARCHAR(20) | Sale timestamp | `2025-10-02 14:30:15` |

#### **Table: `posmp_player_stats`**
Aggregated selling statistics:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `uuid` | VARCHAR(36) | Player UUID | `069a79f4-44e9-4726-...` |
| `total_sold` | INT | Total items sold | `15234` |
| `total_value` | DOUBLE | Total money earned | `123456.78` |
| `blocks_sold` | INT | Blocks category count | `5000` |
| `ores_sold` | INT | Ores category count | `3000` |
| `tools_sold` | INT | Tools category count | `50` |
| `weapons_sold` | INT | Weapons category count | `25` |
| `food_sold` | INT | Food category count | `7000` |
| `mob_drops_sold` | INT | Mob drops category count | `2000` |
| `last_updated` | VARCHAR(20) | Last update timestamp | `2025-10-02 14:30:15` |

**Example Queries:**
```sql
-- Top 10 sellers by total earnings
SELECT p.username, s.total_value 
FROM posmp_player_stats s
JOIN posmp_player_data p ON s.uuid = p.uuid
ORDER BY s.total_value DESC
LIMIT 10;

-- Player's recent transactions
SELECT item_type, item_amount, item_value, timestamp
FROM posmp_sell_history
WHERE uuid = '069a79f4-44e9-4726-...'
ORDER BY timestamp DESC
LIMIT 20;

-- Most sold item type
SELECT item_type, SUM(item_amount) as total_sold
FROM posmp_sell_history
GROUP BY item_type
ORDER BY total_sold DESC
LIMIT 1;
```

---

### **7. Marriage System**
**Config File:** `features/marriage.yml`  
**Table:** `posmp_marriages`

**Special:** Marriage system supports MySQL, PostgreSQL, **and** SQLite!

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `player1_uuid` | VARCHAR(36) | First player UUID | `069a79f4-44e9-4726-...` |
| `player2_uuid` | VARCHAR(36) | Second player UUID | `550e8400-e29b-41d4-...` |
| `player1_name` | VARCHAR(16) | First player username | `Steve` |
| `player2_name` | VARCHAR(16) | Second player username | `Alex` |
| `married_since` | BIGINT | Marriage date timestamp | `1696262400000` |
| `home_world` | VARCHAR(50) | Marriage home world | `world` |
| `home_x` | DOUBLE | Marriage home X | `100.0` |
| `home_y` | DOUBLE | Marriage home Y | `64.0` |
| `home_z` | DOUBLE | Marriage home Z | `200.0` |

**Configuration Example:**
```yaml
storage:
  type: mysql  # Options: yaml, mysql, sqlite, postgresql
  
  mysql:
    host: localhost
    port: 3306
    database: posmp
    username: posmp
    password: your_password_here
```

---

## 🔄 Migration Guide

### **Migrating from YAML to MySQL**

#### **Step 1: Backup Current Data**

**CRITICAL:** Always backup before migrating!

```bash
cd plugins/PoSMP
tar -czf backup_$(date +%Y%m%d_%H%M%S).tar.gz data/ features/
```

Or on Windows:
```powershell
Compress-Archive -Path plugins\PoSMP\data\*, plugins\PoSMP\features\* -DestinationPath backup.zip
```

---

#### **Step 2: Configure MySQL**

Update the appropriate config file(s) with your MySQL credentials:

**For Centralized Features:**
```yaml
# config.yml
player-data-storage:
  type: mysql  # Change from 'yaml'
  mysql:
    # ... your credentials
```

**For Individual Features:**
```yaml
# features/bounty.yml (example)
storage:
  type: mysql  # Change from 'yaml'
  mysql:
    # ... your credentials
```

---

#### **Step 3: Restart Server**

1. **Stop server completely** (not just reload!)
2. **Start server**
3. **Watch console** for migration messages:

```
[PoSMP] [HomeFeature] MySQL database initialized successfully
[PoSMP] [HomeFeature] Created table: posmp_homes
[PoSMP] [HomeFeature] Loaded 150 homes from MySQL
```

---

#### **Step 4: Verify Data**

Connect to MySQL and verify data was migrated:

```sql
USE posmp;

-- Check tables were created
SHOW TABLES;

-- Check data was migrated (example)
SELECT COUNT(*) FROM posmp_player_data;
SELECT COUNT(*) FROM posmp_homes;
```

**Expected Results:**
- Tables exist with `posmp_` prefix
- Row counts match your player base
- Sample queries return expected data

---

#### **Step 5: Test In-Game**

1. **Join server** with test account
2. **Test basic commands:** `/home`, `/team`, `/bounty list`, etc.
3. **Verify data persists** after logout/login
4. **Check for errors** in console

---

### **Rolling Back to YAML**

If you encounter issues:

1. **Stop server**
2. **Change `type: mysql` back to `type: yaml`** in configs
3. **Restore YAML backup** if needed:
   ```bash
   cd plugins/PoSMP
   tar -xzf backup_YYYYMMDD_HHMMSS.tar.gz
   ```
4. **Start server**

PoSMP will automatically switch back to file storage!

---

## 🔧 Troubleshooting

### **Common Issues**

#### **1. "Failed to connect to MySQL"**

**Symptoms:**
```
[ERROR] [PoSMP] Failed to connect to MySQL database
java.sql.SQLException: Communications link failure
```

**Solutions:**
- ✅ Verify MySQL is running: `sudo systemctl status mysql`
- ✅ Check host/port in config (default: `localhost:3306`)
- ✅ Test connection: `mysql -u posmp -p -D posmp`
- ✅ Check firewall allows MySQL port (3306)
- ✅ For remote connections, verify MySQL binds to `0.0.0.0` not `127.0.0.1`

---

#### **2. "Access denied for user 'posmp'@'localhost'"**

**Symptoms:**
```
[ERROR] Access denied for user 'posmp'@'localhost' (using password: YES)
```

**Solutions:**
- ✅ Verify username/password in config
- ✅ Check MySQL user exists: `SELECT User, Host FROM mysql.user;`
- ✅ Verify permissions: `SHOW GRANTS FOR 'posmp'@'localhost';`
- ✅ Recreate user if needed (see Step 3 of Database Setup)

---

#### **3. "Table doesn't exist" after migration**

**Symptoms:**
```
[ERROR] Table 'posmp.posmp_player_data' doesn't exist
```

**Solutions:**
- ✅ Verify database name matches config
- ✅ Check table prefix is correct
- ✅ Manually create table (see Schema Reference below)
- ✅ Grant CREATE permission: `GRANT CREATE ON posmp.* TO 'posmp'@'localhost';`

---

#### **4. Data not persisting after restart**

**Symptoms:**
- Data saves during session but disappears after restart
- Console shows "Loaded 0 records from MySQL"

**Solutions:**
- ✅ Check autosave is enabled (default: every 5 minutes)
- ✅ Verify data is actually in database: `SELECT COUNT(*) FROM posmp_player_data;`
- ✅ Check for errors during save operations in console
- ✅ Verify UUID format matches (should be dashed: `069a79f4-44e9-4726-...`)

---

#### **5. Slow performance after enabling MySQL**

**Symptoms:**
- Server TPS drops
- Commands take longer to execute
- "Connection timeout" errors

**Solutions:**
- ✅ Increase connection pool size in config:
  ```yaml
  pool:
    maximum-pool-size: 20  # Increase from 10
    minimum-idle: 5        # Increase from 2
  ```
- ✅ Check MySQL server resources (CPU, RAM, disk I/O)
- ✅ Optimize MySQL configuration (`my.cnf`):
  ```ini
  [mysqld]
  max_connections = 200
  innodb_buffer_pool_size = 1G
  ```
- ✅ Add database indexes (see Performance Optimization below)

---

### **Performance Optimization**

#### **Recommended MySQL Indexes**

Add these indexes for better query performance:

```sql
-- Player data lookups
CREATE INDEX idx_uuid ON posmp_player_data(uuid);
CREATE INDEX idx_team ON posmp_player_data(team_id);

-- Home queries
CREATE INDEX idx_home_uuid ON posmp_homes(uuid);

-- Bounty lookups
CREATE INDEX idx_bounty_target ON posmp_bounties(target_uuid);
CREATE INDEX idx_bounty_expires ON posmp_bounties(expires_at);

-- Auction queries
CREATE INDEX idx_auction_seller ON posmp_auctions(seller_uuid);
CREATE INDEX idx_auction_expires ON posmp_auctions(expires_at);

-- SellGUI history queries
CREATE INDEX idx_sell_uuid ON posmp_sell_history(uuid);
CREATE INDEX idx_sell_transaction ON posmp_sell_history(transaction_id);
CREATE INDEX idx_sell_timestamp ON posmp_sell_history(timestamp);
```

---

## 💡 Best Practices

### **1. Security**

✅ **DO:**
- Use dedicated MySQL user with minimum required permissions
- Use strong passwords (16+ characters)
- Enable SSL for remote MySQL connections
- Restrict MySQL access by IP address
- Regular password rotation (every 90 days)

❌ **DON'T:**
- Use root MySQL user
- Allow connections from any host (`%`)
- Store passwords in plaintext outside config
- Expose MySQL port to public internet without VPN

---

### **2. Backups**

✅ **Automated MySQL Backups:**

**Linux (cronjob):**
```bash
# Add to crontab: crontab -e
0 3 * * * mysqldump -u posmp -p'password' posmp > /backups/posmp_$(date +\%Y\%m\%d).sql
```

**Windows (Task Scheduler):**
```powershell
# backup-posmp.ps1
$date = Get-Date -Format "yyyyMMdd_HHmmss"
mysqldump -u posmp -p'password' posmp > "C:\backups\posmp_$date.sql"
```

✅ **Retention Policy:**
- Keep daily backups for 7 days
- Keep weekly backups for 1 month
- Keep monthly backups for 1 year

---

### **3. Monitoring**

Monitor these metrics:

- **Connection pool usage:** Should stay under 80% of max
- **Query execution time:** Should be <50ms for most queries
- **Database size:** Monitor growth over time
- **Error frequency:** Check logs for SQL errors

**Useful Queries:**
```sql
-- Database size
SELECT 
    table_name AS 'Table',
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS 'Size (MB)'
FROM information_schema.TABLES
WHERE table_schema = 'posmp'
ORDER BY (data_length + index_length) DESC;

-- Connection count
SHOW STATUS WHERE variable_name = 'Threads_connected';
```

---

### **4. Multi-Server Setup**

For lobby/game server networks:

```
         [MySQL Database]
                |
    +-----------+-----------+
    |           |           |
[Lobby]      [Game 1]    [Game 2]
```

**Configuration:**
- All servers point to same MySQL host
- Use same `table-prefix` across all servers
- Ensure network connectivity between servers and MySQL
- Consider read replicas for load balancing

**Example Config (all servers):**
```yaml
player-data-storage:
  type: mysql
  mysql:
    host: mysql.yournetwork.com  # Centralized MySQL server
    port: 3306
    database: posmp
    username: posmp
    password: your_password
    table-prefix: posmp_
```

---

## 📞 Support

### **Getting Help**

If you encounter issues:

1. **Check console logs** - Most errors include helpful messages
2. **Verify MySQL connection** - Test with `mysql` command
3. **Review this guide** - Especially Troubleshooting section
4. **Check GitHub Issues** - Others may have solved your problem
5. **Ask for support** - Include:
   - PoSMP version
   - MySQL version
   - Relevant error logs
   - Configuration (remove password!)

### **Useful Commands**

**Check PoSMP version:**
```
/posmp version
```

**MySQL version:**
```bash
mysql --version
```

**Check MySQL status:**
```bash
# Linux
sudo systemctl status mysql

# Windows (as Administrator)
net start | findstr MySQL
```

---

## 📚 Additional Resources

- **MySQL Documentation:** https://dev.mysql.com/doc/
- **HikariCP (Connection Pool):** https://github.com/brettwooldridge/HikariCP
- **PoSMP GitHub:** https://github.com/TheCodingLawyer/posmp
- **SQL Tutorial:** https://www.w3schools.com/sql/

---

**Last Updated:** October 2, 2025  
**Guide Version:** 1.0  
**PoSMP Version:** 1.3.4+

---

*This guide is maintained by the PoSMP development team. For corrections or suggestions, please open an issue on GitHub.*

