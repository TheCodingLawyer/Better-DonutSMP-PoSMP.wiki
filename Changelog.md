# Changelog

Complete version history for PoSMP plugin.

---

## Version 1.4.0 (December 27, 2025)

**Type:** Major Feature Release
**Priority:** RECOMMENDED for all users

### Major Features

**Skript Addon Support**
- Full integration with Skript plugin for custom scripting
- Server owners can customize PoSMP features without Java knowledge
- Includes 1 custom event (team creation)
- Includes 2 expressions (player's team, player's crystals)
- Includes 1 effect (create team)
- Includes 1 condition (check if player in team)
- Requires Skript 2.9.5+ (optional, gracefully disabled if not present)

**FILE Storage History System**
- SellGUI history now works WITHOUT database requirement
- Complete transaction history saved to YAML files
- Transaction list with dates, values, and pagination
- Click transactions to view full item details
- Each item displays name, amount, value, and category
- Stores last 100 transactions per player
- Saves to plugins/PoSMP/sell_history.yml

**Team Deletion GUI**
- New delete team button in Team Info menu (owner only)
- Confirmation system before deletion
- Proper cleanup of all member data
- Notifies all team members when team deleted

### Critical Bugs Fixed

- Fixed: History GUI crash with FILE storage (NullPointerException)
- Fixed: All pagination functions now work with FILE storage
- Fixed: Transaction details display correctly
- Fixed: Chat logging IOException causing console spam
- Fixed: Double "left team" messages
- Fixed: Color codes not rendering in console
- Fixed: Unclear ChatFeature disable message
- Fixed: History key name mismatch (total_items vs item_count)

### Technical Changes

- Added 6 new Skript addon classes
- Modified SellGUIFeature.java for FILE storage history
- Modified HistoryGUI.java with null checks and FILE support
- Modified TransactionDetailGUI.java for FILE storage viewing
- Modified ChatFeature.java fixing logging issues
- Modified TeamCommand.java adding deletion GUI
- Added Skript maven repository and dependency
- Enhanced JAR exclusions (no .md files)

### Compatibility

- Tested on Leaf 1.21.4 (fully compatible)
- Tested on Paper 1.20.4 - 1.21.4
- Works on Spigot 1.20.4+
- Compatible with all Paper forks (Purpur, Pufferfish, etc.)

---

## Version 1.3.9 (December 27, 2025)

**Type:** Critical Hotfix
**Priority:** HIGH

### Bugs Fixed

**History GUI Crash (CRITICAL)**
- Fixed NullPointerException when clicking History with FILE storage
- Added database availability check
- Shows user-friendly message for FILE storage users
- Explains history requires MySQL or SQLite
- No more crashes

**Chat Conflict Messages**
- Fixed raw color codes showing in console
- Removed color codes from console logging
- Used clean Bukkit Logger formatting
- Professional, readable warning messages

**ChatFeature Messaging**
- Clarified "will disable on next restart" message
- Added re-enable instructions
- Mentioned ignore-chat-conflicts option

### Technical Changes

- Modified HistoryGUI.java (lines 70-106)
- Modified ChatFeature.java (lines 153-199)
- Updated version to 1.3.9

### Compatibility

- Tested on Leaf 1.21.4
- Compatible with Paper 1.20.x - 1.21.x
- Compatible with Spigot 1.20.x - 1.21.x

---

## Version 1.3.8 (December 27, 2025)

**Type:** Major Compatibility Update
**Focus:** Leaf 1.21.4 Compatibility, Storage Overhaul

### Major Changes

**SQLite Native Library Fix**
- Fixed UnsatisfiedLinkError on Leaf servers
- Changed default storage type from sqlite to file (YAML)
- Added automatic fallback when SQLite fails
- Comprehensive error handling with user-friendly messages
- Detailed logging for storage backend selection

**Storage System Overhaul**
- New FILE storage (YAML-based, default)
- SQLite storage (may not work on Leaf)
- MySQL storage (recommended for networks)
- Automatic error recovery and fallback
- Storage type validation

**LPC Compatibility**
- Added LPC and LuckPermsChat to conflict detection
- ChatFeature auto-disables when LPC detected
- Clean coexistence with LuckPerms Chat plugin
- Override option with ignore-chat-conflicts setting

### Bugs Fixed

- Fixed plugin crash on Leaf 1.21.4
- Fixed config reset bug
- Fixed team deletion from config
- Fixed "not in team" error on creation
- Fixed team data persistence
- Fixed database initialization failures

### Technical Changes

- Added UnsatisfiedLinkError detection
- Added SQLException handling with detailed logging
- Implemented graceful degradation
- Automatic config updates for fallback scenarios
- Updated sellgui.yml with storage documentation

### Compatibility

- Leaf 1.21.4 (fully tested)
- Paper 1.20.x - 1.21.x
- Spigot 1.20.x - 1.21.x
- All Paper forks (Purpur, Pufferfish, Airplane)

### Storage Compatibility

Storage Type | History | Selling | Status
------------ | ------- | ------- | ------
FILE | Works (v1.4.0+) | Works | Recommended default
SQLite | Works | Works | May fail on Leaf
MySQL | Works | Works | Recommended for networks

---

## Version 1.3.7

**Type:** Bug Fixes and Enhancements

### Changes

- Various bug fixes
- Performance improvements
- Feature enhancements

---

## Version 1.3.6

**Type:** Feature Additions

### Changes

- New feature additions
- System improvements
- Bug fixes

---

## Version 1.3.2

**Type:** Documentation Update

### Changes

- Comprehensive documentation created
- Wiki pages established
- Command reference completed
- Permission system documented

---

## Upgrade Guide

### From v1.3.8 or v1.3.9 to v1.4.0

1. Stop your server
2. Backup plugins/PoSMP/ folder
3. Replace old JAR with PoSMP-1.4.0.jar
4. Start server
5. No config changes needed

### For Skript Support (Optional)

1. Install Skript 2.9.5+ from SkriptLang releases
2. Install PoSMP 1.4.0
3. Restart server
4. Create scripts in plugins/Skript/scripts/
5. Check console for "PoSMP Skript addon loaded successfully"

### For History System

If upgrading and using FILE storage:
1. Delete plugins/PoSMP/sell_history.yml (old format)
2. Restart server
3. Make new sales to populate new history format

---

## Version Support

Version | Status | Support
------- | ------ | -------
1.4.0 | Current | Full support
1.3.9 | Previous | Security fixes only
1.3.8 | Previous | Security fixes only
1.3.7 | Legacy | No longer supported
1.3.6 | Legacy | No longer supported
1.3.2 | Legacy | No longer supported

---

## Links

- GitHub Repository: https://github.com/TheCodingLawyer/Better-DonutSMP-PoSMP
- Complete Documentation: DOCUMENTATION.md
- Installation Guide: Installation
- Troubleshooting: Troubleshooting

