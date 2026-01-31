# CHANGELOG

All notable changes to KLBQ-Macro will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-03-17

### Added
- Year 9 Season 1 (Y9S1) optimized profile
- Improved recoil patterns for new season meta
- Enhanced documentation structure
- Comprehensive README with installation guide
- Chinese language documentation (README_CN.md)
- CHANGELOG for version tracking
- Weapon configuration reference guide

### Changed
- Reorganized repository structure with proper directories
- Renamed files to use English with consistent naming convention
- Moved configuration files to `config/` directory
- Moved profile files to `profiles/` with subdirectories
- Updated weapon parameter naming for consistency

### Fixed
- Fixed typo: `ELAumber` → `ELANumber`
- Fixed typo: `WMWumber` → `WMWNumber`
- Fixed typo: `Q552umber` → `Q552Number`
- Corrected file naming inconsistencies

## [0.9.0] - 2024-03-15

### Added
- Initial Rainbow Six Siege macro configuration
- 50+ weapon recoil profiles
- Character-specific loadout optimization
- DPI management features
- G-key binding support

### Changed
- Base recoil compensation values adjusted for current game version
- Optimized macro timing for better accuracy

## [Legacy] - 2023-06

### Added
- Original legacy configuration
- Basic weapon support
- Initial macro implementation

---

## Version Comparison

| Version | Profiles | Weapons | Key Features |
|---------|----------|---------|--------------|
| 1.0.0   | 3        | 50+     | Y9S1 support, full docs, organized structure |
| 0.9.0   | 2        | 50+     | Base R6 configuration |
| Legacy  | 1        | 40+     | Original implementation |

## Upgrade Guide

### From 0.9.0 to 1.0.0

1. **Backup existing configuration**
   - Export your current G-Hub profile
   - Save any custom weapon values

2. **Update repository**
   ```bash
   git pull origin main
   ```

3. **File location changes**
   - Old: `KLBQ.config` → New: `config/weapons.lua`
   - Old: `KLBQ-Macro.xml` → New: `profiles/base/klbq-standard.xml`
   - Old: `R6/*.xml` → New: `profiles/seasonal/*.xml`

4. **Import new profile**
   - Open G-Hub
   - Import `profiles/seasonal/r6-siege-y9s1-2024-03-17.xml`

5. **Restore custom settings**
   - Edit `config/weapons.lua`
   - Apply your saved weapon values

### From Legacy to 1.0.0

1. **Complete reinstall recommended**
   - Legacy configuration is significantly different
   - Export any custom values first

2. **Follow Quick Start guide**
   - See [README.md](../README.md) for full installation

3. **Reconfigure weapon settings**
   - Old configuration format is incompatible
   - Use new `config/weapons.lua` format

## Known Issues

### v1.0.0
- None reported

### v0.9.0
- Variable naming inconsistencies (fixed in v1.0.0)
- File organization issues (fixed in v1.0.0)

## Planned Features

### v1.1.0 (Planned)
- [ ] Automatic weapon detection
- [ ] In-game overlay integration
- [ ] Per-operator configuration profiles
- [ ] Advanced sensitivity curves
- [ ] One-click setup script

### v2.0.0 (Future)
- [ ] Support for other competitive FPS games
- [ ] Machine learning-based recoil prediction
- [ ] Cloud profile synchronization
- [ ] Mobile companion app

## Migration Notes

### Directory Structure Changes

**Before (Legacy):**
```
KLBQ-Macro/
├── KLBQ.config
├── KLBQ-Macro.xml
├── 卡拉彼丘-罗技-202306.xml
└── R6/
    ├── R6-20240315xml.xml
    └── R6-Y9S1-20240317.xml
```

**After (v1.0.0):**
```
KLBQ-Macro/
├── config/
│   └── weapons.lua
├── profiles/
│   ├── base/
│   │   └── klbq-standard.xml
│   ├── seasonal/
│   │   ├── r6-siege-2024-03-15.xml
│   │   └── r6-siege-y9s1-2024-03-17.xml
│   └── archived/
│       └── klbq-legacy-2023-06.xml
└── docs/
    ├── CHANGELOG.md
    ├── README_CN.md
    ├── SETUP.md
    └── WEAPONS.md
```

## Support

For issues or questions about specific versions:
- [GitHub Issues](https://github.com/BlueSkyXN/KLBQ-Macro/issues)
- [GitHub Discussions](https://github.com/BlueSkyXN/KLBQ-Macro/discussions)
