# Frequently Asked Questions

Common questions about PoSMP answered!

---

## 📦 General Questions

### Q: Is PoSMP compatible with EssentialsX?
**A:** Yes! Set `essentials: enabled: false` in `features.yml` to avoid conflicts. Use PoSMP's other features alongside EssentialsX.

### Q: Can I use only some features?
**A:** Absolutely! Disable unwanted features in `features.yml`. Each feature can be independently enabled/disabled.

### Q: Does PoSMP work on Spigot?
**A:** Yes, but Paper is recommended for better performance and features.

### Q: What Minecraft versions are supported?
**A:** 1.19.x through 1.21.x are officially supported.

### Q: Is PoSMP updated regularly?
**A:** Yes! Regular updates with new features, improvements, and bug fixes.

### Q: How much RAM does PoSMP use?
**A:** Typical usage is 50-100 MB depending on enabled features and player count.

---

## 🏠 Feature Questions

### Q: How many homes can players have?
**A:** Default is 3, configurable in `home.yml` or via permissions (`posmp.home.limit.X`).

**Example permission for 5 homes:**
```yaml
posmp.home.limit.5
```

### Q: Can players have multiple teams?
**A:** No, each player can only be in one team at a time.

### Q: Are crystals separate from regular money?
**A:** Yes, crystals are a secondary currency system separate from your economy plugin.

### Q: Can I disable specific essentials commands?
**A:** Yes! In `essentials.yml` under the `commands` section, set individual commands to `enabled: false`.

### Q: Does RTP work in the Nether/End?
**A:** Yes, if configured in `allowed-worlds` in `rtp.yml`.

### Q: Can teams have their own homes?
**A:** Yes! Team leaders can set team homes with `/team sethome`.

### Q: How does the bounty system work?
**A:** Players place bounties on others. When the target is killed, the killer receives the bounty reward automatically.

### Q: Can I customize the scoreboard?
**A:** Yes! Edit `scoreboard.yml` to customize title, lines, colors, and placeholders.

---

## ⚙️ Configuration Questions

### Q: Do I need to restart after config changes?
**A:** Most changes work with `/posmp reload`, but feature enable/disable requires restart.

### Q: Can I use MySQL instead of SQLite?
**A:** Yes, configure in `config.yml` database section.

**Example:**
```yaml
database:
  type: "MYSQL"
  host: "localhost"
  port: 3306
  database: "posmp"
  username: "root"
  password: "password"
```

### Q: Can I customize plugin messages?
**A:** Yes, most messages can be customized in feature configuration files.

### Q: Can I use hex colors?
**A:** Yes! Use `&#RRGGBB` format (requires MC 1.16+).

**Example:**
```yaml
title: "&#FF5733Welcome"
```

### Q: How do I disable the scoreboard by default?
**A:** In `scoreboard.yml`, set:
```yaml
default-enabled: false
```

---

## 🔧 Performance Questions

### Q: Will PoSMP lag my server?
**A:** No, PoSMP is optimized with async operations. Disable unused features for best performance.

### Q: What's the recommended player count?
**A:** PoSMP works well from small (10 players) to large (500+) servers.

### Q: Does PoSMP use a lot of RAM?
**A:** No, typical usage is 50-100 MB depending on enabled features.

### Q: Can I reduce resource usage?
**A:** Yes! Disable unused features in `features.yml` and increase update intervals in feature configs.

**Example in `scoreboard.yml`:**
```yaml
update-interval: 40  # Instead of 20 (slower updates = less CPU)
```

### Q: Does PoSMP support async operations?
**A:** Yes! Database queries, file I/O, world scanning, and statistics are all async.

---

## 🔌 Compatibility Questions

### Q: Works with CMI?
**A:** Yes, disable conflicting features in `features.yml`.

### Q: Compatible with LuckPerms?
**A:** Yes, full LuckPerms integration with all permission nodes.

### Q: Works with PlaceholderAPI?
**A:** Yes, 70+ placeholders available. See [[Placeholders]].

### Q: Compatible with TAB plugin?
**A:** Yes, tablist feature is TAB-compatible.

### Q: Can I use PoSMP with Multiverse-Core?
**A:** Yes, PoSMP supports multi-world setups.

### Q: Does it work with custom economy plugins?
**A:** Yes, as long as they hook into Vault.

---

## 🐛 Troubleshooting Questions

### Q: Why am I getting "Economy not found"?
**A:** Install Vault and an economy plugin (LiteEco, EssentialsX Economy), then restart (not reload).

### Q: Commands not working?
**A:** Check:
1. Feature is enabled in `features.yml`
2. You have the required permission
3. No command conflicts with other plugins

### Q: Why do placeholders show as text?
**A:** For `%posmp_%` placeholders, install PlaceholderAPI. For `{placeholder}`, ensure the feature is enabled.

### Q: Data not saving?
**A:** Check:
1. File permissions on `plugins/PoSMP/` folder
2. Database connection (if using MySQL)
3. Console for save errors
4. Server shutdown properly (not crashed)

### Q: High CPU usage?
**A:** 
1. Disable unused features
2. Increase update intervals in configs
3. Reduce placeholder usage
4. Check database connection

---

## 💰 Economy Questions

### Q: Can I change crystal starting balance?
**A:** Yes! In `crystal.yml`:
```yaml
starting-balance: 100  # Change to desired amount
```

### Q: How do players earn crystals?
**A:** 
- AFK earnings (if enabled)
- Admin commands
- Economy integration
- Configurable per server

### Q: Can I disable the crystal system?
**A:** Yes! In `features.yml`:
```yaml
crystal:
  enabled: false
```

### Q: Do bounties use real money or crystals?
**A:** Bounties use your economy plugin currency (Vault integration).

---

## 👥 Team Questions

### Q: How do I increase team size limit?
**A:** In `team.yml`:
```yaml
max-team-size: 8  # Change to desired size
```

Or use permission: `posmp.team.limit.X`

### Q: Can teams have friendly fire?
**A:** Yes, configure in `team.yml`:
```yaml
friendly-fire: true  # or false
```

### Q: How do I delete a team?
**A:** Team leader uses `/team delete`, or admin uses `/team admin delete <team>`.

### Q: Can players join multiple teams?
**A:** No, players can only be in one team at a time.

---

## 🎮 Gameplay Questions

### Q: Can I cancel a teleport?
**A:** Yes, move during the teleport delay to cancel it (if configured).

### Q: How long do TPA requests last?
**A:** Default is 60 seconds, configurable in `tpa.yml`:
```yaml
request-timeout: 60  # seconds
```

### Q: Can I teleport during combat?
**A:** No, if combat-check is enabled in configs (default).

### Q: How does AFK detection work?
**A:** Automatic after no movement for configured time (default: 5 minutes).

---

## 🔐 Permission Questions

### Q: What's the admin permission?
**A:** `posmp.admin` grants all permissions.

### Q: How do I give players 5 homes?
**A:** Grant permission: `posmp.home.limit.5`

### Q: What's the default permission?
**A:** `posmp.use` for basic plugin usage.

### Q: Can I bypass teleport cooldowns?
**A:** Yes, with permissions like:
- `posmp.home.bypass.cooldown`
- `posmp.tpa.bypass.cooldown`
- `posmp.rtp.bypass.cooldown`

---

## 📥 Installation Questions

### Q: What dependencies do I need?
**A:** Required: Vault + economy plugin. Optional: PlaceholderAPI, LuckPerms.

### Q: Can I reload instead of restart?
**A:** Use `/posmp reload` for config changes, but feature enable/disable requires restart.

### Q: Where are player data stored?
**A:** `plugins/PoSMP/data/` for SQLite, or in configured database.

### Q: How do I backup data?
**A:** 
1. Stop server
2. Copy `plugins/PoSMP/` folder
3. Store backup safely

---

## 🎯 Admin Questions

### Q: How do I give crystals to players?
**A:** `/crystals give <player> <amount>`

### Q: Can I reset player stats?
**A:** Yes! `/stats reset <player>` (requires permission)

### Q: How do I force teleport a player?
**A:** `/ptp <player>` or `/tpa <player>` with force permission

### Q: Can I see all teams?
**A:** Yes, use admin commands: `/team admin list`

---

## 📊 Statistics Questions

### Q: What stats are tracked?
**A:** Kills, deaths, K/D ratio, playtime, and more.

### Q: Can I reset stats?
**A:** Yes, admins can use `/stats reset <player>`.

### Q: Are stats stored permanently?
**A:** Yes, in database or data files.

---

## 🎨 Customization Questions

### Q: Can I change command aliases?
**A:** Not currently, but you can disable commands and use other plugins.

### Q: Can I add custom biomes to RTP?
**A:** Yes, any Minecraft biome can be added to `rtp.yml`.

### Q: Can I customize GUI items?
**A:** Some GUIs have configurable items in their config files.

---

## 🔄 Update Questions

### Q: Will updates reset my config?
**A:** No, configs are preserved. New options are added with defaults.

### Q: Will updates delete player data?
**A:** No, player data is preserved during updates.

### Q: How do I update PoSMP?
**A:**
1. Backup server
2. Stop server
3. Replace JAR file
4. Start server

---

## 📞 Support Questions

### Q: Where can I get support?
**A:** Contact through your purchase platform (BuiltByBit, Polymart, etc.).

### Q: How do I report bugs?
**A:** Provide:
- Server version
- PoSMP version
- Error logs
- Steps to reproduce

### Q: Can I request features?
**A:** Yes! Feature requests are welcome through your purchase platform.

---

**Still have questions?**
- Check [[Troubleshooting]] for common issues
- Review [[Commands]] for command help
- Visit [[Configuration]] for config guides

---

**Need more help?** Contact support through your purchase platform!

