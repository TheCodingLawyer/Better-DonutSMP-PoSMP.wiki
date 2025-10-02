# Commands Reference

Complete command reference for PoSMP.

> **📖 Full Documentation:** For the most comprehensive command list with examples, see the [Complete Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#commands-reference) on GitHub.

---

## 🎯 Main Command

| Command | Description | Permission |
|---------|-------------|------------|
| `/posmp` | Main plugin command | `posmp.use` |
| `/posmp help` | Show help menu | `posmp.use` |
| `/posmp features` | Open features GUI | `posmp.admin.features` |
| `/posmp commands` | List all commands | `posmp.use` |
| `/posmp version` | Show version | `posmp.use` |
| `/posmp reload` | Reload configs | `posmp.reload` |

---

## 🏠 Home Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/home <name>` | Teleport to home | `posmp.home` |
| `/sethome <name>` | Set a home | `posmp.home.set` |
| `/delhome <name>` | Delete a home | `posmp.home.delete` |
| `/homes` | List all homes | `posmp.home.list` |

**Advanced:**
- `posmp.home.limit.X` - Allow X homes
- `posmp.home.bypass.cooldown` - Bypass cooldown
- `posmp.home.bypass.delay` - Bypass delay

---

## 🔄 TPA Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/tpa <player>` | Send teleport request | `posmp.tpa.send` |
| `/tpahere <player>` | Request player TP to you | `posmp.tpa.send` |
| `/tpaccept [player]` | Accept request | `posmp.tpa.accept` |
| `/tpadeny [player]` | Deny request | `posmp.tpa.deny` |

---

## 👥 Team Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/team create <name>` | Create team | `posmp.team.create` |
| `/team invite <player>` | Invite player | `posmp.team.invite` |
| `/team join <team>` | Join team | `posmp.team.join` |
| `/team leave` | Leave team | `posmp.team.leave` |
| `/team kick <player>` | Kick member | `posmp.team.kick` |
| `/team delete` | Delete team | `posmp.team.delete` |
| `/team setleader <player>` | Transfer leadership | `posmp.team.setleader` |
| `/team sethome` | Set team home | `posmp.team.sethome` |
| `/team home` | TP to team home | `posmp.team` |
| `/team chat` | Toggle team chat | `posmp.team.chat` |
| `/team info` | View team info | `posmp.team` |

---

## 💎 Crystal Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/crystals balance` | View balance | `posmp.crystal.balance` |
| `/crystals pay <player> <amt>` | Pay crystals | `posmp.crystal.pay` |
| `/crystals top` | Top balances | `posmp.crystal.top` |
| `/crystals shop` | Open shop | `posmp.crystal.use` |
| `/crystals give <player> <amt>` | Give crystals (admin) | `posmp.crystal.give` |
| `/crystals take <player> <amt>` | Take crystals (admin) | `posmp.crystal.take` |
| `/crystals set <player> <amt>` | Set balance (admin) | `posmp.crystal.set` |

---

## 💰 Bounty Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/bounty place <player> <amt>` | Place bounty | `posmp.bounty.place` |
| `/bounty list` | List bounties | `posmp.bounty.list` |
| `/bounty info <player>` | View bounty details | `posmp.bounty` |
| `/bounty remove <player>` | Remove your bounty | `posmp.bounty.cancel` |

---

## 🏪 Auction Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/auction` | Open auction house | `posmp.auction` |
| `/auction list` | Your auctions | `posmp.auction` |
| `/auction create <price>` | Create auction | `posmp.auction` |
| `/auction bid <id> <amount>` | Bid on auction | `posmp.auction` |
| `/ah` | Shorthand for auction | `posmp.auction` |

---

## 🎲 RTP Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/rtp` | Random teleport | `posmp.rtp` |
| `/rtp random` | Random teleport | `posmp.rtp` |
| `/rtp biomes` | Biome selector | `posmp.rtp` |
| `/rtp favorite <biome>` | Favorite biome | `posmp.rtp` |
| `/rtp favorites` | List favorites | `posmp.rtp` |

---

## 📊 Stats Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/stats [player]` | View statistics | `posmp.stats.view` |
| `/leaderboard [category]` | View leaderboards | `posmp.stats.leaderboard` |

**Leaderboard Categories:** `kills`, `deaths`, `kdr`, `playtime`, `crystals`

---

## 💍 Marriage Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/marry propose <player>` | Propose marriage | `posmp.marriage` |
| `/marry accept` | Accept proposal | `posmp.marriage` |
| `/marry deny` | Deny proposal | `posmp.marriage` |
| `/marry status` | View status | `posmp.marriage` |
| `/marry tp` | TP to partner | `posmp.marriage` |
| `/marry chat` | Toggle marriage chat | `posmp.marriage.chat` |
| `/divorce` | End marriage | `posmp.marriage` |

---

## 🏗️ Build Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/build gallery` | Browse builds | `posmp.build` |
| `/build categories` | View categories | `posmp.build` |
| `/build list` | Your builds | `posmp.build` |
| `/build rate <build> <rating>` | Rate build | `posmp.build` |
| `/createbuild <name>` | Create showcase | `posmp.build.create` |

---

## ⚙️ Settings & Display Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/settings` | Open settings GUI | `posmp.settings` |
| `/scoreboard toggle` | Toggle scoreboard | `posmp.scoreboard.toggle` |
| `/tablist toggle` | Toggle tablist | `posmp.tablist.toggle` |
| `/afk` | Toggle AFK status | `posmp.afk` |

---

## 💵 Sell Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/sell hand` | Sell item in hand | `posmp.sell` |
| `/sell all` | Sell all sellable items | `posmp.sell` |
| `/sell <category>` | Sell by category | `posmp.sell` |
| `/sellgui` | Open sell GUI | `posmp.sellgui` |

---

## 🎁 Crates Commands (Admin)

| Command | Description | Permission |
|---------|-------------|------------|
| `/crates create <name>` | Create crate | `posmp.crates.admin` |
| `/crates delete <name>` | Delete crate | `posmp.crates.admin` |
| `/crates editor <name>` | Open editor | `posmp.crates.admin` |
| `/crates keygive <player> <crate>` | Give key | `posmp.crates.admin` |
| `/crates list` | List crates | `posmp.crates.admin` |

---

## ⛏️ VeinMiner / TreeFeller Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/veinminer toggle` | Toggle veinminer | `posmp.veinminer` |
| `/treefeller toggle` | Toggle treefeller | `posmp.treefeller` |

---

## 🔧 PoSMP Essentials Commands

All essentials commands use `/p` prefix to avoid conflicts with other plugins.

### Admin Commands
- `/pgamemode <mode>` - Change gamemode
- `/pgmc`, `/pgms`, `/pgma`, `/pgmsp` - Quick gamemode switches
- `/pfly [player]` - Toggle flight
- `/pgod [player]` - Toggle god mode
- `/pvanish [player]` - Toggle vanish

### Teleport Commands
- `/ptp <player>` - Teleport to player
- `/ptphere <player>` - Teleport player to you
- `/pback` - Return to previous location
- `/pspawn` - Teleport to spawn
- `/psetspawn` - Set spawn location

### Player Commands
- `/pheal [player]` - Heal player
- `/pfeed [player]` - Feed player
- `/pspeed <speed>` - Change movement speed
- `/pkill <player>` - Kill player

### Communication Commands
- `/pmsg <player> <message>` - Private message
- `/preply <message>` - Reply to message
- `/pbroadcast <message>` - Broadcast message

### World Commands
- `/ptime <time>` - Change time
- `/pweather <weather>` - Change weather

### Utility Commands
- `/pgive <player> <item>` - Give items
- `/pinvsee <player>` - View inventory
- `/penderchest [player]` - View enderchest
- `/pworkbench` - Open crafting table
- `/prepair` - Repair items
- `/ptrash` - Trash disposal
- `/pseen <player>` - Last seen info
- `/pwhois <player>` - Player information
- `/pplaytime [player]` - View playtime
- `/pnear [radius]` - List nearby players

### Advanced Commands
- `/pspawnmob <mob>` - Spawn mobs
- `/pkillall <type>` - Remove entities
- `/pburn <player>` - Set on fire
- `/pnuke` - Create explosion
- `/pexp <give|set> <player> <amt>` - Manage experience
- `/psocialspy` - Monitor messages
- `/pworth [item]` - Item value
- `/pgc` - Server performance stats
- `/pclearinventory [player]` - Clear inventory

> **📚 Full List:** See [Complete Commands Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#commands-reference) for all commands with detailed examples.

---

## 💡 Command Tips

### Tab Completion
Most commands support tab completion for player names, arguments, and options.

### Command Aliases
Many commands have shorter aliases:
- `/ah` = `/auction`
- `/cb` = `/createbuild`
- `/sb` = `/scoreboard`
- `/tc` = `/team chat`
- `/pm` = `/pmsg`
- `/pr` = `/preply`

### Permission-based Commands
Commands appear in tab completion only if you have permission to use them.

### Console Usage
Most player-specific commands can be run from console by specifying the player name.

---

## 📖 Related Pages

- [[Permissions]] - Complete permission reference
- [[Configuration]] - Configure command settings
- [[Features]] - Feature-specific command details
- [[Quick Start]] - Getting started with commands

---

**Need more details?** Check the [Full Commands Documentation](https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP/blob/main/DOCUMENTATION.md#commands-reference) on GitHub!

