# Configuration Guide

Complete configuration guide for PoSMP.

> **📖 Full Documentation:** For detailed configuration examples, see the [Complete Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#configuration-guide) on GitHub.

---

## 📂 Configuration Files

All configuration files are located in `plugins/PoSMP/`

```
plugins/PoSMP/
├── features.yml           # Master feature control
├── features/              # Individual feature configs
│   ├── home.yml
│   ├── tpa.yml
│   ├── team.yml
│   ├── crystal.yml
│   ├── bounty.yml
│   ├── rtp.yml
│   ├── scoreboard.yml
│   ├── tablist.yml
│   ├── chat.yml
│   ├── sellgui.yml
│   ├── afk.yml
│   └── ... (25+ feature configs)
└── data/                  # Player data storage
```

---

## 🎛️ Master Feature Control

### `features.yml`

**Location:** `plugins/PoSMP/features.yml`

Controls which features are loaded at startup. Disabling features here prevents them from loading entirely (no commands, no events, no conflicts).

```yaml
# Core Features
home:
  enabled: true
  description: "Home management system"

tpa:
  enabled: true
  description: "Teleport request system"

team:
  enabled: true
  description: "Team management"

settings:
  enabled: true
  description: "Player settings GUI"

# Economy & Currency
bounty:
  enabled: true
crystal:
  enabled: true
auction:
  enabled: true
sellgui:
  enabled: true

# Social & Communication
chat:
  enabled: true
marriage:
  enabled: true
afk:
  enabled: true

# Utility Features
rtp:
  enabled: true
stats:
  enabled: true
build:
  enabled: true
tablist:
  enabled: true
scoreboard:
  enabled: true

# Essential Commands
essentials:
  enabled: true  # Set to false to disable ALL essentials commands
  description: "Essential server commands"

# Advanced Features
crates:
  enabled: true
itemvalue:
  enabled: true
veinminer:
  enabled: true
treefeller:
  enabled: true
pvpmanager:
  enabled: true

# Performance Settings
performance:
  parallel-loading: true
  load-timeout: 30
  continue-on-error: true

# Logging
logging:
  verbose-loading: true
  log-feature-actions: true
  log-command-registration: false
```

**Important Notes:**
- Changes require server restart
- Set `essentials: enabled: false` when using EssentialsX or CMI
- Disabled features use zero resources

---

## 🏠 Home Configuration

### `features/home.yml`

```yaml
# Maximum homes per player (default, can be overridden by permissions)
max-homes: 3

# Cooldown between home teleports (seconds)
cooldown: 60

# Teleport delay (seconds, 0 for instant)
teleport-delay: 3

# Cancel teleport on movement
cancel-on-move: true

# Cancel teleport on damage
cancel-on-damage: true

# GUI settings
gui:
  enabled: true
  title: "&6&lYour Homes"
  size: 54

# Cost per home teleport (requires economy)
teleport-cost: 0.0

# Cost to set a home
set-home-cost: 100.0

# Allowed worlds for homes
allowed-worlds:
  - "world"
  - "world_nether"
  - "world_the_end"

# Home name restrictions
name-restrictions:
  min-length: 1
  max-length: 16
  allowed-characters: "a-zA-Z0-9_"
```

---

## 🔄 TPA Configuration

### `features/tpa.yml`

```yaml
# Request timeout (seconds)
request-timeout: 60

# Cooldown between requests (seconds)
cooldown: 120

# Teleport delay (seconds)
teleport-delay: 5

# Cancel teleport on movement
cancel-on-move: true

# Cancel teleport on damage
cancel-on-damage: true

# Prevent teleport during combat
combat-check: true
combat-time: 10  # seconds

# Cost per teleport (requires economy)
teleport-cost: 50.0

# Allow tpahere requests
enable-tpahere: true

# Maximum pending requests per player
max-pending-requests: 5
```

---

## 👥 Team Configuration

### `features/team.yml`

```yaml
# Maximum team size (default, can be overridden by permissions)
max-team-size: 8

# Maximum teams on server
max-teams: 100

# Allow team friendly fire
friendly-fire: false

# Team chat prefix
chat-prefix: "&a[TEAM] "

# Team creation cost (requires economy)
creation-cost: 1000.0

# Team home settings
team-home:
  enabled: true
  cooldown: 300
  teleport-delay: 5

# Team name restrictions
name-restrictions:
  min-length: 3
  max-length: 16
  allowed-characters: "a-zA-Z0-9_"
  blocked-names:
    - "admin"
    - "staff"
    - "server"
```

---

## 💎 Crystal Configuration

### `features/crystal.yml`

```yaml
# Starting balance for new players
starting-balance: 100

# Minimum transfer amount
min-transfer: 1

# Maximum balance
max-balance: 1000000

# AFK crystal earnings
afk-earnings:
  enabled: true
  amount-per-minute: 5
  require-permission: true  # posmp.crystal.earn

# Shop GUI settings
shop:
  enabled: true
  title: "&b&lCrystal Shop"
  items:
    - material: DIAMOND
      name: "&b100 Crystals"
      cost: 1000.0
      crystals: 100
```

---

## 💰 Economy Features Configuration

### Bounty (`features/bounty.yml`)

```yaml
min-bounty: 100.0
max-bounty: 100000.0
expiration-hours: 72
allow-multiple: false
bounty-fee: 0.1  # 10% fee
prevent-self-bounty: true
broadcast-new: true
broadcast-claimed: true
```

### RTP (`features/rtp.yml`)

```yaml
radius:
  min: 1000
  max: 10000
max-attempts: 10
cooldown: 300
cost: 100.0
allowed-worlds:
  - "world"
biomes:
  enabled: true
  discovery-enabled: true
  favorites-limit: 5
```

---

## 📊 Display Configuration

### Scoreboard (`features/scoreboard.yml`)

```yaml
enabled: true
update-interval: 20  # ticks (20 = 1 second)

title: "<gradient:#FF5733:#33FF57>My Server</gradient>"

lines:
  - "&fOnline: &a{online}/{max}"
  - "&fTPS: &a{tps}"
  - ""
  - "&fKills: &c%posmp_stats_kills%"
  - "&fDeaths: &7%posmp_stats_deaths%"
  - ""
  - "&fCrystals: &b%posmp_crystal_amount%"
  - "&fPing: &a{ping}ms"

layout:
  ping-position: "bottom"  # top, bottom, custom

default-enabled: true
```

### TabList (`features/tablist.yml`)

```yaml
enabled: true
update-interval: 20

header: |
  &6&lWelcome to the server!
  &7Online: {online}/{max} | TPS: {tps}

footer: |
  &7Crystals: &b%posmp_crystal_amount%

name-format: "{prefix}&f{player}{suffix}"

tab-plugin-compatible: true
```

---

## 💬 Chat Configuration

### `features/chat.yml`

```yaml
format:
  global: "{prefix}{team_color}[{team_name}] &f{player}&8: &f{message}"
  team: "&a[TEAM] {team_color}{player}&8: &f{message}"
  staff: "&c[STAFF] &f{player}&8: &f{message}"

rules:
  cooldown: 1  # seconds between messages
  blocked-words:
    - "example_bad_word"
  spam-protection:
    enabled: true
    max-messages: 5
    time-window: 10  # seconds

mentions:
  enabled: true
  sound: "BLOCK_NOTE_BLOCK_PLING"
  format: "&e@{player}"
```

---

## 😴 AFK Configuration

### `features/afk.yml`

```yaml
# Auto-AFK timeout (seconds)
auto-afk-timeout: 300

# Kick on AFK (seconds, 0 to disable)
kick-timeout: 600

# Broadcast messages
broadcast:
  enabled: true
  format: "&7{player} is now AFK"
  return-format: "&7{player} is no longer AFK"

# AFK rewards (crystals)
rewards:
  enabled: true
  amount-per-minute: 5
  require-permission: true

# Movement threshold (blocks)
movement-threshold: 1.0
```

---

## 📈 Quick Configuration Tips

### 1. Adjust Home Limits
```yaml
# In home.yml
max-homes: 5  # or use permissions: posmp.home.limit.X
```

### 2. Change Teleport Delays
```yaml
# In tpa.yml or home.yml
teleport-delay: 3  # seconds before teleport
```

### 3. Modify Team Size
```yaml
# In team.yml
max-team-size: 10  # maximum members per team
```

### 4. Configure Economy Costs
```yaml
# In various feature configs
teleport-cost: 100.0
set-home-cost: 500.0
```

### 5. Update Display Intervals
```yaml
# In scoreboard.yml or tablist.yml
update-interval: 40  # slower = better performance
```

---

## 🔄 Reloading Configurations

### After Config Changes

```bash
# Reload most config changes
/posmp reload

# Feature enable/disable requires restart
stop
# Start server again
```

### What Can Be Reloaded
- ✅ Feature settings (delays, cooldowns, costs)
- ✅ Display configurations (scoreboard, tablist)
- ✅ Chat formats
- ✅ Economy settings
- ❌ Feature enable/disable (requires restart)
- ❌ Command registration (requires restart)

---

## 💾 Database Configuration

### `config.yml`

```yaml
database:
  type: "SQLITE"  # SQLITE, MYSQL, MARIADB, POSTGRESQL
  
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

---

## 📖 Related Pages

- [[Features]] - Feature overview
- [[Commands]] - Command reference
- [[Permissions]] - Permission setup
- [[Troubleshooting]] - Common configuration issues

---

**Need more examples?** Check the [Full Configuration Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#configuration-guide) on GitHub!

