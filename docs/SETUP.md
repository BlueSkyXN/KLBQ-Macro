# Installation and Setup Guide

Complete guide for installing and configuring KLBQ-Macro for Rainbow Six Siege.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation Steps](#installation-steps)
3. [Configuration](#configuration)
4. [Weapon Setup](#weapon-setup)
5. [G-Key Configuration](#g-key-configuration)
6. [Advanced Settings](#advanced-settings)
7. [Testing](#testing)
8. [Troubleshooting](#troubleshooting)

## Prerequisites

### Required Software

1. **Logitech G-Hub** (Recommended)
   - Download: [Logitech G-Hub](https://www.logitechg.com/en-us/innovation/g-hub.html)
   - Version: Latest stable release
   - Alternative: Logitech Gaming Software (LGS) 9.02+

2. **Rainbow Six Siege**
   - Platform: PC (Steam or Uplay)
   - Version: Latest patch
   - Installed and configured

### Required Hardware

1. **Logitech Gaming Mouse**
   - Recommended models:
     - Logitech G502 (HERO/Proteus)
     - Logitech G Pro Wireless
     - Logitech G403/G703
     - Any Logitech G-series mouse with programmable buttons

2. **Logitech Gaming Keyboard** (Optional)
   - For G-key functionality:
     - Logitech G910
     - Logitech G815/G915
     - Any Logitech keyboard with G-keys

## Installation Steps

### Step 1: Download Repository

**Option A: Git Clone**
```bash
git clone https://github.com/BlueSkyXN/KLBQ-Macro.git
cd KLBQ-Macro
```

**Option B: Direct Download**
1. Visit [GitHub Repository](https://github.com/BlueSkyXN/KLBQ-Macro)
2. Click "Code" → "Download ZIP"
3. Extract to desired location

### Step 2: Install Logitech G-Hub

1. Download G-Hub from Logitech website
2. Run installer and follow prompts
3. Connect your Logitech mouse
4. Verify device is detected in G-Hub

### Step 3: Import Profile

1. **Open G-Hub**
   - Launch Logitech G-Hub application
   - Ensure your mouse is connected and detected

2. **Navigate to Profiles**
   - Click on your mouse device
   - Go to "Profiles" section
   - Click the settings/gear icon

3. **Import Configuration**
   - Click "Import Profile" button
   - Navigate to: `KLBQ-Macro/profiles/base/`
   - Select `klbq-standard.xml`
   - Click "Open"

4. **Verify Import**
   - Profile should appear in your profiles list
   - Check that profile name shows correctly
   - Verify macros are visible

### Step 4: Configure Game Detection

1. **Link to Rainbow Six Siege**
   - In G-Hub, select the imported profile
   - Click "Link Application"
   - Browse to R6 Siege executable:
     - Steam: `C:\Program Files (x86)\Steam\steamapps\common\Tom Clancy's Rainbow Six Siege\RainbowSix.exe`
     - Uplay: `C:\Program Files (x86)\Ubisoft\Ubisoft Game Launcher\games\Tom Clancy's Rainbow Six Siege\RainbowSix.exe`
   - Click "Add"

2. **Test Detection**
   - Launch Rainbow Six Siege
   - G-Hub should automatically switch to R6 profile
   - Profile indicator should show active

## Configuration

### Basic Configuration

1. **Open Configuration File**
   - Navigate to: `KLBQ-Macro/config/`
   - Open `weapons.lua` in text editor
   - Notepad++, VS Code, or any text editor

2. **Understand Parameters**
   ```lua
   -- Weapon Format:
   WeaponName = Value  -- Comment
   
   -- Value Range: 0-10
   -- 0 = No recoil compensation
   -- 10 = Maximum compensation
   ```

3. **Example Configuration**
   ```lua
   AK47Number = 4    -- Moderate compensation
   MPXNumber = 5     -- Medium-high compensation
   UMP45Number = 0   -- Disabled (low recoil weapon)
   ```

## Weapon Setup

### Step 1: Choose Your Weapons

Identify which weapons you use most frequently:

**Popular Attacker Weapons:**
- R4-C (Ash)
- F2 (Twitch)
- AK-12 (Fuze/Ace)
- C8-SFW (Buck)
- 556XI (Thermite)

**Popular Defender Weapons:**
- 416-C Carbine (Jäger)
- MP7 (Bandit)
- Scorpion EVO (Ela)
- MP5 (Doc/Rook)
- K1A (Vigil)

### Step 2: Configure Weapon Values

1. **Edit config/weapons.lua**
   ```lua
   -- Example: Ash main
   R4CNumber = 6     -- R4-C with high compensation
   
   -- Example: Jäger main
   C416Number = 5    -- 416-C with medium-high compensation
   ```

2. **Save Changes**
   - Save the file
   - Restart G-Hub if profile is already active

### Step 3: Test In-Game

1. Launch Training Grounds
2. Select operator with configured weapon
3. Test recoil compensation
4. Adjust values if needed

## G-Key Configuration

### For Logitech Keyboards with G-Keys

1. **Open config/weapons.lua**
2. **Configure G-Key Bindings**
   ```lua
   -- Format: WeaponName_Gkey = KeyNumber
   
   -- Example setup:
   R4C_Gkey = 1      -- Press G1 for R4-C
   C416_Gkey = 2     -- Press G2 for 416-C
   MP5_Gkey = 3      -- Press G3 for MP5
   AK12_Gkey = 4     -- Press G4 for AK-12
   ```

3. **Save and Test**
   - Save configuration
   - In-game, press G-keys to switch weapon profiles
   - Verify correct profile activates

### Alternative: F-Key Mapping

If no G-keys available:
```lua
-- Use F-keys instead (F1-F12)
R4C_Gkey = 0      -- Disable G-key
-- Then manually bind in G-Hub:
-- F1 → Weapon Profile 1
-- F2 → Weapon Profile 2
```

## Advanced Settings

### Secondary Recoil Configuration

Enable two sets of recoil values:

```lua
-- Primary configuration (normal use)
AK12Number = 6

-- Secondary configuration (alternate values)
AK12key = 4        -- Lower compensation for tap firing

-- Activation key (hold while firing)
Second = "lctrl"   -- Hold Left-Ctrl to use secondary values
```

**Usage:**
- Normal fire: Left-click only (uses primary values)
- Alternate fire: Hold Left-Ctrl + Left-click (uses secondary values)

### Right-Click Activation

Control when recoil compensation activates:

```lua
Rightclicknextfire = true  -- Require aiming to activate
-- true = Must hold right-click (ADS) to enable macro
-- false = Always active when firing
```

### DPI Settings

Configure in G-Hub:
1. Open mouse settings
2. Go to "Sensitivity (DPI)"
3. Set up DPI levels:
   - Level 1: 400 DPI (low sensitivity)
   - Level 2: 800 DPI (medium sensitivity)
   - Level 3: 1600 DPI (high sensitivity)

### Mouse Button Assignment

Assign macros to mouse buttons:
1. In G-Hub, go to "Assignments"
2. Click mouse button to configure
3. Select "Macros"
4. Choose weapon macro
5. Click "Assign"

## Testing

### Test Procedure

1. **Launch Training Grounds**
   - Solo mode
   - Classic difficulty
   - Disable "Aim Assist" if present

2. **Select Operator**
   - Choose operator with configured weapon
   - Enter game

3. **Test Recoil**
   - Find a wall
   - Fire full magazine at single point
   - Observe bullet grouping

4. **Evaluate Results**
   - Too high: Bullets go below target → Decrease value
   - Too low: Bullets go above target → Increase value
   - Good: Tight grouping on target → Keep value

5. **Iterate**
   - Adjust configuration
   - Test again
   - Repeat until satisfied

### Comparison Testing

Test with and without macro:
1. Fire without macro (disable in G-Hub)
2. Note recoil pattern
3. Fire with macro enabled
4. Compare patterns
5. Adjust for natural feel

## Troubleshooting

### Profile Not Activating

**Problem:** G-Hub doesn't switch to R6 profile when game launches

**Solutions:**
1. Verify game path in profile settings
2. Check if process name matches:
   - `RainbowSix.exe` or `RainbowSix_BE.exe`
3. Manually activate profile and test
4. Restart G-Hub
5. Reinstall G-Hub if persistent

### Macro Not Working

**Problem:** Recoil compensation not functioning

**Solutions:**
1. Verify macro is assigned to correct mouse button
2. Check if profile is active (profile indicator)
3. Test with different weapon to isolate issue
4. Verify `Rightclicknextfire` setting matches usage
5. Check Windows permissions for G-Hub

### Recoil Too Strong/Weak

**Problem:** Compensation overshoots or undershoots

**Solutions:**
1. Adjust weapon `Number` value:
   - Decrease by 1-2 for less compensation
   - Increase by 1-2 for more compensation
2. Test in increments of 1
3. Consider in-game sensitivity settings
4. May need different values for different scopes

### G-Keys Not Responding

**Problem:** G-key presses don't switch profiles

**Solutions:**
1. Verify keyboard has G-key support
2. Check G-key assignments in G-Hub
3. Ensure `_Gkey` values are correct in config
4. Test with G-Hub overlay visible
5. Reassign G-keys manually in G-Hub

### Game Performance Issues

**Problem:** FPS drops or input lag with macro

**Solutions:**
1. Check G-Hub CPU usage
2. Lower macro polling rate if available
3. Disable G-Hub overlay
4. Update G-Hub to latest version
5. Consider hardware upgrade if persistent

## Support

For additional help:
- [GitHub Issues](https://github.com/BlueSkyXN/KLBQ-Macro/issues)
- [Documentation](../README.md)
- [中文文档](./README_CN.md)

---

**Next Steps:**
- Configure your main weapons
- Test in Training Grounds
- Adjust values for comfort
- Read [WEAPONS.md](./WEAPONS.md) for weapon-specific tips
