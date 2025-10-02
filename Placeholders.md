# Placeholders Guide

Complete placeholder reference for PoSMP.

> **📖 Full Documentation:** For comprehensive placeholder guide with examples, see [placeholders.md](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/placeholders.md) on GitHub.

---

## 🔧 Placeholder Types

PoSMP supports **70+ placeholders** in two formats:

1. **Internal Placeholders** - Use `{placeholder}` format (no PlaceholderAPI needed)
2. **PlaceholderAPI Placeholders** - Use `%posmp_placeholder%` format (requires PlaceholderAPI)

---

## 🌐 Internal Placeholders

Work **without PlaceholderAPI** across all PoSMP features.

### Server Information

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{online}` | Online players | `42` |
| `{max}` | Max players | `100` |
| `{server_name}` | Server name | `CraftBukkit` |
| `{server_version}` | Server version | `1.21.1` |
| `{tps}` | Server TPS | `19.8` |
| `{staffonline}` | Staff online | `3` |
| `{date}` | Current date | `2025-10-02` |
| `{time}` | Current time | `14:30:25` |

### Player Information

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{player}` | Player name | `Steve` |
| `{display_name}` | Display name | `§6Steve` |
| `{world}` | Current world | `world` |
| `{health}` | Current health | `18.5` |
| `{max_health}` | Maximum health | `20.0` |
| `{ping}` | Player ping | `45` |

---

## 🔌 PlaceholderAPI Placeholders

Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed.

### Player Information

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%posmp_name%` | Player name | `Steve` |
| `%posmp_displayname%` | Display name | `§6Steve` |
| `%posmp_world%` | Current world | `world` |
| `%posmp_health%` | Current health | `18.5` |
| `%posmp_max_health%` | Max health | `20.0` |
| `%posmp_ping%` | Player ping | `45` |

### Team System

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%posmp_team_name%` | Team name | `Builders` |
| `%posmp_team_color%` | Team color code | `§a` |
| `%posmp_team_member_count%` | Team members | `5` |

### Statistics

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%posmp_stats_kills%` | Kill count | `127` |
| `%posmp_stats_deaths%` | Death count | `43` |
| `%posmp_stats_kdr%` | K/D ratio | `2.95` |
| `%posmp_stats_playtime%` | Playtime | `5h 30m` |
| `%posmp_stats_playtime_raw%` | Playtime (seconds) | `19800` |
| `%posmp_stats_playtime_formatted%` | Formatted playtime | `5 hours 30 minutes` |

### Crystal System

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%posmp_crystal_amount%` | Crystal balance | `1250` |

### AFK System

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%posmp_afk%` | AFK status | `true`/`false` |
| `%posmp_afk_time%` | AFK time | `5m 30s` |

---

## 📝 Usage Examples

### Scoreboard Configuration

```yaml
# In scoreboard.yml
title: "&6&l{player}'s Stats"
lines:
  - "&fOnline: &a{online}/{max}"
  - "&fTPS: &a{tps}"
  - ""
  - "&fKills: &a%posmp_stats_kills%"
  - "&fDeaths: &c%posmp_stats_deaths%"
  - "&fK/D Ratio: &e%posmp_stats_kdr%"
  - ""
  - "&fCrystals: &b%posmp_crystal_amount%"
  - "&fTeam: &d%posmp_team_name%"
```

### TabList Configuration

```yaml
# In tablist.yml
header: |
  &6&lWelcome to the server!
  &7There are {online}/{max} players online
  &7Current TPS: {tps}

footer: |
  &7Your stats: &a%posmp_stats_kills% kills &c%posmp_stats_deaths% deaths
  &7Crystals: &b%posmp_crystal_amount%
```

### Chat Format

```yaml
# In chat.yml
format:
  global: "{prefix}{team_color}[{team_name}] &f{player} &8» &f{message}"
  team: "&a[TEAM] {team_color}{player} &8» &f{message}"
```

### Welcome Messages

```yaml
messages:
  first-join: |
    &6&lWelcome to the server, {player}!
    &7You have &b%posmp_crystal_amount% &7crystals to start with.
  join: "&e{player} &7joined the game! &8(&a{online}/{max}&8)"
  leave: "&e{player} &7left the game! &8(&c{online}/{max}&8)"
```

---

## 🧪 Testing Placeholders

### Verify PlaceholderAPI

```bash
# Check if PlaceholderAPI is installed
/plugins

# List registered expansions
/papi list
# Should show 'posmp' in the list

# Test a placeholder
/papi parse me %posmp_name%
# Should show your name, not the placeholder text

# Test server info
/papi parse me Server: %posmp_server_name% with %posmp_online_players% players
```

### Test in Scoreboard

Add a test line to `scoreboard.yml`:
```yaml
lines:
  - "&fTest: %posmp_name%"  # Should show your name
```

Then reload:
```bash
/posmp reload
```

---

## 🎨 Color Support

Placeholders support all Minecraft color codes:

### Standard Colors
- `&a` - Green
- `&c` - Red
- `&6` - Gold
- `&b` - Aqua
- `&e` - Yellow

### Hex Colors (1.16+)
```yaml
title: "&#FF5733Welcome"
# Or use gradient format
title: "<gradient:#FF5733:#33FF57>Welcome</gradient>"
```

---

## 🔍 Troubleshooting Placeholders

### Placeholder Shows as Text

**Problem:** `%posmp_stats_kills%` displays literally

**Solutions:**
1. Install PlaceholderAPI
2. Check if PoSMP is registered: `/papi list`
3. Ensure feature is enabled
4. Reload: `/papi reload` and `/posmp reload`

### Internal Placeholders Not Working

**Problem:** `{player}` shows as literal text

**Solutions:**
1. Verify feature supports internal placeholders
2. Check placeholder syntax (curly braces vs percent signs)
3. Ensure PoSMP is fully loaded

### Feature-Specific Placeholders Empty

**Problem:** `%posmp_team_name%` returns empty

**Solutions:**
1. Verify player is in a team
2. Check if Team feature is enabled
3. Ensure player has required permissions

---

## 📊 Placeholder Categories

| Category | Count | Example |
|----------|-------|---------|
| Internal Server | 8 | `{online}`, `{tps}`, `{date}` |
| Internal Player | 6 | `{player}`, `{health}`, `{ping}` |
| PlaceholderAPI Basic | 8 | `%posmp_name%`, `%posmp_world%` |
| Team System | 3 | `%posmp_team_name%` |
| Statistics | 6 | `%posmp_stats_kills%`, `%posmp_stats_kdr%` |
| Crystal System | 1 | `%posmp_crystal_amount%` |
| AFK System | 2 | `%posmp_afk%`, `%posmp_afk_time%` |
| **Total** | **70+** | **All features covered** |

---

## 💡 Tips

### Most Commonly Used

- `{player}` / `%posmp_name%` - Player name
- `{online}` - Online player count
- `%posmp_stats_kills%` - Kill count
- `%posmp_crystal_amount%` - Crystal balance
- `%posmp_team_name%` - Team name
- `{tps}` - Server performance

### Performance Considerations

- Placeholder refresh rates vary
- Database placeholders may have slight delays
- Reduce placeholder usage if experiencing lag
- Increase update intervals in configs

### Combining with Other Plugins

```yaml
# PoSMP + Vault + LuckPerms
scoreboard:
  lines:
    - "&fBalance: &a%vault_eco_balance_formatted%"
    - "&fCrystals: &b%posmp_crystal_amount%"
    - "&fRank: &e%luckperms_primary_group_name%"
    - "&fKills: &c%posmp_stats_kills%"
```

---

## 📖 Related Pages

- [[Configuration]] - Use placeholders in configs
- [[Features]] - Feature-specific placeholders
- [[Troubleshooting]] - Fix placeholder issues

---

**Need more placeholder examples?** Check the [Full Placeholders Guide](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/placeholders.md) on GitHub!

