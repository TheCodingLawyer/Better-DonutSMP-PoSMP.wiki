# Permissions Reference

Complete permission reference for PoSMP.

> **📖 Full Documentation:** For the most comprehensive permission list with examples, see the [Complete Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#permissions-reference) on GitHub.

---

## 🔐 Permission Hierarchy

```
posmp.*                          # All permissions (op)
├─ posmp.admin                   # All administrative functions
├─ posmp.staff                   # Staff commands
├─ posmp.use                     # Basic plugin usage
└─ posmp.reload                  # Reload configurations
```

---

## 🎯 Core Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `posmp.*` | All permissions | op |
| `posmp.admin` | All admin functions | op |
| `posmp.staff` | Staff commands | op |
| `posmp.use` | Basic plugin usage | true |
| `posmp.reload` | Reload plugin | op |
| `posmp.debug` | Debug commands | op |

---

## 🏠 Home Permissions

| Permission | Description |
|------------|-------------|
| `posmp.home` | Use home system |
| `posmp.home.set` | Set homes |
| `posmp.home.delete` | Delete homes |
| `posmp.home.list` | List homes |
| `posmp.home.limit.X` | Allow X homes (e.g., `posmp.home.limit.5`) |
| `posmp.home.bypass.cooldown` | Bypass cooldown |
| `posmp.home.bypass.delay` | Bypass teleport delay |
| `posmp.home.bypass.distance` | Bypass distance limit |

**Examples:**
- `posmp.home.limit.3` - 3 homes
- `posmp.home.limit.5` - 5 homes
- `posmp.home.limit.10` - 10 homes
- `posmp.home.limit.999` - Unlimited homes

---

## 🔄 TPA Permissions

| Permission | Description |
|------------|-------------|
| `posmp.tpa` | Use TPA system |
| `posmp.tpa.send` | Send requests |
| `posmp.tpa.accept` | Accept requests |
| `posmp.tpa.deny` | Deny requests |
| `posmp.tpa.cancel` | Cancel requests |
| `posmp.tpa.force` | Force teleport (admin) |
| `posmp.tpa.bypass.delay` | Bypass delay |
| `posmp.tpa.bypass.cooldown` | Bypass cooldown |

---

## 👥 Team Permissions

| Permission | Description |
|------------|-------------|
| `posmp.team` | Use team system |
| `posmp.team.create` | Create teams |
| `posmp.team.delete` | Delete teams |
| `posmp.team.invite` | Invite players |
| `posmp.team.kick` | Kick members |
| `posmp.team.setleader` | Set leader |
| `posmp.team.sethome` | Set team home |
| `posmp.team.chat` | Use team chat |
| `posmp.team.join` | Join team |
| `posmp.team.leave` | Leave team |
| `posmp.team.admin` | Admin commands |
| `posmp.team.limit.X` | Allow X members |

---

## 💎 Crystal Permissions

| Permission | Description |
|------------|-------------|
| `posmp.crystal.use` | Use crystal system |
| `posmp.crystal.balance` | View balance |
| `posmp.crystal.pay` | Pay crystals |
| `posmp.crystal.top` | View top balances |
| `posmp.crystal.set` | Set balance (admin) |
| `posmp.crystal.give` | Give crystals (admin) |
| `posmp.crystal.take` | Take crystals (admin) |
| `posmp.crystal.reset` | Reset balance (admin) |
| `posmp.crystal.earn` | Earn while AFK |
| `posmp.crystal.admin` | All admin functions |

---

## 💰 Economy Feature Permissions

### Bounty
| Permission | Description |
|------------|-------------|
| `posmp.bounty` | Use bounty system |
| `posmp.bounty.place` | Place bounties |
| `posmp.bounty.claim` | Claim bounties |
| `posmp.bounty.list` | View bounties |
| `posmp.bounty.cancel` | Cancel own bounties |
| `posmp.bounty.admin` | Admin functions |

### Auction
| Permission | Description |
|------------|-------------|
| `posmp.auction` | Use auction house |
| `posmp.auction.list` | List items |
| `posmp.auction.bid` | Bid on items |
| `posmp.auction.admin` | Admin functions |

### Sell
| Permission | Description |
|------------|-------------|
| `posmp.sell` | Sell items |
| `posmp.sellgui` | Use sell GUI |
| `posmp.sell.admin` | Admin functions |

---

## 🛠️ Utility Permissions

### RTP
| Permission | Description |
|------------|-------------|
| `posmp.rtp` | Use RTP |
| `posmp.rtp.bypass.cooldown` | Bypass cooldown |
| `posmp.rtp.others` | Teleport others |
| `posmp.rtp.bypass.cost` | Bypass economy cost |
| `posmp.rtp.admin` | Admin commands |

### Stats
| Permission | Description |
|------------|-------------|
| `posmp.stats.view` | View own stats |
| `posmp.stats.view.others` | View other stats |
| `posmp.stats.leaderboard` | View leaderboards |
| `posmp.stats.reset` | Reset stats (admin) |
| `posmp.stats.admin` | Admin functions |

### Build
| Permission | Description |
|------------|-------------|
| `posmp.build` | View builds |
| `posmp.build.create` | Create builds |
| `posmp.build.rate` | Rate builds |
| `posmp.build.admin` | Admin functions |

---

## 👥 Social Permissions

### Marriage
| Permission | Description |
|------------|-------------|
| `posmp.marriage` | Use marriage system |
| `posmp.marriage.chat` | Marriage chat |
| `posmp.marriage.admin` | Admin functions |

### AFK
| Permission | Description |
|------------|-------------|
| `posmp.afk` | Use AFK system |
| `posmp.afk.others` | Set others AFK |
| `posmp.afk.bypass.kick` | Bypass AFK kick |
| `posmp.afk.reward` | Earn rewards |
| `posmp.afk.see` | See invisible AFK |

---

## ⚙️ Display Permissions

| Permission | Description |
|------------|-------------|
| `posmp.settings` | Access settings |
| `posmp.settings.advanced` | Advanced settings |
| `posmp.scoreboard.toggle` | Toggle scoreboard |
| `posmp.tablist.toggle` | Toggle tablist |

---

## 🎁 Advanced Feature Permissions

| Permission | Description |
|------------|-------------|
| `posmp.crates.use` | Use crates |
| `posmp.crates.admin` | Admin functions |
| `posmp.veinminer` | Use veinminer |
| `posmp.treefeller` | Use treefeller |
| `posmp.pvp.toggle` | Toggle PvP |
| `posmp.pvp.bypass.cooldown` | Bypass cooldown |
| `posmp.combat.bypass` | Bypass combat tag |
| `posmp.pvp.admin` | Admin functions |

---

## 🔧 PoSMP Essentials Permissions

| Permission | Description |
|------------|-------------|
| `posmp.gamemode` | Change gamemode |
| `posmp.gamemode.creative` | Creative mode |
| `posmp.gamemode.survival` | Survival mode |
| `posmp.gamemode.adventure` | Adventure mode |
| `posmp.gamemode.spectator` | Spectator mode |
| `posmp.fly` | Toggle flight |
| `posmp.god` | God mode |
| `posmp.vanish` | Vanish |
| `posmp.teleport` | Teleport command |
| `posmp.tphere` | Teleport here |
| `posmp.back` | Back command |
| `posmp.speed` | Speed command |
| `posmp.heal` | Heal command |
| `posmp.feed` | Feed command |
| `posmp.broadcast` | Broadcast messages |
| `posmp.message` | Private messages |
| `posmp.kill` | Kill players |
| `posmp.give` | Give items |
| `posmp.time` | Change time |
| `posmp.weather` | Change weather |
| `posmp.spawn` | Spawn teleport |
| `posmp.setspawn` | Set spawn |
| `posmp.invsee` | View inventory |
| `posmp.enderchest` | View enderchest |
| `posmp.workbench` | Workbench access |
| `posmp.repair` | Repair items |
| `posmp.trash` | Trash disposal |
| `posmp.exp` | Manage experience |
| `posmp.socialspy` | Social spy |
| `posmp.worth` | Item worth |
| `posmp.gc` | Server stats |
| `posmp.clearinventory` | Clear inventory |

---

## 📋 Recommended Permission Groups

### Default Player

```yaml
permissions:
  - posmp.use
  - posmp.home
  - posmp.home.set
  - posmp.home.delete
  - posmp.home.list
  - posmp.home.limit.3
  - posmp.tpa
  - posmp.tpa.send
  - posmp.tpa.accept
  - posmp.tpa.deny
  - posmp.team
  - posmp.crystal.use
  - posmp.crystal.balance
  - posmp.crystal.pay
  - posmp.bounty
  - posmp.auction
  - posmp.rtp
  - posmp.stats.view
  - posmp.stats.leaderboard
  - posmp.afk
  - posmp.settings
  - posmp.marriage
  - posmp.build
  - posmp.sell
  - posmp.scoreboard.toggle
  - posmp.tablist.toggle
```

### VIP/Donor

```yaml
permissions:
  # Inherits all default permissions plus:
  - posmp.home.limit.5
  - posmp.home.bypass.cooldown
  - posmp.tpa.bypass.cooldown
  - posmp.rtp.bypass.cooldown
  - posmp.settings.advanced
  - posmp.veinminer
  - posmp.treefeller
  - posmp.crystal.earn
```

### Moderator

```yaml
permissions:
  # Inherits all VIP permissions plus:
  - posmp.staff
  - posmp.team.admin
  - posmp.tpa.force
  - posmp.rtp.others
  - posmp.afk.others
  - posmp.afk.see
  - posmp.combat.bypass
  - posmp.stats.view.others
  - posmp.vanish
  - posmp.invsee
  - posmp.socialspy
```

### Admin

```yaml
permissions:
  - posmp.admin  # Grants all permissions
```

---

## 💡 Permission Tips

### Using LuckPerms

```bash
# Grant basic access
/lp group default permission set posmp.use true

# Set home limit
/lp user PlayerName permission set posmp.home.limit.5

# Grant admin access
/lp user AdminName permission set posmp.admin true

# Create VIP group
/lp creategroup vip
/lp group vip parent add default
/lp group vip permission set posmp.home.limit.5
/lp group vip permission set posmp.veinminer
```

### Permission Hierarchy

- More specific permissions override general ones
- Use `posmp.admin` for full access
- Use `posmp.staff` for moderation
- Use `posmp.use` for basic player access

### Wildcard Permissions

- `posmp.*` - All permissions
- `posmp.home.*` - All home permissions
- `posmp.crystal.*` - All crystal permissions

**⚠️ Use wildcards carefully!** They grant ALL current and future permissions for that category.

---

## 📖 Related Pages

- [[Commands]] - See what each permission allows
- [[Configuration]] - Configure permission requirements
- [[Features]] - Feature-specific permissions

---

**Need more details?** Check the [Full Permissions Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#permissions-reference) on GitHub!

