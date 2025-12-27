# Features Overview

PoSMP includes **25+ integrated features** organized into 6 categories. This page provides a complete overview of all available features.

---

## Core Features

### Home System
Set multiple homes with customizable limits and teleportation.

**Key Features:**
- Multiple homes per player (default: 3, configurable)
- GUI-based home management
- Teleport delays and cooldowns
- Permission-based home limits (`posmp.home.limit.X`)
- Home sharing capabilities
- Team homes

**Commands:**
- `/home <name>` - Teleport to home
- `/sethome <name>` - Set a home
- `/delhome <name>` - Delete a home
- `/homes` - List all homes

**Configuration:** `features/home.yml`

---

### TPA (Teleport Request)
Send and receive teleport requests between players.

**Key Features:**
- Send teleport requests to other players
- Accept/deny system with timeouts
- `/tpahere` for reverse requests
- Configurable delays and cooldowns
- Combat tag prevention
- Movement cancellation option

**Commands:**
- `/tpa <player>` - Request to teleport to player
- `/tpahere <player>` - Request player teleport to you
- `/tpaccept [player]` - Accept request
- `/tpadeny [player]` - Deny request

**Configuration:** `features/tpa.yml`

---

### Team System
Create and manage player teams with collaboration features.

**Key Features:**
- Create teams with customizable size limits
- Team chat channel
- Team homes
- Team invitations and management
- Leader promotion system
- Configurable team names

**Commands:**
- `/team create <name>` - Create team
- `/team invite <player>` - Invite player
- `/team join <team>` - Join team
- `/team leave` - Leave team
- `/team chat` - Toggle team chat
- `/team home` - Teleport to team home

**Configuration:** `features/team.yml`

---

### Settings GUI
Player preference management through intuitive interface.

**Key Features:**
- Toggle features on/off per player
- Privacy settings
- Notification preferences
- Beautiful GUI interface
- Per-player customization

**Commands:**
- `/settings` - Open settings GUI

**Configuration:** `features/settings.yml`

---

## Economy & Currency

### Crystal Currency
Custom currency system integrated throughout the plugin.

**Key Features:**
- Custom currency (Crystals 💎)
- Player-to-player transactions
- Crystal shop GUI
- AFK earnings (configurable)
- Top balances leaderboard
- Admin management commands

**Commands:**
- `/crystals balance` - View balance
- `/crystals pay <player> <amount>` - Send crystals
- `/crystals top` - Top balances
- `/crystals shop` - Open shop

**Configuration:** `features/crystal.yml`

---

### Bounty System
Place bounties on players with automatic rewards.

**Key Features:**
- Place bounties on players
- Automatic rewards on kill
- Bounty leaderboards
- Configurable minimum/maximum amounts
- Economy integration
- Expiration system

**Commands:**
- `/bounty place <player> <amount>` - Place bounty
- `/bounty list` - List active bounties
- `/bounty remove <player>` - Remove your bounty

**Configuration:** `features/bounty.yml`

---

### Auction House
Player-to-player item marketplace with bidding.

**Key Features:**
- List items for sale
- Bidding system
- Configurable listing fees
- Item categories
- Search and filter
- Auto-expiration

**Commands:**
- `/auction` - Open auction house
- `/auction list` - Your auctions
- `/auction bid <id> <amount>` - Bid on item

**Configuration:** `features/auction.yml`

---

### SellGUI
Sell items from inventory through GUI.

**Key Features:**
- GUI-based selling
- Item value calculation
- Sell by category
- Quick sell options
- Economy integration
- Configurable prices

**Commands:**
- `/sell [hand|all|category]` - Sell items
- `/sellgui` - Open sell GUI

**Configuration:** `features/sellgui.yml`

---

### Item Value System
Automatic item price calculation and management.

**Key Features:**
- Automatic pricing
- Configurable item values
- Economy integration
- Admin price management
- Custom item support

**Configuration:** `features/itemvalue.yml`

---

## Social & Communication

### Enhanced Chat System
Advanced chat formatting with multiple channels.

**Key Features:**
- Custom chat formats
- Team chat channels
- Staff chat
- Chat colors and formatting
- Mention system (@player)
- Chat filter/rules
- PlaceholderAPI integration

**Configuration:** `features/chat.yml`

---

### Marriage System
Marry other players with benefits and interactions.

**Key Features:**
- Propose and marry players
- Marriage benefits (teleport to partner)
- Marriage chat channel
- Divorce system
- Marriage status display
- Anniversary tracking

**Commands:**
- `/marry propose <player>` - Propose
- `/marry accept` - Accept proposal
- `/marry tp` - Teleport to partner
- `/divorce` - End marriage

**Configuration:** `features/marriage.yml`

---

### AFK System
Automatic AFK detection and management.

**Key Features:**
- Automatic AFK detection
- Configurable timeout
- AFK broadcast messages
- Kick on AFK (optional)
- AFK rewards (crystals)
- Staff visibility options

**Commands:**
- `/afk` - Toggle AFK status

**Configuration:** `features/afk.yml`

---

## Utility Features

### Random Teleport (RTP)
Random location teleportation with biome system.

**Key Features:**
- Random location teleportation
- Biome-specific teleports
- Biome discovery system
- Favorite biomes
- Configurable radius and restrictions
- Cooldown system
- Safe location detection
- Economy integration

**Commands:**
- `/rtp` - Random teleport
- `/rtp random` - Random teleport
- `/rtp biomes` - Biome selector
- `/rtp favorite <biome>` - Favorite biome

**Configuration:** `features/rtp.yml`

---

### Statistics Tracking
Comprehensive player statistics system.

**Key Features:**
- Track kills, deaths, playtime, and more
- Leaderboards by category
- K/D ratio calculation
- Playtime tracking
- GUI display
- PlaceholderAPI support

**Commands:**
- `/stats [player]` - View statistics
- `/leaderboard [category]` - View leaderboards

**Configuration:** `features/stats.yml`

---

### Build Gallery
Showcase player builds with rating system.

**Key Features:**
- Showcase player builds
- Build rating system
- Categories
- Build browsing
- Location markers
- Comments and reviews

**Commands:**
- `/build gallery` - Browse builds
- `/createbuild <name>` - Create showcase
- `/build rate <build> <rating>` - Rate build

**Configuration:** `features/build.yml`

---

### Scoreboard
Customizable sidebar with real-time information.

**Key Features:**
- Customizable sidebar
- Real-time updates
- PlaceholderAPI support
- Gradient titles
- Animated content
- Per-player toggle
- Configurable layout

**Commands:**
- `/scoreboard toggle` - Toggle scoreboard
- `/scoreboard on/off` - Enable/disable

**Configuration:** `features/scoreboard.yml`

---

### TabList
Custom player list display.

**Key Features:**
- Custom player list
- TAB plugin compatible
- Header and footer
- Animations
- Sorting options
- PlaceholderAPI support

**Commands:**
- `/tablist toggle` - Toggle tablist

**Configuration:** `features/tablist.yml`

---

## Essential Commands

### PoSMP Essentials
46+ admin commands prefixed with `/p` to avoid conflicts.

**Admin Commands:**
- `/pgamemode` - Change gamemode
- `/pfly` - Toggle flight
- `/pgod` - Toggle god mode
- `/pvanish` - Toggle vanish
- `/ptp` - Teleport commands
- `/pheal` - Heal players
- `/pfeed` - Feed players

**World Commands:**
- `/ptime` - Change time
- `/pweather` - Change weather
- `/pspawn` - Spawn teleport

**Utility Commands:**
- `/pinvsee` - View inventory
- `/penderchest` - View enderchest
- `/pworkbench` - Open crafting
- `/prepair` - Repair items

See [[Commands]] for complete list.

**Configuration:** `features/essentials.yml`

---

## Advanced Features

### Crates System
Customizable crate rewards system.

**Key Features:**
- Customizable crate rewards
- Physical and virtual keys
- Animated opening
- Multiple crate types
- Rarity system
- Key management

**Commands:**
- `/crates create <name>` - Create crate
- `/crates editor <name>` - Edit crate
- `/crates keygive <player> <crate>` - Give key

**Configuration:** `features/crates.yml`

---

### VeinMiner
Mine entire ore veins at once.

**Key Features:**
- Mine entire ore veins
- Configurable ore types
- Durability consumption
- Permission-based
- Toggle on/off

**Commands:**
- `/veinminer toggle` - Toggle feature

**Configuration:** `features/veinminer.yml`

---

### TreeFeller
Chop entire trees with one break.

**Key Features:**
- Chop entire trees
- Automatic leaf decay
- Tool durability consumption
- Configurable tree types
- Toggle on/off

**Commands:**
- `/treefeller toggle` - Toggle feature

**Configuration:** `features/treefeller.yml`

---

### PvP Manager
Combat tagging and PvP toggle system.

**Key Features:**
- PvP toggle system
- Combat tagging
- Keep inventory setting
- Cooldown system
- Combat restrictions

**Configuration:** `features/pvpmanager.yml`

---

### EnderChest Manager
Admin enderchest viewing and management.

**Key Features:**
- View player enderchests
- Admin management
- Backup system

**Commands:**
- `/penderchest <player>` - View enderchest

---

## Developer Features

### Skript Addon (NEW in v1.4.0)

Full integration with Skript plugin for custom scripting without Java knowledge.

**Key Features:**
- Custom event for team creation
- Expressions for player teams and crystals
- Effect to create teams programmatically
- Condition to check team membership
- Optional dependency (gracefully disabled if not present)
- Server owners can customize PoSMP without coding

**Requires:** Skript 2.9.5+ (optional)

**Available Syntax:**

Events:
- `on posmp team create` - Fires when team is created

Expressions:
- `%player%'s posmp team` - Get player's team name (text)
- `%player%'s crystals` - Get/modify player's crystal balance (number)

Effects:
- `create posmp team named %string% for %player%` - Create a team

Conditions:
- `%player% is in a posmp team` - Check if player has team
- `%player% is not in a posmp team` - Check if player has no team

**Example Script:**
```
on posmp team create:
    broadcast "%player% created team %event-text%!"
    add 1000 to player's crystals
    give diamond to player
    send "&6Welcome to team management!" to player
```

**Script Location:** `plugins/Skript/scripts/`

**Reload Command:** `/sk reload scriptname`

---

## Feature Summary

| Category | Feature Count | Status |
|----------|--------------|--------|
| Core | 4 | Active |
| Economy | 5 | Active |
| Social | 3 | Active |
| Utility | 5 | Active |
| Essentials | 46+ commands | Active |
| Advanced | 5 | Active |
| Developer | 1 | Active (v1.4.0+) |
| **Total** | **25+ Features** | **Ready** |

---

## Feature Control

All features can be enabled/disabled in `features.yml`:

```yaml
# Core Features
home:
  enabled: true
tpa:
  enabled: true
team:
  enabled: true

# And so on...
```

See [[Configuration#Master Feature Control]] for details.

---

## Feature Configuration

Each feature has its own configuration file in `plugins/PoSMP/features/`:

- Individual feature settings
- Commands can be disabled per feature
- Permissions can be customized
- Messages can be modified

See [[Configuration]] for detailed guides.

---

## Coming Soon

Features in development:
- Multi-language support (10 languages)
- Additional economy features
- More social interactions

---

**Need help with a specific feature?** Check out:
- [[Commands]] - Complete command reference
- [[Configuration]] - Configuration guides
- [[Troubleshooting]] - Common issues

---

**Ready to configure?** Head to [[Configuration]] to customize your features!

