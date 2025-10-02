# Advanced Features

Advanced configuration and features for PoSMP.

> **📖 Full Documentation:** For complete advanced features guide, see the [Complete Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#advanced-features) on GitHub.

---

## 🎯 Features GUI

Manage all features through a beautiful GUI interface.

### Usage

```bash
/posmp features
```

### Features

- **View all features** with status indicators
- **Toggle features** with one click
- **Runtime changes** - no restart needed for most features
- **Smart command management** - commands auto-register/unregister
- **Auto-save** to configuration

### How It Works

1. Open GUI with `/posmp features`
2. Click any feature to toggle enabled/disabled
3. Green = Enabled, Red = Disabled
4. Changes save automatically to `features.yml`
5. Most features apply immediately (some require restart)

---

## 🔧 Command System

**Three Levels of Control:**

### Level 1: Master Control (features.yml)

Prevent feature from loading entirely:
```yaml
essentials:
  enabled: false  # Feature never loads, no commands
```

### Level 2: Feature Control (feature.yml)

Disable feature but keep file:
```yaml
enabled: false  # Feature loads but disabled
```

### Level 3: Individual Commands

Disable specific commands per feature:
```yaml
commands:
  gamemode:
    enabled: false  # Only this command disabled
```

---

## 🔌 Plugin Compatibility

### EssentialsX / CMI Compatibility

**Method 1: Disable PoSMP Essentials (Recommended)**

```yaml
# In features.yml
essentials:
  enabled: false  # Prevents ALL PoSMP essentials commands
```

Then restart server. PoSMP's other features work alongside EssentialsX/CMI!

**Method 2: Keep Both (Use Prefixes)**

Leave PoSMP essentials enabled:
- PoSMP commands: `/pgamemode`, `/pfly`, `/pheal`
- EssentialsX commands: `/gamemode`, `/fly`, `/heal`

No conflicts!

### Other Plugin Compatibility

**TAB Plugin:**
```yaml
# In tablist.yml
tab-plugin-compatible: true  # Enable compatibility mode
```

**PlaceholderAPI:**
- Install PlaceholderAPI
- PoSMP automatically registers 70+ placeholders
- No configuration needed

**LuckPerms:**
- Full permission integration
- Use PoSMP permission nodes
- Works out of the box

**Multiverse-Core:**
- Full multi-world support
- Configure per-world in feature configs

---

## ⚡ Performance Optimization

### Async Operations

PoSMP uses async processing for:
- Database queries
- File I/O operations
- World scanning (RTP)
- Statistics calculation

### Caching

Optimized caching for:
- Player data
- Configuration files
- Placeholder results
- Team information

### Configuration

```yaml
# In features.yml
performance:
  parallel-loading: true    # Load features in parallel
  load-timeout: 30          # Timeout per feature
  continue-on-error: true   # Don't stop on single feature failure
```

### Optimization Tips

**1. Disable Unused Features**
```yaml
# In features.yml - disable what you don't use
feature-name:
  enabled: false
```

**2. Increase Update Intervals**
```yaml
# In scoreboard.yml or tablist.yml
update-interval: 40  # Instead of 20 (slower = less CPU)
```

**3. Reduce Placeholder Usage**
- Remove unnecessary placeholders from scoreboard
- Limit placeholders in tablist
- Simplify chat formats

**4. Use MySQL for Large Servers**
```yaml
# In config.yml
database:
  type: "MYSQL"  # Better performance than SQLite for 100+ players
```

---

## 💾 Data Storage

### Database Support

**Supported:**
- **SQLite** (default, no setup required)
- **MySQL** (recommended for large servers)
- **MariaDB**
- **PostgreSQL**

### Configuration

```yaml
# In config.yml
database:
  type: "MYSQL"  # Change type
  
  # MySQL/MariaDB/PostgreSQL settings
  host: "localhost"
  port: 3306
  database: "posmp"
  username: "root"
  password: "password"
  
  # Connection pool settings
  pool:
    maximum-pool-size: 10
    minimum-idle: 5
    connection-timeout: 30000
```

### When to Use MySQL

- **100+ players** online
- **Heavy economy usage**
- **Large team counts**
- **Multiple servers** (shared database)

---

## 🔄 Backup System

### Automatic Backups

PoSMP automatically backs up:
- Player data (daily)
- Configuration files (on change)
- Database (if configured)

### Manual Backup

```bash
# Stop server
stop

# Copy entire PoSMP folder
# Windows:
xcopy /E /I plugins\PoSMP backup\PoSMP

# Linux:
cp -r plugins/PoSMP backup/PoSMP

# Start server
```

### What to Backup

**Essential:**
- `plugins/PoSMP/data/` - Player data
- `plugins/PoSMP/features.yml` - Feature configuration
- `plugins/PoSMP/features/` - All feature configs

**Optional:**
- Database dump (if using MySQL)
- Plugin JAR file

### Backup Schedule

**Recommended:**
- **Daily:** Player data
- **Weekly:** Full plugin folder
- **Before updates:** Complete backup
- **After major changes:** Configuration backup

---

## 🔐 Security Best Practices

### Permission Security

```yaml
# Use specific permissions, not wildcards
permissions:
  - posmp.home
  - posmp.tpa
# NOT: posmp.*  (too broad)
```

### Database Security

```yaml
# Use strong passwords
database:
  username: "posmp_user"  # Not 'root'
  password: "St3ong!P@ssw0rd"  # Not 'password'
```

### Command Security

```yaml
# Disable powerful commands if not needed
essentials:
  enabled: false  # If using another plugin
```

---

## 📊 Monitoring & Debugging

### Enable Debug Logging

```yaml
# In features.yml
logging:
  verbose-loading: true           # Detailed startup logs
  log-feature-actions: true       # Feature enable/disable logs
  log-command-registration: true  # Command registration logs
```

### Monitor Performance

```bash
# Check server performance
/posmp version  # Shows plugin info

# If using essentials commands
/pgc  # Server stats (TPS, memory, etc.)
```

### Common Monitoring Points

- **TPS** - Should stay above 19
- **Memory** - Watch for gradual increases (memory leaks)
- **Database** - Check query times in console
- **Player count** - Adjust config for your player base

---

## 🌐 Multi-Server Setup

### Shared Database

Use MySQL to share data across multiple servers:

```yaml
# Same config on all servers
database:
  type: "MYSQL"
  host: "shared-db.example.com"
  database: "posmp_network"
  username: "posmp_user"
  password: "secure_password"
```

**Shared Data:**
- Player statistics
- Crystal balances
- Team information
- Bounties

**Server-Specific:**
- Homes (can be shared if desired)
- Feature configurations

### Load Balancing

**Considerations:**
- Database connection pooling
- Async operations help with load
- Monitor database performance
- Consider Redis for caching (future feature)

---

## 🔧 Advanced Configuration Examples

### Custom Economy Integration

```yaml
# Adjust costs globally
home:
  teleport-cost: 100.0
  set-home-cost: 500.0
  
tpa:
  teleport-cost: 50.0
  
rtp:
  cost: 150.0
```

### Multi-World Configuration

```yaml
# In home.yml
allowed-worlds:
  - "world"
  - "world_nether"
  - "world_the_end"
  - "custom_world"
  
# In rtp.yml
allowed-worlds:
  - "world"  # Only overworld for RTP
```

### Custom Team Setup

```yaml
# In team.yml
max-team-size: 12        # Larger teams
max-teams: 50            # Fewer total teams
creation-cost: 5000.0    # Higher cost
friendly-fire: true      # Allow PvP in teams
```

---

## 🚀 Scaling for Large Servers

### Recommended Settings (500+ Players)

```yaml
# Use MySQL
database:
  type: "MYSQL"
  pool:
    maximum-pool-size: 20  # More connections
    minimum-idle: 10

# Reduce update frequency
scoreboard:
  update-interval: 60  # Update every 3 seconds

tablist:
  update-interval: 60

# Optimize features
performance:
  parallel-loading: true
  load-timeout: 60  # Longer timeout
```

### Performance Checklist

- ✅ MySQL instead of SQLite
- ✅ Increased update intervals
- ✅ Disabled unused features
- ✅ Optimized database connection pool
- ✅ Regular server restarts
- ✅ Monitor memory usage
- ✅ Keep plugin updated

---

## 📖 Related Pages

- [[Configuration]] - Basic configuration
- [[Features]] - Feature overview
- [[Troubleshooting]] - Common issues
- [[FAQ]] - Frequently asked questions

---

**Need more advanced configuration help?** Check the [Full Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#advanced-features) on GitHub!

