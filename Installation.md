# Installation Guide

This guide will walk you through installing PoSMP on your Minecraft server.

---

## 📋 Prerequisites

### Required
- **Minecraft Server** - Version 1.19.x - 1.21.x (Paper/Spigot/Purpur)
- **Java 17 or higher**
- **[Vault](https://www.spigotmc.org/resources/vault.34315/)** plugin
- **Economy plugin** - LiteEco, EssentialsX Economy, etc.

### Optional but Recommended
- **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)** - For advanced placeholder support
- **[LuckPerms](https://luckperms.net/)** - For advanced permission management
- **[TAB](https://github.com/NEZNAMY/TAB)** - For enhanced tablist features

---

## 🚀 Installation Steps

### Step 1: Download PoSMP
Download the latest `PoSMP-X.X.X.jar` from your purchase source.

### Step 2: Install Dependencies
1. Download and install **Vault** plugin
2. Install your chosen economy plugin (e.g., LiteEco, EssentialsX)
3. (Optional) Install PlaceholderAPI for advanced features

### Step 3: Upload Plugin
Place `PoSMP-X.X.X.jar` into your server's `plugins/` folder.

### Step 4: Restart Server
**Fully restart** your server (reload is not supported for initial setup).

```bash
# Stop server
stop

# Start server again
# PoSMP will generate configuration files
```

### Step 5: Verify Installation
After server starts, verify PoSMP is running:

```bash
/plugins
# PoSMP should be green

/posmp version
# Should show version information
```

---

## ⚙️ First-Time Configuration

### For EssentialsX or CMI Users

If you're using EssentialsX or CMI alongside PoSMP:

1. Open `plugins/PoSMP/features.yml`
2. Find the `essentials` section:
   ```yaml
   essentials:
     enabled: false  # Set this to false
   ```
3. Save the file
4. Restart server

This prevents command conflicts. PoSMP's other features will work alongside your existing essentials plugin!

### For Full PoSMP Setup

If you want to use PoSMP's essentials commands (prefixed with `/p`):

1. Leave `features.yml` as default (essentials: enabled: true)
2. PoSMP commands use `/p` prefix: `/pgamemode`, `/pfly`, `/pheal`, etc.
3. No conflicts with other plugins!

---

## ✅ Post-Installation Checklist

After installation, verify these are working:

```bash
# Check main command
/posmp help

# View all features
/posmp features

# Check economy integration
/crystals balance

# Test a basic feature
/sethome test
/home test
```

If any commands fail, check:
1. Vault is installed and enabled
2. Economy plugin is installed and enabled
3. Permissions are set correctly
4. Check console for error messages

---

## 🔧 Configuration

PoSMP creates configuration files in `plugins/PoSMP/`:

```
plugins/PoSMP/
├── features.yml           # Master feature control
├── features/              # Individual feature configs
│   ├── home.yml
│   ├── tpa.yml
│   ├── team.yml
│   ├── crystal.yml
│   └── ... (25+ feature configs)
└── data/                  # Player data storage
```

### Important Configuration Files

- **`features.yml`** - Controls which features are loaded ([[Configuration#Master Feature Control]])
- **`features/home.yml`** - Home system settings ([[Configuration#Home Configuration]])
- **`features/tpa.yml`** - TPA system settings
- **`features/team.yml`** - Team system settings

See [[Configuration]] for detailed configuration guides.

---

## 🔄 Updating PoSMP

To update PoSMP to a newer version:

1. **Backup your server** (especially `plugins/PoSMP/` folder)
2. **Stop your server**
3. **Replace** old JAR with new JAR in `plugins/` folder
4. **Start server**
5. Check console for migration messages
6. Run `/posmp version` to verify new version

**Note:** Your configurations and player data are preserved during updates.

---

## 🐛 Troubleshooting Installation

### "Economy not found" Error

**Solution:**
1. Install Vault: https://www.spigotmc.org/resources/vault.34315/
2. Install economy plugin (LiteEco/EssentialsX Economy)
3. Restart server (do NOT reload)
4. Check console for economy connection messages

### Commands Not Working

**Solution:**
1. Check if feature is enabled in `features.yml`
2. Verify permissions with `/posmp commands`
3. Check for command conflicts with other plugins
4. Try with op/admin account to rule out permissions

### "Command already registered" Error

**Solution:**
1. Edit `plugins/PoSMP/features.yml`
2. Set conflicting feature to `enabled: false`
3. Restart server

Common: Set `essentials: enabled: false` if using EssentialsX/CMI

### Plugin Won't Load

**Solution:**
1. Verify Java version: `/version` (need Java 17+)
2. Check Minecraft version compatibility (1.19-1.21)
3. Verify Vault is installed
4. Check console for detailed error messages
5. Ensure plugin file isn't corrupted (re-download if needed)

---

## 📞 Need Help?

If you're still having issues:

1. Check the [[Troubleshooting]] page for common issues
2. Review the [[FAQ]] for answers to frequent questions
3. Check console logs for error messages
4. Contact support through your purchase platform

---

## ✨ Next Steps

Now that PoSMP is installed:

1. **[[Quick Start]]** - Learn basic commands and features
2. **[[Features]]** - Explore all available features
3. **[[Configuration]]** - Customize PoSMP to your needs
4. **[[Permissions]]** - Set up permissions for your players

---

**Ready to get started?** Check out the [[Quick Start]] guide!

