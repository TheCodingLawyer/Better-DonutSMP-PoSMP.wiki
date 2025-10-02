# Quick Start Guide

Get up and running with PoSMP in minutes!

---

## 🎯 For Server Administrators

### First Commands to Try

After [[Installation]], verify everything works:

```bash
# Check PoSMP status
/posmp version

# View all features
/posmp features

# List all commands
/posmp commands

# Reload configurations
/posmp reload
```

### Basic Setup

**1. Set Up Permissions**

Grant players basic permissions:
```yaml
# Using LuckPerms example
/lp group default permission set posmp.use true
/lp group default permission set posmp.home true
/lp group default permission set posmp.tpa true
/lp group default permission set posmp.team true
```

See [[Permissions]] for complete permission list.

**2. Configure Features**

Edit feature configurations in `plugins/PoSMP/features/`:
- `home.yml` - Adjust home limits, cooldowns
- `tpa.yml` - Configure teleport delays
- `team.yml` - Set team size limits
- `crystal.yml` - Configure crystal economy

**3. Test Features**

```bash
# Try setting a home
/sethome base

# Teleport to home
/home base

# Create a team
/team create MyTeam

# Check crystal balance
/crystals balance
```

---

## 👤 For Players

### Essential Commands

**Home System:**
```bash
/sethome <name>     # Set a home at your location
/home <name>        # Teleport to your home
/homes              # List all your homes
/delhome <name>     # Delete a home
```

**Teleport Requests:**
```bash
/tpa <player>       # Request to teleport to a player
/tpaccept           # Accept a teleport request
/tpadeny            # Deny a teleport request
```

**Team System:**
```bash
/team create <name> # Create a team
/team invite <player> # Invite player to your team
/team join <team>   # Join a team (with invite)
/team chat          # Toggle team chat
/team home          # Teleport to team home
```

**Crystal Currency:**
```bash
/crystals balance   # Check your crystal balance
/crystals pay <player> <amount> # Send crystals
/crystals top       # View top balances
/crystals shop      # Open crystal shop
```

**Random Teleport:**
```bash
/rtp                # Teleport to random location
/rtp biomes         # Choose specific biome
/rtp favorite <biome> # Favorite a biome
```

**Statistics:**
```bash
/stats              # View your statistics
/stats <player>     # View another player's stats
/leaderboard        # View server leaderboards
```

**Settings:**
```bash
/settings           # Open settings GUI
```

---

## 🏠 Home System - Quick Guide

### Setting Homes

```bash
# Set your first home
/sethome home

# Set home at specific location
/sethome base

# Set home with descriptive name
/sethome farm
```

### Home Limits

- Default: 3 homes per player
- Can be increased with permissions: `posmp.home.limit.X`
- Example: `posmp.home.limit.5` = 5 homes

### Using Homes

```bash
# Teleport to home
/home home

# List all homes
/homes

# Delete a home
/delhome oldbase
```

---

## 🔄 Teleport Requests - Quick Guide

### Sending Requests

```bash
# Request to teleport TO a player
/tpa PlayerName

# Request a player to teleport TO YOU
/tpahere PlayerName
```

### Receiving Requests

```bash
# Accept the request
/tpaccept

# Deny the request
/tpadeny

# Accept from specific player
/tpaccept PlayerName
```

### Tips
- Requests expire after 60 seconds (configurable)
- Teleport has a 5-second delay (configurable)
- Movement cancels teleport
- Combat prevents teleporting

---

## 👥 Team System - Quick Guide

### Creating Teams

```bash
# Create a team
/team create Builders

# Invite players
/team invite Steve
/team invite Alex
```

### Managing Teams

```bash
# Set team home
/team sethome

# Teleport to team home
/team home

# Use team chat
/team chat
# Type message (only team sees it)

# Leave team
/team leave

# Kick member (leader only)
/team kick PlayerName
```

---

## 💎 Crystal System - Quick Guide

### What are Crystals?

Crystals are PoSMP's built-in currency system:
- Start with 100 crystals
- Earn by being active
- Spend in crystal shop
- Trade with players

### Basic Commands

```bash
# Check balance
/crystals balance

# Send to player
/crystals pay Steve 100

# View top balances
/crystals top

# Open shop
/crystals shop
```

---

## 🎲 Random Teleport - Quick Guide

### Basic Usage

```bash
# Random teleport
/rtp

# Or use main command
/rtp random
```

### Biome Selection

```bash
# Open biome menu
/rtp biomes

# Click discovered biomes to teleport there
```

### Biome Discovery

- Automatically discover biomes when you teleport to them
- Rare biomes are harder to find
- Favorite your preferred biomes for quick access

---

## ⚙️ Settings GUI - Quick Guide

Open personalization menu:

```bash
/settings
```

Configure:
- Feature toggles
- Privacy settings
- Notification preferences
- Display options

---

## 📊 Statistics - Quick Guide

### View Stats

```bash
# Your stats
/stats

# Another player's stats
/stats PlayerName
```

### Leaderboards

```bash
# All leaderboards
/leaderboard

# Specific category
/leaderboard kills
/leaderboard playtime
/leaderboard crystals
```

---

## 🎯 Admin Quick Commands

Essential admin commands (require permissions):

```bash
# View all features
/posmp features

# Reload configs
/posmp reload

# Check version
/posmp version

# Give crystals (admin)
/crystals give <player> <amount>

# Manage teams (admin)
/team admin <subcommand>
```

### PoSMP Essentials Commands

All prefixed with `/p` to avoid conflicts:

```bash
/pgamemode <mode>   # Change gamemode
/pfly               # Toggle flight
/pgod               # Toggle god mode
/pheal              # Heal player
/ptp <player>       # Teleport to player
```

See [[Commands]] for complete command list.

---

## 🔧 Quick Configuration Tips

### Adjust Home Limits

Edit `plugins/PoSMP/features/home.yml`:
```yaml
max-homes: 3  # Change to desired limit
```

### Change Teleport Delays

Edit `plugins/PoSMP/features/tpa.yml`:
```yaml
teleport-delay: 5  # Seconds before teleport
```

### Modify Team Size

Edit `plugins/PoSMP/features/team.yml`:
```yaml
max-team-size: 8  # Maximum members per team
```

---

## 🐛 Quick Troubleshooting

**Economy not working?**
- Ensure Vault + economy plugin installed
- Restart server (don't reload)

**Commands not showing?**
- Check permissions
- Verify feature is enabled in `features.yml`

**Conflicts with EssentialsX?**
- Set `essentials: enabled: false` in `features.yml`
- Restart server

See [[Troubleshooting]] for more help.

---

## ✨ Next Steps

Now that you know the basics:

- **[[Features]]** - Explore all 25+ features in detail
- **[[Commands]]** - Complete command reference
- **[[Configuration]]** - Customize PoSMP to your needs
- **[[Permissions]]** - Set up permission groups

---

**Happy playing!** 🎮

