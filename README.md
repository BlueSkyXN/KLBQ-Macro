# KLBQ-Macro

Logitech Gaming Mouse Macro Configuration for Rainbow Six Siege

[中文说明](./docs/README_CN.md)

## Overview

This repository contains optimized Logitech mouse macro profiles for Rainbow Six Siege, featuring anti-recoil configurations for various weapons and characters. The macros are designed for use with Logitech Gaming Software (LGS) or Logitech G-Hub.

**Note:** These macros reduce weapon recoil for easier aiming. While they can help with gameplay, consider that Rainbow Six Siege already has relatively low recoil. Use responsibly and only if needed.

## Features

- ✅ Anti-recoil configurations for 50+ weapons
- ✅ Character-specific loadout optimization
- ✅ DPI management and switching support
- ✅ Keyboard G-key bindings
- ✅ Season-specific profiles (Y9S1, etc.)
- ✅ Configurable weapon parameters

## Repository Structure

```
KLBQ-Macro/
├── config/          # Configuration files
│   └── weapons.lua  # Weapon recoil parameters
├── profiles/        # Logitech macro profiles
│   ├── base/        # Standard profiles
│   ├── seasonal/    # Season-specific profiles
│   └── archived/    # Legacy profiles
├── docs/            # Documentation
└── LICENSE          # GPL-3.0 License
```

## Quick Start

### Requirements

- Logitech Gaming Mouse (G series recommended)
- Logitech G-Hub or Logitech Gaming Software (LGS)
- Rainbow Six Siege game

### Installation

1. **Download Profile**
   - Clone or download this repository
   - Navigate to `profiles/base/`
   - Choose `klbq-standard.xml` for the main profile

2. **Import to Logitech G-Hub**
   - Open Logitech G-Hub
   - Click Settings → Profiles
   - Click "Import Profile"
   - Select the downloaded XML file

3. **Configure Game Detection**
   - The profile auto-detects Rainbow Six Siege
   - Manually verify game path in profile settings if needed

4. **Customize Settings**
   - Edit `config/weapons.lua` to adjust recoil values
   - Configure G-key bindings for quick weapon switching

### Basic Usage

1. **Launch Game**: Start Rainbow Six Siege
2. **Profile Activation**: G-Hub will automatically switch to the R6 profile
3. **Weapon Selection**: Use G-keys or mouse buttons to select weapon preset
4. **Fire with Macro**: Hold right-click to aim, left-click to fire with recoil compensation

For detailed configuration, see [SETUP.md](./docs/SETUP.md).

## Configuration Guide

### Weapon Parameters

Edit `config/weapons.lua` to customize weapon settings:

```lua
-- Example: AK-47 configuration
AK47Number = 4  -- Recoil compensation value (0-10)

-- Main weapon configurations
MPXNumber = 5   -- MPX SMG
UMP45Number = 0 -- UMP45 SMG
ELANumber = 8   -- Ela's Scorpion EVO
```

See [WEAPONS.md](./docs/WEAPONS.md) for complete weapon list.

## Profiles

### Base Profile
- `klbq-standard.xml` - Main configuration with all weapons

### Seasonal Profiles
- `r6-siege-y9s1-2024-03-17.xml` - Year 9 Season 1 optimized
- `r6-siege-2024-03-15.xml` - Standard R6 configuration

### Archived Profiles
- `klbq-legacy-2023-06.xml` - Legacy configuration from June 2023

## Troubleshooting

**Profile not activating:**
- Verify game is detected in G-Hub
- Check executable path in profile settings
- Restart G-Hub if necessary

**Recoil compensation too strong/weak:**
- Adjust weapon `Number` values in `config/weapons.lua`
- Lower values = less compensation

**G-keys not working:**
- Ensure you have a Logitech keyboard with G-key support
- Verify G-key assignments in G-Hub

## Disclaimer

⚠️ **Important Notice:**
- These macros are for personal use and educational purposes
- Use of macros may violate game terms of service
- The author is not responsible for any bans or penalties
- Rainbow Six Siege has relatively low recoil - consider playing without macros

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## Credits

- Original Author: [@BlueSkyXN](https://github.com/BlueSkyXN)
- Based on configurations adapted from other gaming macro templates

---

**Game Compatibility**: Rainbow Six Siege (PC)  
**Driver Support**: Logitech G-Hub, Logitech Gaming Software (LGS)  
**Last Updated**: 2024-03-17
