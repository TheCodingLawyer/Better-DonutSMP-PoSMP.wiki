# Troubleshooting Guide

Solutions to common issues with PoSMP.

---

## 🔍 Quick Diagnosis

Before troubleshooting, check:

1. ✅ **Server version** - `/version` (need 1.19-1.21)
2. ✅ **PoSMP version** - `/posmp version`
3. ✅ **Dependencies** - Vault installed and enabled
4. ✅ **Economy plugin** - Installed and enabled
5. ✅ **Console logs** - Check for error messages

---

## ⚠️ Common Issues

### 1. "Economy not found" Error

**Symptoms:**
- Features requiring economy don't work
- Console shows "No economy provider registered"
- Crystal/bounty systems not functional

**Solutions:**

✅ **Install Vault**
```
Download: https://www.spigotmc.org/resources/vault.34315/
Place in plugins/ folder
```

✅ **Install Economy Plugin**
- LiteEco (recommended)
- EssentialsX Economy
- Or any Vault-compatible economy

✅ **Restart Server**
```bash
# IMPORTANT: Restart, don't reload!
stop
# Start server again
```

✅ **Verify Connection**
Check console for:
```
[PoSMP] Economy integration enabled for Feature using provider: LiteEco
```

**Still not working?**
- Ensure economy plugin loads BEFORE PoSMP
- Check economy plugin is enabled: `/plugins`
- Verify Vault hooks to economy: Check Vault console messages

---

### 2. Commands Not Working

**Symptoms:**
- Commands show but don't execute
- "Unknown command" message
- Commands missing from tab completion

**Solutions:**

✅ **Check Feature Enabled**
```bash
/posmp features
# Verify feature is enabled (green)
```

Or check `features.yml`:
```yaml
feature-name:
  enabled: true  # Must be true
```

✅ **Check Permissions**
```bash
/posmp commands
# Shows required permissions for each command
```

Test with op account to rule out permissions.

✅ **Check Command Conflicts**
Another plugin might have the same command.

**Solution:**
```yaml
# In features.yml
essentials:
  enabled: false  # If conflicting with EssentialsX/CMI
```

✅ **Restart After Changes**
```bash
# Config changes to features.yml require restart
stop
# Start again
```

---

### 3. "Command already registered" Error

**Symptoms:**
- Server won't start
- Console shows command registration errors
- Conflicts with other plugins

**Solutions:**

✅ **Disable PoSMP Essentials**
```yaml
# In features.yml
essentials:
  enabled: false  # Prevents all PoSMP essentials commands
```

✅ **Disable Specific Commands**
```yaml
# In features/essentials.yml
commands:
  gamemode:
    enabled: false  # Disable individual commands
```

✅ **Remove Conflicting Plugin**
If possible, choose one plugin for each command type.

---

### 4. Placeholders Not Working

**Symptoms:**
- Placeholders show as literal text
- `%posmp_...%` displays instead of value
- Scoreboard/TabList show raw placeholders

**Solutions:**

✅ **For %posmp_% Placeholders**

Install PlaceholderAPI:
```bash
# Download PlaceholderAPI
# Place in plugins/
# Restart server
```

Verify registration:
```bash
/papi list
# Should show 'posmp' in list
```

Reload if needed:
```bash
/papi reload
/posmp reload
```

✅ **For {placeholder} Placeholders**

These work without PlaceholderAPI!

Check feature is enabled:
```yaml
# In features.yml
feature-name:
  enabled: true
```

✅ **Test Placeholders**
```bash
/papi parse me %posmp_name%
# Should show your name, not the placeholder text
```

---

### 5. Data Not Saving

**Symptoms:**
- Player data resets
- Homes disappear
- Stats don't persist
- Teams lost after restart

**Solutions:**

✅ **Check File Permissions**
```bash
# Linux/Mac
chmod 755 plugins/PoSMP/
chmod 644 plugins/PoSMP/data/*

# Windows
# Right-click folder → Properties → Security
# Ensure "Full Control" for server user
```

✅ **Check Database Connection**

If using MySQL:
```yaml
# In config.yml - verify settings
database:
  type: "MYSQL"
  host: "localhost"  # Correct host?
  port: 3306         # Correct port?
  database: "posmp"  # Database exists?
  username: "root"   # Correct username?
  password: "pass"   # Correct password?
```

Test connection manually or check console for errors.

✅ **Check Disk Space**
```bash
# Linux
df -h

# Windows
# Check drive properties
```

✅ **Verify Proper Shutdown**
- Use `/stop` command
- Don't kill server process
- Wait for save-all to complete

---

### 6. High CPU Usage

**Symptoms:**
- Server lag
- High CPU in task manager
- TPS drops below 20

**Solutions:**

✅ **Disable Unused Features**
```yaml
# In features.yml
feature-name:
  enabled: false  # Disable features you don't use
```

✅ **Increase Update Intervals**
```yaml
# In scoreboard.yml
update-interval: 40  # Instead of 20 (slower = less CPU)

# In tablist.yml
update-interval: 40
```

✅ **Reduce Placeholder Usage**
Remove unnecessary placeholders from:
- Scoreboard lines
- TabList header/footer
- Chat formats

✅ **Check Database Performance**
- Use MySQL instead of SQLite for large servers
- Optimize database tables
- Check connection pool settings

✅ **Check for Memory Leaks**
```bash
/posmp reload  # Reload instead of restart to test
```

If CPU usage drops after reload, might be a memory leak. Report to support.

---

### 7. GUI Not Opening

**Symptoms:**
- `/settings` doesn't open GUI
- `/posmp features` doesn't work
- Click actions not responding

**Solutions:**

✅ **Check You're a Player**
```bash
# GUIs don't work from console
# Must run from in-game
```

✅ **Check Permissions**
```bash
# Verify you have permission for the command
/posmp commands
```

✅ **Check Inventory Space**
Some GUIs require empty inventory slots.

✅ **Check for Errors**
Look in console when clicking - might show error.

---

### 8. Teleport Not Working

**Symptoms:**
- `/home` doesn't teleport
- `/tpa` requests don't work
- Stuck at current location

**Solutions:**

✅ **Check Teleport Delay**
```yaml
# In home.yml or tpa.yml
teleport-delay: 5  # Wait 5 seconds

# Don't move during delay!
cancel-on-move: true  # Movement cancels teleport
```

✅ **Check Combat Status**
```yaml
# In tpa.yml
combat-check: true  # Can't teleport during combat
combat-time: 10     # Combat lasts 10 seconds
```

Wait for combat to end.

✅ **Check Cooldown**
```yaml
# In home.yml
cooldown: 60  # Must wait 60 seconds between uses
```

Or use bypass permission: `posmp.home.bypass.cooldown`

✅ **Check Safe Location**
RTP might fail if no safe location found. Increase attempts:
```yaml
# In rtp.yml
max-attempts: 20  # Try more locations
```

---

### 9. Team Features Not Working

**Symptoms:**
- Can't create teams
- Team chat not working
- Team homes not functional

**Solutions:**

✅ **Check Team Limit**
```yaml
# In team.yml
max-teams: 100  # Server-wide team limit

max-team-size: 8  # Members per team
```

✅ **Check Team Name**
```yaml
# In team.yml
name-restrictions:
  min-length: 3
  max-length: 16
  allowed-characters: "a-zA-Z0-9_"
```

Name must meet requirements.

✅ **Check Permissions**
```
posmp.team.create  # Create teams
posmp.team.invite  # Invite players
posmp.team.sethome # Set team home
```

---

### 10. Scoreboard/TabList Issues

**Symptoms:**
- Scoreboard not showing
- TabList not updating
- Gradients not rendering

**Solutions:**

✅ **Check Toggle Status**
```bash
/scoreboard toggle  # Enable if disabled
/tablist toggle
```

✅ **Check Default State**
```yaml
# In scoreboard.yml
default-enabled: true  # Enabled by default
```

✅ **Check TAB Conflict**
If using TAB plugin:
```yaml
# In tablist.yml
tab-plugin-compatible: true  # Enable compatibility mode
```

✅ **Check Gradient Format**
```yaml
# Correct format
title: "<gradient:#FF5733:#33FF57>Title</gradient>"

# Or use &x format
title: "&x&F&F&5&7&3&3Title"
```

---

## 🔧 Debug Mode

Enable debug logging for detailed information:

```yaml
# In features.yml
logging:
  verbose-loading: true
  log-feature-actions: true
  log-command-registration: true
```

Then check console for detailed logs.

---

## 📋 Diagnostic Commands

Run these to gather information:

```bash
# Plugin version
/posmp version

# Feature status
/posmp features

# Check permissions
/posmp commands

# Server version
/version

# Plugin list
/plugins

# If using PlaceholderAPI
/papi list
/papi parse me %posmp_name%
```

---

## 🆘 Getting Help

If issues persist, gather this information:

### Information to Provide

1. **Server Details**
   ```bash
   /version  # Copy output
   ```

2. **PoSMP Version**
   ```bash
   /posmp version  # Copy output
   ```

3. **Error Logs**
   - Copy relevant console errors
   - Include full stack trace
   - Note when error occurs

4. **Configuration**
   - Relevant config files
   - `features.yml`
   - Specific feature configs

5. **Plugin List**
   ```bash
   /plugins  # Copy output
   ```

6. **Steps to Reproduce**
   - What you did
   - What you expected
   - What actually happened

### Where to Get Help

1. **Check Documentation**
   - [[FAQ]] for common questions
   - [[Commands]] for command help
   - [[Configuration]] for config help

2. **Contact Support**
   - Your purchase platform (BuiltByBit, Polymart, etc.)
   - Include all information above
   - Be specific about the issue

---

## ✅ Prevention Tips

### Best Practices

1. **Always Backup**
   - Before updates
   - Before major config changes
   - Regular scheduled backups

2. **Use Latest Version**
   - Check for updates regularly
   - Read patch notes before updating

3. **Test Changes**
   - Test on dev server first
   - Make one change at a time
   - Verify each change works

4. **Monitor Console**
   - Watch for errors during startup
   - Check logs regularly
   - Note warnings

5. **Keep Dependencies Updated**
   - Update Vault regularly
   - Update economy plugin
   - Update PlaceholderAPI

---

**Still having issues?** Contact support through your purchase platform with the diagnostic information above!

